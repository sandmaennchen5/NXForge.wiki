<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Download-badge) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Download-badge)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Download-Zähler

Der Badge verwendet [downloads.json](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/.github/downloads.json).
[Der Workflow](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/.github/workflows/update-download-badge.yml) aktualisiert ihn alle sechs
Stunden oder nach manuellem Start. Die Filterregel steht im
[Zählskript](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/.github/scripts/update_download_badge.py).

## Welche Downloads zählen?

Alle veröffentlichten Releases einschließlich Betas werden berücksichtigt:
x64 und x86, mit und ohne Runtime.

- `NxFileViewerFork_v<Version>[_self-contained]_<x64|x86>.zip`
- Alte `NxFileViewer_v<Version>...zip` nur für Versionen vor 4.1.0.

Nicht mitgezählt werden Übergangs-Updater ab 4.1.0, LogViewer, Explorer-Pakete,
Firmware-Hashes, Manifeste, Quellcodearchive und Actions-Artefakte.
Andere oder unversionierte Dateinamen werden nicht geraten.

GitHub und Forgejo liefern download_count. GitLab-Release-Links bieten keinen
entsprechenden Zähler; direct_asset_download_count existiert dort nicht.
GitLab ist deshalb ausdrücklich ausgenommen.

## Zuverlässigkeit

Release-Listen und GitHub-Asset-Listen werden vollständig seitenweise gelesen.
Forgejos Asset-Endpunkt liefert die gesamte Liste ohne Seitennavigation.
HTTP-Status, Antwortformat und Zähler werden geprüft. Requests haben Timeouts;
vorübergehende Fehler werden begrenzt wiederholt. Schlägt eine Quelle fehl,
bleibt der alte Badge erhalten und der Workflow meldet einen Fehler.

Gezählt werden Downloads, keine eindeutigen Benutzer. Erneute Downloads und
Programmupdates zählen ebenfalls. Gelöschte Assets lassen sich nicht mehr
abfragen; der Badge-Cache kann die Anzeige verzögern.

Lokale Tests im Hauptrepository:

```powershell
python -B -m unittest discover -s .github/scripts -p test_update_download_badge.py
```
