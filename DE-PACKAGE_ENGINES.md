<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/PACKAGE_ENGINES) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-PACKAGE_ENGINES)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Paketwerkzeuge: Rust, Kronos und NXPress

Unter **Einstellungen → Plugins → Zusammenführen / Inhalte aufteilen / Umwandeln** kannst du eine Hauptengine und eine optionale Backupengine wählen. Zur Auswahl stehen nscb_rust, Kronos / NSC_BUILDER und NXPress. Die Auswahl für Kompression und Dekompression ist unabhängig.

Unter **Einstellungen → Optionale Funktionen** enthält der Kasten **Plugins** die Schalter für Plugins und Startseiten-Verknüpfungen. Deaktivierte Plugins stehen für neue Aufgaben nicht zur Auswahl. Bei verwalteten Installationen bietet der Viewer beim Deaktivieren die Deinstallation an.

## Installation

Installieren/Aktualisieren lädt das Werkzeug herunter und speichert den neuen
Pfad erst nach erfolgreicher Prüfung. Andere offene Einstellungsänderungen
werden dadurch nicht übernommen. Jede Installation liegt in einem neuen Ordner
unter Plugins/PackageEngines; frühere Versionen bleiben erhalten.

Rust wird aus dem neuesten stabilen Release von cxfcxf/nscb_rust geladen und
gegen den SHA-256-Wert des GitHub-Assets geprüft. Für Kronos wird der aktuelle
master-Commit vor dem Download festgehalten. Der Installer ergänzt geprüftes
portables Python 3.12.10 x64 und Abhängigkeiten von PyPI. System-Python wird nicht
verändert. Erst ein erfolgreicher CLI-Starttest aktiviert die Installation.
Da PyPI die Bibliotheksversionen auflöst, ist sie nicht vollständig reproduzierbar.

## Aktionen

| Aktion | Verarbeitung |
| --- | --- |
| Convert zu NSP / XCI | Jede gewählte lokale NSP/XCI-Datei einzeln |
| Merge zu NSP / XCI | Mehrere Dateien zu einem Paket |
| Split zu NSP / XCI | Enthaltene Inhalte einer Super-Datei als einzelne Pakete |

Split ist kein FAT32-Dateisplit. NSZ/XCZ müssen für diese Paketaktionen vorher
dekomprimiert werden. Pro Title-ID ist nur eine Version erlaubt.

Mehrfachauswahl bleibt beim Rechtsklick erhalten. Die Anzahl im Menü zeigt,
wie viele markierte Dateien für die Aktion geeignet sind. Merge sortiert anhand
der erneut gelesenen CNMT-Daten: Spiel → Update → DLC. Bei Super-Dateien entscheidet
der früheste enthaltene Typ in dieser Rangfolge; innerhalb eines Rangs bleibt
die Eingabereihenfolge erhalten.

## Prüfung und Ausgabe

Quellen bleiben unverändert. Beide Engines arbeiten in einem isolierten temporären
Auftrag unter dem Zielordner. Die NCA-Integrität sowie alle Titel-IDs und Versionen
werden vorher und nachher geprüft. Geänderte Signaturen bei gültigen Hashes sind
für Repacking zulässig; fehlende oder beschädigte Inhalte verhindern die Ausgabe.
Eine automatische Firmware-/Schlüsselgenerations-Absenkung ist nicht aktiviert.

Geprüfte Dateien gelangen einzeln in einen neuen NXFV-<Operation>-<ID>-Ordner.
Vorhandene Ergebnisse werden nicht überschrieben. Vorübergehende Sperren werden
kurz wiederholt. Bei dauerhaftem Veröffentlichungsfehler bleiben geprüfte Daten
erhalten; eine Teilausgabe enthält NXFV-INCOMPLETE.txt. Private Engine-Dateien
werden weiterhin bereinigt.

Kronos bekommt eigene Arbeitsdateien und Schlüsselkopien im Auftrag; seine
Installation wird nicht umkonfiguriert. Abbruch wird unterstützt. Der zu Beginn
erfasste Engine-Stand bleibt für den gesamten Auftrag gültig.

Automatisierte Tests decken Parameter, Auswahl, Einstellungen, frühe Abbrüche
und ungültige Quellen ab. Reale Convert-/Merge-/Split-Ergebnisse beider Engines
müssen weiterhin mit geeigneten Testdateien praktisch verglichen werden.
