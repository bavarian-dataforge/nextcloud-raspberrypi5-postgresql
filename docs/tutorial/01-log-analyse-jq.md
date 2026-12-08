# 1. Protokoll analysieren mit jq

**Warnung:** *„579 Fehler in den Protokollen seit 1. Dezember“*

Eine Zahl allein sagt nichts. Die Frage ist: **Wie viele verschiedene Ursachen stecken dahinter?**
Meistens sind es zwei oder drei, die sich tausendfach wiederholen.

## Schritt 1: Logdatei finden

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ log:file
```

```
Log backend file: enabled
Log file: /mnt/raid1/nextcloud/data/nextcloud.log
Rotate at: 100 MB
```

- `Log backend file: enabled`: Es wird in eine Datei geloggt (nicht nur syslog).
- `Rotate at: 100 MB`: Ab dieser Größe beginnt Nextcloud eine neue Datei.

## Schritt 2: jq installieren

Das Nextcloud-Log ist **JSON Lines**: ein vollständiges JSON-Objekt pro Zeile. Dafür ist `jq` das Werkzeug.

```bash
sudo apt update && sudo apt install -y jq
```

- `apt update`: Paketlisten aktualisieren (installiert nichts)
- `&&`: Installation nur bei erfolgreichem Update
- `-y`: Rückfrage automatisch bestätigen

## Schritt 3: Fehler nach Häufigkeit gruppieren

```bash
sudo jq -r 'select(.level >= 3) | "\(.app) | \(.message | tostring | .[0:120])"' \
  /mnt/raid1/nextcloud/data/nextcloud.log | sort | uniq -c | sort -rn | head -20
```

| Teil | Bedeutung |
|---|---|
| `sudo` | Die Logdatei gehört `www-data`; zum Lesen reicht root, kein `-u` nötig |
| `-r` | „raw output“: Text ohne Anführungszeichen |
| `select(.level >= 3)` | nur Fehler. Stufen: 0 Debug, 1 Info, 2 Warnung, **3 Fehler**, 4 Fatal |
| `"\(.app) \| \(…)"` | String-Interpolation, wie ein f-String in Python |
| `.message \| tostring \| .[0:120]` | Meldung sicher in Text umwandeln, auf 120 Zeichen kürzen (Slicing wie in Python). Kürzen fasst Varianten mit unterschiedlichem Ende zusammen. |
| `sort` | alphabetisch sortieren, Voraussetzung für `uniq` |
| `uniq -c` | aufeinanderfolgende gleiche Zeilen zusammenfassen, `-c` = Anzahl davor |
| `sort -rn` | nach Anzahl sortieren: `-n` numerisch, `-r` absteigend |
| `head -20` | nur die ersten 20 Zeilen |

Ergebnis (gekürzt):

```
   1874 webdav | Exception thrown: Sabre\DAV\Exception\Locked
     73 no app in context | Uncaught exception
     13 core | Could not find the session token to renew
      2 PHP | Allowed memory size of 134217728 bytes exhausted …
      2 no app in context | Redis server went away
      …
```

**Erkenntnis:** Ein einziger Fehlertyp macht über 90 % aus. Dem gehen wir nach.

## Schritt 4: Wann? – Fehler pro Tag

Hypothese: Die Locked-Fehler stammen aus der Zeit vor Redis (Datenbank-Locking). Redis läuft seit dem 18.11.

```bash
sudo jq -r 'select(.level >= 3 and (.message | tostring | contains("Locked"))) | .time[0:10]' \
  /mnt/raid1/nextcloud/data/nextcloud.log | sort | uniq -c
```

- `and (…)`: beide Bedingungen müssen gelten
- `contains("Locked")`: Teilstring-Suche, wie `"Locked" in message`
- `.time[0:10]`: aus `2026-12-01T18:47:26+01:00` nur `2026-12-01`
- Weil das Datumsformat JJJJ-MM-TT ist, ist alphabetisch gleich chronologisch.

Ergebnis: Die Fehler laufen **täglich weiter** (20 bis 200 pro Tag), auch lange nach dem 18.11.
→ **Hypothese widerlegt.** Redis ist nicht die Ursache.

> Die Konfiguration hatten wir vorher geprüft:
> ```bash
> sudo -u www-data php /mnt/raid1/nextcloud/app/occ config:list system \
>   | jq '.system | {local: .["memcache.local"], locking: .["memcache.locking"], redis: .redis}'
> systemctl status redis-server --no-pager
> ```
> `.["memcache.local"]` statt `.memcache.local`, weil der Schlüssel einen Punkt enthält.
> `port: 0` bei Redis bedeutet **Unix-Socket**, kein Fehler.

## Schritt 5: Wer? – Benutzer und Client

```bash
sudo jq -r 'select(.message | tostring | contains("Locked")) | "\(.user) | \((.userAgent // "-")[0:45])"' \
  /mnt/raid1/nextcloud/data/nextcloud.log | sort | uniq -c | sort -rn
```

- `//` ist der Alternativ-Operator von jq: fehlt der Wert, nimm `"-"` (wie `value or "-"`).

Ergebnis: **Alle** Fehler kommen von einem Benutzer und dem Desktop-Client
(`mirall` ist der interne Name des Nextcloud-Sync-Clients) auf einem einzigen Mac.

## Schritt 6: Welche Dateien?

Die Locked-Exception enthält **keinen Dateipfad**, das Feld `.exception.Message` ist leer.
Der Pfad steht stattdessen in der **URL der Anfrage**:

```bash
sudo jq -r 'select(.message | tostring | contains("Locked")) | "\(.method) | \(.url | tostring | .[0:130])"' \
  /mnt/raid1/nextcloud/data/nextcloud.log | sort | uniq -c | sort -rn | head -15
```

- `.method`: HTTP-Methode. `PUT` = hochladen, `MOVE` = umbenennen/Chunks zusammensetzen, `DELETE`, `GET`.

Variante, falls die Ausgabe zu lang ist, gruppiert nach **Ordner**:

```bash
… | "\(.method) | \(.url | tostring | sub("/[^/]*$"; "") | .[0:120])"
```

`sub("/[^/]*$"; "")` entfernt per regulärem Ausdruck den letzten Pfadteil (`re.sub(r"/[^/]*$", "", url)`).

Ergebnis:

```
   1437 PUT | /remote.php/dav/files/<user>/…/hardware/einkaufsliste.md
    429 PUT | /remote.php/dav/files/<user>/…/Obsidian/90 Meta/index.md
```

**Zwei Markdown-Dateien verursachen 99 % aller Fehler.** Weiter in [Kapitel 2](02-dateisperren.md).

## Merksatz

> Gruppieren → zählen → sortieren. `jq … | sort | uniq -c | sort -rn` ist das Schweizer Taschenmesser
> für jede Logdatei. Dann schrittweise eingrenzen: **was → wann → wer → wo**.
