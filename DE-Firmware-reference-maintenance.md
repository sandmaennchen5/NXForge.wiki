<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/NXForge/wiki/Firmware-reference-maintenance) | [Deutsch](https://github.com/sandmaennchen5/NXForge/wiki/DE-Firmware-reference-maintenance)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Firmware-Referenzen pflegen

fw enthält eine kumulative DAT über archivierte THZoria/NX_Firmware-Releases,
einschließlich regulärer Versionen, rebootless Updates und Vorabversionen.

| Datei | Inhalt |
| --- | --- |
| Nintendo Switch Firmware.dat | Gesamter archivierter Referenzbestand |
| archive-index.json | Dauerhafte Zuordnung über unveränderliche Release-IDs |
| hashes/<tag>.json | Größen, CRC32, MD5, SHA-1 und SHA-256 je Release |
| hashes/<tag>-SHA256SUMS.txt | Einfache SHA-256-Liste |
| sync_firmware_dat.py | Synchronisation und Generierung |

Originalnamen und Pfade aus den ZIPs bleiben erhalten. Unterschiedliche Varianten
verwenden eigene Tags und kollidieren nicht allein wegen derselben Basisversion.

## Synchronisation

- Alle verfügbaren nicht als Entwurf markierten Releases werden betrachtet.
- Bereits indizierte Releases werden nicht erneut heruntergeladen oder gehasht.
- Neue ZIPs werden einmal geladen, geprüft, entpackt und gehasht.
- Fehlerhafte/nicht erreichbare Assets werden mit Warnung übersprungen.
- Fehlende abgeleitete JSON-/SHA256SUMS-Dateien können aus vorhandenen DAT-Hashes
  wiederhergestellt werden, ohne die Firmware erneut zu laden.
- Ein verschwundenes upstream-Release löscht keinen bestehenden Archivbestand.
- Bereits archivierte Releases werden nicht stillschweigend ersetzt.
- Es findet keine automatische .cnmt.nca-Umbenennung statt.
- Die Action committet nur bei tatsächlichen Änderungen unter fw.

Der Workflow unter .github/workflows/sync-firmware-dat.yml läuft täglich um
06:15 UTC und kann manuell gestartet werden. Eine Kopie unter fw/.github ist
nur eine Vorlage; GitHub erkennt Workflows im Stammverzeichnis .github/workflows.

Der Viewer nutzt die Referenzen zum Prüfen, nicht zum Verteilen oder Herunterladen
von Firmware selbst. Die normalen Programm-ZIPs enthalten die Firmware-Hashes
nicht; ein gesondertes Zusatzpaket beziehungsweise Online-Referenzen übernehmen
diese Aufgabe. Siehe [Firmware-Prüfung](https://github.com/sandmaennchen5/NXForge/wiki/DE-Firmware-verification).
