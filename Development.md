<!-- Generated from docs/Development.md; edit the source repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Development) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Development)

# Development and publishing

[Documentation index](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Documentation) · [Project overview](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Home)

## Build

Use Windows and the .NET 10 SDK; Visual Studio 2026 or later is optional.
Run SDK commands from `src` so `src/global.json` selects the SDK.
`src/Directory.Build.props` supplies shared build settings.

From the repository root:

```powershell
cd src
dotnet restore NxFileViewer.sln
dotnet build NxFileViewer.sln -c Release --no-restore
```

## Tests

The test projects provide xUnit executable runners. From `src`, build to a shared
output directory and then run both executables:

```powershell
$testOutput = [IO.Path]::GetFullPath((Join-Path $PWD '../work/tests/'))
dotnet build NxFileViewer.sln -c Release "-p:OutDir=$testOutput"
& (Join-Path $testOutput 'NxFileViewer.Test.exe') -noLogo -noColor
& (Join-Path $testOutput 'LibHac.NSZ.Test.exe') -noLogo -noColor
```

Automated tests live under `src/*.Test`. The ignored `/test/` directory contains
personal test data.

Download-badge tests run without network access from the repository root:

```powershell
python -B -m unittest discover -s .github/scripts -p test_update_download_badge.py
```

## Full release packages

Run Publish.ps1 from the **repository root**:

```powershell
.\Publish.ps1
```

It builds x64/x86/ARM64 WPF viewer and standalone LogViewer ZIPs, plus x64/x86
legacy transition ZIPs, in standard and self-contained variants, with firmware hashes, the update descriptor and
optional Explorer packages. `-LogViewerOnly` selects the LogViewer packages;
`-SkipLogViewer` omits them. Explorer signing and packaging options are described
in [Explorer integration](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Explorer-integration#publishing).

Application ZIPs contain NxFileViewerFork.exe, nxfileviewer-package.json and LICENSE.txt.

The Build workflow provides separate artifacts retained for seven days. Release
ZIPs belong in GitHub Releases for permanent downloads and application updates.
See [update packages and release automation](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Application-updates).

## Individual executables

Select any of these switches to build only the requested EXEs:

| Program | x64 | x86 | ARM64 |
| --- | --- | --- | --- |
| WPF viewer | `-ViewerX64` | `-ViewerX86` | `-ViewerArm64` |
| WPF LogViewer | `-LogViewerX64` | `-LogViewerX86` | `-LogViewerArm64` |
| Legacy transition updater | `-TransitionX64` | `-TransitionX86` | Not built |

Append `WithRuntime` to any selector for a self-contained variant. Selectors can
be combined:

```powershell
.\Publish.ps1 -ViewerX64
.\Publish.ps1 -ViewerX64 -LogViewerX86WithRuntime
.\Publish.ps1 -TransitionX64WithRuntime -OutputDirectory Publish-Test
```

These modes write EXEs into versioned output subfolders. They create no ZIPs,
release descriptors, firmware archives or Explorer packages. Without `WithRuntime`,
the target machine needs .NET 10 Desktop Runtime for the selected architecture.

## beta3 development version and local test copies

The viewer, WPF/Avalonia LogViewers, Avalonia viewer and transition project use
`4.1.1-beta3` for direct builds. Publish/release commands still take their version
from the main viewer project or an explicit `-Version`; the Explorer package keeps
its independent version. Tag `v4.1.1-beta3` or `4.1.1-beta3` creates a prerelease when
published through the release workflow. Preparing local files does not create a tag
or publish a release.

The local `PublishTest.ps1` helper has project-selection and copy settings near its
start. `$CopyExecutables` accepts several project/name pairs, and `$TestDirectory`
sets the destination. Keep destination names distinct for WPF/Avalonia outputs and
close running test executables before replacement. This helper is not the release
packaging matrix. See [experimental Avalonia builds](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Avalonia).

## Editable defaults and native components

- [Application and naming defaults](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Configuration): embedded at build time; saved user settings take precedence.
- [External sources](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Update-sources): service addresses and package update configuration.
- [Explorer integration](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Explorer-integration): native x64/x86/ARM64 extension and package build.
- [Download badge](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Download-badge): viewer-only release counters and scheduled updates.
- [LogViewer](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/LogViewer) and [logging](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Logging): diagnostics and saved logs.

Release diagnostics map source paths to `/_/NxFileViewer/`, with debug symbols
embedded in the executable. Runtime file paths remain visible.

## Contributing and attribution

Contributions and translations are welcome. See [credits and dependency versions](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/CREDITS.txt),
the [project license](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/LICENSE), [third-party notices](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/docs/THIRD-PARTY-NOTICES.txt)
and [icon provenance](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Icon-provenance). License notices are embedded in the application and available offline on the Info page.

Based on [Myster-Tee/NxFileViewer](https://github.com/Myster-Tee/NxFileViewer) and
[LibHac](https://github.com/Thealexbarney/LibHac). Thanks also to
[eliboa](https://github.com/eliboa), [THZoria](https://github.com/THZoria),
[nicoboss](https://github.com/nicoboss) and the Nintendo Switch community.
