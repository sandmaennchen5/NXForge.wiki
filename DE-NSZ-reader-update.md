<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/NSZ-reader-update) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-NSZ-reader-update)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Technik des NCZ-Lesers

Die Referenz vergleicht den eingebauten C#-NCZ-Leser mit NSZ 5.0.0 und dem damals
geprüften upstream-master. Es wird nicht die vollständige Python-Anwendung in
den Viewer übernommen.

## Block-NCZ

Jeder komprimierte Block wird über einen begrenzten Quellstream gelesen.
Zstd kann dadurch nicht in nachfolgende Blöcke vorlesen. Zu große dekodierte
Blöcke, ungültige gespeicherte Größen und eine unpassende Blockanzahl werden
zurückgewiesen.

Der letzte Block wird sowohl bei exakten Vielfachen als auch bei Restgrößen
korrekt behandelt. Blocksuche verwendet direkt den Index statt alle vorherigen
Blöcke zu durchsuchen. Rohe Blöcke vertragen kurze Reads; Null-Byte-Reads starten
keine Dekompression. MaxCacheSize=0 deaktiviert den Cache.

## Solid-NCZ und temporärer Platz

Ein lazy Festplatten-Cache unter Temp/NCZ speichert bereits dekodierte Präfixe.
Rückwärtslesen muss diese Bereiche nicht erneut dekomprimieren. Ein erstmaliger
weiter Vorwärtssprung muss das davorliegende Solid-Präfix weiterhin dekodieren.

Der Cache kann bis zur Nutzlastgröße wachsen. Temporäre Hash-Leser werden nach
jeder NCA freigegeben, auch bei Fehlern oder Abbruch. Das Schließen eines Pakets
schließt seine verschachtelten NCZ-Leser. Die Dateien werden beim Schließen
gelöscht. Ein nicht beschreibbares Programmverzeichnis führt zu einem Fehler,
nicht zu einem stillen AppData-Ausweichpfad.

## Abschnitte im Originalpräfix

NCZ-Abschnitte können vor 0x4000 beginnen, etwa bei 0xC00. Die rekonstruierte
NCA-Länge ist das maximale Abschnittsende, mindestens aber die Originalpräfixlänge.
Bytes vor 0x4000 werden bereits vom Präfix geliefert und dürfen nicht nochmals
aufaddiert werden.

Synthetische Tests decken Blockgrenzen, Rückwärtslesen, kurze Reads, EOF, fehlerhafte
Größen und Freigabe ab. Sie benötigen keine Spiele oder Schlüssel.
Details und historischer Teststand stehen in der englischen Referenz; aktuelle
Build-/Testbefehle enthält [Entwicklung](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Development).
