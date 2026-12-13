<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Logging) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Logging)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Protokollierung

Die allgemeine Mindeststufe wird in den Einstellungen gewählt. Unter Plugins →
Protokollstufen der Plugins kann sie für nicoboss/nsz, NxNandManager, MTP und
NSC_BUILDER/nscb_rust überschrieben werden. Standard ist die Übernahme der
allgemeinen Einstellung. Aus unterdrückt die Meldungen des betreffenden Plugins.
Das gilt für die Logansicht und die gespeicherte Sitzungsdatei; der Sitzungskopf
mit Programmversion und Startzeit bleibt erhalten.

Beispiel: Allgemein Warning und NSZ Debug zeigt ausführliche NSZ-Prozessmeldungen,
während das restliche Programm nur Warnungen und Fehler protokolliert. Gemeinsam
genutzte Lese- und Integritätsdienste behalten ihre allgemeine Stufe. Dialoge und
Fortschrittsanzeigen werden durch diese Filter nicht ausgeblendet.

| Stufe | Bedeutung |
| --- | --- |
| Trace / Debug | Technische Details; NSZ-Rohmeldungen stehen unter Debug |
| Information | Start, erfolgreicher Abschluss, Umbenennung und bewusster Abbruch |
| Warning | Fehlende optionale Bilder, Einschränkungen und mögliche Ausweichwege |
| Error | Fehlgeschlagene Aktion, fehlende Pflichtinhalte oder fehlerhafte Integrität |
| Critical | Schwerwiegender Ausfall; aktiviert wie Error die Fehleranzeige |

Die Mindeststufe umfasst alle höheren Schweregrade. None deaktiviert Meldungen
und ist selbst keine auszugebende Meldungsstufe. Gewöhnliche Dateifehler werden
nicht künstlich auf Critical hochgestuft.

## Speicherdiagnose

Bei allgemeinem Trace werden sofort und alle zehn Sekunden passive RAM-, Heap-
und GC-Zähler aufgezeichnet. In der Stapelansicht werden zusätzliche Diagnose-
und CSV-Funktionen sowie die manuelle Speicherbereinigung verfügbar.
Ein Trace-Override nur für ein Plugin aktiviert die globale Messung nicht.
Automatische Messungen erzwingen keine Garbage Collection.

Die sichtbare Logansicht hält höchstens 2.000 Einträge. Ältere Meldungen bleiben
in der Sitzungsdatei; die aktive Dateigruppenüberschrift bleibt sichtbar.
Siehe [Speicherdiagnose](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Memory-diagnostics).
## Neu in 4.1.1-beta3

Der Sitzungskopf enthält Programm-/Build- und Assembly-Version, Betriebssystem,
Plattform, Prozess-/OS-Architektur, WPF/Avalonia, .NET-Auslieferung und Runtime-ID.
Damit sind x86/x64/ARM64 und gebündelte oder systemweite Runtime unterscheidbar.

Nur der öffentlich geteilte Log-Auszug wird lokal anonymisiert und bleibt vor dem
Senden bearbeitbar. Das optionale private Original bleibt unverändert und kann
persönliche Pfade/Namen enthalten. Siehe [Community-Funktionen](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Community).
