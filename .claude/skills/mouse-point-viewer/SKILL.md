---
name: mouse-point-viewer
description: Maintain Mouse Point Viewer, the VB.NET .NET Framework 4.8 WinForms desktop inspector. Use for window hit testing, process and pixel information, PropertyGrid, global hotkeys, magnifier geometry and rendering, light/dark themes, native interop, settings, MSTest, CI and release work. Usar también para revisar código, corregir regresiones, refactorizar, implementar funcionalidades y mantener documentación de este repositorio.
---

# Mouse Point Viewer

Use this skill for all work on the repository. Respond to the owner in Spanish; keep code, comments, XML documentation, new UI text, diagnostics and commit proposals in English. Explicit task instructions take precedence. Project-specific contracts override general defaults where necessary.

## Required workflow

1. Read [coding standards](references/coding-standards.md) in full before writing or editing code, tests or scripts. Read [repository and standards](references/repository-and-standards.md) and identify the actual supplied revision, not a presumed historical checkout.
2. Load relevant domain references before making changes: [window hit-testing and interop](references/window-hit-testing-and-interop.md), [property information and refresh](references/property-info-and-refresh.md), [hotkeys and magnifier](references/hotkeys-and-magnifier.md), [themes and settings](references/themes-and-settings.md). Review neighboring source, callers, ownership and existing tests.
3. Read [lessons and regressions](references/lessons-and-regressions.md) for historical failures and outstanding audit candidates. Do not copy historical proposals blindly or treat implementation limitations as desired contracts.
4. Read [testing and verification](references/testing-and-verification.md) before selecting tests and [delivery and release](references/delivery-and-release.md) before producing changes. Respect static-only requests; distinguish portable inspection from real Windows runtime and visual validation.
5. Keep changes scoped, preserve existing functionality and avoid unrequested Git operations, dependencies, broad refactors or test weakening. For repetitive tasks, provide a ready-to-run automation when useful.

## Non-negotiable invariants

- Inspect windows without taking ownership of them, installing input hooks, stealing focus or changing unrelated applications. Global hotkeys must be explicit, releasable and limited in lifetime.
- Keep hit testing, process metadata, GDI resources and coordinate systems correct on x86/x64 and multiple monitors. Handle disappearing windows/processes and unavailable native data without fabricating results.
- Preserve the native PropertyGrid editing/selection/expansion behavior, light and dark chevron indentation, and safe DWM caption repainting. Keep the magnifier non-activating and out of its own capture area whenever geometry permits.
- Keep refresh responsive, resource ownership deterministic and settings/test side effects isolated. Do not claim a visual or native regression fixed without appropriate evidence.

## Definition of done

Verify project includes, API compatibility, relevant regression tests, resource lifetimes, state restoration, encoding, and actual build/test outcomes when authorized and available. Report missing tools, blocked checks and skips. Separate historical outcomes from current results. Preserve the user's work and provide the requested delivery with an English commit title/body for code changes. Never report unexecuted tests as passed.
