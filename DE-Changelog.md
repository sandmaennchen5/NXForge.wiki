<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Changelog) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Changelog)

# Änderungen in 4.1.1-beta3

Stand: **20. November 2026**, gegenüber dem Prerelease **4.1.1-beta2**.

## Neu

- Stabile öffentliche Support-ID und Fehler-/Funktionsmeldungen mit und ohne GitHub.
- Unabhängige öffentliche anonymisierte und private unveränderte Log-Anhänge.
- App-Rückmeldung mit Empfangskennung, wenn der Webdienst eine Meldung vor der GitHub-Erstellung annimmt.
- Zweisprachige App-Umfragen mit privaten Freitext-Antworten, optionalen Start-Hinweisen
  und gespeicherter Nichtteilnahme.
- Optionale pseudonyme Nutzungsstatistik mit Erklärung und Einstellung im Programm.
- WPF-Viewer-/LogViewer-Pakete für Windows ARM64.
- Experimentelle separate Avalonia-Viewer-/LogViewer-Projekte.
- Getrennte Discord-Benachrichtigungen für Releases und Prereleases.

## Geändert und korrigiert

- Reports und Logs zeigen die vollständige Prerelease-/Build-Version und Systemdetails.
- x86 erkennt neuere x64-only-Versionen; Wechsel auf x64-Windows nur mit Bestätigung,
  x86-Windows erhält einen Hinweis auf die 64-Bit-Voraussetzung.
- Statistik-Abfrage: Schließen/Esc und zehn Sekunden Countdown lassen aktiviert;
  „Deaktivieren“ schaltet ausdrücklich aus.
- Dark-Mode-Texte und neue Community-Texte sind korrigiert/lokalisiert.
- Bereinigung alter Programm-/Pluginversionen sowie separate NSZ-Caches und Kronos-Sitzungen.
- NSCB Desktop als optionale externe GUI von nscb_rust unterscheidbar.
- Mehrere Test-EXEs mit getrennten Namen kopierbar; Avalonia-Ausgaben korrekt erkannt.
- Transition-Updater baut wieder mit der gemeinsamen Antwortschnittstelle.
- Paketerkennung toleriert kurze Stream-Lesezugriffe.

Änderungen ausschließlich am Webdienst stehen getrennt in
`tools/feedback/CHANGELOG.md`. Dieser Changelog beschreibt die Anwendung und
veröffentlicht kein Release automatisch.

[Vollständiger englischer Changelog und Historie](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Changelog)
