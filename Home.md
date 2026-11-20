<!-- Generated from README.md; edit the source repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Home) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Home)

# NxFileViewer Fork v4

[![Viewer downloads](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/sandmaennchen5/fork_NxFileViewer/master/.github/downloads.json)](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Download-badge)

Browse, verify and manage Nintendo Switch packages in a Windows desktop application based on [LibHac](https://github.com/Thealexbarney/LibHac).

**[Download](https://github.com/sandmaennchen5/fork_NxFileViewer/releases)** · **[Documentation](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Documentation)** · **[Screenshots](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Screenshots)** · **[Changelog](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Changelog)** · **[Discord](https://discord.gg/tjvhd3jw3d)**

## Get started

1. Download and extract the **x64**, **x86** or **Windows ARM64** WPF viewer ZIP matching your system.
2. Choose **self-contained** to include .NET, or install [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) for the standard ZIP.
3. Start `NxFileViewerFork.exe` from a writable folder and configure your keys under **Settings → Keys**.
4. Open a file, drop files/folders into Batch, or use the optional Explorer menu.

Firmware references, the standalone LogViewer and Explorer setup packages are separate downloads. See [installation and updates](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Application-updates).

The current development prerelease is **4.1.1-beta3**; see the [changes since beta2](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Changelog#411-beta3---2026-11-20). Experimental Avalonia builds have a smaller feature set than the WPF viewer.

## Features

| Feature | Capabilities |
| --- | --- |
| [File browser](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/User-guide#file-check) | NSP, NSZ, XCI, XCZ, NCA and Super packages; content tree, metadata, images and exports |
| [Integrity checks](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/User-guide#file-check) | NCA hashes and signatures, missing contents/keys, package structure and security information |
| [NUP (experimental)](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/User-guide#nup-files) | Base game, update and DLC metadata, ExeFS/RomFS browsing and SHA-256 verification in File and Batch |
| [Batch processing](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/User-guide#batch-check) | Multiple files/folders, selected-file actions, filtering, sorting, saved history and CSV/Excel export |
| [Renaming](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Renaming) | Independent game/update/DLC/Super/multi-package presets, custom variables, simulation and target folders |
| [Compression](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/NSZ-plugin) | NSP ↔ NSZ and XCI ↔ XCZ using nicoboss/nsz or nscb_rust, with source/output verification |
| [Package tools](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/PACKAGE_ENGINES) | Convert, merge and split NSP/XCI using nscb_rust or Kronos; merge order game → update → DLC |
| [Homebrew and SD](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/SD-and-MTP) | NRO metadata, read-only NAX0, FAT32 split NCAs and emuMMC content discovery |
| [Sphaira MTP](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/SD-and-MTP) | Import Switch files/folders into a local cache; experimental direct reading |
| [NAND](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/NAND-plugin) | Read-only dump analysis and partition export through NxNandManager |
| [Archives](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/User-guide#archives-and-firmware) | ZIP/7z, nested archives, game packages and firmware folders |
| [Firmware](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Firmware-verification) | Identify and verify firmware sets; online references and optional offline hashes |
| [Explorer integration](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Explorer-integration) | Classic/Windows 11 menus, file associations and multi-file open, verify and package actions |
| [Key management](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/User-guide#keys-and-title-sources) | prod.keys/title.keys discovery, validation, custom paths and missing-key diagnostics |
| [Title sources](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Title-providers) | Configurable title-name providers and title websites |
| [Updates](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Application-updates) | Application/plugin update checks, architecture/runtime matching and verified downloads |
| [Diagnostics](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Logging) | Live logs, retained sessions and a separate [LogViewer](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/LogViewer) |
| Interface | English, French, German and Spanish; light/dark/system themes; shared workspace with retained results |

Detailed workflows, configuration and limitations are in the **[documentation](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Documentation)**.

## Screenshots

![Start](https://raw.githubusercontent.com/sandmaennchen5/fork_NxFileViewer/master/screenshots/Start.png)

![Batch game overview](https://raw.githubusercontent.com/sandmaennchen5/fork_NxFileViewer/master/screenshots/Batch-Game-Overview.png)

[All screenshots](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Screenshots)

## Feedback and community

Report bugs or feature requests, find your Support ID and participate in polls under **Info**. See [feedback, polls and usage statistics](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Community) for public/private log choices, reminders, optional reporting and companion-service requirements.

## Development and credits

Build with the **.NET 10 SDK** on Windows; see [build, tests and publishing](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Development).
Default settings and naming presets are editable under [src/config](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Configuration).

Based on [Myster-Tee/NxFileViewer](https://github.com/Myster-Tee/NxFileViewer) and [LibHac](https://github.com/Thealexbarney/LibHac).
See [credits](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/CREDITS.txt), [license](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/LICENSE) and [third-party notices](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/docs/THIRD-PARTY-NOTICES.txt).
