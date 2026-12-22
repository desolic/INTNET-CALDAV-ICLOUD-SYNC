# INTNET-CALDAV-ICLOUD-SYNC

## Arbeitsregeln (Stand 23.12.2026)

Gilt für jede Änderung in diesem Repo. Der Block steht wortgleich in allen Repos
und wird nur zentral geändert.

- Autor und Committer: Desolic Digital Media
  <29438240+desolic-it@users.noreply.github.com>, im Klon gesetzt mit
  `git config user.name` und `git config user.email`. Commits unsigniert
  (`git config commit.gpgsign false`), Zeitzone Europe/Berlin.
- Commit-Nachricht: Betreff und Text auf Deutsch, keine weiteren Zeilen.
- Branches: `intnet/<thema>` mit sprechendem Thema, ohne Zufallsteil. Ein vom
  Inhaber oder im Auftrag genannter Branch geht vor. Nie selbst mergen. Kein
  erzwungener Push, außer der Inhaber gibt ihn frei oder ein Auftrag schreibt
  ihn vor. Auf main/master nur pushen, wenn der Inhaber es für das Repo freigibt.
- PR-Texte: Änderung, Belege, Prüfergebnis, sonst nichts. Gibt ein Auftrag den
  PR-Text vor, gilt der Auftrag.
- Pull Requests werden als Entwurf angelegt. PR-Text-Änderungen, Kommentare,
  Reviews, Releases und Tags nur auf Ansage des Inhabers.
- Commits, PR-Texte, Code und Doku enthalten nur Projektbezogenes, keine
  absoluten Pfade außerhalb des Repos.
- Projektdoku ist die Datei mit diesem Block (Websites: `.quelle/CLAUDE.md`).
  Dorthin kommt, was neben dem Code anfällt: Beschreibung, Fakten,
  Entscheidungen, Offenes, Changelog. Jede Änderung am Repo bringt ihren
  Eintrag im selben Commit mit. Fakten nur belegt, mit Quelle und Prüfdatum;
  Unbelegtes als unbelegt kennzeichnen.
- Nicht in die Doku: Zugangsdaten, personenbezogene Daten, interne Adressen,
  offene Sicherheitslücken. In öffentlichen Repos auch nichts aus privaten Repos.
- Vor jedem Push: `git fetch origin '+refs/heads/*:refs/remotes/origin/*'`,
  dann zeigt `git log --format='%an <%ae> %ad | %cn <%ce> %cd' HEAD --not --remotes`
  nur Name und Adresse oben und +0100/+0200, und keine dieser Commits trägt eine
  Signatur (`git cat-file commit <sha>` ohne Zeile `gpgsig`).

## Projekt

Docker-Container, der Kalender zwischen iCloud und einem Synology-NAS in beide
Richtungen abgleicht. Die Arbeit macht vdirsyncer über CalDAV; das Repo liefert
Image, Konfiguration aus Umgebungsvariablen und die Sync-Schleife.

- Für wen: Betreiber eines Synology-NAS, die den Container über die Oberfläche
  des Container Managers bedienen, ohne Terminal.
- Projektnummer: DESOLIC-IT PROJECT 56Q122. Bis 28.10.2026 hieß das Projekt
  CALDAV-ICLOUD-SYNC-V1.
- Status: kein Release, keine Tags; das Image wird aus dem Repo gebaut. Wo es
  läuft, ist im Repo nicht belegt.
- Bedienung und Start stehen in `README.md`, alle Variablen in `.env.example`.
- Andere Projekte des Inhabers benutzt der Code nicht.

## Aufbau

| Datei | Aufgabe |
|---|---|
| `Dockerfile` | Image: Python-Basis, `tini`, `gosu`, vdirsyncer, Benutzer `sync` (UID 10001), Healthcheck |
| `sync.sh` | Startskript: Rechte, Konfiguration, Discovery, Sync-Schleife, Log-Rotation |
| `render_config.py` | prüft die Variablen für vdirsyncer und gibt die vdirsyncer-Konfiguration auf stdout aus |
| `.env.example` | kommentierte Liste aller Variablen |

Ablauf vom Start bis zum Betrieb:

