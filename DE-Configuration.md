<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Configuration) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Configuration)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Konfiguration und Standardwerte

Die vier Dateien stehen im Hauptrepository unter src/config:

| Datei | Aufgabe |
| --- | --- |
| [default-settings.json](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/src/config/default-settings.json) | Allgemeine Vorgaben und Checkboxen |
| [naming-presets.json](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/src/config/naming-presets.json) | Benennungsvorlagen und Zeichenersetzung |
| [package-manifest.json](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/src/config/package-manifest.json) | Update-Quellen, Optionen und Migrationen |
| [external-sources.json](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/src/config/external-sources.json) | Plugin-, Firmware-, Explorer- und Online-Quellen |

<a id="default-settings"></a>
## Standard-Einstellungen

Die Vorgaben werden beim Build eingebunden. Validate-DefaultSettings prüft vor
Publish fehlende/unbekannte Schlüssel, Datentypen, Enum-Werte und Zahlenbereiche.

- Settings enthält allgemeine Optionen, Plugins, Updates, Kompression und Darstellung.
- RenamingOptions enthält die Umbenennungsoptionen.
- true bedeutet angehakt, false nicht angehakt.
- Auswahlwerte verwenden Enum-Namen wie System, Auto, Rust oder Information.

Zuerst gelten eingebettete Vorgaben. Die lokale NxFileViewerFork.settings.json
überschreibt anschließend vorhandene Werte, auch ausdrücklich gespeicherte false.
Fehlende Eigenschaften behalten ihren Standardwert. Zurücksetzen stellt die
eingebundenen Vorgaben wieder her; erst Übernehmen speichert sie.

Neue Defaults überschreiben keine bestehenden Benutzerwerte. Persönliche Pfade,
Fensterpositionen, Tabellenlayout und zuletzt geöffnete Dateien sind Laufzeitdaten.

## Häufige Checkboxen

| Schlüssel | Funktion |
| --- | --- |
| CheckViewerUpdatesOnStartup | Beim Start nach Programmupdates suchen |
| IncludeViewerPrereleases | Vorabversionen berücksichtigen |
| EnableNszPlugin / EnableNandPlugin | NSZ-/NAND-Plugins aktivieren |
| EnableMtp / EnableNand | MTP-/NAND-Funktionen aktivieren |
| EnablePackageOperations | Paketwerkzeuge aktivieren |
| EnableFirmwareCheck | Firmware prüfen |
| EnableBatchHistory / SaveBatchHistoryLogos | Verlauf und dessen Bilder speichern |
| VerifyBatchDrops | In die Stapelprüfung gezogene Dateien prüfen |
| VerifyFilesOpenedInProgram / VerifyFilesOpenedFromWindows | Automatische Dateiprüfung |
| RememberWindowPlacement | Fensterposition und Größe merken |
| IsSimulation | Umbenennen simulieren |
| IncludeSubdirectories | Unterordner einbeziehen |
| ReplaceWhiteSpaceChars | Leerraum ersetzen |
| AutoCloseOpenedFile | Geöffnete Datei vor dem Umbenennen schließen |

EnablePlugins ist der alte gemeinsame Plugin-Schalter. Individuelle gespeicherte
Plugin-Werte haben Vorrang; ohne solche Werte kann ein alter gemeinsamer false-Wert
beide Plugins deaktivieren.

<a id="naming-presets"></a>
## Benennungsvorlagen

SchemaVersion 2 enthält unabhängige Bereiche Application, Patch, Addon, Combined
und MultiPackage. Jeder hat DefaultPreset und Presets. Eine Vorlage enthält Id,
übersetzte Names und Pattern. IDs sind innerhalb eines Bereichs eindeutig; manual
ist reserviert. Mindestens die englische Bezeichnung en ist erforderlich.
Die manuelle Auswahl ergänzt das Programm automatisch.

Unter Defaults stehen InvalidFileNameCharsReplacement (standardmäßig ꞉),
ReplaceWhiteSpaceChars (false) und WhiteSpaceCharsReplacement (_).
Ein leerer Ersatztext entfernt die Zeichen. Unzulässige Windows-Zeichen werden
vom Betriebssystem ermittelt; Schrägstriche im Muster dienen als Ordnertrenner.

Weitere Details stehen bei [Umbenennen](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Renaming) und
[Update-/Dienstquellen](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Update-sources).
