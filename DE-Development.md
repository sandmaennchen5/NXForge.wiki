<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Development) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Development)

# Bauen, Testen und Veröffentlichen

Windows und das .NET 10 SDK werden benötigt; Visual Studio 2026 oder neuer ist
optional. SDK-Befehle aus src starten, damit src/global.json berücksichtigt wird.
Directory.Build.props liegt ebenfalls dort und enthält gemeinsame Build-Vorgaben.

```powershell
cd src
dotnet restore NxFileViewer.sln
dotnet build NxFileViewer.sln -c Release --no-restore
```

## Tests

Die Testprojekte stellen ausführbare xUnit-Runner bereit. Aus src:

```powershell
$testOutput = [IO.Path]::GetFullPath((Join-Path $PWD '../work/tests/'))
dotnet build NxFileViewer.sln -c Release "-p:OutDir=$testOutput"
& (Join-Path $testOutput 'NxFileViewer.Test.exe') -noLogo -noColor
& (Join-Path $testOutput 'LibHac.NSZ.Test.exe') -noLogo -noColor
```

Automatisierte Tests stehen unter src/*.Test. Das ignorierte Verzeichnis /test
enthält persönliche Testdaten. Badge- und Wiki-Exporttests sind separate
Python-Unittests unter .github/scripts.

## Vollständige Release-Pakete

Publish.ps1 aus dem Repository-Stamm ausführen:

```powershell
.\Publish.ps1
```

Es entstehen Viewer-, Übergangs- und LogViewer-ZIPs für x64/x86 mit/ohne Runtime,
Firmware-Hashes, Update-Descriptor und optionale Explorer-Pakete.
-LogViewerOnly baut nur die LogViewer-Pakete; -SkipLogViewer lässt sie aus.

<a id="individual-executables"></a>
## Einzelne EXE-Varianten

| Programm | x64 | x86 |
| --- | --- | --- |
| Viewer | -ViewerX64 | -ViewerX86 |
| LogViewer | -LogViewerX64 | -LogViewerX86 |
| Übergangs-Updater | -TransitionX64 | -TransitionX86 |

WithRuntime an den Schalter anhängen, um eine Variante mit Runtime zu erhalten.
Mehrere Schalter sind kombinierbar. Beispiel:

```powershell
.\Publish.ps1 -ViewerX64 -LogViewerX86WithRuntime
```

Die EXEs landen in versionierten Unterordnern. Diese Auswahl erzeugt keine ZIPs,
Firmware-Pakete, Explorer-Setups oder Release-Descriptoren.

Konfiguration siehe [src/config](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Configuration), native Explorer-Builds
siehe [Explorer-Integration](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Explorer-integration).
Release-Diagnosen verwenden /_/NxFileViewer/ statt des lokalen Checkoutpfads;
Laufzeit-Dateipfade bleiben sichtbar. Lizenzhinweise sind im Programm unter Info
auch offline verfügbar.
## Neu in 4.1.1-beta3

Die Desktop- und Transition-Projekte verwenden **4.1.1-beta3**. Publish und
Release-Workflow übernehmen weiter die Hauptprojektversion bzw. den expliziten
Version-Parameter. Die Explorer-Paketversion bleibt unabhängig.

Der WPF-Publish baut Viewer und LogViewer für x64/x86/ARM64, Transition-Pakete für
x64/x86, jeweils mit/ohne Runtime. EXE-Auswahl: `-ViewerArm64`, `-LogViewerArm64`
und jeweils `WithRuntime`.

Der lokale `PublishTest.ps1` erlaubt mehrere ausgewählte Projekte und mehrere
EXE-Kopien mit getrennten Zielnamen. Avalonia-Viewer und -LogViewer müssen von
WPF-Zielnamen unterschieden werden. Siehe [Avalonia](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Avalonia).

Das Vorbereiten der Dateien erstellt keinen Tag und veröffentlicht kein Release.
