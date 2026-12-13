<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Firmware-verification) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Firmware-verification)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Firmware-Prüfung

Firmware-ZIP/7z, Ordner oder einzelne Firmware-NCAs in der Dateiprüfung öffnen.
Batch erkennt Firmware-Kandidaten in Ordnern und gemischten Archiven.
Der Bericht lässt sich auch exportieren.

## Referenzen und Abgleich

Dateigröße und SHA-256 werden gegen bekannte Firmware-Referenzen geprüft.
Die passendste Version wird gesucht; fehlende, geänderte, zusätzliche, doppelte
oder falsch benannte NCA-Einträge werden gemeldet. Varianten wie rebootless
Updates und Vorabversionen bleiben getrennte Referenzstände.

Hash-Prüfung benötigt keine Schlüssel. Die Prüfung benennt Quelldateien nicht um
und lädt keine Firmware-Pakete herunter.

Online-Referenzen werden bei erkannten Kandidaten oder ausdrücklicher Anfrage
gelesen. Reine Spieleordner lösen keine Firmware-Referenzabfrage aus.
Quellen kommen aus der eingebetteten Dienstkonfiguration; ein gültiger lokaler
Zusatzbestand dient als kenntlich gemachter Offline-Fallback.

## Archive

Direkte ZIP-Einträge können ohne vollständiges Entpacken gehasht werden.
Gemischte/verschachtelte Archive und 7z können die gemeinsame temporäre
Archivextraktion verwenden. Genügend Platz vorsehen.

## Aktionen unter Updates

Online-Hashes prüfen liest verfügbare Referenzen, ohne sie lokal zu installieren.
Offline-Hashes aktualisieren ersetzt ausdrücklich den lokalen Bestand und erhält
die vorgesehene Sicherung. Die Anzeige unterscheidet lokale Referenzen und online
verfügbare Firmware-Stände.

Bei mehreren Quellen wird für den tatsächlichen Import jeder vollständige Bestand
einschließlich seiner Dateien geprüft. Fehlerhafte Teilbestände werden verworfen,
bevor eine andere Quelle verwendet wird. Siehe [Quellen](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Update-sources)
und [Referenzpflege](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Firmware-reference-maintenance).
