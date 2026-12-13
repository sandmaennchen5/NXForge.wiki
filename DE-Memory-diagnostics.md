<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Memory-diagnostics) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Memory-diagnostics)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Speicherdiagnose

Die globale Protokollstufe Trace aktiviert passive Messungen von Arbeitsspeicher,
verwaltetem Heap und Garbage Collection. Sie werden sofort und anschließend
alle zehn Sekunden in das Sitzungslog geschrieben.

Zusätzlich stellt die Stapelprüfung Speicherdiagnosen, CSV-Messpunkte bei
Scan-/Verlaufsereignissen und eine manuelle GC-Schaltfläche bereit. Trace nur
für ein einzelnes Plugin aktiviert diese globalen Funktionen nicht.

Automatische Messungen erzwingen keine Speicherbereinigung. Der manuelle
GC-Aufruf ist ein Diagnosewerkzeug; eine dadurch sinkende Speichernutzung allein
beweist weder einen Fehler noch dessen Behebung.

## Vergleich eines Scans mit dem Verlauf

1. Allgemeine Protokollstufe auf Trace setzen.
2. Einen reproduzierbaren Datensatz einlesen und relevante Messpunkte notieren.
3. Zwischen Arbeitsbereichen wechseln und denselben Verlauf anzeigen.
4. Messungen vor/nach Abschluss sowie nach dem Schließen der aktiven Datei
   vergleichen. Anzahl der Dateien, Paketarten und aktive Vorschaudaten beachten.

Aktive Dateimodelle, gespeicherte Verlaufsmetadaten und temporäre
Dekompressions-Caches haben unterschiedliche Lebensdauern. Ein steigender
Prozess-Arbeitssatz ist deshalb nicht automatisch ein dauerhaftes Speicherleck.
Für solid NCZ kann zusätzlich erheblicher Platz auf der Festplatte nötig sein.

Der [LogViewer](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-LogViewer) bietet einen RAM-/GC-Filter. Weitere Einzelheiten
und Messhinweise enthält die englische Referenz über den Sprachumschalter.
