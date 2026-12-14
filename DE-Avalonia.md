<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/NXForge/wiki/Avalonia) | [Deutsch](https://github.com/sandmaennchen5/NXForge/wiki/DE-Avalonia)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Avalonia-Anwendungen

Viewer und LogViewer verwenden Avalonia. Der Viewer wird für Windows, Linux und macOS gebaut. Die Windows-Explorer-Erweiterung gehört zum Windows-Paket.

## Pakete und Daten

Unter Windows und Linux kann der Viewer seinen Datenordner neben der Anwendung verwenden. Alternativ sind Dokumente und der benutzerspezifische Datenordner verfügbar. Unter macOS stehen das App-Bundle und die üblichen macOS-Datenpfade zur Verfügung. Siehe [Installation und Datenpfade](https://github.com/sandmaennchen5/NXForge/wiki/Installation).

## Wechsel von WPF

Der Viewer kann ältere Einstellungen und WPF-Stapelverläufe übernehmen. Für lokale Release-Pakete ist `-Extras CompatibilityWpf41 UpdateManifest` der aktuelle Schalter für die alten WPF-ZIP-Namen. Weitere verfügbare Kompatibilitätsoptionen stehen unter [Anwendungsupdates](https://github.com/sandmaennchen5/NXForge/wiki/DE-Application-updates).
