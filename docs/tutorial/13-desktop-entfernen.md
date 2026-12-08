# 13. Desktop vom Server-Pi entfernen

Beim Systemupdate fielen Pakete wie `vlc`, `pipewire`, `rpd-wayland-core` und Kamera-Tools auf:
Auf dem Pi läuft **Raspberry Pi OS mit Desktop**. Für einen Server, der im Keller steht, ist das unnötig.

## Lohnt sich das überhaupt?

`top` zeigte vorher: Load 0.03, **922 MB RAM belegt von 8 GB**, Swap ungenutzt. Ehrliche Einordnung:

| Aspekt | Nutzen |
|---|---|
| CPU | praktisch keiner. Ein Desktop ohne Benutzer rechnet nicht. |
| RAM | nur, **wenn der Desktop tatsächlich startet**, dann einige hundert MB |
| Updates | spürbar: weniger Pakete, kürzere Updates, weniger Rückfragen |
| Angriffsfläche | jedes installierte Programm kann Lücken haben |
| Speicherplatz | einige GB auf der Systempartition |
| Risiko | gering, **wenn** man die Löschliste vorher prüft |

Daraus ergeben sich drei Optionen:

| Option | Aufwand | Umkehrbar |
|---|---|---|
| A: so lassen | – | – |
| **B: nur grafischen Start abschalten** | 1 Befehl | jederzeit mit 1 Befehl |
| **C: Desktop-Pakete entfernen** | mehrere geprüfte Schritte | Neuinstallation nötig |

Hier wurde erst B und dann C gemacht.

## Schritt 1: Bestandsaufnahme

```bash
systemctl get-default; who; dpkg -l 'rpd-*' 'raspberrypi-ui-mods' 'lightdm' 'labwc' 'wayfire' \
  'xserver-xorg-core' 'pipewire' 'vlc' 2>/dev/null | grep '^ii' | awk '{print $2}'
```

| Teil | Bedeutung |
|---|---|
| `systemctl get-default` | Start-Ziel: `graphical.target` (mit Desktop) oder `multi-user.target` (Server) |
| `who` | angemeldete Sitzungen. `pts/…` + IP = SSH, `seat0`/`tty1` = direkt am Gerät |
| `dpkg -l '<muster>'` | Pakete auflisten. Anführungszeichen, damit die Shell `*` nicht selbst auflöst |
| `grep '^ii'` | nur **installierte** Pakete (Statuskürzel `ii`) |
| `awk '{print $2}'` | nur die zweite Spalte = Paketname |

Ergebnis:

```
graphical.target
florian  sshd pts/0   … (192.168.x.x)
florian  seat0        …
florian  tty1         …
labwc  lightdm  pipewire  rpd-applications  rpd-developer  rpd-graphics  rpd-wayland-core
rpd-x-core  …  vlc  xserver-xorg-core
```

**Befund:** Der Pi startet grafisch, und direkt nach dem Booten meldet sich `florian` **automatisch**
an (`seat0`, `tty1`), ohne dass jemand davorsitzt. Wer Bildschirm und Tastatur anschließt, hat
eine angemeldete Sitzung mit `sudo`-Rechten vor sich.

## Schritt 2 (Option B): Grafischen Start und Auto-Login abschalten

```bash
sudo raspi-config nonint do_boot_behaviour B1 && systemctl get-default
# multi-user.target
```

| Teil | Bedeutung |
|---|---|
| `raspi-config` | Einstellungswerkzeug von Raspberry Pi OS (sonst als blaues Textmenü) |
| `nonint` | „non-interactive“: eine Funktion direkt aufrufen statt Menü |
| `do_boot_behaviour` | Startmodus |
| **`B1`** | **Konsole, Anmeldung mit Passwort** → Server |
| `B2` | Konsole, Auto-Login |
| `B3` | Desktop, Anmeldung mit Passwort |
| `B4` | Desktop, Auto-Login (vorheriger Zustand) |

Vorteil gegenüber `systemctl set-default multi-user.target`: `raspi-config` stellt Start-Ziel **und**
Auto-Login (LightDM und Konsole) zusammen um. Rückgängig: `sudo raspi-config nonint do_boot_behaviour B4`.

Nach `sudo reboot`:

```bash
who; systemctl is-active lightdm; free -h
```

