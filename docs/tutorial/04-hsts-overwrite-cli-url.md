# 4. HSTS-Warnung trotz gesetztem Header

**Warnung:** *„Der `Strict-Transport-Security`-HTTP-Header ist nicht gesetzt (er sollte mindestens `15552000` Sekunden betragen).“*

## Was ist HSTS?

HTTP Strict Transport Security weist den Browser an: *„Rufe diese Domain für die nächsten N Sekunden
nur noch über HTTPS auf.“* 15552000 Sekunden sind 180 Tage. Das schützt gegen Angriffe, bei denen
jemand die erste unverschlüsselte Anfrage abfängt.

> **Achtung:** Ist HSTS einmal ausgeliefert, verweigern Browser für diese Zeit jede HTTP-Verbindung.
> Nur aktivieren, wenn die Seite dauerhaft per HTTPS erreichbar bleibt.

## Ist-Zustand

Die Zeile stand bereits im HTTPS-VirtualHost (`/etc/apache2/sites-enabled/nextcloud-le-ssl.conf`):

```apache
Header always set Strict-Transport-Security "max-age=15552000"
```

Prüfung, ob Apache den Header wirklich ausliefert:

```bash
curl -sI --resolve cloud.example.org:443:127.0.0.1 https://cloud.example.org/ | grep -i strict-transport
```

| Teil | Bedeutung |
|---|---|
| `-s` | still, keine Fortschrittsanzeige |
| `-I` | nur die HTTP-Header anfordern (HEAD) |
| `--resolve name:443:127.0.0.1` | für **diese eine** Anfrage den Namen direkt auf den Pi auflösen, ohne DNS und Router. Das Zertifikat passt trotzdem, weil der Name gleich bleibt. |
| `grep -i` | Zeile suchen, Groß-/Kleinschreibung egal |

Nach einem Apache-Neustart wurde der Header ausgeliefert. Offenbar war die Zeile früher ergänzt,
Apache danach aber nie neu geladen worden. **Die Warnung blieb trotzdem.**

## Ursache: Wie Nextcloud sich selbst prüft

Die Prüfung läuft **nicht** im Browser, sondern **serverseitig**: Nextcloud ruft sich selbst auf.
Welche Adresse es dafür nimmt, bestimmt vor allem `overwrite.cli.url`:

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ config:system:get overwrite.cli.url
# http://localhost
sudo -u www-data php /mnt/raid1/nextcloud/app/occ config:system:get trusted_domains
```

`http://localhost` stammt noch aus der Erstinstallation. Die Selbstprüfung landete deshalb beim
**Port-80-VirtualHost**, der zu Recht keinen HSTS-Header setzt (HSTS über HTTP ist wirkungslos).

## Lösung

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ config:system:set overwrite.cli.url --value="https://cloud.example.org"
```

- `config:system:set`: schreibt in `config.php`, wirkt sofort, ohne Neustart
- Wert mit `https://` und **ohne** abschließenden Schrägstrich

**Nebeneffekt (ein guter):** `overwrite.cli.url` wird auch für Links in **E-Mails und
Benachrichtigungen** verwendet. Mit `localhost` hätten Freigabe-Links bei anderen ins Leere geführt.

## Merksatz

> Wenn eine Prüfung „falsch“ meldet, obwohl der eigene Test stimmt: Herausfinden, **von wo und über
> welche Adresse** die Prüfung läuft.
