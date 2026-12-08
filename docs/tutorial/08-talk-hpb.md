# 8. Talk-Hochleistungs-Backend (HPB)

**Fehler:** *„Kein Hochleistungs-Backend eingerichtet – … skaliert Talk nur für kleinere Meetings (max. 2–3 Teilnehmer).“*

## Brauche ich das?

Ohne HPB baut in einem Anruf **jeder Teilnehmer eine direkte Verbindung zu jedem anderen** auf (Mesh).
Bei n Teilnehmern sendet jeder n−1 Videoströme. Für 2–3 Personen ist das kein Problem. Mit HPB
sendet jeder nur **einen** Strom an den Server, und der verteilt ihn.

| Nutzung von Talk | Empfehlung |
|---|---|
| gar nicht | App deaktivieren, Warnung verschwindet |
| nur Chat | Warnung kann ignoriert werden |
| Anrufe | HPB einrichten (dieses Kapitel) |

## Was steckt im Container?

Der fertige `aio-talk`-Container aus Nextcloud All-in-One enthält vier Dienste:

| Dienst | Aufgabe |
|---|---|
| **Signaling-Server** | koordiniert, wer mit wem verbunden ist (WebSocket, Port 8081) |
| **Janus** | Medienserver, verteilt Audio-/Videoströme |
| **NATS** | Nachrichtenbus zwischen den Diensten |
| **coturn** | TURN/STUN-Server (Port 3478), hilft durch Firewalls/NAT |

## Schritt 1: Drei Geheimnisse

```bash
sudo mkdir -p /opt/talk-hpb
sudo sh -c 'printf "SIGNALING_SECRET=%s\nTURN_SECRET=%s\nINTERNAL_SECRET=%s\n" \
  "$(openssl rand -hex 32)" "$(openssl rand -hex 32)" "$(openssl rand -hex 32)" > /opt/talk-hpb/.env'
sudo chmod 600 /opt/talk-hpb/.env
sudo ls -l /opt/talk-hpb/.env      # 240 Bytes
```

`printf "A=%s\nB=%s" "x" "y"` ersetzt jedes `%s` der Reihe nach, wie `"A=%s\nB=%s" % (x, y)` in Python.

| Geheimnis | Zweck |
|---|---|
| `SIGNALING_SECRET` | Nextcloud ↔ Signaling-Server |
| `TURN_SECRET` | Nextcloud erzeugt daraus zeitlich begrenzte TURN-Zugangsdaten |
| `INTERNAL_SECRET` | interne Kommunikation im Container |

**Größenkontrolle:** (16+1+64+1) + (11+1+64+1) + (15+1+64+1) = 82 + 77 + 81 = **240 Bytes**.

## Schritt 2: Compose-Datei

Datei: [`docker/talk-hpb/compose.yaml`](../../docker/talk-hpb/compose.yaml)

Diesmal in **zwei Blöcken** einfügen, zuerst das Here-Document, dann die Prüfung, weil beim
Whiteboard die Zeile nach `EOF` verschluckt wurde ([Stolpersteine](11-stolpersteine.md)).

```yaml
services:
  talk-hpb:
    image: ghcr.io/nextcloud-releases/aio-talk:latest
    container_name: nextcloud-talk-hpb
    init: true
    restart: unless-stopped
    ports:
      - "127.0.0.1:8081:8081"
      - "3478:3478/tcp"
      - "3478:3478/udp"
    environment:
      NC_DOMAIN: cloud.example.org
      TALK_HOST: cloud.example.org
      TALK_PORT: "3478"
      TURN_SECRET: ${TURN_SECRET}
      SIGNALING_SECRET: ${SIGNALING_SECRET}
      INTERNAL_SECRET: ${INTERNAL_SECRET}
      TZ: Europe/Berlin
```

| Schlüssel | Bedeutung |
|---|---|
| `init: true` | kleines Init-Programm als PID 1. Bei mehreren Diensten in einem Container räumt es beendete Prozesse auf und leitet Stopp-Signale weiter. |
| `127.0.0.1:8081` | Signaling nur lokal, von außen über Apache |
| `3478/tcp` + `/udp` | TURN **ohne** `127.0.0.1`, denn Browser müssen ihn direkt erreichen. TURN geht nicht über Apache. |
| `NC_DOMAIN` | nur diese Nextcloud darf den Server nutzen |
| `TALK_HOST` | Adresse, unter der TURN von außen erreichbar ist |
| `TZ` | Zeitzone für korrekte Log-Zeitstempel |

```bash
cd /opt/talk-hpb && sudo docker compose config --quiet && echo "Compose-Datei OK"
sudo docker compose up -d && sleep 45; sudo docker compose ps; sudo docker compose logs --tail 25
```

45 statt 30 Sekunden, weil der Container größer ist und vier Dienste nacheinander startet.

Gute Zeichen in den Logs:

```
janus.go: Connected to Janus WebRTC Server …
main.go:  Using janus MCU
main.go:  Listening on [::]:8081
```

`Plugin janus.eventhandler.wsevh not found` betrifft nur eine optionale Statistikfunktion.

## Schritt 3: Apache

```apache
ProxyPass /standalone-signaling/ http://127.0.0.1:8081/ upgrade=websocket
```

