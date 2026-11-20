<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Explorer-integration) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Explorer-integration)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Windows-Explorer-Integration

Unter Einstellungen → Programm → Windows-Dateizuordnungen lassen sich klassisches
und modernes Kontextmenü unabhängig verwalten. Die Registrierung verändert weder
die Windows-Standardanwendung noch UserChoice oder bestehende Öffnen-mit-Einträge.

| Auswahl | Aktion |
| --- | --- |
| Eine unterstützte Datei | Im File öffnen oder prüfen |
| Dateien/Ordner, auch mehrere | Im Batch öffnen oder prüfen |
| NSP/XCI-Dateien | Komprimieren |
| NSZ/XCZ-Dateien | Dekomprimieren |
| NSP/XCI-Dateien | Convert zu NSP/XCI, Split zu NSP/XCI |
| Mindestens zwei NSP/XCI-Dateien | Merge zu NSP/XCI |

Ausdrückliches Öffnen/Prüfen über das Menü übersteuert die automatische
Prüfeinstellung, ohne sie zu ändern. Ordner verwenden die Stapeloptionen.
Ungeeignete gemischte Auswahlen blenden die betreffenden Aktionen aus.

Ein laufender Viewer empfängt weitere Aufträge über eine benutzergebundene Named
Pipe. Während eines Auftrags warten neue Anfragen. Eine UTF-16-Übergabedatei
vermeidet die Windows-Kommandozeilenlängengrenze. Unterschiedliche portable
Installationen haben getrennte Empfänger.

## Klassisches Menü

Hinzufügen/Aktualisieren extrahiert eine passende native DLL nach
%LOCALAPPDATA%/NxFileViewerFork/ExplorerIntegration und registriert HKCU-Einträge.
Administratorrechte oder Standard-App-Änderungen sind dafür nicht nötig.
Unter Windows 11 findet sich dieses Menü unter Weitere Optionen anzeigen.

Nicht mehr registrierte alte DLLs werden bereinigt; aktive, veränderte oder
gesperrte Dateien bleiben erhalten. Explorer wird nicht zwangsweise beendet.

## Modernes Windows-11-Menü

Der Viewer prüft die installierte MSIX-Version unabhängig von der Programmversion
und sucht das höchste passende x64-/ARM64-Explorer-Paket. GitHub liefert
Asset-Digests; andere Quellen benötigen den passenden Descriptor.
Die Einstellung für Vorabversionen gilt auch hier.

Vor einer Zertifikatsbestätigung werden ZIP-Inhalt, Paketidentität, Version,
Architektur, Publisher und Signierer geprüft. Heruntergeladene ZIP-Skripte werden
nicht ausgeführt. Für ein noch nicht vertrautes Zertifikat kann ein sichtbarer
Administratorhelfer mit YES-Bestätigung nötig sein. Abbruch stoppt die Einrichtung.
Die MSIX-Installation erfolgt für den ursprünglichen Benutzer.

Lokale MSIX-Dateien bleiben als Offline-Einrichtung möglich. Moderne und klassische
Registrierung haben getrennte Hinzufügen-/Entfernen-Schaltflächen. Nach einem
Umzug des Viewers die gewünschte Integration erneut hinzufügen. Bei Windows-
Zwischenspeicherung Explorer selbst neu starten oder ab-/anmelden.

## Paketaktionen

Die in den Einstellungen ausgewählte Rust-/Kronos-Engine wird verwendet.
Convert und Split verarbeiten mehrere Quellen einzeln. Merge sortiert anhand der
CNMT-Daten: Spiel → Update → DLC. Ordner und NSZ/XCZ sind für diese Paketaktionen
ausgeschlossen.

Explorer liest zur Menüdarstellung keine Paketmetadaten oder Schlüssel. Split
erscheint deshalb bei NSP/XCI unabhängig von deren tatsächlicher Inhaltsanzahl;
die Verarbeitung prüft die Inhalte im Programm.

<a id="publishing"></a>
## Bauen und Veröffentlichen

Publish erstellt passende Explorer-Setup-ZIPs. Nach einem Programmupdate
klassische Integration erneut hinzufügen oder das moderne Paket aktualisieren,
damit die neue DLL geladen wird. Native Bibliotheken müssen passend zur Architektur
gebaut sein; das Build-Skript prüft das Windows-DLL-Format.

Ausführliche Zertifikats-, Paket- und Prüfbeispiele stehen in der englischen
Referenz. Das Entfernen normaler Dateizuordnungen ist unabhängig von beiden
Kontextmenüs und setzt keine andere Anwendung als Standard.
