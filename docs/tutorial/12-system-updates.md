# 12. Systemupdates auf dem Pi (Debian / Raspberry Pi OS)

Wer Ubuntu kennt, kennt das meiste schon: Ubuntu basiert auf Debian, beide verwenden `apt`.
Auf einem Server, auf dem Nextcloud mit mehreren Zusatzdiensten läuft, lohnt sich trotzdem ein
kontrolliertes Vorgehen.

## Ubuntu vs. Debian / Raspberry Pi OS

| | Ubuntu | Debian / Raspberry Pi OS |
|---|---|---|
| Paketverwaltung | `apt` | `apt`, identisch |
| Updates innerhalb der Version | `apt update && apt upgrade` | genauso |
| Neue Hauptversion | `do-release-upgrade` | gibt es nicht. Paketquellen umstellen (z. B. `trixie` → Nachfolger), eigenes Thema |
| Kernel und Firmware | über Ubuntu-Quellen | beim Pi zusätzlich über `archive.raspberrypi.com` |

## `upgrade` vs. `full-upgrade` (`dist-upgrade`)

| Befehl | Verhalten |
|---|---|
| `apt upgrade` | aktualisiert Pakete, **installiert keine neuen und entfernt keine**. Pakete mit neuen Abhängigkeiten werden zurückgehalten („kept back“). |
| `apt full-upgrade` (= `apt-get dist-upgrade`) | darf zusätzlich **Pakete installieren oder entfernen**, wenn ein Update es erfordert |

**`dist-upgrade` ist trotz des Namens kein Wechsel der Debian-Version.** Man bleibt auf derselben
Release (hier Debian 13 *trixie*). Raspberry Pi empfiehlt für Pi OS `full-upgrade`, weil Kernel-,
Firmware- und Kamera-Pakete oft neue Abhängigkeiten mitbringen.

## Schritt 1: Vorher ansehen, was kommt

```bash
sudo apt update && apt list --upgradable 2>/dev/null | grep -iE "linux-image|raspi|firmware|php|postgres|apache|docker|containerd|redis"
```

| Teil | Bedeutung |
|---|---|
| `apt update` | Paketlisten aller Quellen laden (Debian, Raspberry Pi, Docker). **Installiert nichts.** |
| `apt list --upgradable` | Pakete mit neuerer Version, inkl. alter/neuer Versionsnummer |
| `2>/dev/null` | Warnung „apt does not have a stable CLI interface“ unterdrücken |
| `grep -iE "…"` | nur die serverrelevanten Pakete herausfiltern |

Was die Treffer bedeuten:

| Paket enthält | Auswirkung |
|---|---|
| `linux-image`, `raspi`, `firmware` | **Neustart nötig** |
| `php` | PHP-FPM wird neu gestartet, Nextcloud kurz nicht erreichbar |
| `postgres` | Wartungsupdate innerhalb der Hauptversion, DB-Neustart |
| `apache`, `redis` | kurzer Neustart |
| `docker`, `containerd` | Docker-Neustart. Container mit `restart: unless-stopped` kommen selbst wieder. |

## Schritt 2: Update mit Kontrolle

```bash
sudo apt update && sudo apt full-upgrade
```

**Bewusst ohne `-y`**: `apt` zeigt erst eine Zusammenfassung und fragt `[Y/n]`.

```
Summary:
  Upgrading: 18, Installing: 1, Removing: 0, Not Upgrading: 0
```

- `Removing: 0` → mit `Y` bestätigen.
- `Removing` > 0 → **`n`** und die Liste ansehen. Bei PHP-, PostgreSQL- oder Apache-Paketen genau prüfen.

Bei der Einrichtung hielt `upgrade` z. B. Kamera- und Audio-Pakete zurück (`libcamera…`, `rpicam-apps…`,
`pipewire…`), weil `libcamera0.8` als **neues** Paket dazukam. Für Nextcloud irrelevant, `full-upgrade` holt sie nach.

### Während des Updates

1. **Nicht abbrechen.** Ein abgebrochenes `apt` hinterlässt halb installierte Pakete.
2. **Rückfrage zu einer Konfigurationsdatei:**
   ```
   Configuration file '/etc/php/8.4/fpm/php.ini'
    ==> Modified (by you or by a script) since installation.
    ==> Package distributor has shipped an updated version.
      Y or I  : install the package maintainer's version
      N or O  : keep your currently-installed version
   ```
   → **`N`** (eigene Version behalten). Mit `Y` wären angepasste Einstellungen für Nextcloud weg.