1. `tini` startet `sync.sh` als root. Das Skript setzt UID und GID von `sync` auf
   `PUID`/`PGID`, übereignet `/config` und `/home/sync` und startet sich über
   `gosu` als `sync` neu.
2. `render_config.py` erzeugt `/home/sync/.config/vdirsyncer/config` (Rechte 600).
   Fehlt eine Pflichtvariable oder lehnt es einen Wert ab, endet der Container.
3. `vdirsyncer discover icloud_synology` läuft bei jedem Start und schreibt die
   gefundenen Kalender ins Log. Schlägt das fehl, endet der Container.
4. Die Schleife rotiert das Log, ruft `vdirsyncer sync icloud_synology` auf und
   wartet `SYNC_INTERVAL` Sekunden. Als Erfolg zählt nur Exit-Code 0 ohne „error“
   oder „critical“ in der Ausgabe. Ein Fehlschlag beendet die Schleife nicht.
5. SIGTERM und SIGINT beenden die Schleife mit Code 0.

Schnittstellen:

- Seite A ist iCloud: `https://caldav.icloud.com/`, fest in `render_config.py`.
  Seite B ist Synology: `SYNOLOGY_CALDAV_URL`, nur mit `https://`.
- Volume `/config`: `status/` (Abgleichstand von vdirsyncer) und
  `logs/sync.log` samt rotierten Dateien `sync.log.1` bis `sync.log.<LOG_KEEP>`.
- Die fünf Pflichtvariablen (`APPLE_ID`, `APPLE_APP_PASSWORD`,
  `SYNOLOGY_CALDAV_URL`, `SYNOLOGY_USER`, `SYNOLOGY_PASSWORD`) gibt es auch als
  `…_FILE` mit Dateipfad. Ist beides gesetzt, gilt die Datei.

## Fakten

Alle Angaben geprüft am 23.12.2026. Eingesetzte Versionen laut `Dockerfile`:

