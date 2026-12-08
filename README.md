# nextcloud-raspberrypi5-postgresql

Self-hosted Nextcloud auf einem Raspberry Pi 5 – Dokumentation, Konfigurationsvorlagen und Betriebsnotizen.

## Setup

| Komponente | Details |
|---|---|
| Hardware | Raspberry Pi 5, 2 TB RAID1 (mdadm) unter `/mnt/raid1` |
| Betriebssystem | Debian 13 (trixie), aarch64 |
| Webserver | Apache 2.4 mit PHP, Let's-Encrypt-Zertifikat |
| Datenbank | PostgreSQL |
| Caching / Locking | APCu (lokal), Redis über Unix-Socket (Locking + verteilt) |
| Zusatzdienste (Docker) | Whiteboard-Echtzeitserver, Talk-Hochleistungs-Backend (`aio-talk`) |
| Zusatzdienste (systemd) | Client-Push (`notify_push`) |

## Inhalt

| Pfad | Beschreibung |
|---|---|
| [`docs/tutorial/`](docs/tutorial/README.md) | **Ausführliches Tutorial**: jeder Befehl mit allen Parametern erklärt, inkl. Stolpersteine |
| [`docs/2026-12-08-einrichtungswarnungen-beheben.md`](docs/2026-12-08-einrichtungswarnungen-beheben.md) | Kompakte Referenz: Einrichtungswarnungen behoben, Whiteboard, Talk-HPB und Client-Push eingerichtet |
| [`systemd/notify_push.service`](systemd/notify_push.service) | systemd-Unit für den Client-Push-Dienst |
| [`docker/whiteboard/`](docker/whiteboard/) | Compose-Datei und `.env`-Vorlage für den Whiteboard-WebSocket-Server |
| [`docker/talk-hpb/`](docker/talk-hpb/) | Compose-Datei und `.env`-Vorlage für das Talk-Hochleistungs-Backend |
| [`apache/nextcloud-le-ssl.conf.example`](apache/nextcloud-le-ssl.conf.example) | HTTPS-VirtualHost mit Reverse-Proxy und HSTS |

## Hinweise

- Domain und persönliche Pfade sind durch Platzhalter ersetzt (`cloud.example.org`).
- Geheimnisse liegen nur in `.env`-Dateien auf dem Server (`chmod 600`) und sind per `.gitignore` ausgeschlossen.
