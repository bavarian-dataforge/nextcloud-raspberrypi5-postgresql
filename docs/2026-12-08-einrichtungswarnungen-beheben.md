# Einrichtungswarnungen beheben, Whiteboard-Echtzeit und Talk-HPB einrichten

**Datum:** 08.12.2026
**System:** Raspberry Pi 5, Debian 13 (trixie, aarch64), Nextcloud 35, Apache 2.4.69, PHP, PostgreSQL, Redis (Unix-Socket), APCu
**Installationspfad:** `/mnt/raid1/nextcloud/app`, Daten unter `/mnt/raid1/nextcloud/data`

> Domain, Benutzer und Dateipfade sind in diesem öffentlichen Repo durch Platzhalter ersetzt
> (`cloud.example.org`). Geheimnisse stehen ausschließlich in `.env`-Dateien auf dem Pi.

Alle `occ`-Befehle laufen als Webserver-Benutzer:

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ <befehl>
```

Im Folgenden abgekürzt als `occ <befehl>`.

---

## Ausgangslage

Unter *Verwaltungseinstellungen → Übersicht → Sicherheits- & Einrichtungswarnungen*:

| Typ | Meldung |
|---|---|
| ❌ Fehler | Whiteboard real-time collaboration – WebSocket-Server-URL nicht konfiguriert |
| ❌ Fehler | Hochleistungs-Backend (Talk) nicht eingerichtet |
| ⚠️ Warnung | 579 Fehler im Protokoll |
| ⚠️ Warnung | Fehlender Index `text_steps_doc_id_id_index` in Tabelle `text_steps` |
| ⚠️ Warnung | HTTP-Header `Strict-Transport-Security` nicht gesetzt |
| ⚠️ Warnung | Client-Push nicht installiert |
| ℹ️ Info | AppAPI-Bereitstellungs-Daemon |

## Ergebnis

| Meldung | Status | Ursache / Lösung |
|---|---|---|
| Fehlender Index | ✅ behoben | `occ db:add-missing-indices` |
| Fehler im Protokoll | ✅ Ursache behoben | Hängende Text-App-Sperren (`files_lock`) auf `.md`-Dateien – Zahl sinkt von selbst |
| HTTP-Header (HSTS) | ✅ behoben | Header war gesetzt, aber `overwrite.cli.url` zeigte auf `http://localhost` |
| Whiteboard Echtzeit | ✅ behoben | WebSocket-Server als Docker-Container + Apache-Reverse-Proxy |
| Hochleistungs-Backend | ✅ behoben | `aio-talk`-Container (Signaling, Janus, NATS, coturn) + Reverse-Proxy + TURN-Portfreigabe |
| Client-Push | ✅ behoben | `notify_push` als systemd-Dienst + Reverse-Proxy, `/etc/hosts` + `trusted_proxies` |
| AppAPI | ➖ ignoriert | nur nötig für ExApps |

---

## 1. Fehlende Datenbank-Indizes

```bash
occ db:add-missing-indices
```

Vergleicht das erwartete Schema mit der Datenbank und legt fehlende Indizes an. Wird bei Upgrades
bewusst nicht automatisch ausgeführt, weil es bei großen Tabellen dauern kann.

## 2. Protokollfehler analysieren

### Logdatei finden

```bash
occ log:file
# Log file: /mnt/raid1/nextcloud/data/nextcloud.log
```

### Fehler nach Häufigkeit gruppieren

Das Log ist JSON-Lines (ein Objekt pro Zeile). `jq` installieren: `sudo apt install -y jq`.

```bash
LOG=/mnt/raid1/nextcloud/data/nextcloud.log

# Fehler (Level >= 3) nach App + Meldung zählen
sudo jq -r 'select(.level >= 3) | "\(.app) | \(.message | tostring | .[0:120])"' "$LOG" \
  | sort | uniq -c | sort -rn | head -20
```

Ergebnis: **1874 × `Sabre\DAV\Exception\Locked`** (webdav) – mit großem Abstand die Hauptursache.
Daneben u. a. PHP-Speicherlimit (128 MB) erschöpft, abgebrochene Uploads, nicht versendbare Mails.

