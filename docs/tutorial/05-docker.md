# 5. Docker auf dem Raspberry Pi installieren

Whiteboard-Server und Talk-Backend laufen am einfachsten als Container. Docker wird aus dem
**offiziellen Docker-Repository** installiert, nicht als `docker.io` aus den Debian-Quellen:
aktuellere Versionen, und das Compose-Plugin ist dabei.

## Schritt 1: Prüfen, ob Docker schon da ist

```bash
docker --version && docker compose version
# -bash: docker: command not found
```

## Schritt 2: System und Architektur bestimmen

```bash
grep -E "^(PRETTY_NAME|VERSION_CODENAME)=" /etc/os-release; uname -m
```

| Teil | Bedeutung |
|---|---|
| `/etc/os-release` | Textdatei mit Name, Version und Codename des Systems |
| `grep -E "^(A\|B)="` | nur Zeilen, die mit `A=` oder `B=` **beginnen** (`^`) |
| `uname -m` | Prozessorarchitektur: `aarch64` = 64-Bit-ARM |

```
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
VERSION_CODENAME=trixie
aarch64
```

## Schritt 3: Signaturschlüssel ablegen

`apt` installiert nur Pakete, deren Signatur es prüfen kann. Dafür braucht es den öffentlichen Schlüssel von Docker.

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

| Befehl / Parameter | Bedeutung |
|---|---|
| `ca-certificates` | Stammzertifikate, damit `curl` HTTPS prüfen kann |
| `install -m 0755 -d <ordner>` | Ordner anlegen und Rechte setzen in einem Schritt. `-d` = directory, `-m 0755` = rwx für root, r-x für alle |
| `curl -f` | bei HTTP-Fehler abbrechen, statt die Fehlerseite als Schlüssel zu speichern |
| `curl -s` / `-S` | still, aber Fehler trotzdem anzeigen |
| `curl -L` | Weiterleitungen folgen |
| `-o <datei>` | in Datei speichern. `.asc` = Schlüssel im Textformat |
| `chmod a+r` | Leserecht für alle (`a` = all), damit `apt` lesen kann |

Kontrolle:

```bash
ls -l /etc/apt/keyrings/docker.asc && head -1 /etc/apt/keyrings/docker.asc
# -rw-r--r-- 1 root root 3817 … docker.asc
# -----BEGIN PGP PUBLIC KEY BLOCK-----
```

Die erste Zeile beweist, dass ein echter Schlüssel heruntergeladen wurde und keine HTML-Fehlerseite.

## Schritt 4: Paketquelle im deb822-Format eintragen

```bash
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
```

Hier steht `<<EOF` **ohne** Anführungszeichen, weil die Shell `$( … )` beim Schreiben ausführen soll.

| Feld | Bedeutung |
|---|---|
| `Types: deb` | fertige Binärpakete |
| `Suites: $(…)` | `.` lädt `/etc/os-release`, `echo` gibt den Codename aus → `trixie` |
| `Components: stable` | nur stabile Versionen |
| `Architectures: $(dpkg --print-architecture)` | → `arm64` (Schreibweise, die `apt` erwartet) |
| `Signed-By:` | Pakete dieser Quelle **nur** mit diesem Schlüssel akzeptieren |

`.sources` (deb822) ist unter Debian 13 das Standardformat. In der Ausgabe von `apt update` muss
`https://download.docker.com/linux/debian trixie InRelease` erscheinen und **kein** `NO_PUBKEY`.

## Schritt 5: Installieren und testen

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run --rm hello-world && sudo docker compose version
```

| Paket | Aufgabe |
|---|---|
| `docker-ce` | Docker Engine (Dienst `dockerd`) |
| `docker-ce-cli` | Kommandozeile `docker` |
| `containerd.io` | Container-Laufzeit unterhalb von Docker |
| `docker-buildx-plugin` | erweitertes Image-Bauen |
| `docker-compose-plugin` | Befehl `docker compose` |

| Test-Parameter | Bedeutung |
|---|---|
| `run` | Image holen, Container erstellen, starten |
| `--rm` | Container nach dem Beenden automatisch löschen |
| `hello-world` | Mini-Image, beweist: Download, Start, Ausgabe funktionieren |

Die Meldungen `Created symlink … docker.service` beim Installieren zeigen, dass systemd Docker beim Booten startet.

## Entscheidung: kein Mitglied der Gruppe `docker`

Häufig wird `usermod -aG docker $USER` empfohlen, um sich `sudo` zu sparen. Wer in der Gruppe
`docker` ist, hat aber **faktisch Root-Rechte ohne Passwort**. Auf einem Server, der aus dem Internet
erreichbar ist, wird Docker deshalb bewusst mit `sudo` bedient.
