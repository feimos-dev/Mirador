<p align="center">
  <img src="src/Mirador.App/Assets/Mirador.png" width="128" height="128" alt="Mirador's icon: Monado's hexagon set into four window panes">
</p>

<h1 align="center">Mirador</h1>

A Windows app for running [Monado](https://monado.freedesktop.org/), the open-source OpenXR runtime, with the headsets
it supports. Mirador installs Monado, starts and stops it, switches the active OpenXR runtime and starts Monado when a
game needs it. A profile can add a headset module, which keeps the headset's own software out of the way (Pimax's),
and a direct-mode layer for a headset the GPU's driver keeps off the desktop (NVIDIA's).

While Monado runs, Mirador puts two things in the headset: a home, a floor grid shown whenever no game is, and a
dashboard, a bar the system button opens over the home and over games, with the controllers' batteries, a recentre
button, the desktop on a panel (the laser is the mouse) and an exit button. Holding the system button for a second
recentres. Both need a Monado that offers libmonado.

## Installing

Download `Mirador-<version>-setup.exe` from [Releases](https://github.com/feimos-dev/Mirador/releases/latest) and run
it. Requires Windows 10 version 2004 or newer, x64. The installer and Mirador's programs are signed by Finn Zeruhn.
Mirador downloads Monado itself, and installs OpenLamina (OpenComposite) for OpenVR games when you ask it to.

## Building

You need Windows 10 version 2004 or newer, the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and the
Windows 11 SDK (10.0.26100). The app is WinUI 3, unpackaged and self-contained, for x64 only.

```powershell
tools\build.ps1          # Release build of Mirador.slnx
tools\build.ps1 -Test    # the same, then all tests
dotnet run --project src\Mirador.App -p:Platform=x64
```

The stand-in (`standin\`, C) needs Visual Studio's C++ x64 tools; `tools\build.ps1` builds it first (with a warning,
not a failure, when they're missing) into `artifacts\standin\mirador-standin.exe`, and `standin\build.ps1` builds it
alone.

The direct-mode Vulkan layer (`layer\`, C++) needs the same tools, CMake and Ninja (Visual Studio's) and vcpkg (its
`vcpkg.json`); `tools\build.ps1` builds it into `artifacts\layer-build` after the stand-in and, with `-Test`, runs its
Catch2 tests (skipped with a warning when the C++ tools are missing, except on CI). `tools\build-cmake.ps1 -Source layer
-BuildDir artifacts\layer-build -Configure -Build -Test` builds it alone.

The installer: `tools\build-bundle.ps1` puts the install layout in `artifacts\bundle`, then
`tools\build-installer.ps1` (Inno Setup 6: `winget install JRSoftware.InnoSetup`) makes
`artifacts\Mirador-<version>-setup.exe` from it. The bundle has the layer, which it builds from `layer\`, and no Monado
or OpenLamina: Mirador downloads Monado, and installs OpenLamina with OpenLamina's own installer.

CI (`.github/workflows/`):
- `build.yml` builds and tests every push and pull request on a Windows runner, leaving out tests marked
  `Category=Hardware` (`tools\build.ps1 -Test -SkipHardware`).
- `release.yml` builds the installer on every push (an artifact of the run); only a `v*` tag signs it and puts it on
  its release (a new draft, or the release made on GitHub's release page), after checking the tag against `<Version>`.
- `monado-weekly.yml` builds the bundled Monado: upstream Monado's `main` with `tools\build-monado.ps1`, checked by
  `tools\check-monado-build.ps1` and then started headless with an OpenXR app connecting
  (`tools\check-monado-session.ps1`). On Mondays (and when started by hand) it publishes the build as a
  prerelease `monado-<date>-<commit>`, which Mirador's helper downloads; it keeps the last two. A push that changes the
  recipe, the checks or the workflow builds and checks without publishing. Scheduled runs only start from `main`.

Signing a release waits for the maintainer's approval; every other build, the weekly Monado included, is unsigned.

## Layout

| Project | What it is |
|---|---|
| `src\Mirador.App` | The WinUI 3 app (`Mirador.exe`) |
| `src\Mirador.Core` | UI-free core: data paths, profiles, the Monado service and the session, builds and Verify |
| `src\Mirador.DirectMode` | NVIDIA direct mode: the layer's checks, the display check, and the layer's part of a session |
| `src\Mirador.Pimax` | The Pimax module: the P3C headsets (Crystal Light, Crystal Super, Dream Air SE, Dream Air), each with its own steps |
| `layer\` | The direct-mode Vulkan layer (C++), registered by the helper while a profile uses it |
| `tools\xr-check\` | Verify's OpenXR test client (C++) |
| `src\Mirador.Xr` | The home and the dashboard in the headset (`Mirador.Xr.exe`, on StereoKit), started beside Monado, and the desktop program the dashboard starts |
| `tools\openxr-loader\` | The Khronos OpenXR loader as a DLL for the desktop program (vcpkg) |
| `src\Mirador.Ipc` | Messages between the app and the helper service, and between the app and the home and dashboard |
| `src\Mirador.Helper` | The helper Windows service, which does the steps that need admin rights |
| `standin\` | The stand-in (C): sits where Monado's runtime DLL looks for the service (as `mirador-standin.exe`, and as `monado-service.exe` for builds configured as upstream does) and asks Mirador to start Monado |
| `installer\` | The Inno Setup script |
| `tests\` | xUnit tests, one project per source project |

Mirador keeps its data in `%LOCALAPPDATA%\Mirador\`. Uninstalling leaves it there, with the branches Mirador built
(`Builds\`) and its build tools (`tools\`), often several gigabytes: delete that folder by hand to remove them too.
OpenLamina is an app of its own: Windows' Installed apps removes it. An OpenComposite installed before the rename is another app: Mirador leaves it alone, and Home says so when OpenVR games still go to it.

The helper service is not part of a plain build. To try it on a development machine, run
`tools\dev-install-helper.ps1` from an administrator PowerShell (it installs the service `MiradorHelper` from
`%ProgramFiles%\Mirador\`, beside the app, as the installer does) and `tools\dev-uninstall-helper.ps1` to take it out again.

## Dependencies

Every version is pinned in `Directory.Packages.props` (central package management); stable releases only, but for
StereoKit.

- .NET 10, `net10.0-windows10.0.26100.0`, minimum Windows version 10.0.19041.0.
- Windows App SDK 2.6.5 (WinUI 3), self-contained.
- The helper service uses `Microsoft.Extensions.Hosting` 10.0.14, `Microsoft.Extensions.Hosting.WindowsServices`
  10.0.14 and `System.Management` 10.0.14 (the newest stable releases).
- xUnit 2.9.3 with `xunit.runner.visualstudio` 4.0.1 and `Microsoft.NET.Test.Sdk` 18.11.0, on VSTest.
- `CommunityToolkit.WinUI.Controls.SettingsControls` 8.2.251219 and `H.NotifyIcon.WinUI` 2.4.1: both declare only
  "Windows App SDK 1.6 or newer", so they were checked against 2.6.5. Both restored, compiled and ran there (a
  `SettingsCard` holding a working `Slider`, and a tray icon with a one-item menu that Windows registered), so Mirador
  uses them as they are, with no `SettingsRow` of its own and no `Shell_NotifyIconW` code.
- `CommunityToolkit.Mvvm` 8.4.2 for the pages' view models.
- [StereoKit](https://stereokit.net/) `0.4.0-preview.3902` for the home and the dashboard: a preview, because the
  stable 0.3 line has no laser pointing at buttons and no haptics. The icons (`src\Mirador.Xr\Assets`) are drawn by
  `tools\make-xr-icons.py` (Python with Pillow).
- The desktop program (`Mirador.Xr.exe --desktop`, which the dashboard starts) shows a monitor as an OpenXR quad layer
  from a D3D11 overlay session of its own: `Silk.NET.OpenXR` 2.23.0 for OpenXR, `Vortice.Direct3D11` 3.8.3 for D3D11
  and Windows.Graphics.Capture, and the Khronos OpenXR loader as a DLL, which `tools\openxr-loader` builds through
  vcpkg.
- The icons in `src\Mirador.App\Assets` (also the picture at the top of this README) are drawn by
  `tools\make-icons.py` (Python with Pillow).

## License

[Boost Software License 1.0](LICENSE).

The home and the dashboard are built on StereoKit, Vortice.Windows, SharpGen.Runtime and Silk.NET, and draw the
controllers with the WebXR Input Profiles' models, all under the MIT license, and the desktop program loads OpenXR
through the Khronos OpenXR loader (Apache-2.0, MIT and BSL-1.0):
[their notices](src/Mirador.Xr/Assets/THIRD-PARTY-NOTICES.txt).

The icons contain Monado's logo, from Monado's Android launcher icon, Copyright 2023, Collabora, Ltd.,
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); Mirador's icons recolour it and set it into four panes.
