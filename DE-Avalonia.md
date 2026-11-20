<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Avalonia) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Avalonia)

# Experimentelle Avalonia-Oberflächen

Seit **4.1.1-beta3** gibt es separate Viewer- und LogViewer-Projekte mit Avalonia.
Sie sind Experimente und bieten keine vollständige Funktionsgleichheit zur WPF-App.
Linux/macOS sind damit noch keine geprüften oder veröffentlichten Releaseziele.

Der Viewer bietet Datei-/Paketübersicht, gemeinsame Metadaten, NCA-Hash-/Signatur-
prüfungen soweit möglich, Stapelordner mit Abbruch, lokale Firmware-Referenzen und
Umbenennen mit Simulation. Deutsch/Englisch/Französisch/Spanisch sowie helles/dunkles/
automatisches Theme sind wählbar. Einstellungen liegen separat in
`NxFileViewerFork.Avalonia.settings.json` neben der EXE.

WPF-Community-Funktionen, vollständige Pluginverwaltung, Updater, Explorer-Integration
und weitere Arbeitsabläufe sind damit nicht automatisch in Avalonia vorhanden.
Der Avalonia-LogViewer teilt Parser und Texte mit dem WPF-LogViewer, hat aber eine
separate Oberfläche.

- `src/NxFileViewer.Avalonia` → `NxFileViewerFork.Avalonia.exe`
- `src/NxFileViewer.LogViewer.Avalonia` → `NxFileViewerFork.LogViewer.Avalonia.exe`

Der normale `Publish.ps1`-Releasepfad bleibt WPF. Für lokale Tests kann
`PublishTest.ps1` Projekte auswählen und mehrere EXEs mit getrennten Zielnamen
kopieren. Details: [Entwicklung und Publish](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Development).
