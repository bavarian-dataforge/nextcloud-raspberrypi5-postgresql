# 7. Whiteboard: Echtzeit-Zusammenarbeit

**Fehler:** *„Whiteboard real-time collaboration – WebSocket-Server-URL ist nicht konfiguriert.“*

Das Whiteboard funktioniert auch ohne diesen Server. Damit aber mehrere Personen **gleichzeitig**
auf einem Board zeichnen und sich live sehen, braucht es einen WebSocket-Server, den Nextcloud als
Container anbietet.

## Ablauf

1. Gemeinsames Geheimnis (JWT-Schlüssel) erzeugen
2. Container per Compose starten
3. Apache-Weiterleitung `/whiteboard/` ([Kapitel 6](06-reverse-proxy.md))
4. URL und Geheimnis in Nextcloud eintragen

## Schritt 1: Projektordner und Geheimnis

```bash
sudo mkdir -p /opt/whiteboard
sudo sh -c 'echo "JWT_SECRET_KEY=$(openssl rand -hex 32)" > /opt/whiteboard/.env'
sudo chmod 600 /opt/whiteboard/.env
sudo ls -l /opt/whiteboard/.env
# -rw------- 1 root root 80 … /opt/whiteboard/.env
```

| Teil | Bedeutung |
|---|---|
| `/opt` | üblicher Ort für Software, die nicht über Pakete kommt |
| `mkdir -p` | fehlende Elternordner mit anlegen, kein Fehler, wenn vorhanden |
| `sudo sh -c '…'` | Root-Shell, damit `>` Schreibrechte hat |
| `.env` | Docker Compose liest diese Datei im Projektordner automatisch. So steht das Geheimnis nicht in der YAML-Datei. |
| `chmod 600` | nur root darf lesen/schreiben |

**Wozu der JWT-Schlüssel?** Nextcloud signiert damit kurzlebige Zugangs-Tokens. Der Container prüft
die Signatur mit demselben Schlüssel und weiß so, dass ein Browser wirklich von Nextcloud geschickt wurde.

## Schritt 2: Compose-Datei

Datei: [`docker/whiteboard/compose.yaml`](../../docker/whiteboard/compose.yaml)

```bash
sudo tee /opt/whiteboard/compose.yaml > /dev/null <<'EOF'
services:
  whiteboard:
    image: ghcr.io/nextcloud-releases/whiteboard:stable
    container_name: nextcloud-whiteboard
    restart: unless-stopped
    ports:
      - "127.0.0.1:3002:3002"
    environment:
      NEXTCLOUD_URL: https://cloud.example.org
      JWT_SECRET_KEY: ${JWT_SECRET_KEY}
      RECORDING_ENABLED: "false"
EOF
```

`<<'EOF'` **mit** Anführungszeichen: `${JWT_SECRET_KEY}` soll wörtlich in der Datei landen. Ersetzt
wird es erst von Compose beim Start.

| Schlüssel | Bedeutung |
|---|---|
| `image: …:stable` | offizielles Image, Kanal `stable` |
| `container_name` | fester, sprechender Name |
| `restart: unless-stopped` | nach Absturz/Neustart automatisch starten, außer bewusst gestoppt |
| `ports: "127.0.0.1:3002:3002"` | nur lokal erreichbar ([Kapitel 6](06-reverse-proxy.md)) |
| `NEXTCLOUD_URL` | Adresse der Nextcloud |
| `RECORDING_ENABLED: "false"` | Aufnahmefunktion aus, die sonst einen kompletten Chromium startet. Anführungszeichen, damit YAML einen String übergibt und keinen Boolean. |

Prüfen und starten:

```bash
cd /opt/whiteboard && sudo docker compose config --quiet && echo "Compose-Datei OK"
sudo docker compose up -d && sudo docker compose ps
sleep 30; sudo docker compose ps; sudo docker compose logs --tail 20
```

| Befehl | Bedeutung |
|---|---|
| `compose config --quiet` | Syntax prüfen, Variablen einsetzen, bei Erfolg **nichts** ausgeben (also auch kein Geheimnis) |
| `up -d` | erstellen und im Hintergrund starten (`-d` = detached) |
| `ps` | Status. Ziel: `Up … (healthy)` |
| `logs --tail 20` | letzte 20 Zeilen der Programmausgabe |

**Warum 30 Sekunden warten?** Direkt nach dem Start stand dort `Created 14 seconds ago`, aber
`Up Less than a second`. Das kann ein Neustart-Loop sein. Nach 30 s zeigte `Up About a minute (healthy)`,
dass alles stabil ist.

Log-Zeilen, die irritieren können:

- `injected env (0) from .env`: Im Container gibt es keine `.env`, Compose hat die Variable vorher übergeben. ✓
- `Listening on interface 0.0.0.0`: gilt **innerhalb** des Containers. Von außen greift die `127.0.0.1`-Bindung. ✓

## Schritt 3: Apache

```apache
ProxyPass /whiteboard/ http://127.0.0.1:3002/ upgrade=websocket
```

Siehe [Kapitel 6](06-reverse-proxy.md). Test: `HTTP 200`.

## Schritt 4: Nextcloud verbinden

```bash
SECRET=$(sudo grep '^JWT_SECRET_KEY=' /opt/whiteboard/.env | cut -d= -f2)
sudo -u www-data php /mnt/raid1/nextcloud/app/occ config:app:set whiteboard collabBackendUrl --value="https://cloud.example.org/whiteboard"
sudo -u www-data php /mnt/raid1/nextcloud/app/occ config:app:set whiteboard jwt_secret_key --type=string --value="$SECRET" --no-interaction
unset SECRET
```

| Teil | Bedeutung |
|---|---|
| `SECRET=$(…)` | Geheimnis aus der Datei lesen, **ohne es anzuzeigen** |
| `collabBackendUrl` | **öffentliche** Adresse, denn die Browser verbinden sich direkt damit. Nicht `127.0.0.1`! |
| `--type=string` | Datentyp ausdrücklich festlegen |
| `--no-interaction` | sonst fragt Nextcloud beim Setzen eines Geheimnisses nach Bestätigung |
| `unset SECRET` | Variable löschen |

Nextcloud markiert den Wert automatisch als `<sensitive>`.

Kontrolle: *Verwaltungseinstellungen → Whiteboard* zeigt den Verbindungsstatus. Ein
Authentifizierungsfehler dort hieße, dass die Schlüssel nicht übereinstimmen.
