# Tutorial: Nextcloud-Einrichtungswarnungen verstehen und beheben

Ein Praxis-Tutorial auf Basis einer echten Sitzung an einer Nextcloud auf dem Raspberry Pi 5.
Jeder Befehl wird mit allen Parametern erklärt, und die Fehler und Umwege, die dabei passiert sind,
sind bewusst enthalten, weil man daraus am meisten lernt.

## Für wen?

Für alle, die eine selbst gehostete Nextcloud betreiben, sicher im Terminal sind und verstehen wollen,
**warum** ein Befehl funktioniert, nicht nur **dass** er funktioniert.

## Ausgangssystem

| Komponente | Version / Details |
|---|---|
| Hardware | Raspberry Pi 5, RAID1 unter `/mnt/raid1` |
| Betriebssystem | Debian 13 (trixie), aarch64 |
| Nextcloud | 35, installiert unter `/mnt/raid1/nextcloud/app` |
| Webserver | Apache 2.4.69 mit PHP 8.4 über PHP-FPM (`proxy_fcgi`) |
| Datenbank | PostgreSQL |
| Cache / Locking | APCu (lokal), Redis über Unix-Socket |
| Zertifikat | Let's Encrypt (Certbot) |
| Router | FRITZ!Box |

In allen Beispielen steht `cloud.example.org` für die eigene Domain und `203.0.113.10` für die
öffentliche IP-Adresse. Beides muss durch die eigenen Werte ersetzt werden.

## Kapitel

| Nr. | Kapitel | Worum es geht |
|---|---|---|
| 0 | [Grundlagen](00-grundlagen.md) | `occ`, `sudo -u www-data`, Here-Documents, `tee`, Pipes, `&&` und `;` |
| 1 | [Protokoll analysieren mit jq](01-log-analyse-jq.md) | 579 Fehler auf ihre Ursache zurückführen |
| 2 | [Hängende Dateisperren](02-dateisperren.md) | Warum `Sabre\DAV\Exception\Locked` und wie man es löst |
| 3 | [Fehlende Indizes](03-indizes.md) | Der schnellste Fix des Tages |
| 4 | [HSTS trotz gesetztem Header](04-hsts-overwrite-cli-url.md) | Wie Nextcloud sich selbst prüft |
| 5 | [Docker installieren](05-docker.md) | Offizielles Repository, Signaturen, deb822 |
| 6 | [Apache als Reverse Proxy](06-reverse-proxy.md) | `ProxyPass`, WebSockets, Loopback-Bindung |
| 7 | [Whiteboard in Echtzeit](07-whiteboard.md) | WebSocket-Server per Docker Compose |
| 8 | [Talk-Hochleistungs-Backend](08-talk-hpb.md) | Signaling, Janus, TURN, Portfreigaben |
| 9 | [Client-Push](09-client-push.md) | systemd-Dienst, trusted proxies, `/etc/hosts` |
| 10 | [PHP-Speicherlimit](10-php-speicherlimit.md) | Warum `php.ini` nicht das letzte Wort hat |
| 11 | [Stolpersteine](11-stolpersteine.md) | Alles, was schiefging, und was man daraus lernt |
| 12 | [Systemupdates](12-system-updates.md) | `upgrade` vs. `full-upgrade`, Neustart, Kontrolle aller Dienste |
| 13 | [Desktop entfernen](13-desktop-entfernen.md) | Auto-Login abschalten, 583 Pakete sicher entfernen mit dreifacher Prüfung |

## Vorgehensweise

Das wichtigste Prinzip zieht sich durch alle Kapitel: **erst messen, dann ändern.**
Fast jede Änderung wird hier so durchgeführt:

1. Ist-Zustand anzeigen (nur lesende Befehle)
2. Sicherung anlegen
3. Ändern
4. Syntax prüfen (`configtest`, `compose config`)
5. Übernehmen (`reload` / `restart`)
6. Ergebnis prüfen (`curl`, `status`, Logs)
