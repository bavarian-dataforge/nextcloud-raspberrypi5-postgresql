# 9. Client-Push (`notify_push`)

**Warnung:** *„Client-Push ist nicht installiert. Dies kann zu verzögerten Talk-Benachrichtigungen führen.“*

## Was bringt das?

Ohne Push fragen Desktop-Client, Handy-App und Talk **regelmäßig nach**, ob sich etwas geändert hat
(Polling). Das erzeugt Last und Verzögerung. Mit Push erfährt ein kleiner Dienst über **Redis** von
jeder Änderung und meldet sie über eine offene WebSocket-Verbindung **sofort** an die Clients.

Diesmal **ohne Docker**: Die App bringt ein fertiges Programm (in Rust geschrieben) mit, das als
systemd-Dienst läuft.

## Schritt 1: App installieren

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ app:install notify_push
ls -l /mnt/raid1/nextcloud/app/apps/notify_push/bin/aarch64/
# -rwxr-xr-x 1 www-data www-data 21145848 … notify_push
```

Das `x` in `-rwxr-xr-x` zeigt, dass die Datei ausführbar ist. Pro Architektur gibt es ein eigenes Programm.

## Schritt 2: systemd-Dienst

Datei: [`systemd/notify_push.service`](../../systemd/notify_push.service)

```bash
sudo tee /etc/systemd/system/notify_push.service > /dev/null <<'EOF'
[Unit]
Description=Push daemon for Nextcloud clients
After=network-online.target redis-server.service php8.4-fpm.service postgresql.service
Wants=network-online.target

[Service]
Environment=PORT=7867
Environment=BIND=127.0.0.1
ExecStart=/mnt/raid1/nextcloud/app/apps/notify_push/bin/aarch64/notify_push /mnt/raid1/nextcloud/app/config/config.php
User=www-data
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

| Abschnitt / Schlüssel | Bedeutung |
|---|---|
| `After=` | erst nach Netzwerk, Redis, PHP-FPM und PostgreSQL starten |
| `Wants=network-online.target` | Netzwerk soll vollständig bereit sein |
| `Environment=PORT=7867` | Standardport von notify_push |
| `Environment=BIND=127.0.0.1` | nur lokal lauschen |
| `ExecStart=… config.php` | Programm + Pfad zur `config.php`, aus der es DB- und Redis-Zugang liest |
| `User=www-data` | nicht als root. Darf `config.php` lesen und auf den Redis-Socket zugreifen |
| `Restart=always`, `RestartSec=5` | nach Absturz nach 5 s neu starten |
| `WantedBy=multi-user.target` | beim normalen Systemstart mitstarten |

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now notify_push && sleep 3 \
  && systemctl status notify_push --no-pager && sudo ss -ltnp | grep 7867
```

| Befehl | Bedeutung |
|---|---|
| `daemon-reload` | systemd liest Unit-Dateien neu ein |
| `enable --now` | beim Booten starten **und** sofort starten |
| `ss -ltnp` | offene Sockets: `-l` lauschend, `-t` TCP, `-n` numerisch, `-p` Prozess (braucht `sudo`) |

Ziel: `active (running)` und `LISTEN … 127.0.0.1:7867 … notify_push`.

## Schritt 3: Apache

```apache
ProxyPass /push/ http://127.0.0.1:7867/ upgrade=websocket
ProxyPassReverse /push/ http://127.0.0.1:7867/
```

`ProxyPassReverse` siehe [Kapitel 6](06-reverse-proxy.md). Beide Zeilen mit **einem** `sed`-Befehl (`\n` im eingefügten Text).

## Schritt 4: Einrichten und Selbsttest

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ notify_push:setup https://cloud.example.org/push
```

Erster Versuch:

```
✓ redis is configured
✓ push server is receiving redis messages
✓ push server can load mount info from database
✓ push server can connect to the Nextcloud server
🗴 push server is not a trusted proxy by Nextcloud or another proxy in the chain.
  … from the following remote: 203.0.113.10
```

### Analyse

`203.0.113.10` ist die **eigene öffentliche IP**. Der Ablauf:

```
notify_push → DNS: cloud.example.org = 203.0.113.10 → FRITZ!Box → (NAT-Loopback) → Pi
```

Die FRITZ!Box behält beim Zurückleiten die öffentliche IP als Absender. Nextcloud sieht deshalb eine
Anfrage „aus dem Internet“.

**Die öffentliche IP als trusted proxy einzutragen, wäre falsch:**
- Sie ist dynamisch und ändert sich bei der nächsten Zwangstrennung.
- Ein trusted proxy darf Nextcloud vorgeben, von welcher IP ein Besucher kommt. Das sollte nur für Adressen gelten, die man wirklich kontrolliert.

### Lösung: Eigenen Namen lokal auflösen

```bash
echo -e "127.0.0.1\tcloud.example.org\n::1\tcloud.example.org" | sudo tee -a /etc/hosts
getent hosts cloud.example.org
# ::1             cloud.example.org
```

| Teil | Bedeutung |
|---|---|
| `/etc/hosts` | IP↔Name-Tabelle, wird **vor** DNS befragt |
| `echo -e` | Steuerzeichen aktivieren: `\t` Tab, `\n` Zeilenumbruch |
| `::1` | IPv6-Loopback. Ohne diese Zeile könnte ein Programm, das IPv6 bevorzugt, weiter die öffentliche IPv6 aus dem DNS nehmen. |
| **`tee -a`** | **anhängen**. Ohne `-a` wäre `/etc/hosts` überschrieben, inklusive `localhost`. |
| `getent hosts` | Namensauflösung genau so, wie Programme sie nutzen (`/etc/hosts` + DNS) |

Das Zertifikat passt weiterhin, weil der Name gleich bleibt.

Dann die Loopback-Adressen als vertrauenswürdige Proxys eintragen:

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ config:system:set trusted_proxies 0 --value="127.0.0.1"
sudo -u www-data php /mnt/raid1/nextcloud/app/occ config:system:set trusted_proxies 1 --value="::1"
sudo -u www-data php /mnt/raid1/nextcloud/app/occ notify_push:setup https://cloud.example.org/push
```

- `trusted_proxies` ist eine Liste, `0` und `1` sind die Positionen.
- Sicher, weil Anfragen von `127.0.0.1`/`::1` **nur vom Pi selbst** kommen können.

```
✓ push server is a trusted proxy
✓ push server is running the same version as the app
  configuration saved
```

**Nebeneffekt:** Auch alle anderen Selbstprüfungen von Nextcloud laufen jetzt direkt über den Pi,
schneller und unabhängig von der öffentlichen IP.

## Wartung

Bei Updates der App `notify_push` wird das Programm ausgetauscht. Danach:

```bash
sudo systemctl restart notify_push
```

Sonst schlägt *„running the same version as the app“* fehl.
