<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Renaming) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Renaming)

# Benennungsmuster und Umbenennen

Unter Einstellungen → Benennung werden Muster getrennt für Anwendungen, Updates,
DLC, gleichartige kombinierte Pakete und gemischte Multi-Pakete ausgewählt.
Manuell öffnet einen geprüften Editor; vorhandene benutzerdefinierte Muster werden
angezeigt, ohne automatisch einen Dialog zu öffnen. Abbrechen erhält die bisherige
Vorlage. Übernehmen/Abbrechen der Einstellungen gilt auch für diese Änderungen.

## Variablen

Das Fragezeichen und der Editor zeigen die im jeweiligen Bereich erlaubten
Variablen. :U erzwingt Groß-, :L Kleinschreibung, z. B. {TitleId:U} und {Ext:L}.

| Variable | Bedeutung |
| --- | --- |
| TitleId | ID des aktuellen Inhalts |
| AppId | Zugehörige Basis-Anwendungs-ID |
| PatchId | Update-ID einer Anwendung |
| PatchNum | Inhalts-/Patch-Revision, nicht die rohe Versionszahl |
| VerNum | Rohe Versionszahl, etwa 393216 |
| VerDsp | Anzeigename der Version aus Metadaten |
| Title | Lokaler Titel, soweit für den Inhalt verfügbar |
| WTitle / WAppTitle | Titel über die konfigurierte Onlinequelle |
| Ext | Ermitteltes Dateiformat |
| GameCount / UpdateCount / DlcCount | Anzahl der jeweiligen enthaltenen Inhalte |
| PackageVerNum | Höchste relevante Spiel-/Update-Version eines kombinierten Pakets |

PatchNum kann z. B. 6 ergeben, während VerNum 393216 ist.
Wer die rohe Zahl im Dateinamen behalten möchte, verwendet VerNum.

## Einzel-, Super- und Multi-Pakete

Eine Datei mit genau einem Inhalt verwendet ihr Anwendungs-, Update- oder DLC-Muster.
Mehrere Inhalte derselben Anwendung mit Spiel/Update verwenden das kombinierte
Muster. Gemischte Anwendungs-IDs und reine DLC-Sammlungen verwenden das Multi-Muster.
Die Zähler beziehen sich auf CNMT-Inhalte, nicht einzelne NCA-Dateien.

```text
{WAppTitle} [{AppId:U}] [v{PackageVerNum}] ({GameCount}G+{UpdateCount}U+{DlcCount}D).{Ext:L}
MultiPaket ({GameCount}G+{UpdateCount}U+{DlcCount}D).{Ext:L}
```

Daraus kann MultiPaket (2G+3U+5D).nsz entstehen. Multi-Vorlagen erlauben nur die
Inhaltszähler und Ext, damit keine beliebige einzelne Spiel-ID oder Version
für die gesamte gemischte Datei verwendet wird.

## Zielordner und Sicherheit

Ohne Zielordner bleibt jede Datei an ihrem bisherigen Ort. Im Muster können
relative Unterordner stehen. Absolute Pfade und übergeordnete Pfadwechsel sind
verboten. Simulation legt weder Dateien noch Ordner an. Echtes Umbenennen legt
benötigte Unterordner an und überschreibt keine vorhandene Datei.

QUELL:: und ZIEL:: sind reine Anzeige-Markierungen für die Herkunft bzw. einen
anderen Zielstamm. Ungültige Zeichen und Leerraum werden nach den gespeicherten
Vorgaben behandelt. Nicht verfügbare Onlinetitel können auf lokale Namen
zurückfallen.

## Stapelaktionen

Namensprüfung vergleicht geeignete physische NSP/NSZ/XCI/XCZ mit den aktuellen
Mustern. Die Spalten zeigen passenden/abweichenden Namen, Vorschlag und Fehler.
Rechtsklick funktioniert für einzelne oder mehrere markierte Dateien. Umbenennen
erhält die vorhandenen Bestätigungen; nicht geeignete Archiv-/Firmwareeinträge
werden nicht verarbeitet. Die Namensprüfung ist unabhängig von der Hash-Prüfung.

Der eingebettete Katalog unter [src/config](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Configuration) legt die
Standards fest. Gespeicherte Benutzerwerte haben weiterhin Vorrang.
