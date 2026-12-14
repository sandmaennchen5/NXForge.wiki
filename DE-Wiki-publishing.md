<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/NXForge/wiki/Wiki-publishing) | [Deutsch](https://github.com/sandmaennchen5/NXForge/wiki/DE-Wiki-publishing)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Wiki erzeugen und veröffentlichen

Das Wiki hat ein eigenes Repository:
https://github.com/sandmaennchen5/NXForge.wiki.git

Die englische Dokumentation bleibt im Hauptrepository. Das Exportskript erzeugt
daraus zusätzliche Wiki-Seiten mit Startseite, Navigation und korrigierten Links.

## Export

Im Stamm des Hauptrepositories:

```powershell
python -B .github/scripts/export_wiki.py
```

Standardziel ist der benachbarte Ordner NXForge.wiki.
Das ist zunächst ein Exportordner, nicht automatisch ein Git-Checkout.
Der Export committet, klont oder pusht nichts.

Eigene zusätzliche Seiten und .git bleiben unberührt. Bereits verwaltete Seiten
werden aktualisiert und bei weggefallener Quelle entfernt.
Vorhandene fremde Seiten mit kollidierenden Namen werden nur mit ausdrücklichem
--overwrite ersetzt.

## Erstes Veröffentlichen

Wiki auf GitHub einschalten und gegebenenfalls die erste Startseite speichern.
Das separate Repo anschließend in einen leeren Ordner klonen. Ist der normale
Exportordner bereits befüllt, für den Clone einen anderen leeren Ordner verwenden:

```powershell
git clone https://github.com/sandmaennchen5/NXForge.wiki.git ../NXForge.wiki-publish
python -B .github/scripts/export_wiki.py --output ../NXForge.wiki-publish --overwrite
cd ../NXForge.wiki-publish
git status
git add .
git commit -m "Update documentation wiki"
git push origin HEAD
```

Vor späteren Exporten den Wiki-Defaultbranch aktualisieren. Keine unabhängige
lokale Historie mit Force-Push über ein bestehendes Wiki schreiben.

## Deutsche Fassung nur im Wiki

Die deutschen Texte stehen in .nxfileviewer-wiki-de.json im Wiki-Verzeichnis.
Daraus entstehen DE-Seiten und English/Deutsch-Sprachumschalter. Die englischen
Dateien im Hauptrepository bleiben unverändert. Die deutschen Seiten sind kompakte
Anleitungen zu denselben Themen; die technische Langreferenz bleibt über English
erreichbar.

Für einen neuen anderen Checkout --german-source mit dem Pfad zur vorhandenen
JSON-Datei angeben und diese Datei ebenfalls in den neuen Checkout kopieren.
Die JSON zusammen mit den Seiten und dem Exportmanifest committen.
Fehlt die Quelle später, bricht der Export ab, statt die deutschen Seiten zu löschen.

Ein sourceSha256 pro Eintrag erkennt geänderte englische Quellen. Dann erscheint
ein Hinweis auf die möglicherweise veraltete Übersetzung. Nach deutscher
Überarbeitung den Hash aktualisieren. Es findet keine automatische externe
Übersetzung statt; kein API-Schlüssel ist nötig.
## Neu in 4.1.1-beta3

Der Export umfasst nun auch den Changelog, Community-Funktionen und Avalonia.
Englische Seiten stammen aus dem Hauptrepository; deutsche Texte weiterhin nur
aus `.nxfileviewer-wiki-de.json` im Wiki-Verzeichnis. Ein Export schreibt lokale
Dateien, führt aber keinen Commit oder Push aus.