| Teil | Bedeutung |
|---|---|
| `systemctl is-active lightdm` | Login-Manager → `inactive` |
| `free -h` | Speicherbelegung, `-h` = lesbar (MiB/GiB) |

```
florian  sshd pts/0   …            ← nur noch SSH
inactive
Mem:  7.9Gi total   796Mi used   …  7.1Gi available
```

RAM ca. 125 MB weniger. Danach wie in [Kapitel 12](12-system-updates.md) alle Dienste und Container prüfen.

## Schritt 3 (Option C): Entfernen simulieren

```bash
sudo apt-get purge --autoremove -s 'rpd-*' lightdm labwc xserver-xorg-core vlc pipewire \
  > /tmp/desktop-removal.txt 2>&1
grep -cE '^(Purg|Remv)' /tmp/desktop-removal.txt
```

| Teil | Bedeutung |
|---|---|
| `apt-get` statt `apt` | gleiche Funktion, aber **stabiles Ausgabeformat** für die Auswertung mit `grep` (keine Warnung „no stable CLI interface“) |
| `purge` | Pakete **inkl. Konfigurationsdateien** entfernen (`remove` behielte sie) |
| `--autoremove` | zusätzlich alles entfernen, was **nur** als Abhängigkeit kam und nicht mehr gebraucht wird. Das ist der Großteil, und hier liegt das Risiko. |
| `-s` | **simulieren**: nichts wird verändert |
| `'rpd-*'` | alle Desktop-Metapakete |
| `> datei 2>&1` | normale Ausgabe **und** Fehler (Kanal 2 → Kanal 1) in die Datei |
| `grep -cE '^(Purg\|Remv)'` | Zeilen zählen, die mit `Purg` oder `Remv` beginnen |

> **Stolperstein:** In der Simulation beginnen Entfernungen bei `remove` mit **`Remv`**, bei `purge`
> aber mit **`Purg`**. Wer nur nach `Remv` sucht, zählt bei `purge` **0** und glaubt, es passiere nichts.

Ergebnis: **607 Pakete.**

## Schritt 4: Die Löschliste dreifach prüfen

### Prüfung 1: Serverdienste

```bash
grep -E '^(Purg|Remv)' /tmp/desktop-removal.txt | awk '{print $2}' \
  | grep -iE "php|apache|postgres|redis|docker|containerd|openssh|curl|jq|cron|sudo"
```

**`awk '{print $2}'` ist wichtig:** Jede Zeile enthält in eckigen Klammern auch die abhängigen Pakete.
Ohne `awk` gibt es Fehltreffer (z. B. `libssh-4` wegen „ssh“, `sudopwd` wegen „sudo“). Beides sind
Desktop-Komponenten. Der SSH-Server und `sudo` selbst sind nicht betroffen.

### Prüfung 2: Lebenswichtiges

```bash
grep -E '^(Purg|Remv)' /tmp/desktop-removal.txt | awk '{print $2}' \
  | grep -iE "network|netplan|dhcp|wpa|mdadm|nfs|rpcbind|rsync|git$|^nano|^vim|systemd|udev|dbus|polkit|openssh|avahi|raspi-config|raspberrypi-sys|firmware|linux-image|kernel|e2fs|parted|iptables|nftables|ca-cert|locales|tzdata|bluez"
```

Worauf es ankommt:

| Paket | Folge, wenn entfernt |
|---|---|
| **NetworkManager** | Pi nach dem nächsten Neustart **nicht mehr erreichbar**, auch nicht per SSH |
| **mdadm** | RAID mit den Nextcloud-Daten nicht mehr verwaltet |
| **nfs-kernel-server** | Backups von Proxmox/Home Assistant brechen ab |
| `openssh-server`, `systemd`, `udev`, `dbus`, Kernel, Firmware | System nicht mehr bedienbar |

Treffer waren nur Desktop-Bibliotheken: `brightness-udev`, `libdbus-glib…`, `libqt…network…`,
`lxpolkit`, `mate-polkit…`, `python3-pyudev`. **NetworkManager, mdadm, NFS, SSH, systemd, dbus, Kernel: nicht dabei.**

### Prüfung 3: Python-Pakete und eigene Projekte