### Eingrenzen: Wann, wer, welche Datei?

```bash
# Locked-Fehler pro Tag – treten sie nach Einrichtung von Redis noch auf?
sudo jq -r 'select(.level >= 3 and (.message | tostring | contains("Locked"))) | .time[0:10]' "$LOG" \
  | sort | uniq -c

# Benutzer und Client
sudo jq -r 'select(.message | tostring | contains("Locked")) | "\(.user) | \((.userAgent // "-")[0:45])"' "$LOG" \
  | sort | uniq -c | sort -rn

# Betroffene Dateien (der Pfad steht in der Request-URL, nicht in der Exception)
sudo jq -r 'select(.message | tostring | contains("Locked")) | "\(.method) | \(.url | tostring | .[0:130])"' "$LOG" \
  | sort | uniq -c | sort -rn | head -15
```

Befunde:

- Die Locked-Fehler traten **täglich weiter auf**, auch nachdem Redis für `memcache.locking` lief
  (Redis seit Wochen stabil, Konfiguration korrekt). Redis war also nicht die Ursache.
- **Alle** Fehler kamen vom Desktop-Sync-Client (`mirall`) eines einzigen Macs.
- **Über 99 %** betrafen **zwei `.md`-Dateien**, jeweils `PUT` (Upload einer lokalen Änderung).

### Ursache: Sperren der Text-App über `files_lock`

```bash
occ app:list | grep -iE "files_lock|text:"
occ config:app:get files_lock enabled   # -> yes
```

Wird eine Markdown-Datei im Browser mit der Text-App geöffnet, sperrt `files_lock` sie für die
Bearbeitungssitzung. Endet die Sitzung nicht sauber (z. B. Tab geschlossen), bleibt die Sperre
bestehen – anders als Redis-Locks, die nach `filelocking.ttl` (Standard 1 h) ablaufen.
Der Sync-Client versucht daraufhin bei jedem Durchlauf erfolglos, die lokale Version hochzuladen.

**Lösung:** In der Web-Oberfläche (App *Dateien*) zeigt die Datei ein Schloss-Stift-Symbol.
→ Drei-Punkte-Menü → **Entsperren**. Danach lädt der Client die wartenden Änderungen hoch.

**Vorbeugung:** Dateien, die lokal (z. B. in Obsidian) bearbeitet werden, nicht parallel im Browser öffnen.

### Nebenbefund: `.htaccess` im Sync-Client

Nextcloud verbietet das Hochladen von `.htaccess`-Dateien (Sicherheitsfunktion, keine Fehlfunktion).
Für Web-Projekte im Sync-Ordner im Desktop-Client unter *Einstellungen → Ignorierte Dateien* das
Muster `.htaccess` hinzufügen („Löschen erlauben“ aus). Die Dateien bleiben lokal erhalten.

## 3. HSTS-Warnung trotz gesetztem Header

Der Header stand bereits im HTTPS-VirtualHost:

```apache
Header always set Strict-Transport-Security "max-age=15552000"
```

Prüfung direkt gegen Apache (ohne DNS/Router):

```bash
curl -sI --resolve cloud.example.org:443:127.0.0.1 https://cloud.example.org/ | grep -i strict-transport
```

Nach einem Apache-Neustart wurde der Header ausgeliefert, die Warnung blieb aber. Ursache: Nextcloud
prüft serverseitig über `overwrite.cli.url` – und die stand noch von der Erstinstallation auf
`http://localhost` (Port-80-VirtualHost, dort zu Recht kein HSTS).

```bash
occ config:system:get overwrite.cli.url        # http://localhost
occ config:system:set overwrite.cli.url --value="https://cloud.example.org"
```

Nebeneffekt: Links in E-Mails und Benachrichtigungen zeigen jetzt auf die richtige Adresse.

## 4. Docker auf dem Pi installieren (offizielles Repository)

```bash
# Signaturschlüssel
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Paketquelle (deb822-Format)
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update

# Installation und Test
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run --rm hello-world && sudo docker compose version
```

