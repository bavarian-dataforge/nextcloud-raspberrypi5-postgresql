# 3. Fehlende Datenbank-Indizes

**Warnung:** *„In der Datenbank fehlen Indizes … `text_steps_doc_id_id_index` in Tabelle `text_steps`“*

## Hintergrund

Apps bringen mit neuen Versionen gelegentlich neue Indizes mit. Bei großen Tabellen kann das Anlegen
dauern und die Leistung vorübergehend beeinträchtigen. Deshalb macht Nextcloud das **bei Upgrades
nicht automatisch**, sondern meldet es nur.

## Lösung

```bash
sudo -u www-data php /mnt/raid1/nextcloud/app/occ db:add-missing-indices
```

| Teil | Bedeutung |
|---|---|
| `sudo -u www-data php …/occ` | siehe [Grundlagen](00-grundlagen.md) |
| `db:add-missing-indices` | vergleicht das erwartete Schema mit der echten Datenbank und legt fehlende Indizes an |

Ausgabe:

```
Adding additional text_steps_doc_id_id_index index to the oc_text_steps table, this can take some time...
oc_text_steps table updated successfully.
```

Die Tabelle `text_steps` gehört der **Text-App**: Sie speichert die einzelnen Bearbeitungsschritte
beim gemeinsamen Editieren. Der Index beschleunigt die Suche nach Schritten eines Dokuments.

Verwandte Befehle für dieselbe Situation:

```bash
occ db:add-missing-columns
occ db:add-missing-primary-keys
```
