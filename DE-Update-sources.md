<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Update-sources) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Update-sources)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Update- und Dienstquellen

[package-manifest.json](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/src/config/package-manifest.json) definiert Programmupdate-Quellen
und Migrationen. Publish ergänzt die Version und den EXE-Namen.
Die interne ApplicationId bleibt bei einer Umbenennung stabil.

## Unterstützte Quellen

```json
"UpdateSources": [
  "github:sandmaennchen5/fork_NxFileViewer",
  "gitlab:https://gitlab.com/team/application",
  "forgejo:https://forge.example.org/team/application",
  "manifest:https://updates.example.org/application/index.json"
]
```

Ältere owner/repository-Angaben gelten als GitHub. GitLab unterstützt verschachtelte
Gruppen und explizite API-Projektadressen; Forgejo auch explizite API-Endpunkte
mit Deployment-Präfix. Unabhängige Quellen verwenden öffentliche HTTPS-JSON-Dateien.
Git-/SSH-Klonadressen sind keine Updatequellen; Git selbst wird nicht benötigt.

Die höchste passende Version aller funktionierenden Quellen gewinnt. Quellen
müssen öffentlich per HTTPS mit gültigem Zertifikat und ohne eingebettete
Zugangsdaten erreichbar sein. Private-Forge-Anmeldung ist nicht implementiert.
Vor einem Umzug alte und neue Quellen gemeinsam veröffentlichen.

## Pakete auf einer Forge oder unabhängigem HTTPS

Programm-ZIPs und nxfileviewer-update.json gehören als benannte Assets/Links zum
gleichen Release. Der Descriptor ordnet ZIP-Namen, Architektur, Runtime und SHA-256
zu. Die Adapter filtern Versionen, Entwürfe und Vorabversionen. GitLab-Veröffentlichungen
in der Zukunft werden ignoriert; ältere passende Releases können berücksichtigt werden.

Bei nativen GitLab-/Forgejo-Quellen müssen Descriptor und Download zum konfigurierten
HTTPS-Origin gehören. GitLab bevorzugt direct_asset_url. Normale HTTPS-Weiterleitungen
zum Asset-Speicher sind möglich. Für ausdrücklich andere Hosts/CDNs eine unabhängige
Manifestquelle verwenden.

GitHub prüft vorhandene API-Digests und bleibt mit älteren Releases ohne Descriptor
kompatibel. Andere Quellen benötigen die ZIP-Prüfsummen im Descriptor. HTTPS und
Prüfsummen ersetzen kein separates Entwickler-Signatursystem.

Unabhängiges Hosting kann den generierten Descriptor neben seinen ZIPs anbieten.
ZIPs zuerst bereitstellen, danach das Manifest veröffentlichen. Kataloge können
mehrere Releases und Varianten enthalten. Draft-Einträge werden nicht angeboten;
Beta-Versionen gelten als Previews. Das Publizieren eines Live-Katalogs ist der
Veröffentlichungsschritt. Ein Commit der lokalen Vorlage verändert keine Installation.

## Quellen deaktivieren und Timeouts

```json
"UpdateSourceOptions": {
  "github:sandmaennchen5/fork_NxFileViewer": { "Enabled": true, "TimeoutSeconds": 15 },
  "gitlab:https://gitlab.com/team/application": { "Enabled": false, "TimeoutSeconds": 30 }
}
```

Die Optionsschlüssel müssen genau zu Einträgen aus UpdateSources passen.
Ohne Optionsobjekt gelten Enabled=true und TimeoutSeconds=30. Zulässig sind
1 bis 300 Sekunden für die gesamte Metadatenprüfung einer Quelle einschließlich
Seitennavigation. Einzelne HTTP-Requests können früher enden.
ZIP-Downloads/Installation behalten ihre eigenen Abläufe.

Deaktivierte Quellen werden nicht angefragt. Sind alle deaktiviert, wird nicht
stillschweigend die Standardquelle wieder aktiviert. Erfolgreiche Updates speichern
Quellen/Optionen im lokalen update-state; fehlgeschlagene Installationen rollen
sie zurück. Ohne Update-Zustand liefert das installierte Paketmanifest die Werte.

<a id="external-component-and-online-service-sources"></a>
## Externe Komponenten und Dienste

[external-sources.json](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/src/config/external-sources.json) wird beim Build in die EXE eingebettet.

- FirmwareHashes und TitleDb: Repository, Ref und Pfad der Referenzdateien.
- NszRepository/NandRepository: GitHub-Repositories für Plugin-Releases.
- RustPackageRepository/KronosPackageRepository: Paketwerkzeuge.
- ExplorerSources: typisierte Quellen für moderne Explorer-Setup-Releases.
- TitlePageUrl, TitleInfoApiUrl, NLibApiUrl, NxContentPageUrl: HTTPS-Vorlagen mit
  unveränderten Platzhaltern wie {TitleId} und {Language}.

Die Änderung wird erst nach Neubau/Veröffentlichung wirksam. Bestehende persönliche
Titel-URLs bleiben erhalten. Das lokale Firmware-ZIP aus fw/hashes ist unabhängig
von diesen Remote-Vorgaben.

Explorer und Firmware unterstützen GitHub, GitLab und Forgejo. Firmware verwendet
in Quellenreihenfolge den ersten vollständig gültigen Bestand; fehlerhafte
Teilbestände werden verworfen. Der Explorer sucht die höchste passende Paketversion.
Für GitLab/Forgejo müssen Explorer-Setup-ZIPs und der passende Descriptor zusammen
veröffentlicht werden. ZIP, MSIX-Identität, Architektur und Signatur werden weiter
geprüft. NSZ, NxNandManager und TitleDB werden dadurch nicht allgemein zu Multi-Forge-
Adaptern. Der vorhandene GitHub-Veröffentlichungsworkflow publiziert nicht automatisch
zusätzliche GitLab-/Forgejo-Releases.
