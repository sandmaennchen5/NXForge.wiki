<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Application-updates) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Application-updates)

# Programmupdates und Release-Pakete

Unter Einstellungen → Updates nach einer neuen Version suchen und das angebotene
Paket herunterladen/installieren. Start verweist ebenfalls auf diese Seite.
Automatische Prüfungen beim Programmstart sind optional und installieren nichts
ohne Bestätigung. Netzwerkfehler werden protokolliert; das Programm bleibt nutzbar.

## Veröffentlichung über Versions-Tags

Ein gepushter Tag wie v4.2.0 erzeugt ein reguläres Release; v4.2.0-beta oder
v4.2.0-beta1 erzeugen ein Pre-Release. Das v ist optional. Entscheidend ist der
Tag-Commit, nicht der Branchname. Auf diesem Commit muss der Release-Workflow
vorhanden sein. Pushes ohne Tag auf master/beta erzeugen Actions-Artefakte.

Der Release-Vorlauf übernimmt die Version aus dem Tag in den Build und verwendet
den passenden Changelog-Abschnitt für die Release-Notizen. Pakete werden vollständig
hochgeladen, bevor das zunächst als Entwurf erzeugte Release sichtbar wird.

## Architektur und Runtime

Updates erhalten x64/x86 sowie die installierte Runtime-Variante.
Die Standardvariante benötigt .NET 10 Desktop Runtime; self-contained bringt sie
mit. ZIPs enthalten Haupt-EXE, nxfileviewer-package.json und LICENSE.txt.
Firmware-Hashes, Explorer-Setup und LogViewer sind getrennte Pakete.

## Quellen und Manifest

Die Vorlage steht in [package-manifest.json](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/src/config/package-manifest.json).
Publish ergänzt Version und EXE-Namen und legt sie als nxfileviewer-package.json
ins Programmpaket. Das Entwicklungsmanifest wird nicht automatisch von bereits
installierten Programmen nachgeladen.

GitHub, GitLab, Forgejo und unabhängige HTTPS-Manifeste werden unterstützt.
Alle aktivierten Quellen werden geprüft; die höchste passende Version gewinnt.
Rate-Limits, Fehler und Timeouts einer Quelle lassen andere Quellen weiterarbeiten.
Die [Quellenkonfiguration](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Update-sources) beschreibt Syntax,
Timeouts, Aktivierung und erlaubte Download-Adressen.

Für einen Repo-Umzug zunächst ein Update mit alten und neuen Quellen veröffentlichen.
Erfolgreiche Installation merkt sie in NxFileViewerFork.update-state.json;
Fehler rollen die Zustandsänderung zurück. Wer das vorbereitende Update auslässt,
braucht weiterhin die alte Adresse oder ein manuelles Update.

<a id="available-manifest-actions"></a>
## Migrationsaktionen

Unterstützt werden MoveFile und MoveDirectory. Pfade sind relativ zum
Installationsverzeichnis; unsichere Pfade und geschützte Einstellungen/Schlüssel
sind ausgeschlossen. Die Feldnamen und Versionsbedingungen müssen dem folgenden Schema entsprechen:

```json
{
  "Id": "example-move",
  "WhenInstalledVersionBelow": "4.2.0",
  "ApplyFromTargetVersion": "4.2.0",
  "Actions": [
    { "Type": "MoveFile", "From": "old/file.dat", "To": "new/file.dat", "IfTargetExists": "KeepExisting" }
  ]
}
```

Maßgeblich ist das vom Publish-Skript geprüfte Schema. Eigenständige Copy-/Delete-
Aktionen sind nicht implementiert. ZIP-Inhalte können Dateien ergänzen/ersetzen;
nicht enthaltene Dateien werden nicht pauschal gelöscht.

Migrationen werden bei einer tatsächlich installierten neuen Version ausgeführt,
nicht allein durch einen Commit des Entwicklungsmanifests. Bereits abgeschlossene
Migrationen werden im Update-Zustand erfasst.

## Prüfung, Installation und Rückkehr

Download-Paket, SHA-256, Version, Architektur, EXE und Installationspfade werden
vor der Ersetzung geprüft. Die Installation nutzt eingebettetes PowerShell und
transaktionale Sicherungen. Bei Fehlern wird der vorherige Stand wiederhergestellt.

Metadatenprüfungen berücksichtigen Cache und Rate-Limit-Cooldowns.
Vorabversionen werden nur angeboten, wenn die entsprechende Einstellung aktiv ist.
Die englische Referenz enthält genaue Veröffentlichungsbeispiele, Prüfabläufe und
die Vorgehensweise für eine bewusste Rückkehr auf eine frühere Programmversion.

## Alte Installationen

Alte Updater können an bestimmte ZIP-Namen und Release-Strukturen gebunden sein.
Übergangs-Pakete müssen weiterhin erreichbar bleiben, wenn solche Installationen
ohne Zwischenschritte aktualisiert werden sollen. Moderne Vollpaket-Updates
benötigen keine separate Hilfupdater-EXE.
