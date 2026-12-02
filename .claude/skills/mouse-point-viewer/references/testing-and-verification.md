# Testing and verification

- Use existing SDK-style MSTest net48 project, not xUnit or a replacement target. Tests reference actual application, with InternalsVisibleTo. 147 TestMethod and 112 DataRow attributes observed at baseline; not a count of executed cases. Assembly DoNotParallelize is required because tests share Main search options and native desktop/global theme state. Use STATestClass where appropriate, dispose owned windows, and restore state via Finally/cleanup.
- Pure suites: AllInfoContainerTests, GeometryPropertyInfoTests, ProcessPropertyInfoTests, PixelColorPropertyInfoTests, WebColorConverterTests, WindowPropertyInfoTests, WindowHelperTests and geometry parts of MagnifierTests. Preserve exact text, color aliases, boundary/invalid values, x86/x64 handle semantics. Test missing/disappearing process without touching real user processes.
- Native/UI suites: MainFormTests, GlobalHotkeyManagerTests, MagnifierTests, NativeMethodsTests, ThemeTests, UIComponentsTests, WindowHelperIntegrationTests, ImageHelperTests as appropriate. Inspect actual categories per method/class. `UI` category covers desktop-dependent tests. WindowSearchOptionsScope restores shared flags; TestWindow creates owned borderless TopMost fixtures and bounded WaitUntil (3 seconds). Use synthetic colors and real window Z-order for integration, not the user's desktop state. Ignore irrelevant layered/transparent overlays in fixtures except tests intentionally exercising them. No forced cursor motion, global keyboard hooks, real user clipboard writes, production preference changes or termination of foreign processes. Use isolated Windows session for hotkeys and screen sampling; unregister promptly even on failure. Avoid showing Main in DEBUG, which creates an extra debug overlay.
- Preserve the tests that proved native NumericUpDown clamping, visual-style flag restoration, PropertyGrid expansion persistence and the dark/light glyph restoration. Do not relax a test merely to match a regression. When a test's premise was wrong, explain the real behavior and retain a targeted test for the intended contract.
- Test real native effects on Windows: x86/x64 ABI, HDC lifetime on BitBlt failure, missing/rapidly changing HWNDs, multi-monitor/DPI positioning, hotkey conflicts and repeated show/hide, dark/light alternation then title-bar dragging, visible chevrons at all nested levels, focus, keyboard and designer. Use repeated samples for compositor-dependent assertions with bounded timeout rather than fixed sleeps or image assumptions. A reflected property or successful build is not visual proof.
- Historical conversation reports successful compilation with reference assemblies but no native Windows test execution; do not conflate with current outcomes. Earlier counts (81 methods/83 DataRow, later 144/112) are historical only. Static-only instructions override all commands below.

## Windows verification example (PowerShell 5.1, from repository root)

Use installed Visual Studio MSBuild and NuGet; detect actual executable paths (PATH or vswhere). Use actual configuration/platform; do not install tools or clear global caches without authorization. Stop on native-command failures. The following is a restricted first pass, not the full suite:

```powershell
$solution = 'Source\Mouse Point Viewer.sln'
$tests = 'Source\Mouse Point Viewer.Tests\Mouse Point Viewer.Tests.vbproj'
$msbuild = (Get-Command msbuild.exe -ErrorAction Stop).Source
$nuget = (Get-Command nuget.exe -ErrorAction Stop).Source
& $nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
& $msbuild $solution /p:Configuration=Release /p:GenerateResourceUsePreserializedResources=false /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('mpv-tests-' + [Guid]::NewGuid().ToString('N'))
[void][IO.Directory]::CreateDirectory($results)
& dotnet test $tests -c Release --no-build --filter 'TestCategory!=UI' --results-directory $results --logger 'trx;LogFileName=unit.trx'
$exitCode = $LASTEXITCODE
$trx = Join-Path $results 'unit.trx'
if (-not (Test-Path -LiteralPath $trx -PathType Leaf)) { throw 'Missing test results.' }
[xml]$report = Get-Content -LiteralPath $trx -Raw
$c = $report.TestRun.ResultSummary.Counters
if ($null -eq $c) { throw 'Missing test counters.' }
$c | Format-List
if ($exitCode -ne 0 -or [int]$c.total -le 0 -or [int]$c.executed -ne [int]$c.total -or [int]$c.passed -ne [int]$c.total) { throw 'Test run did not fully pass.' }
```

Inspect skips, inconclusive outcomes, not-executed and aborted cases; preserve logs. Some uncategorized tests may still need Windows. Full native/visual verification requires an isolated interactive Windows desktop: remove filter only there and use a separate results directory. Report actual build warnings/errors, framework/platform, selected filter, counts and limitations. Do not run --no-build against stale output. No automatic release on success.
