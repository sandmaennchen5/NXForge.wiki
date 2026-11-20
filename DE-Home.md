<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Home) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Home)

# NxFileViewer Fork

Windows-Anwendung zum Anzeigen, Prüfen und Verwalten von Nintendo-Switch-Paketen,
basierend auf LibHac.

[Downloads](https://github.com/sandmaennchen5/fork_NxFileViewer/releases) ·
[Deutsche Dokumentation](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Documentation) · [Screenshots](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Screenshots)

## Einstieg

1. Viewer-ZIP für x64, x86 oder Windows ARM64 herunterladen und entpacken.
2. Die Variante self-contained enthält .NET. Die Standardvariante benötigt die
   .NET 10 Desktop Runtime passend zur gewählten Architektur.
3. `NxFileViewerFork.exe` aus einem beschreibbaren Ordner starten.
4. Eigene Schlüssel unter Einstellungen → Schlüssel einrichten und Dateien öffnen
   oder in die Stapelprüfung ziehen.

## Funktionen

| Bereich | Möglichkeiten |
| --- | --- |
| Dateiprüfung | NSP, NSZ, XCI, XCZ, NCA und Super-Pakete anzeigen; Inhalte exportieren |
| Integrität | NCA-Hashes, Signaturen, fehlende Inhalte und Schlüssel erkennen |
| Stapelprüfung | Mehrere Dateien/Ordner, Filter, Verlauf, Mehrfachaktionen und CSV/Excel |
| Umbenennen | Eigene Muster für Spiele, Updates, DLC, Super- und Multi-Pakete; Simulation |
| Kompression | NSP ↔ NSZ und XCI ↔ XCZ mit anschließender Prüfung |
| Paketwerkzeuge | NSP/XCI konvertieren, zusammenführen und aufteilen; Rust oder Kronos |
| SD und Homebrew | NRO, NAX0, gesplittete NCAs, emuMMC und Sphaira-MTP |
| NAND | Schreibgeschütztes Lesen und Export von Partitionen |
| Firmware | Firmware-Sätze identifizieren und gegen Hash-Referenzen prüfen |
| Explorer | Klassisches/Windows-11-Menü und Aktionen für mehrere Dateien |
| Updates | Programm, Plugins, Titelquellen und Firmware-Referenzen verwalten |

Die Oberfläche unterstützt Deutsch, Englisch, Französisch und Spanisch sowie
helle, dunkle und systemabhängige Darstellung. Einstellungen und Ergebnisse bleiben
beim Wechsel zwischen den Arbeitsbereichen erhalten.

![Start](https://raw.githubusercontent.com/sandmaennchen5/fork_NxFileViewer/master/screenshots/Start.png)

![Stapelübersicht](https://raw.githubusercontent.com/sandmaennchen5/fork_NxFileViewer/master/screenshots/Batch-Game-Overview.png)

Weitere Anleitungen stehen in der [Dokumentation](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Documentation).
Die vollständige englische Originalseite ist über den Sprachumschalter erreichbar.
## Neu in 4.1.1-beta3

WPF-Pakete gibt es für x64, x86 und Windows ARM64, jeweils mit oder ohne .NET.
Die aktuelle Entwicklungsversion ist **4.1.1-beta3**.

Unter **Info** stehen Fehler-/Funktionsmeldungen mit Support-ID und Umfragen bereit.
Die Umfragen unterstützen Deutsch/Englisch, private Freitext-Antworten und
„Nicht teilnehmen“. Der erste Statistik-Hinweis erklärt die Daten; Schließen, Esc
und der sichtbare Zehn-Sekunden-Countdown lassen die Statistik aktiviert.

- [Community-Funktionen](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Community)
- [Änderungen seit beta2](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Changelog)
- [Experimentelle Avalonia-Oberflächen](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Avalonia)

Die Avalonia-Ausgaben sind separate Experimente und bieten nicht alle Funktionen
der WPF-Hauptanwendung. Linux/macOS sind dadurch noch keine geprüften Releaseziele.
