# 0. Grundlagen: Werkzeuge, die im ganzen Tutorial vorkommen

## `occ` – die Kommandozeile von Nextcloud

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ <befehl>
```

| Teil | Bedeutung |
|---|---|
| `sudo` | Befehl mit erhöhten Rechten ausführen |
| `-u www-data` | … aber **als Benutzer `www-data`**, nicht als root. Unter diesem Benutzer läuft der Webserver, ihm gehören die Nextcloud-Dateien. Als root gestartet würde `occ` Dateien mit falschem Besitzer anlegen, deshalb verweigert Nextcloud das. |
| `php` | Der PHP-Interpreter, denn `occ` ist ein PHP-Skript |
| `…/occ` | Pfad zum Werkzeug im Installationsverzeichnis („ownCloud Console“) |
| `<befehl>` | z. B. `db:add-missing-indices`, `config:system:get`, `app:list` |

Wichtige Unterbefehle aus diesem Tutorial:

| Befehl | Zweck |
|---|---|
| `config:system:get <key>` | Wert aus `config.php` lesen |
| `config:system:set <key> --value=…` | Wert in `config.php` schreiben |
| `config:system:set <liste> <index> --value=…` | Element einer Liste setzen (z. B. `trusted_proxies 0`) |
| `config:list system` | ganze `config.php` als JSON, **Geheimnisse automatisch ausgeblendet** |
| `config:app:get <app> <key>` / `config:app:set …` | App-Einstellungen lesen/schreiben |
| `app:list`, `app:install <app>` | Apps auflisten/installieren |
| `log:file` | Pfad und Einstellungen der Logdatei |

## Befehle verketten: `;`, `&&`, `|`

| Operator | Bedeutung | Python-Vergleich |
|---|---|---|
| `a ; b` | `b` läuft **immer** nach `a` | zwei Zeilen untereinander |
| `a && b` | `b` läuft **nur, wenn `a` erfolgreich** war (Exit-Code 0) | `if a(): b()` |
| `a \| b` | Ausgabe von `a` wird Eingabe von `b` | `b(a())` |

`&&` ist ein Sicherheitsnetz: `apache2ctl configtest && systemctl reload apache2` lädt Apache nur
neu, wenn die Konfiguration fehlerfrei ist.

## Dateien als root schreiben: warum `sudo echo … > datei` nicht funktioniert

```bash
sudo echo "text" > /etc/datei     # FALSCH: Permission denied
```

Die Umleitung `>` führt **deine** Shell aus, nicht `sudo`. `echo` läuft zwar als root, aber
das Schreiben in die Datei macht dein normaler Benutzer. Zwei Lösungen:

```bash
echo "text" | sudo tee /etc/datei > /dev/null   # tee schreibt mit Root-Rechten
echo "text" | sudo tee -a /etc/datei            # -a = anhängen statt überschreiben!
sudo sh -c 'echo "text" > /etc/datei'           # ganze Shell als root
```

- `tee` liest von der Standardeingabe und schreibt in eine Datei **und** auf den Bildschirm.
- `> /dev/null` verwirft die Bildschirmausgabe.
- **`-a` (append) ist bei Dateien wie `/etc/hosts` lebenswichtig.** Ohne `-a` wird die Datei überschrieben.

## Here-Documents: mehrzeiliger Text im Terminal

```bash
sudo tee /pfad/datei > /dev/null <<'EOF'
Zeile 1
Zeile 2 mit ${VARIABLE}
EOF
```

Alles zwischen `<<'EOF'` und der Zeile `EOF` wird als Eingabe übergeben, wie ein `"""…"""`-String in Python.

| Schreibweise | Was die Shell mit `$…` macht | Wann verwenden |
|---|---|---|
| `<<EOF` | **ersetzt** Variablen und `$(befehl)` | Wenn Werte beim Schreiben eingesetzt werden sollen |
| `<<'EOF'` | lässt alles **wörtlich** stehen | Compose-Dateien mit `${PLATZHALTER}`, die erst Docker ersetzt |

**Stolperstein:** Die abschließende Zeile muss **exakt** `EOF` lauten, ohne Leerzeichen davor oder dahinter.
Sonst wartet die Shell mit einem `>`-Prompt weiter auf Eingabe. Abbrechen mit **Strg + C**.

## Befehlsersetzung `$( … )`

```bash
SECRET=$(sudo grep '^JWT_SECRET_KEY=' /opt/whiteboard/.env | cut -d= -f2)
```

`$( … )` führt den Befehl aus und setzt seine Ausgabe ein, so wie `subprocess.check_output()` in Python.
`cut -d= -f2` teilt am `=` und nimmt das zweite Feld (`line.split("=")[1]`).
Danach mit `unset SECRET` die Variable wieder löschen.

## Geheimnisse erzeugen

```bash
openssl rand -hex 32
```

32 kryptografisch sichere Zufallsbytes als 64 Hex-Zeichen, entspricht `secrets.token_hex(32)` in Python.

## Absolute und relative Pfade

Ein Pfad, der mit `/` beginnt (`/opt/talk-hpb/.env`), gilt **unabhängig vom aktuellen Ordner**.
Nur Docker Compose verlangt, dass man im Projektordner steht (`cd /opt/talk-hpb`), weil es
`compose.yaml` und `.env` dort automatisch sucht.
