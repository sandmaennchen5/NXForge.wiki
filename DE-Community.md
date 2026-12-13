<!-- German wiki text: edit .nxfileviewer-wiki-de.json in the wiki repository and export again. -->

[English](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/Community) | [Deutsch](https://github.com/sandmaennchen5/fork_NxFileViewer/wiki/DE-Community)

> Hinweis: Die englische Quelle wurde seit der letzten deutschen Überarbeitung geändert. Bitte auch die englische Fassung prüfen.

# Feedback, Umfragen und Nutzungsstatistik

Feedback, Umfragen und Systemberichte sind im Avalonia-Viewer verfügbar. Für die jeweiligen Funktionen muss ein passender HTTPS-Begleitdienst eingerichtet sein.

## Fehler und Funktionswünsche

Unter **Info → Fehler / Funktionswunsch melden** Problem und Schritte zum Nachstellen
oder gewünschte Funktion beschreiben. Mit GitHub im Browser autorisieren oder ohne
GitHub-Konto melden. Ein frei gewählter Anzeigename ist optional und öffentlich.
Die App speichert keinen GitHub-Anmeldetoken lokal.

Die stabile öffentliche **Support-ID** lässt sich kopieren und auf GitHub suchen.
Sie steht bei beiden Meldearten im Issue. Titel und Beschreibung sind öffentlich:
persönliche Angaben vorher entfernen.

Zwei unabhängige Log-Optionen:

- Öffentlicher Auszug: Pfade/Dateinamen werden lokal anonymisiert; Vorschau prüfen
  und gegebenenfalls bearbeiten.
- Privates Original: unverändertes aktuelles Sitzungslog, maximal 5 MiB; kann
  persönliche Namen/Pfade enthalten und ist nur im geschützten Adminbereich abrufbar.

Beides kann gemeinsam, einzeln oder gar nicht gewählt werden. Das lokale Log wird
nicht durch die Anonymisierung verändert.

Der Webdienst speichert angenommene Meldungen vor dem GitHub-Aufruf. Wartende,
erfolgreiche und zu prüfende Meldungen bleiben im privaten Adminarchiv lesbar.
Eine Empfangskennung bestätigt die Speicherung beim Betreiber, nicht zwingend die
Issue-Erstellung. Sichere Wiederholungen laufen per Cronjob; unklare POSTs werden
nicht blind doppelt gesendet. Fehlende GitHub-Autorisierung wird nicht durch eine
Veröffentlichung als Bot ersetzt. Ist der Webdienst selbst offline, kann keine
serverseitige Speicherung bestätigt werden.

## Umfragen

Deutsch und Englisch teilen dieselben Stimmen und Antwort-IDs. Ohne englischen
Text wird Deutsch angezeigt. Auswahl-Umfragen erlauben eine Stimme pro Kennung;
Freitext erlaubt eine private Antwort mit höchstens 2000 Zeichen. Andere Nutzer
sehen diese Texte nicht, öffentliche Ergebnisse zeigen nur deren Anzahl.

„Nicht teilnehmen“ speichert die Ablehnung beim Dienst und entfernt die Start-
Erinnerung auch nach einem Neustart. „Doch teilnehmen“ macht dies rückgängig.
Ablehnen ist keine Stimme und entfernt keine vorhandene Antwort. Die App und
Browser verwenden unterschiedliche Kennungen. Ein Sprachwechsel ändert sie nicht.

Administratoren können Fragen/Übersetzungen ändern, Antworten hinzufügen oder
entfernen. Entfernte Optionen behalten ID und Stimmen im Ergebnis und können
wieder aktiviert werden. Es müssen 2–20 aktive Auswahlen bleiben. Bei Textänderungen
die ursprüngliche Bedeutung für vorhandene Stimmen erhalten.

App-Teilnahme, App-Ergebnisse und Start-Erinnerung haben getrennte Schalter.
Ohne Erinnerung bleibt eine Umfrage optional unter Info erreichbar. Beide
Anzeigeschalter ausschalten blendet sie vollständig aus der App aus; die öffentliche
Webseite bleibt unabhängig. Ausgeblendete Ergebnisse werden bereits in der API
maskiert. Der frühere Webübersicht-Button ist aus dem App-Umfragefenster entfernt.

## Nutzungsstatistik

Ohne gespeicherte Auswahl erklärt ein Fenster Daten und Zweck. Standard ist
aktiviert. „Aktiviert lassen“, Schließen, Esc und der sichtbare Countdown von zehn
Sekunden speichern aktiviert. Nur „Deaktivieren“ schaltet aus. Eine gespeicherte
Auswahl wird bei späteren Starts nicht ersetzt; unter Einstellungen → Programm
bleibt sie änderbar.

Gesendet werden höchstens täglich und zusätzlich nach einem Build-Wechsel eine
lokal abgeleitete Kennung, Programm-/Build-Version, OS/Plattform, Architekturen,
Oberfläche, .NET-Auslieferung und Runtime-ID. Die ursprüngliche Windows-Kennung,
Anzeigenamen, persönliche Pfade, Dateiinhalte und Logs gehören nicht zur Statistik.
Die feste Kennung ist technisch pseudonym und intern mit Supportmeldungen
verknüpfbar. Ein Offline-Dienst verhindert den Programmstart nicht.

Öffentliche Badges und Diagramme zeigen ausschließlich zusammengefasste Werte und
Verläufe über den konfigurierten Zeitraum. Einzelne Support-IDs, private Meldungen,
Logs und Nutzungszuordnungen erfordern Admin-Anmeldung.

## Webdienst

Öffentliche Seiten und Admin unterstützen Deutsch/English. Benutzerrechte sind
individuell wählbar; Authenticator-2FA ist optional oder je Benutzer verpflichtend.
Sitzungsgrenzen, Anmeldelimits und Wiederherstellungscodes sind vorgesehen.

Das System startet mit einer neuen leeren SQLite-/MariaDB-Datenbank, ohne Übernahme
alter Testdaten. Private Dateien, Schlüssel und Datenbanken bleiben außerhalb des
öffentlichen Webroots. Die einzige vollständige [Webdienst-Anleitung](https://github.com/sandmaennchen5/fork_NxFileViewer/blob/master/tools/feedback/README.md)
bleibt beim Begleitdienst. Ein App-Update lädt diese Webseite nicht automatisch hoch.
