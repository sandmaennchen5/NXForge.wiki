<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/SD-and-MTP) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-SD-and-MTP)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Homebrew, SD-Karten und MTP

## Homebrew

NRO-Dateien können einzeln, in Archiven und im Stapel geöffnet werden.
Die Übersicht zeigt eingebettete NACP-Titel, Autor, Anzeigenversion, Sprachen,
Build-ID und Bild, soweit vorhanden. NRO benötigt keine Schlüssel und erhält
keine NCA-Hash-/Signaturprüfung.

## Switch-SD und emuMMC

SD öffnen akzeptiert das Kartenhauptverzeichnis, Nintendo oder Nintendo/Contents.
NAX0-Inhalte werden ausschließlich gelesen. Erforderlich sind der passende sd_seed
und davon abgeleitete SD-Schlüssel aus den aktiven prod.keys; eine zusätzliche
console.keys ist dafür nicht nötig. Der Seed muss zur Ursprungskonsole gehören.
Die originalen registered-Pfade sind Bestandteil der Verschlüsselung und müssen
erhalten bleiben.

Erkannt werden das originale Nintendo-Verzeichnis sowie RAW- und dateibasierte
emuMMC-Strukturen. Bei mehreren Inhaltssätzen gibt es eine Auswahl; im Batch
erscheint je erkanntem Satz ein NAX0-Ergebnis. FAT32-Teil-NCAs in 00/01/...-Ordnern
werden auch ohne erhaltenes Archiv-Attribut gelesen.

Installierte SD-Inhalte lassen sich nicht über normale Paketaktionen umbenennen,
verschieben oder konvertieren.

## Sphaira-MTP mit Cache

Unter 64-Bit-Linux und macOS verwendet der Import libmtp. Installiere die libmtp-Laufzeit deiner Distribution oder auf macOS `brew install libmtp`. Der experimentelle Direktmodus ist unter Windows verfügbar.

MTP in Sphaira starten, USB verbinden und im Viewer Sphaira auswählen. Gerät,
microSD, Contents, Datei oder Ordner wählen. Unterstützte Inhalte werden in
einen gewählten lokalen oder Netzwerk-Cache kopiert; die Switch bleibt unverändert.

Die Dateiprüfung öffnet die erste geeignete Datei; Batch übernimmt die Quelle für
einen regulären Scan. Der Fortschritt zeigt Datei und verfügbare Größenangaben.
Abbruch entfernt die unvollständige Kopie nach Rückkehr des aktuellen Geräte-Reads.
Fertige Kopien bleiben für die Sitzung nutzbar. Fehler können Cache-Reste hinterlassen.

## SD-Bereichsfilter

Auto erkennt SD-Wurzeln anhand Nintendo, emuMMC oder hbmenu.nro.
Switch SD erzwingt den konfigurierten Filter; normaler Ordner umgeht ihn.
Optional können nur ausgewählte Bereiche wie switch, Nintendo, emuMMC, tools,
DBIsaves, dumps und eigene relative Pfade verarbeitet werden.

Der Filter ist standardmäßig aus. Absolute Laufwerks-/UNC-Pfade, Wildcards und
übergeordnete Pfadwechsel sind nicht erlaubt. Ein aktiver Filter ohne gewählte
Bereiche findet keine Inhalte. Explizit geöffnete einzelne Dateien bleiben davon
unberührt. Der Filter gilt auch beim Durchlaufen von MTP-Ordnern.

## Direktes Lesen: experimentell

Direkt lesen versucht einzelne NSP/NSZ, XCI/XCZ oder NCA ohne vorherige
Programmkopie zu lesen. Das Gerät muss verbunden bleiben. Referenzen gelten nur
während der laufenden Sitzung und sind nicht für Umbenennen/Verschieben/Konvertieren
geeignet. Archive, NAND, gesplittete NCAs und SD-Strukturen benötigen Cachemodus.

Windows kann intern trotzdem große Datenmengen puffern. Tests mit kleinen Dateien
waren erfolgreich; ein Zugriff ans Ende einer großen Datei blieb hängen und wurde
beendet. Auch ein kleiner realer NCA-Lesezyklus war langsam. Blockierende native
Seek-Aufrufe lassen sich erst nach ihrer Rückkehr abbrechen. Der Modus garantiert
daher weder schnelle Zugriffe noch festplattenfreies Arbeiten.

MTP ist für Datei-/Ordnerübertragung gedacht, nicht für rohe NAND-Laufwerke.
Für NAX0 im Cache werden weiterhin die passenden Konsolenschlüssel benötigt.