3. **„Daemons using outdated libraries“** (needrestart): Vorauswahl mit Enter bestätigen.

### Meldungen, die harmlos sind

```
NOTICE: Not enabling PHP 8.4 FPM by default.
NOTICE: To enable PHP 8.4 FPM in Apache2 do:
NOTICE: a2enmod proxy_fcgi setenvif
NOTICE: a2enconf php8.4-fpm
```

Erscheint bei jedem Update von `php8.4-fpm`, wenn Apache installiert ist. Bedeutet nur, dass das Paket
FPM nicht **selbst** in Apache aktiviert. Ist es bereits eingerichtet (`apache2ctl -M` zeigt
`proxy_fcgi_module`), ist nichts zu tun.

## Schritt 3: Neustart nötig?

```bash
cat /var/run/reboot-required 2>/dev/null || echo "Kein Neustart nötig"
```

| Teil | Bedeutung |
|---|---|
| `/var/run/reboot-required` | legt Debian an, wenn z. B. ein neuer Kernel installiert wurde |
| `2>/dev/null` | Fehlermeldung unterdrücken, falls die Datei fehlt |
| `\|\|` | Gegenstück zu `&&`: zweiter Befehl läuft **nur, wenn der erste fehlschlägt** |

Hinweise in der Update-Ausgabe auf einen nötigen Neustart:

```
Setting up linux-image-rpi-2712 (…)
update-initramfs: Generating /boot/initrd.img-…-rpi-2712
```

```bash
sudo reboot
```

Die SSH-Verbindung bricht ab (`Connection reset by peer`), das ist normal. Nach 1–2 Minuten wieder verbinden.

## Schritt 4: Nach dem Neustart alles prüfen

```bash
uname -r; systemctl is-active apache2 php8.4-fpm postgresql redis-server docker notify_push; \
  sudo docker ps --format "table {{.Names}}\t{{.Status}}"
```

| Teil | Bedeutung |
|---|---|
| `uname -r` | laufende Kernel-Version (`-r` = kernel release). Muss der neu installierten entsprechen. |
| `systemctl is-active a b c …` | pro Dienst eine Zeile: `active`, `inactive` oder `failed`, in derselben Reihenfolge |
| `docker ps` | laufende Container |
| `--format "table {{.Names}}\t{{.Status}}"` | nur Name und Status. `{{…}}` sind Go-Template-Platzhalter, `\t` ist ein Tab. |

Soll-Ergebnis:

```
6.18.65+rpt-rpi-2712
active
active
active
active
active
active
NAMES                  STATUS
nextcloud-talk-hpb     Up About a minute (healthy)
nextcloud-whiteboard   Up About a minute (healthy)
```

Fehlt die Docker-Tabelle komplett, wartet meist `sudo` auf das Passwort. Nach einem Neustart muss
es neu eingegeben werden, und die Abfrage geht in der Ausgabe leicht unter.

## Nextcloud selbst wird nicht über `apt` aktualisiert

`apt` aktualisiert nur das Betriebssystem. Nextcloud und seine Apps separat:

```bash
# Weboberfläche: Verwaltungseinstellungen → Übersicht bzw. Apps
# oder Kommandozeile:
sudo -u www-data php /mnt/raid1/nextcloud/app/occ app:update --all
```

Wurde dabei `notify_push` aktualisiert:

```bash
sudo systemctl restart notify_push
```

## Gute Gewohnheiten

- **Nicht dauerhaft als root arbeiten.** Wer sich für das Update mit `sudo -i` als root anmeldet
  (Prompt `root@…#`), sollte danach mit `exit` zurück zum normalen Benutzer. Als root wirkt jeder
  Tippfehler sofort, ohne die Schutzschicht von `sudo`.
- **Vor großen Updates ein Backup.** Hier landen Proxmox- und Home-Assistant-Backups auf dem Pi.
  Für Nextcloud selbst gehören Datenbank-Dump, `config.php` und Datenverzeichnis dazu.
- **Desktop auf dem Server?** Pakete wie `vlc`, `rpd-wayland-core`, `pipewire` zeigen, dass Raspberry Pi OS
  **mit Desktop** installiert ist. Für einen reinen Server ist das unnötig (Speicher, Updatezeit,
  Angriffsfläche). Ob man ihn entfernt, ist ein eigenes Thema und nichts für nebenbei.