Bewusst **nicht** in die Gruppe `docker` aufgenommen: Mitgliedschaft entspricht Root-Rechten ohne
Passwortabfrage. Docker wird mit `sudo` bedient.

## 5. Whiteboard-Echtzeitserver

Dateien: [`docker/whiteboard/`](../docker/whiteboard/)

```bash
sudo mkdir -p /opt/whiteboard
sudo sh -c 'echo "JWT_SECRET_KEY=$(openssl rand -hex 32)" > /opt/whiteboard/.env'
sudo chmod 600 /opt/whiteboard/.env
# compose.yaml nach /opt/whiteboard/ kopieren, dann:
cd /opt/whiteboard && sudo docker compose config --quiet && sudo docker compose up -d
sudo docker compose ps     # Up … (healthy), 127.0.0.1:3002->3002/tcp
```

Apache (Version ≥ 2.4.47, daher keine Rewrite-Regeln nötig):

```bash
sudo a2enmod proxy proxy_http headers
# im HTTPS-VirtualHost nach DocumentRoot:
#   ProxyPass /whiteboard/ http://127.0.0.1:3002/ upgrade=websocket
sudo apache2ctl configtest && sudo systemctl restart apache2
curl -s -o /dev/null -w "HTTP %{http_code}\n" --resolve cloud.example.org:443:127.0.0.1 https://cloud.example.org/whiteboard/
```

Hinweis zu `sed -i` bei Dateien in `sites-enabled`: immer `--follow-symlinks` verwenden, sonst wird
der Symlink durch eine normale Datei ersetzt.

Nextcloud verbinden (Geheimnis direkt aus der `.env`, ohne es anzuzeigen):

```bash
SECRET=$(sudo grep '^JWT_SECRET_KEY=' /opt/whiteboard/.env | cut -d= -f2)
occ config:app:set whiteboard collabBackendUrl --value="https://cloud.example.org/whiteboard"
occ config:app:set whiteboard jwt_secret_key --type=string --value="$SECRET" --no-interaction
unset SECRET
```

## 6. Talk-Hochleistungs-Backend

Dateien: [`docker/talk-hpb/`](../docker/talk-hpb/)

```bash
sudo mkdir -p /opt/talk-hpb
sudo sh -c 'printf "SIGNALING_SECRET=%s\nTURN_SECRET=%s\nINTERNAL_SECRET=%s\n" \
  "$(openssl rand -hex 32)" "$(openssl rand -hex 32)" "$(openssl rand -hex 32)" > /opt/talk-hpb/.env'
sudo chmod 600 /opt/talk-hpb/.env
# compose.yaml nach /opt/talk-hpb/ kopieren, dann:
cd /opt/talk-hpb && sudo docker compose config --quiet && sudo docker compose up -d
sudo docker compose logs --tail 25   # "Connected to Janus", "Listening on [::]:8081"
```

Apache:

```bash
# im HTTPS-VirtualHost nach der Whiteboard-Zeile:
#   ProxyPass /standalone-signaling/ http://127.0.0.1:8081/ upgrade=websocket
sudo apache2ctl configtest && sudo systemctl reload apache2
curl -s --resolve cloud.example.org:443:127.0.0.1 https://cloud.example.org/standalone-signaling/api/v1/welcome; echo
# {"nextcloud-spreed-signaling":"Welcome","version":"2.2.0~docker"}
```

Talk konfigurieren:

```bash
SIG=$(sudo grep '^SIGNALING_SECRET=' /opt/talk-hpb/.env | cut -d= -f2)
occ talk:signaling:add "https://cloud.example.org/standalone-signaling/" "$SIG" --verify
unset SIG

TURN=$(sudo grep '^TURN_SECRET=' /opt/talk-hpb/.env | cut -d= -f2)
occ talk:turn:add turn cloud.example.org:3478 udp,tcp --secret="$TURN"
unset TURN

# Kontrolle – Geheimnis ausblenden!
occ talk:signaling:list | grep -v secret
occ talk:turn:list | grep -v secret
```

Erkenntnisse:

