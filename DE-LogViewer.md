<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/LogViewer) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-LogViewer)

# Eigenständiger LogViewer

Der LogViewer liest Diagnoseprotokolle unabhängig vom Hauptprogramm. Plugins und
Schlüsseldateien werden nicht benötigt. ZIP entpacken und
`NxFileViewerFork.LogViewer.exe` starten. Self-contained enthält .NET; die
Standardvariante benötigt die .NET 10 Desktop Runtime.

## Bedienung

- Öffnen mit Strg+O, Drag-and-drop oder dem ersten Kommandozeilenargument.
- Informationen erscheinen blau, Warnungen gelb, Error/Critical rot.
- Die Einträge sind nach zugehöriger Datei gruppiert.
- Strg+F fokussiert die Suche. Gesucht wird ohne Beachtung der Großschreibung
  in Meldungen, Zeitstempeln, Schweregraden und Dateipfaden.
- Suchtext, Mindeststufe und RAM-/GC-Filter werden gemeinsam angewendet.
  Dateigruppen bleiben auch bei ausgeblendeten Öffnungsmeldungen sichtbar.
- Mehrzeilige Ausnahmen bleiben ein Eintrag. Das untere Detailfeld zeigt den
  vollständigen Text; Strg+C kopiert den ausgewählten Eintrag mit Dateikontext.
- F5 lädt den aktuellen Dateistand neu. Es gibt keine automatische Überwachung.

`.log` und `.txt` werden nur gelesen. Die Liste ist virtualisiert und hat keine
2.000-Einträge-Grenze. Der Text bleibt für die Suche im RAM; große Dateien
benötigen entsprechend Speicher. Bei deutscher Windows-Anzeigesprache ist die
Oberfläche Deutsch, sonst Englisch.

## Veröffentlichung

Im Stamm des Hauptrepositories:

```powershell
.\Publish.ps1 -LogViewerOnly
```

Damit entstehen x64-/x86-ZIPs mit und ohne Runtime. Ohne Auswahl enthält der
normale Publish-Aufruf diese Pakete ebenfalls; -SkipLogViewer lässt sie aus.
Einzelne EXE-Varianten beschreibt die [Build-Anleitung](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Development).
## Neu in 4.1.1-beta3

Der WPF-LogViewer wird zusätzlich für Windows ARM64 gebaut. Die eigenständige
Avalonia-Variante heißt `NxFileViewerFork.LogViewer.Avalonia.exe` und verwendet
denselben Log-Parser in einer separaten Oberfläche. Sie ist nicht das WPF-Release-
Paket. Siehe [Avalonia-Ausgaben](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Avalonia).
