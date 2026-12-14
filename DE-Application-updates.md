<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/NXForge/wiki/Application-updates) | [Deutsch](https://github.com/sandmaennchen5/NXForge/wiki/DE-Application-updates)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Anwendungsupdates und Release-Pakete

Öffne **Einstellungen → Updates**. Wähle **Update anzeigen**, um Changelog und Release-Hinweise zu lesen, und bestätige anschließend den Download. Startprüfungen installieren nichts ohne Bestätigung. Beta-Versionen werden nur angeboten, wenn Vorabversionen aktiviert sind.

- Der Updater wählt ein Paket für Betriebssystem, Architektur und passende .NET-Variante aus und prüft dessen SHA-256.
- Linux-AppImages und installierte macOS-App-Bundles können mit passenden nativen Paketen aktualisiert werden.
- Auf kompatiblen Windows-Systemen kann die x86-Ausgabe den Wechsel auf x64 anbieten. Der Wechsel wird ausdrücklich bestätigt.
- Frühere Installationen können für ein Rollback verfügbar sein. Der aktive Datenordner bleibt beim Update erhalten.

Stabile NXForge-Tags wie `1.1.0` verwenden den stabilen Release-Workflow. Vorab-Tags wie `1.1.0-beta1` wählen den Beta-Kanal. Die Release Notes stammen aus dem gleichnamigen Abschnitt im [Changelog](https://github.com/sandmaennchen5/NXForge/wiki/DE-Changelog).

[Installation](https://github.com/sandmaennchen5/NXForge/wiki/Installation) · [Entwicklung und Veröffentlichung](https://github.com/sandmaennchen5/NXForge/wiki/DE-Development)

## Übergang von 4.2.1

Das [alte Forgejo-Repository](https://git.sandmaennchen5.de/sandmaennchen5/fork_NxFileViewer/releases/tag/nxforge-v1.0.0) kann bei NXForge 1.0.0 bleiben. Für das Update von 4.2.1 müssen dort der veröffentlichte Release nxforge-v1.0.0, die kompatiblen ZIPs und beide Update-Manifeste erreichbar bleiben. NXForge 1.0.0 kennt bereits die neuen Updatequellen. Das nächste Übergangsrelease braucht noch einen nxforge-v-Tag, damit der installierte Updater es erkennt.
