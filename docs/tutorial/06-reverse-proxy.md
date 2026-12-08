# 6. Apache als Reverse Proxy

Whiteboard, Talk-Signaling und Client-Push folgen alle demselben Muster. Deshalb steht das Prinzip hier einmal zentral.

## Das Prinzip

```
Browser ──HTTPS──▶ Apache :443 ──HTTP (nur intern)──▶ Dienst auf 127.0.0.1:<port>
                   /whiteboard/           →  127.0.0.1:3002  (Docker)
                   /standalone-signaling/ →  127.0.0.1:8081  (Docker)
                   /push/                 →  127.0.0.1:7867  (systemd)
```

- Nach außen gibt es **nur einen** Eingang: Port 443 mit dem vorhandenen Let's-Encrypt-Zertifikat.
- Die Dienste lauschen **nur auf `127.0.0.1`** und sind aus dem Netz nicht direkt erreichbar.
- Unverschlüsseltes HTTP zwischen Apache und Dienst ist unproblematisch, weil es den Pi nie verlässt.

## Warum `127.0.0.1` in Docker-Portangaben so wichtig ist

```yaml
ports:
  - "127.0.0.1:3002:3002"   # Host-IP : Host-Port : Container-Port
```

Ohne `127.0.0.1` öffnet Docker den Port auf **allen** Netzwerkschnittstellen und schreibt dafür
eigene iptables-Regeln, die eine Host-Firewall **umgehen** können.

## Voraussetzungen

```bash
sudo apache2ctl -v    # Version: ≥ 2.4.47 nötig für upgrade=websocket
sudo apache2ctl -S    # welche Datei definiert den *:443-VirtualHost?
sudo a2enmod proxy proxy_http headers
```

| Befehl | Bedeutung |
|---|---|
| `apache2ctl -S` | alle VirtualHosts mit **Datei und Zeilennummer** |
| `a2enmod` | „Apache 2 enable module“: Symlink von `mods-available/` nach `mods-enabled/` |
| `proxy` | Basismodul für Weiterleitungen |
| `proxy_http` | HTTP-Weiterleitung; ab 2.4.47 inkl. WebSocket-Upgrade, `proxy_wstunnel` ist nicht nötig |
| `headers` | Header setzen (für HSTS) |

## Die Zeile

```apache
ProxyPass /whiteboard/ http://127.0.0.1:3002/ upgrade=websocket
```

| Teil | Bedeutung |
|---|---|
| `ProxyPass` | Anfragen weiterleiten |
| `/whiteboard/` | alles unter `https://cloud.example.org/whiteboard/…` |
| `http://127.0.0.1:3002/` | … geht an diesen internen Dienst |
| `upgrade=websocket` | erlaubt den Wechsel von HTTP auf das WebSocket-Protokoll (dauerhafte, bidirektionale Verbindung) |

Für Client-Push zusätzlich:

```apache
ProxyPassReverse /push/ http://127.0.0.1:7867/
```

Antwortet der Dienst mit einer Weiterleitung (`Location: http://127.0.0.1:7867/…`), schreibt Apache
sie auf die öffentliche Adresse um. Sonst versuchte der Client, `127.0.0.1` auf seinem **eigenen** Rechner zu erreichen.

## Sicher ändern: das Muster

```bash
# 1. Sicherung – bewusst NICHT im Apache-Ordner ablegen
sudo cp /etc/apache2/sites-enabled/nextcloud-le-ssl.conf /root/nextcloud-le-ssl.conf.bak-$(date +%Y%m%d)

# 2. Zeile nach einer bestimmten Zeile einfügen
sudo sed -i --follow-symlinks '/^\s*DocumentRoot \/mnt\/raid1\/nextcloud\/app/a\    ProxyPass /whiteboard/ http://127.0.0.1:3002/ upgrade=websocket' \
  /etc/apache2/sites-enabled/nextcloud-le-ssl.conf

# 3. Kontrolle
sudo grep -n "ProxyPass" /etc/apache2/sites-enabled/nextcloud-le-ssl.conf

# 4. Syntax prüfen, nur bei Erfolg übernehmen
sudo apache2ctl configtest && sudo systemctl reload apache2
```

`sed`-Parameter im Detail:

| Teil | Bedeutung |
|---|---|
| `-i` | in-place: Datei direkt ändern |
| **`--follow-symlinks`** | Dateien in `sites-enabled` sind meist Symlinks nach `sites-available`. Ohne diese Option ersetzt `sed -i` den Symlink durch eine normale Datei, und die Ordner laufen unbemerkt auseinander. |
| `/Muster/` | Zeile per regulärem Ausdruck finden; `^\s*` = Zeilenanfang mit beliebig viel Leerraum; `\/` = maskierter Schrägstrich |
| `a\ Text` | Text als neue Zeile **danach** einfügen (append) |
| `\n` im Text | mehrere Zeilen auf einmal einfügen |

`reload` oder `restart`?

| | `reload` | `restart` |
|---|---|---|
| Bestehende Verbindungen | bleiben bestehen | werden getrennt |
| Neue Module laden | – | ✓ (sicherer Weg nach `a2enmod`) |

## Testen ohne Router und DNS

```bash
curl -s -o /dev/null -w "HTTP %{http_code}\n" \
  --resolve cloud.example.org:443:127.0.0.1 https://cloud.example.org/whiteboard/
```

| Teil | Bedeutung |
|---|---|
| `-o /dev/null` | Seiteninhalt verwerfen |
| `-w "…%{http_code}\n"` | nach der Anfrage nur den Statuscode ausgeben |
| `--resolve` | Name für diese Anfrage auf den Pi selbst auflösen |

| Code | Bedeutung |
|---|---|
| 200 | Dienst antwortet über Apache ✓ |
| 502 / 503 | Apache erreicht den Dienst nicht (läuft er? richtiger Port?) |
| 404 | `ProxyPass` greift nicht, Nextcloud selbst antwortet |
