# 2. Hängende Dateisperren (`Sabre\DAV\Exception\Locked`)

## Befund aus Kapitel 1

- Zwei `.md`-Dateien, fast nur `PUT`-Anfragen, alle vom Desktop-Client
- Der Client versucht bei **jedem** Sync-Durchlauf, eine geänderte Version hochzuladen, und bekommt jedes Mal „gesperrt“

## Hypothese: Text-App + `files_lock`

Beide Dateien sind Markdown. Die **Text-App** öffnet `.md`-Dateien im Browser zur gemeinsamen
Bearbeitung. Die App **`files_lock`** („Temporary files lock“) sperrt eine Datei, solange eine
Bearbeitungssitzung offen ist. Endet die Sitzung nicht sauber (Tab geschlossen, Laptop zugeklappt),
**bleibt die Sperre bestehen**.

Zum Vergleich: Die normalen Transaktions-Sperren über Redis laufen nach `filelocking.ttl`
(Standard 3600 s) automatisch ab. Die `files_lock`-Sperren der Text-App nicht.

## Hypothese prüfen

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ app:list | grep -iE "files_lock|text:"
```

- `grep -i`: Groß-/Kleinschreibung ignorieren
- `-E`: erweiterte reguläre Ausdrücke, damit `|` „oder“ bedeutet
- `text:` mit Doppelpunkt, damit nicht `textprocessing` o. Ä. mitgefunden wird

```
  - files_lock: 35.0.1
  - text: 9.0.2
```

Durch `grep` geht aber die Überschrift „Enabled/Disabled“ verloren. Deshalb gezielt nachfragen:

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ config:app:get files_lock enabled
# yes
```

→ Hypothese sehr wahrscheinlich.

## Lösung: Sperre in der Weboberfläche aufheben

1. **Alle Browser-Tabs schließen**, in denen die Datei offen sein könnte.
2. In der App **Dateien** zum Ordner navigieren. Die Datei zeigt ein **Schloss-mit-Stift-Symbol**,
   und als „Geändert“ steht ein auffällig altes Datum.
3. **Drei-Punkte-Menü (…) → Entsperren.**
4. **Die Datei dabei nicht anklicken.** Sonst startet die Text-App eine neue Sitzung und sperrt sie wieder.
5. Im Desktop-Client **„Jetzt synchronisieren“**. Die wartenden Änderungen werden hochgeladen.

Warum über die Oberfläche und nicht direkt in der Datenbank? Damit die Sperrverwaltung von
Nextcloud konsistent bleibt.

Im Sync-Client tauchte anschließend eine **dritte** gesperrte Datei auf (dieselbe Einkaufsliste
an einem zweiten Ort), die genauso entsperrt wurde.

## Vorbeugung

Dateien, die lokal bearbeitet werden (z. B. ein Obsidian-Vault), **nicht zusätzlich im Browser öffnen.**

## Nebenbefund: `.htaccess` „auf einer schwarzen Liste“

Der Sync-Client meldete für ein Web-Projekt:

> *Der Dateiname steht auf dem Server auf einer schwarzen Liste … `.htaccess`*

Das ist **kein Fehler**, sondern Absicht. `.htaccess`-Dateien steuern Apache, und eine hochgeladene
`.htaccess` könnte das Verhalten des Webservers verändern. **Nicht auf „Datei umbenennen“ klicken**,
sonst funktioniert die Website-Konfiguration nicht mehr.

Lösung im Desktop-Client: *Einstellungen → Allgemein → Ignorierte Dateien bearbeiten → Hinzufügen*:

| Feld | Wert | Warum |
|---|---|---|
| Muster | `.htaccess` | gilt für jede Datei dieses Namens in jedem Unterordner |
| Löschen erlauben | **aus** | sonst dürfte der Client ignorierte Dateien lokal löschen, wenn der Ordner auf dem Server gelöscht wird |

Die lokalen Dateien bleiben unverändert, sie werden nur nicht mehr synchronisiert.