```bash
grep -E '^(Purg|Remv)' /tmp/desktop-removal.txt | awk '{print $2}' | grep '^python3-' | tr '\n' ' '; echo
systemctl list-units --type=service --no-pager | grep -iE "mqtt|monitor"
```

| Teil | Bedeutung |
|---|---|
| `tr '\n' ' '` | „translate“: Zeilenumbrüche durch Leerzeichen ersetzen → alles in einer Zeile |
| `systemctl list-units …` | laufen eigene Python-Dienste, die System-Pakete brauchen? |

Kein eigener Python-Dienst lief (`mdmonitor`, `rpc-statd`, `smartmontools` sind Systemdienste und
werden nicht entfernt). In der Liste standen aber Werkzeuge, die man als Python-Entwickler behalten will.

## Schritt 5: Wichtige Pakete schützen

```bash
sudo apt-mark manual python3-pip python3-dev python3-setuptools python3-wheel python3-psutil
```

`apt` merkt sich pro Paket, ob es **manuell** (bewusst) oder **automatisch** (als Abhängigkeit)
installiert wurde. `autoremove` entfernt **nur automatische** Pakete, die niemand mehr braucht.
`apt-mark manual` nimmt Pakete aus dieser Aufräumaktion heraus (Gegenstück: `apt-mark auto`).

| Paket | Warum behalten |
|---|---|
| `python3-pip` | Pakete installieren, auch in `venv`s |
| `python3-dev` | Header zum Kompilieren von C-Erweiterungen (z. B. `psycopg`) |
| `python3-setuptools`, `python3-wheel` | Grundwerkzeuge zum Bauen/Installieren |
| `python3-psutil` | CPU-/RAM-/Temperaturwerte, z. B. für einen MQTT-Systemmonitor |

Alles andere (`numpy`, `pygame`, `pyqt5` …) lässt sich bei Bedarf in einer `venv` installieren.

Simulation wiederholen und kontrollieren, dass die fünf nicht mehr in der Liste stehen:

```bash
sudo apt-get purge --autoremove -s 'rpd-*' lightdm labwc xserver-xorg-core vlc pipewire > /tmp/desktop-removal.txt 2>&1
grep -cE '^(Purg|Remv)' /tmp/desktop-removal.txt                                   # 583
grep -E '^(Purg|Remv)' /tmp/desktop-removal.txt | awk '{print $2}' \
  | grep -E "^python3-(pip|dev|setuptools|wheel|psutil)$"                         # keine Ausgabe
```

`^…$` sorgt dafür, dass der **ganze** Name passen muss (sonst träfe `python3-numpy-dev`).

## Schritt 6: Wirklich entfernen

```bash
sudo apt-get purge --autoremove 'rpd-*' lightdm labwc xserver-xorg-core vlc pipewire
```

Ohne `-s` und **ohne `-y`**. Vor `Y` die Zusammenfassung prüfen:

```
0 upgraded, 0 newly installed, 583 to remove and 0 not upgraded.
```

- **„0 newly installed“** und dieselbe Zahl wie in der Simulation → `Y`
- deutliche Abweichung → `n` und neu prüfen

Laufende Dienste (Nextcloud, Datenbank, Docker) arbeiten währenddessen normal weiter.

## Schritt 7: Aufräumen und Kontrolle

```bash
sudo apt-get clean
df -h /
sudo reboot
```

| Befehl | Bedeutung |
|---|---|
| `apt-get clean` | heruntergeladene Paketdateien aus `/var/cache/apt/archives` löschen |
| `df -h /` | „disk free“ für die Systempartition, `-h` = lesbar |

Nach dem Neustart wie in [Kapitel 12](12-system-updates.md):

```bash
uname -r; systemctl is-active apache2 php8.4-fpm postgresql redis-server docker notify_push NetworkManager mdmonitor ssh
sudo docker ps --format "table {{.Names}}\t{{.Status}}"
```

`NetworkManager`, `mdmonitor` und `ssh` sind hier bewusst mitgeprüft, als Beweis, dass Netzwerk,
RAID-Überwachung und SSH das Entfernen überstanden haben.

## Merksatz

> Bei `autoremove` mit hunderten Paketen nie blind bestätigen: **simulieren → nach Kategorien prüfen
> → Wichtiges mit `apt-mark manual` schützen → erneut simulieren → erst dann ausführen.**
