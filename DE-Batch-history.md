<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Batch-history) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Batch-history)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Stapelverlauf und Fortsetzen

Standardmäßig werden fünf Scans gespeichert; unter Einstellungen → Programm →
Verlauf sind 1 bis 100 wählbar. Jeder Scan verwendet ein eigenes ZIP unter History
neben der EXE. Der Dateiname enthält Datum, lokale Startzeit und Scan-ID.

Das Archiv enthält scan.json, getrennte Ergebnisdatensätze unter roms und
gegebenenfalls komprimierte Originalbilder unter icons. Identische Bilder eines
Scans teilen einen Eintrag. Fortsetzen aktualisiert dasselbe Archiv; die Anzahl
der Ergebnisse ist nicht die Anzahl der Verlaufsdateien.

## Übersicht ohne erneutes Öffnen

Abgeschlossene Zeilen verwenden getrennte Metadaten-Snapshots. Auswahl von
Ergebnis, Paket oder Sprache liest nur gespeicherte Angaben und benötigte Bilder.
Die ursprüngliche NSP/NSZ/XCI/XCZ oder das Archiv wird dafür nicht erneut geöffnet;
eine Auswahl startet keine Prüfung.

Die vollständigen Scan-Objektgraphen werden nach einem Ergebnis freigegeben.
Nur die aktuell benötigten Bilder werden dekodiert. Speichern/Kopieren eines
Bildes verwendet das gespeicherte Logo.

Logos im Verlauf speichern ist standardmäßig aus. Ohne diese Einstellung enthalten
neu gespeicherte Scans keine Bildreferenzen. Erneutes Speichern eines bestehenden
Scans entfernt dessen gespeicherte Bilder; andere Archive bleiben bis zu ihrer
nächsten Speicherung unverändert.

Gespeichert werden Titel/Publisher in mehreren Sprachen, Paket-IDs und Versionen,
Signatur-/Sicherheitsangaben, fehlende Schlüsseltypen, Firmware- und
Kompressionsinformationen. Entschlüsselte Spielinhalte und Schlüsselwerte werden
nicht gespeichert. Historische Daten beschreiben den damaligen Scanstand.

## Sicherungen und Fortsetzen

Checkpoints werden während Ergebnissen höchstens einmal pro Sekunde und zusätzlich
bei Abschluss/Abbruch geschrieben. Eine temporäre Datei mit atomarer Ersetzung
schützt das bisherige Archiv bei Speicherfehlern. Ein unerwarteter Prozessabbruch
kann die letzten noch nicht gespeicherten Ergebnisse verlieren.

Fortsetzen liest die Quellen neu und bearbeitet offene, geänderte oder
fehlgeschlagene Einträge sowie neue Dateien. Abgeschlossene Ergebnisse werden
nur bei passender Größe/Zeit und unveränderter Delta-Prüfregel übersprungen.
Fortsetzen und Alle prüfen behalten dieselbe Scan-ID; ein neuer Scan erhält eine neue.

Ältere JSON- und Archivformate bleiben lesbar und werden beim Speichern migriert.
Eine alte .legacy-Sicherung kann dabei entstehen. Alte Datensätze können keine
damals noch nicht gespeicherten Bilder oder Felder liefern; ein neuer Scan erfasst sie.