| Komponente | Stand im Code | Dazu |
|---|---|---|
| Basis-Image | `python:3.11-slim`, Digest `sha256:a3ab0b96…` | laut Manifest in der Registry von [Docker Hub](https://hub.docker.com/_/python) 3.11.15 auf Debian trixie, unter anderem für amd64 und arm64; amd64 gebaut am 19.05.2026 (UTC) |
| Python 3.11 | aus dem Basis-Image | Phase „security“, Ende geplant für Oktober 2027 ([Python Developer’s Guide](https://devguide.python.org/versions/)) |
| vdirsyncer | 0.20.0 (`VDIRSYNCER_VERSION`) | vom 28.08.2025, braucht Python ab 3.8; 0.21.0 ist vom 04.09.2026 ([PyPI](https://pypi.org/project/vdirsyncer/)) |
| `tini`, `gosu`, `pip` | nicht festgelegt | Stand beim Bau, ebenso die Abhängigkeiten von vdirsyncer |

Eigenheiten und Grenzen:

| Thema | Fakt | Quelle |
|---|---|---|
| Format | Die vdirsyncer-Konfiguration ist INI-ähnlich, alle Werte sind JSON; ungültiges JSON gilt als Text. | [Konfiguration](https://vdirsyncer.pimutils.org/en/stable/config.html) |
| Paarung | vdirsyncer paart Kalender über den Collection-Namen, bei CalDAV der letzte Teil der URL, nicht über den angezeigten Namen. iCloud vergibt ihn zufällig. Abweichende Namen ordnet `["name", "name_a", "name_b"]` zu, hier `COLLECTIONS_MODE=mapping`. | [Tutorial](https://vdirsyncer.pimutils.org/en/stable/tutorial.html) |
| Kalender fehlt | Gibt es einen Kalender nur auf einer Seite, fragt `discover`, ob er angelegt werden soll. Ohne Eingabe endet es mit Code 1. | Tutorial; Abbruch mit 0.20.0 nachgestellt |
| Neue Kalender | Sie kommen erst mit dem nächsten `discover` dazu, hier also nach einem Neustart. | Tutorial, `sync.sh` |
| Name und Farbe | `sync` überträgt keine Metadaten, dafür gibt es `metasync`. `sync.sh` ruft es nicht auf. | Tutorial, `sync.sh` |
| Konflikt | Er liegt vor, wenn ein Eintrag seit dem letzten Lauf auf beiden Seiten geändert wurde. `a wins` übernimmt iCloud, `b wins` Synology. | Konfiguration, `render_config.py` |
| `status/` | Daran erkennt vdirsyncer, ob ein Eintrag hier neu ist oder dort gelöscht wurde. | Konfiguration |
| `verify` | Seit 0.19.0 nimmt vdirsyncer nur noch den Pfad zu einem eigenen CA-Zertifikat an, keine Wahrheitswerte. | [Changelog](https://vdirsyncer.pimutils.org/en/stable/changelog.html) |
| iCloud | vdirsyncer braucht ein App-spezifisches Passwort. Neue Kalender besser mit einem Apple-Programm oder bei iCloud im Browser anlegen; von vdirsyncer angelegte gehen nicht als Aufgabenliste. | [iCloud-Hinweise](https://vdirsyncer.pimutils.org/en/stable/tutorials/icloud.html) |
| App-Passwort | Setzt Zwei-Faktor-Authentifizierung voraus. Wird das Passwort des Apple Accounts geändert, widerruft Apple alle App-spezifischen Passwörter. | [Apple](https://support.apple.com/de-de/102654) |
| `--env-file` | `#` leitet nur am Zeilenanfang einen Kommentar ein, sonst gehört es zum Wert. | [Docker](https://docs.docker.com/reference/cli/docker/container/run/) |
| Healthcheck | Er prüft nur, ob `sync.log` jünger als zwei Intervalle ist, nicht ob der Abgleich gelungen ist. | `Dockerfile` |

## Entscheidungen

| Entscheidung | Grund | Beleg |
|---|---|---|
| Konfiguration per `render_config.py` mit `json.dumps` statt `sed`/`envsubst` | Sonderzeichen in Passwörtern und Kalender-IDs dürfen die Konfiguration nicht verändern | aa26991 |
| Zugangsdaten nicht auf dem Volume | Sicherheits- und Datenschutz-Härtung | aa26991 |
| Start als root, dann Wechsel auf `sync` | eingebundene Ordner auf dem NAS bekommen den passenden Besitzer | aa26991 |
| Synology-URL nur mit HTTPS | keine Übertragung im Klartext | aa26991 |
| Kalenderauswahl nur über Variablen | über die Synology-Oberfläche bedienbar | aa26991 |
| Basis-Image per Digest, vdirsyncer mit fester Version | reproduzierbar (Kommentar im `Dockerfile`) | aa26991 |
| Log-Rotation nach Größe | das Log wuchs vorher unbegrenzt | aa26991 |
| `sleep` im Hintergrund mit `wait` | SIGTERM unterbricht die Wartezeit sofort (Kommentar in `sync.sh`) | aa26991 |
| Vorgabe: iCloud gewinnt bei Konflikten | Grund nicht belegt | 39fa428, als `a wins` seit 979861e |
| Vorgabe: 300 statt 30 Sekunden Abstand | Grund nicht belegt | aa26991 |

## Gleichlauf

| Was | Wo |
|---|---|
| Variablennamen und Vorgaben | `.env.example`, `README.md`, `render_config.py`, `sync.sh`; `SYNC_INTERVAL` und `COLLECTIONS_MODE` auch im `Dockerfile` |
| UID und GID 10001 | `sync.sh`, `.env.example`; im `Dockerfile` nur die UID |
| Benutzer `sync`, `/home/sync` | `Dockerfile`, `sync.sh`, `README.md` |
| Paarname `icloud_synology`, `/config/status` | `render_config.py`, `sync.sh` |
| `/config/logs/sync.log` | `sync.sh`, Healthcheck im `Dockerfile` |
| Versionen und Digest | `Dockerfile`, Fakten in dieser Datei |

## Prüfen

Im Repo gibt es keine Tests und keinen Workflow; CodeQL läuft über die
Einstellungen bei GitHub. Von Hand:

```bash
bash -n sync.sh
python3 -m py_compile render_config.py
APPLE_ID=a APPLE_APP_PASSWORD=b SYNOLOGY_USER=c SYNOLOGY_PASSWORD=d \
  SYNOLOGY_CALDAV_URL=https://nas.example/caldav/ python3 render_config.py
docker build -t caldav-icloud-sync:latest .
```

Der dritte Befehl gibt die Konfiguration aus; mit `http://` muss er mit Code 1
enden. Danach Start nach `README.md`: Im Log muss „Sync ok“ stehen.

## Offen

- [Entwurf #2](https://github.com/desolic/INTNET-CALDAV-ICLOUD-SYNC/pull/2)
  stellt um, wie vdirsyncer die Zugangsdaten abruft; laut PR steht ein Probelauf
  mit echter Konfiguration noch aus.
- `SECURITY.md` enthält noch den Vorlagentext; unterstützte Versionen und
  Meldeweg sind nicht eingetragen (ec63f62).
- `SYNOLOGY_VERIFY=false` funktioniert nicht: vdirsyncer 0.20.0 bricht damit ab
  (nachgestellt), weil `verify` nur noch einen Pfad annimmt.
- `.env.example` hat Kommentare hinter Werten. Mit `--env-file` werden sie Teil
  des Werts, `CONFLICT_RESOLUTION` wird dann abgelehnt (nachgestellt).
- README und `.env.example` beschreiben `auto` als Paarung nach gleichem
  Kalendernamen; gepaart wird nach dem letzten Teil der URL (siehe Fakten).
- README nennt `…_FILE` für jede Variable, es gibt sie nur für die fünf
  Pflichtvariablen.

## Changelog

Versionen laut Commit-Betreff, sie enden mit V1.25.

23.12.2026: Projektdoku und Arbeitsregeln angelegt.

28.10.2026
- Projekt in INTNET-CALDAV-ICLOUD-SYNC umbenannt (8dc1c8c), `SECURITY.md`
  angelegt (ec63f62).

29.05.2026 (aa26991, PR #1, 33775c6)
- Variablen umbenannt: `SYNOLGY_CALDAV_URL`, `SYNOLGY_USER` und
  `SYNOLGY_PASSWORD` heißen jetzt `SYNOLOGY_…`. Alte Container anpassen.
- Konfiguration entsteht bei jedem Start neu aus den Variablen; Änderungen von
  Hand an `/config/config` wirken nicht mehr, `config.template` entfällt.
- Neu: `…_FILE` für Pflichtwerte, Prüfung der Werte, Synology nur per HTTPS.
- Kalenderauswahl über `COLLECTIONS_MODE` statt Abfrage im Terminal; Discovery
  bei jedem Start.
- Container arbeitet als `sync` statt root, `PUID`/`PGID` einstellbar.
- Abstand 300 statt 30 Sekunden und einstellbar, Konfliktregel einstellbar.
- Neu: Log-Rotation, Healthcheck, `tini`, feste Versionen, `.env.example`.
- `.dockerignore` wirkt jetzt; die Datei hieß vorher `dockerignore`.

16.10.2025 (V1.24, V1.25)
- Discovery nur noch beim ersten Start, dabei Kalenderauswahl im Terminal
  (cbd9d8d, 1ba14dc).

13. bis 15.10.2025 (V1.12 bis V1.22)
- Konfliktregel: iCloud statt Synology gewinnt (39fa428), `a wins` (979861e).
- Discovery wieder vor dem ersten Sync (979861e), dann je Start (e83af49).
- Paar heißt `icloud_synology` (bca290a), Statusordner fest auf
  `/config/status` (308594a), Textwerte in Anführungszeichen (896f055).
- Fehler im Sync werden an der Ausgabe erkannt (ae94bca, b9380d3), `set -e`
  entfällt (b58a901). Zeilenenden LF (39fa428).

09.10.2025 (V1.8 bis V1.10)
- Konfiguration aus Vorlage und Variablen auf dem Volume `/config` statt fest im
  Image (af490a7), Ersetzung mit `envsubst` (2dca4a6, 1b00f11).

07.10.2025: Erste Fassung, Abgleich alle 30 Sekunden (55f3459, fe2f3f1).