Eingefügt **nach** der Whiteboard-Zeile, damit alle Weiterleitungen beieinanderstehen.
Diesmal reicht `reload`, weil kein neues Modul dazukommt. Test:

```bash
curl -s --resolve cloud.example.org:443:127.0.0.1 https://cloud.example.org/standalone-signaling/api/v1/welcome; echo
# {"nextcloud-spreed-signaling":"Welcome","version":"2.2.0~docker"}
```

`; echo` gibt einen Zeilenumbruch aus, weil die JSON-Antwort ohne endet.

## Schritt 4: Signaling-Server in Talk eintragen

```bash
SIG=$(sudo grep '^SIGNALING_SECRET=' /opt/talk-hpb/.env | cut -d= -f2)
sudo -u www-data php /mnt/raid1/nextcloud/app/occ talk:signaling:add "https://cloud.example.org/standalone-signaling/" "$SIG" --verify
unset SIG
sudo -u www-data php /mnt/raid1/nextcloud/app/occ talk:signaling:list | grep -v secret
```

| Teil | Bedeutung |
|---|---|
| `talk:signaling:add <URL> <Geheimnis>` | Signaling-Server hinzufügen |
| `--verify` | TLS-Zertifikat prüfen (Let's Encrypt ist gültig) |
| **`grep -v secret`** | `-v` kehrt die Suche um und blendet die Geheimnis-Zeile aus. **`talk:signaling:list` zeigt das Geheimnis sonst im Klartext!** |

Drei Dinge, die man über diesen Befehl wissen muss (alle in der Praxis gelernt):

1. `talk:signaling:list` gibt das Geheimnis **im Klartext** aus.
2. Das Signaling-Geheimnis gilt **global** für alle Einträge, und ein neues `add` überschreibt es.
3. `talk:signaling:delete` erwartet die **URL**, nicht die Listennummer:
   ```bash
   occ talk:signaling:delete "https://cloud.example.org/standalone-signaling/"
   ```

### Geheimnis rotieren (falls es sichtbar geworden ist)

```bash
sudo sed -i "s/^SIGNALING_SECRET=.*/SIGNALING_SECRET=$(openssl rand -hex 32)/" /opt/talk-hpb/.env
cd /opt/talk-hpb && sudo docker compose up -d        # Container wird mit neuem Wert neu erstellt
SIG=$(sudo grep '^SIGNALING_SECRET=' /opt/talk-hpb/.env | cut -d= -f2)
sudo -u www-data php /mnt/raid1/nextcloud/app/occ talk:signaling:delete "https://cloud.example.org/standalone-signaling/"
sudo -u www-data php /mnt/raid1/nextcloud/app/occ talk:signaling:add "https://cloud.example.org/standalone-signaling/" "$SIG" --verify
unset SIG
```

- `sed -i "s/Muster/Ersatz/"` ersetzt per regulärem Ausdruck, wie `re.sub()`.
- **Doppelte** Anführungszeichen, damit die Shell `$(openssl …)` vorher ausführt.
- `docker compose up -d` erkennt die geänderte Umgebungsvariable und erstellt den Container neu.

## Schritt 5: TURN-Server eintragen

```bash
TURN=$(sudo grep '^TURN_SECRET=' /opt/talk-hpb/.env | cut -d= -f2)
sudo -u www-data php /mnt/raid1/nextcloud/app/occ talk:turn:add turn cloud.example.org:3478 udp,tcp --secret="$TURN"
unset TURN
sudo -u www-data php /mnt/raid1/nextcloud/app/occ talk:turn:list | grep -v secret
```

| Teil | Bedeutung |
|---|---|
| `turn` | Schema. `turns` wäre TURN über TLS. Unverschlüsselt ist hier ok: WebRTC-Medien sind **immer** Ende-zu-Ende per DTLS/SRTP verschlüsselt, TURN reicht nur verschlüsselte Pakete weiter. |
| `cloud.example.org:3478` | muss von außen erreichbar sein |
| `udp,tcp` | Browser versuchen zuerst UDP (schnell), dann TCP |
| `--secret` | daraus entstehen zeitlich begrenzte Zugangsdaten pro Anruf, damit niemand den TURN-Server dauerhaft als Gratis-Relay missbraucht |

## Schritt 6: Portfreigabe im Router (FRITZ!Box)

*Internet → Freigaben → Portfreigaben → Gerät (Pi) bearbeiten → Neue Freigabe → Portfreigabe*

| Bezeichnung | Protokoll | Port an Gerät | Port extern |
|---|---|---|---|
| Talk TURN UDP | **UDP** | 3478 | 3478 |
| Talk TURN TCP | **TCP** | 3478 | 3478 |

- Die FRITZ!Box erlaubt **ein Protokoll pro Freigabe**, daher zwei Einträge.
- **UDP ist der wichtigere Weg.** TCP sendet verlorene Pakete erneut, was bei Echtzeit-Audio/-Video
  zu Verzögerung und Ruckeln führt. UDP überspringt sie einfach.
- Nach dem Anlegen die Liste kontrollieren: Beim ersten Versuch fehlte die UDP-Freigabe.

## Prüfen

- *Verwaltungseinstellungen → Talk*: grüner Haken beim Hochleistungs-Backend (`OK: Running version …`)
  und Test-Button beim TURN-Server
- echter Anruf mit jemandem außerhalb des Heimnetzes oder mit dem Handy im Mobilfunknetz
