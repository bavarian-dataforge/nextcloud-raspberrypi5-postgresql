# 10. PHP-Speicherlimit: warum `php.ini` nicht das letzte Wort hat

**Befund aus dem Protokoll:** `Allowed memory size of 134217728 bytes exhausted` und
`Memory limit: 128M`. Nextcloud empfiehlt 512 MB.

Ergebnis vorweg: **Es war nichts mehr zu tun.** Der Weg dorthin zeigt aber, wo PHP seine Einstellungen herholt.

## Schritt 1: Wie ist PHP eingebunden?

```bash
ls /etc/php/; sudo apache2ctl -M 2>/dev/null | grep -iE "php|proxy_fcgi"
```

| Teil | Bedeutung |
|---|---|
| `ls /etc/php/` | installierte PHP-Versionen (je ein Ordner mit `apache2/`, `fpm/`, `cli/`) |
| `apache2ctl -M` | geladene Apache-Module |
| `2>/dev/null` | Fehlerkanal (stderr = 2) verwerfen |

| Ausgabe | Bedeutung | zuständige `php.ini` |
|---|---|---|
| `php_module` | mod_php (PHP im Apache-Prozess) | `/etc/php/<v>/apache2/php.ini` |
| `proxy_fcgi_module` | **PHP-FPM** (eigener Dienst) | `/etc/php/<v>/fpm/php.ini` |

Hier: **PHP-FPM**, PHP 8.4.

## Schritt 2: Wo steht das Limit?

```bash
grep -n "^memory_limit" /etc/php/*/fpm/php.ini
grep -rn "memory_limit" /etc/php/*/fpm/pool.d/
systemctl list-units --type=service --no-pager | grep -i fpm
```

- `^memory_limit`: nur aktive Zeilen, denn auskommentierte beginnen mit `;`
- `*`: Platzhalter für die Version
- Bei FPM kann der **Pool** (`pool.d/www.conf`) mit `php_admin_value[memory_limit]` die `php.ini` überschreiben

```
435:memory_limit = 2048M
/etc/php/8.4/fpm/pool.d/www.conf:490:;php_admin_value[memory_limit] = 32M   ← auskommentiert
php8.4-fpm.service  loaded active running
```

2048M in der `php.ini`, aber die Fehler sagen 128M bzw. 512M. Wie passt das zusammen?

## Schritt 3: Wann traten die Fehler auf?

```bash
sudo jq -r 'select((.message | tostring) | test("memory size|Memory limit|MB of RAM"))
  | "\(.time[0:16]) | \(.method // "-") | \(.url | tostring | .[0:60]) | \(.message | tostring | .[0:60])"' \
  /mnt/raid1/nextcloud/data/nextcloud.log
systemctl show php8.4-fpm --property=ActiveEnterTimestamp
```

- `test("a|b|c")`: regulärer Ausdruck, wie `re.search()`
- `.url` = `--` bedeutet einen Kommandozeilenaufruf (Cron/occ)
- `ActiveEnterTimestamp`: seit wann FPM läuft

| Zeit | Limit | Deutung |
|---|---|---|
| 02.11. | 128M | echte Abbrüche, aber **vor** dem letzten FPM-Neustart (18.11.), also alter Zustand |
| 02.11., 08.12. | 512M | nur Hinweise auf hohen Verbrauch (288/310 MB) bei App-Installation/-Update, kein Abbruch |
| 04.11., URL `--` | – | CLI-Aufruf (`occ upgrade`) mit 420 MB, nur ein Hinweis |

## Die Erklärung: `.user.ini`

Nextcloud liefert im Programmordner eine **`.user.ini`** mit `memory_limit=512M` aus. PHP-FPM liest
solche Dateien pro Verzeichnis, und sie **überschreiben die `php.ini`**. Effektiv gilt für Nextcloud
also 512 MB, genau der empfohlene Wert.

Wichtig für die Praxis:

- Ein `php_admin_value[memory_limit]` im Pool (`pool.d/*.conf`) kann **nicht** überschrieben werden, weder durch `.user.ini` noch durch `ini_set()`.
- Fehlt er (wie hier, die Zeile ist auskommentiert), setzt sich die `.user.ini` gegen die `php.ini` durch.
- Den tatsächlich gültigen Wert zeigt Nextcloud unter *Verwaltungseinstellungen → Übersicht* bzw. im Log (`Memory limit: …`).

## Merksatz

> Bevor man eine Einstellung „korrigiert“: prüfen, **welcher Wert tatsächlich gilt** und **wann** der
> Fehler auftrat. Alte Fehler im Log sind kein aktuelles Problem.
