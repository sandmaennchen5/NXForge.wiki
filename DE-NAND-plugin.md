<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/NAND-plugin) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-NAND-plugin)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# NAND lesen und Partitionen exportieren

Der NAND-Arbeitsbereich enthält einen schreibgeschützten FAT32-Explorer für
Dump-Dateien, Teil-Dumps und Windows-Laufwerke. NxNandManager bleibt ein separates
CLI-Werkzeug für detaillierte Informationen und Roh-Partitionsexport.
Restore, Größenänderung und AutoRCM-Änderungen werden nicht angeboten.

## Integrierter Explorer

Dump öffnen oder ein Gerät wie `\\.\PhysicalDrive2` auswählen/eingeben.
Rohe Laufwerke können einen als Administrator gestarteten Viewer benötigen.
Der Explorer selbst installiert keine Treiber, führt keine automatische
Rechteerhöhung aus und schreibt nicht auf die Quelle.

Erkannt werden Switch-GPT-Strukturen einschließlich üblicher NAND-/emuNAND-Offsets;
gewöhnliche PC-Partitionstabellen werden abgewiesen. USER oder SYSTEM auswählen,
Ordner per Baum oder Doppelklick öffnen und mit Übergeordneter Ordner zurückgehen.

Dateiexport schreibt nur auf ein neues Ziel. Bereits vorhandene Dateien werden
nicht ersetzt. Ein abgebrochener oder fehlgeschlagener Export entfernt seine
Teildatei. Geteilte Dumps können über Dateigrenzen hinweg gelesen werden.

## NxNandManager einrichten

Unter Einstellungen → Updates → Plugins die verwaltete Installation wählen.
Das stabile THZoria-Release wird mit GitHub-SHA-256 geprüft, einschließlich
benötigter DLLs entpackt und auf CLI-Kompatibilität getestet. Installationen liegen
unter Plugins/NxNandManager; die vorherige Version bleibt für Rückkehr verfügbar.
Fehlgeschlagene Updates erhalten die aktive Version.

Ein eigener EXE-Pfad überschreibt die verwaltete Auswahl und deaktiviert deren
Update-/Rollback-Steuerung. Pfad leeren und übernehmen, um zur verwalteten
Installation zurückzukehren. Ein fehlendes verwaltetes Plugin kann beim Öffnen
eines Dumps installiert werden.

## Schlüssel und Sicherheit

Standardmäßig werden die aktiven prod.keys verwendet, wenn darin gültig
formatierte bis_key_00 bis bis_key_03 stehen. Die BIS-Schlüssel müssen zur
Quellkonsole gehören. Gewöhnliche Spiele-Schlüssel allein entschlüsseln keinen NAND.
Ohne BIS bleiben grundlegende Informationen verfügbar.

Partitionsexport kopiert die gespeicherten Bytes einschließlich Verschlüsselung.
Eine unabhängige NAND-Gesamtintegritätsprüfung führt der Viewer nicht durch;
die normale MD5-Prüfung des CLI bleibt aktiv. Temporäre Ausgaben liegen neben dem
Ziel. Nur erfolgreicher CLI-Abschluss und eine nicht leere Datei werden
veröffentlicht; bestehende Ziele werden auch bei konkurrierender Erstellung
nicht überschrieben.

Die Startseite kann installierte Plugin-GUIs separat öffnen. NxNandManager
verwendet --gui; dabei wird kein neues Plugin heruntergeladen.
