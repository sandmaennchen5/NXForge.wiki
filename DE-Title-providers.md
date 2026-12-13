<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Title-providers) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Title-providers)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Titelinformationen und Webseiten

Die Quelle für Titelnamen wird unter Einstellungen → Programm gewählt.
Vorgaben sind benannte Auswahlen; nur bei passender benutzerdefinierter Auswahl
werden die URL-Felder editierbar.

- Tinfoil verwendet die eingebettete API-Vorlage.
- TitleDB lädt den gewählten regionalen Katalog, standardmäßig DE.de, und verwendet
  US.en als Fallback.
- NLib API setzt TitleId und Language ein, passt die Sprache an die Oberfläche an
  und übernimmt das Bildfeld der Antwort.
- Benutzerdefiniert erlaubt eine eigene API-Vorlage.

Kataloge liegen unter Plugins/TitleDB. Gültige Bestände werden normalerweise nach
24 Stunden aktualisiert. Ein fehlerhaftes Update erhält den alten Katalog; bei
vorhandenem Cache wird später erneut versucht. Auch einzelne Titelantworten werden
zeitlich begrenzt nach Anbieter, URL, Region und Sprache zwischengespeichert.

## Webseiten sind unabhängig

Der Titel-Webseiten-Schalter bietet Tinfoil, NX Content und Benutzerdefiniert.
{TitleId} wird beim Browseraufruf ersetzt. Die Webseitenauswahl ändert nicht den
Metadatenanbieter für das Umbenennen.

## Manuell aktualisieren

TitleDB aktualisieren unter Updates lädt die gespeicherte Region und US.en auch
bei noch frischem Cache. Erfolgreiche Kataloge ersetzen Dateien atomar;
Fehler behalten die alte Version. Danach werden betroffene Titelantworten
invalidiert. Die Anbieterwahl bleibt erhalten.

Die angezeigte Aktualisierungszeit ist der lokale Cache-Zeitpunkt, nicht das
upstream-Veröffentlichungsdatum. Fehlende Kataloge werden ausdrücklich angezeigt.

Fällt die Onlinequelle aus, verwendet Umbenennen vorhandene lokale NACP-Titel.
Fehlt auch dort ein DLC-Titel, bleibt der vorgesehene NO_TITLE-Platzhalter.
Tinfoil-Vorgaben verwenden tinfoil.media; alte Standardadressen können migriert
werden, persönliche URLs bleiben erhalten. Quellen und genaue Vorlagen stehen
in der englischen Referenz.