- `occ talk:signaling:list` gibt das Signaling-Geheimnis **im Klartext** aus → immer mit `grep -v secret`.
- Das Signaling-Geheimnis gilt **global** für alle Signaling-Server-Einträge; ein neues `add` überschreibt es.
- `occ talk:signaling:delete` erwartet die **URL**, nicht die Listennummer.
- Geheimnis rotieren: Zeile in `.env` per `sed` ersetzen, `docker compose up -d` (Container wird neu
  erstellt), Eintrag in Talk mit neuem Geheimnis neu anlegen.

Router (FRITZ!Box → Internet → Freigaben → Portfreigaben), Gerät = Pi:

| Bezeichnung | Protokoll | Port intern | Port extern |
|---|---|---|---|
| Talk TURN UDP | UDP | 3478 | 3478 |
| Talk TURN TCP | TCP | 3478 | 3478 |

Pro Freigabe ist nur ein Protokoll möglich, daher zwei Einträge. UDP ist der Hauptweg für Medien,
TCP die Ausweichlösung.

Prüfung: *Verwaltungseinstellungen → Talk* – grüner Haken beim Hochleistungs-Backend, TURN-Test-Button.

## 7. Client-Push (`notify_push`)

Dateien: [`systemd/notify_push.service`](../systemd/notify_push.service)

```bash
occ app:install notify_push
# Unit nach /etc/systemd/system/notify_push.service kopieren, dann:
sudo systemctl daemon-reload && sudo systemctl enable --now notify_push
sudo ss -ltnp | grep 7867     # 127.0.0.1:7867
```

Apache (nach der Signaling-Zeile):

```apache
ProxyPass /push/ http://127.0.0.1:7867/ upgrade=websocket
ProxyPassReverse /push/ http://127.0.0.1:7867/
```

Der erste `occ notify_push:setup https://cloud.example.org/push` scheiterte am Test *„trusted proxy“*:
Der Push-Dienst erreichte Nextcloud über die öffentliche IP (NAT-Loopback der FRITZ!Box).
Lösung ohne dynamische IP in der Konfiguration:

```bash
echo -e "127.0.0.1\tcloud.example.org\n::1\tcloud.example.org" | sudo tee -a /etc/hosts
occ config:system:set trusted_proxies 0 --value="127.0.0.1"
occ config:system:set trusted_proxies 1 --value="::1"
occ notify_push:setup https://cloud.example.org/push     # alle Tests ✓
```

Nach Updates der App: `sudo systemctl restart notify_push`.

## 8. PHP-Speicherlimit – kein Handlungsbedarf

PHP läuft über PHP-FPM. In `/etc/php/8.4/fpm/php.ini` steht `memory_limit = 2048M`, effektiv gilt
aber `512M` aus Nextclouds `.user.ini` (empfohlener Wert). Die 128M-Fehler im Log stammen vom 02.11.,
also vor dem letzten FPM-Neustart. Die übrigen Einträge sind nur Hinweise auf hohen Verbrauch bei
App-Installationen, keine Abbrüche.

---

## Offene Punkte

- [x] ~~PHP `memory_limit` erhöhen~~ – effektiv bereits 512M (siehe Abschnitt 8)
- [x] ~~Client-Push einrichten~~ – erledigt (siehe Abschnitt 7)
- [ ] Ausstehende Systemupdates installieren (`sudo apt full-upgrade`)
- [ ] SMTP für Nextcloud-Mails einrichten (Passwort-/Freigabe-Mails schlagen fehl)
- [ ] Desktop-Client nicht mit dem `admin`-Konto synchronisieren, sondern mit einem normalen Benutzer
- [ ] TURN-Verbindung mit einem echten Anruf von außen testen

## Nachtrag: Systemupdate am selben Abend

`sudo apt update && sudo apt full-upgrade` → neuer Kernel `6.18.65+rpt-rpi-2712`, PHP 8.4.28,
PostgreSQL 17.12. Nach `sudo reboot` liefen alle Dienste (`apache2`, `php8.4-fpm`, `postgresql`,
`redis-server`, `docker`, `notify_push`) und beide Container (`healthy`) ohne Eingriff wieder.
Ausführlich: [Tutorial, Kapitel 12](tutorial/12-system-updates.md).
