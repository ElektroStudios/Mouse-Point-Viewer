# Repository and standards

## Inspected baseline

- Repository: https://github.com/ElektroStudios/Mouse-Point-Viewer
- `master` at `8373395006b05cb0af47156a8062d43bc4629244`, version 1.4.1.0; 34 commit messages/bodies reviewed. The attached source matched 21 selected Git blobs after allowing CRLF-to-LF normalization. Treat these facts as a baseline, not permanent versions or test counts.
- `Source/Mouse Point Viewer.sln` contains the classic VB WinForms application `Source/Mouse Point Viewer/Mouse Point Viewer.vbproj` and SDK-style `Source/Mouse Point Viewer.Tests/Mouse Point Viewer.Tests.vbproj`.
- Both target .NET Framework 4.8, with AnyCPU/x86/x64 configurations and Prefer32Bit=False. Strict/Explicit On, Infer Off, Binary comparison; 50 inspected VB files use UTF-8 BOM and CRLF. Follow the shared standards and preserve existing file bytes outside changes.
- Application uses framework references (System.Drawing, System.Windows.Forms, System.Configuration, System.Numerics, System.ValueTuple, etc.); no packages.config or active System.Resources.Extensions dependency. The test project uses Microsoft.NET.Test.Sdk 18.11.0, MSTest.TestAdapter and MSTest.TestFramework 4.5.2, plus framework references and a ProjectReference to the real application. Do not change framework or test runner merely to simplify a sandbox build.
- Commit `fd2a02e86920c197d69cbff61f91f16f024f3643` deliberately removed System.Resources.Extensions. Application and Sonar build set GenerateResourceUsePreserializedResources=false. The residual test-project comment about preserialized resources is not evidence that the removed package is needed. Inspect actual project/configuration before changing dependencies.

## Architecture and ownership

- `UI.vb` contains class Main, its refresh/status timers, display preferences, clipboard and hotkey orchestration. `UI.Designer.vb` and `UI.resx` are designer-managed; preserve initialization and real designer compatibility.
- `Helpers/WindowHelper.vb` owns window discovery and pixel sampling; `Win32/NativeMethods.vb`, `Constants.vb`, `Win32.vb` define native declarations and types. `PropertyInfos/` provides PropertyGrid and clipboard models, including ProcessPropertyInfo and AllInfoContainer. `TypeConverters/WebColorConverter.vb` and `UITypeEditors/PixelColorEditor.vb` implement color conversion and display.
- `Hotkeys/` implements message-only NativeWindow registration; `Magnifier/` separates pure geometry from the live Form. `Theming/` owns palette, native theme and reflection helpers; `Extensions/PropertyGridExtensions.vb` supplies internal grid access. `Helpers/ImageHelper.vb` provides resized images; Resources contains separate black and white GitHub marks.
- Preserve the existing empty root namespace and InternalsVisibleTo("Mouse Point Viewer.Tests"). Explicitly register new classic-project Compile/EmbeddedResource items, avoid accidental duplicate files or changes to generated files. Do not introduce a separate library or new control suite unless the task needs it.
- Scope: an observational desktop inspector, not a mouse-locking utility, input logger, or process controller. Do not import unrelated functionality or execute inspected processes. Treat screenshots, clipboard and window captions as potentially private data; never export or log real user data during tests.
