<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/User-guide) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-User-guide)

# Bedienungsanleitung

<a id="workspace"></a>
## Arbeitsbereiche

Start, Dateiprüfung, Stapelprüfung, Umbenennen, NAND, Einstellungen, Log und Info
liegen im selben Fenster. Beim Wechsel bleiben Ergebnisse und offene
Einstellungsentwürfe erhalten. Während eines Hintergrundauftrags sind Navigation
und Aktionen auf den aktiven Bereich sowie Log begrenzt. Abbrechen beendet auch
einen noch laufenden Datei-Ladevorgang.

<a id="file-check"></a>
## Dateiprüfung

NSP, NSZ, XCI, XCZ, NCA und Super-Pakete öffnen; NRO und SD-Inhalte sind ebenfalls
unterstützt. Im Inhaltsbaum lassen sich Dateien exportieren und Titelbilder
speichern/kopieren. Metadaten zeigen Titel, Sprache, Firmware, Schlüsselgeneration,
Kompression, Signaturen und Programmsicherheit.

NCA contents only beschreibt ein Paket ohne zusätzliche Tickets/Zertifikate/XML,
nicht automatisch einen Fehler. Eine ungewöhnliche oder unvollständige
Containerstruktur ist von der tatsächlichen Integritätsprüfung zu unterscheiden.

Automatische Hash-Prüfungen können getrennt für Öffnen im Programm, Öffnen über
Windows und Drag-and-drop in Batch aktiviert werden. Sie starten nach dem Laden
und lassen sich abbrechen. Das Anzeigen gespeicherter Ergebnisse startet keine
neue Prüfung.

Solid NCZ kann bei Vorwärtslesen zunächst die davorliegenden Daten dekomprimieren.
Rückwärtszugriffe nutzen einen temporären Festplatten-Cache unter Temp/NCZ.
Dessen Größe kann sich der Nutzlastgröße nähern; genügend Speicherplatz einplanen.

<a id="batch-check"></a>
## Stapelprüfung

Dateien, Ordner oder Archive auswählen beziehungsweise mehrere Quellen gemeinsam
in die Stapelansicht ziehen. Duplikate werden unterdrückt; Rekursion und Archive
lassen sich ein-/ausschalten.

- Dateiliste einlesen liest Metadaten ohne allgemeine Spiele-Hash-Prüfung.
- Einlesen und prüfen kombiniert beide Schritte.
- Alle prüfen bezieht auch aktuell ausgefilterte Ergebnisse ein.
- Firmware-Kandidaten werden beim Scan erkannt und separat geprüft.
- Suchtext, Typ, Integrität, Namensstatus und Nur Fehler lassen sich kombinieren.
- Spaltenbreite, Reihenfolge und Sichtbarkeit werden gespeichert.
- CSV-/Excel-Export und gespeicherte Scanverläufe erleichtern die Auswertung.

Strg/Shift markiert mehrere Zeilen. Rechtsklick auf eine bereits markierte Zeile
erhält die Auswahl. Die Aktionszahl, etwa Komprimieren (2/5), beschreibt die
geeignete Teilmenge. Einzeldatei-Aktionen bleiben der Einzelauswahl vorbehalten.
Paketinhalte derselben physischen Datei werden für Aktionen nicht mehrfach
verarbeitet. Details: [Paketwerkzeuge](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-PACKAGE_ENGINES), [Verlauf](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Batch-history).

<a id="renaming"></a>
## Umbenennen

Eigene Vorlagen für Spiel, Update, DLC, Super- und Multi-Pakete in den Einstellungen
wählen. Simulation zeigt die Änderungen ohne Dateizugriffe zum Umbenennen.
Echtes Umbenennen überschreibt keine vorhandenen Ziele. Namensprüfung im Batch
ist unabhängig von der Integritätsprüfung. Siehe [Benennungsmuster](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Renaming).

