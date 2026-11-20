<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/NSZ-plugin) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-NSZ-plugin)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Kompression und Dekompression

Lokale NSP/XCI werden nach NSZ/XCZ komprimiert und zurück dekomprimiert.
Das externe Werkzeug ist vom eingebauten NSZ-Leser unabhängig; Dateiansicht und
Hash-Prüfung verwenden weiterhin die integrierten Leser.

## Engine und Installation

nicoboss/nsz und nscb_rust sind getrennt auswählbare Kompressions-Engines.
Die Wahl gilt für Kompression und Dekompression und ist unabhängig vom
Rust-/Kronos-Schalter für Paketoperationen. Der Rust-EXE-Pfad wird mit den
Paketwerkzeugen geteilt.

Verwaltete Plugin-Installation, Aktualisierung und Rückkehr befinden sich unter
Einstellungen → Updates → Plugins. Ein benutzerdefinierter EXE-Pfad hat Vorrang
und wird nicht automatisch ersetzt. Die aktuellen prod.keys werden für den
Auftrag übernommen.

## Einzeldatei und Stapel

Eine geöffnete geeignete Datei kann direkt konvertiert werden. In Batch sind
Aktionen für geeignete Einträge beziehungsweise die markierte Teilmenge verfügbar.
Nicht geeignete Ordner, Archivmitglieder und direkte MTP-Quellen werden nicht
wie gewöhnliche lokale Dateien behandelt.

Das Zielverhalten bei bereits vorhandenen Dateien bietet die vorgesehenen
Möglichkeiten zum Ersetzen, Nummerieren oder Abbrechen. Eine gewählte Quelllöschung
erfolgt ausschließlich nach erfolgreicher Konvertierung und Prüfung.

## Ablauf und Fortschritt

1. Quelldatei prüfen.
2. In einen isolierten Staging-Ordner konvertieren.
3. Ergebnis prüfen.
4. Geprüftes Ergebnis veröffentlichen und gegebenenfalls die freigegebene
   Quelllöschung durchführen.

Die Anzeige unterscheidet diese Phasen. Prozent, Geschwindigkeit und Restzeit
werden übernommen, soweit die CLI sie liefert. Eine unveränderte INFO-Zeile ist
allein kein Stillstandsnachweis. Hohe Kompressionsstufen können erheblich CPU-Zeit
benötigen; aus Prozess-I/O allein lässt sich keine verlässliche Restzeit ableiten.

## Modi und Fehler

nicoboss/nsz bietet die vorgesehenen Auto-/Solid-/Block-Einstellungen und Blockgröße.
Rust stellt diese Modus-/Blockgrößenwahl nicht bereit; die entsprechenden Felder
sind dort deaktiviert. Die Kompressionsstufe bleibt einstellbar.

Temporäre ASCII-Aliase vermeiden Probleme mit Unicode-Dateinamen und Pfaden in
gebündelten Tools. Schlüssel werden nicht als Werte protokolliert. Bei Fehlern
werden bereinigte Diagnosemeldungen verwendet.

Für den erkannten Fehler beim Laden der gebündelten Python-DLL gibt es den
geprüften alternativen CLI-Startpfad des offiziellen GUI-Pakets. Andere Fehler
werden nicht pauschal als Python-Runtime-Problem behandelt. Bereits geprüfte
Downloads können wiederverwendet werden; fehlerhafte Starttests aktivieren keine
neue Installation.

## XCZ und Firmware-Partitionen

Quell- und Zieldateien werden auf Integrität und erwartete Inhalte geprüft.
XCI-Präfixe, HFS0-Einträge und rekonstruierte Gamecard-Strukturen werden nach den
vorhandenen Korrekturregeln behandelt. Diese Prüfungen sollen keine beschädigten
oder fehlenden Inhalte als erfolgreich veröffentlichen.

Die englische Referenz dokumentiert die genauen Layoutfälle, CLI-Parameter,
Startfehler und Grenzen der ursprünglichen NSZ-Versionen.