<a id="keys-and-title-sources"></a>
## Schlüssel und Titelquellen

prod.keys und title.keys haben getrennte Abschnitte. Standardorte, Benutzerordner
und ein eigener Pfad werden geprüft; die tatsächlich verwendete Datei ist markiert.
Neu laden erkennt geänderte Dateien ohne Neustart. Fehlende Schlüssel werden
getrennt von unbenutzten Schlüsseln oder erlaubten Delta-Auslassungen angezeigt.

Master Keys ersetzen keine benötigten Title Keys. Bei fehlenden Title Keys helfen
Rights-ID und zugehöriges Ticket/title.keys. Schlüsselwerte werden in Logs
maskiert und nicht in Verlaufssnapshots gespeichert.

Kopieren nach %USERPROFILE%/.switch und Downloads sind ausdrückliche Aktionen;
es gibt keinen automatischen Schlüsseldownload beim Start. Bestehende Zieldateien
erfordern eine Ersatzbestätigung. Titelanbieter und Titel-Webseite sind
unabhängig konfigurierbar. Details: [Titelquellen](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Title-providers).

<a id="archives-and-firmware"></a>
## Archive und Firmware

ZIP/7z und verschachtelte Archive werden unterstützt. Virtuelle Pfade kennzeichnen
die Archivkette. Ein Archiv wird für gemeinsame Nutzung unter Temp/ZIP entpackt;
genügend Platz vorsehen. Bereits geladene Einträge verwenden denselben Cache.
Schließen gibt die temporären Daten frei.

Gemischte Archive können Spiele und Firmware enthalten. Archivmitglieder werden
nicht unmittelbar umbenannt, verschoben oder konvertiert. Firmware-Prüfung
vergleicht NCA-Größen und SHA-256 und meldet fehlende, zusätzliche, doppelte oder
veränderte Dateien. Siehe [Firmware-Prüfung](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Firmware-verification).

<a id="updates-and-local-storage"></a>
## Updates und lokale Speicherung

Die Update-Seite bündelt Programm-, Plugin-, TitleDB- und Firmware-Aktionen.
Automatische Prüfungen sind optional; Installationen benötigen die vorgesehene
Bestätigung. Unterschiedliche Versionen/Architekturen/Runtime-Varianten werden
berücksichtigt. Siehe [Programmupdates](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Application-updates).

Settings, Plugins, Cache, Temp, History, Logs und Updates liegen beim Programm.
Das Verzeichnis muss beschreibbar sein; es gibt keinen allgemeinen Ausweichspeicher
für Programmdaten in AppData. Gesonderte Explorer-Registrierungsdaten verwenden
weiterhin die dafür vorgesehenen Windows-Benutzerpfade.

<a id="windows-file-associations"></a>
## Windows-Dateizuordnungen

Dateizuordnungen in den Einstellungen registrieren und anschließend die
Standardanwendung über Windows Öffnen mit auswählen. Andere Anwendungen und
Windows UserChoice werden nicht eigenmächtig überschrieben. Nach einem Umzug
die Registrierung erneuern.

[Explorer-Menüs](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Explorer-integration), [NAND](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-NAND-plugin) und
[SD/MTP](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-SD-and-MTP) haben eigene Anleitungen.
## Neu in 4.1.1-beta3

Unter **Info → Fehler / Funktionswunsch melden** lassen sich beide Arten von
Meldungen senden. Die öffentliche Support-ID hilft beim Wiederfinden. Ein
anonymisierter öffentlicher Log-Auszug und das unveränderte private Sitzungslog
sind unabhängig auswählbar.

**Info → Umfragen** bietet Auswahl- und private Freitext-Antworten. „Nicht
teilnehmen“ speichert die Entscheidung beim Dienst und entfernt weitere
Start-Erinnerungen; „Doch teilnehmen“ hebt das wieder auf. Die Sprachauswahl
verändert keine Stimme. Siehe [Community-Funktionen](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Community).
