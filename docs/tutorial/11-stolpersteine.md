# 11. Stolpersteine: was schiefging und was man daraus lernt

Alles hier ist während der echten Einrichtung passiert.

## 1. Mehrere Zeilen eingefügt, Passwortabfrage schluckt eine

```
sudo apt update
sudo apt install …
#[sudo] password for …:
Sorry, try again.
```

Werden mehrere `sudo`-Befehle auf einmal eingefügt und kommt eine Passwortabfrage, kann eine der
eingefügten Zeilen als **Passwort** gelesen werden.
**Lehre:** Hinterher prüfen, ob alle Befehle gelaufen sind (z. B. `ls -l` auf die erwartete Datei).
Oder erst einen einzelnen `sudo`-Befehl ausführen, dann ist das Passwort für einige Minuten gemerkt.

## 2. Here-Document: die Zeile nach `EOF` lief nicht

Nach dem Einfügen von Here-Document **plus** Prüfbefehl kam keine Ausgabe. Die Datei war korrekt
geschrieben, aber der folgende Befehl wurde nicht ausgeführt.
**Lehre:** Here-Document und Folgebefehle **in zwei Blöcken** einfügen. Hängt die Shell mit `>`-Prompt:
**Strg + C**, dann mit `cat` prüfen, was angekommen ist.

## 3. `sed -i` auf Symlinks

Dateien in `/etc/apache2/sites-enabled/` sind meist Symlinks. `sed -i` ohne `--follow-symlinks`
ersetzt den Symlink durch eine Kopie, und `sites-available` und `sites-enabled` laufen auseinander.
**Lehre:** `sed -i --follow-symlinks`.

## 4. Konfiguration geändert, Dienst nie neu geladen

Der HSTS-Header stand seit Langem in der Apache-Konfiguration, wurde aber erst nach einem Neustart ausgeliefert.
**Lehre:** Nach jeder Konfigurationsänderung `configtest && reload`. Der Inhalt einer Datei ist nicht der laufende Zustand.

## 5. Eigener Test grün, Nextcloud-Prüfung rot

`curl` zeigte den HSTS-Header, Nextcloud meldete ihn als fehlend. Nextcloud prüfte über
`overwrite.cli.url = http://localhost`.
**Lehre:** Herausfinden, **von wo und über welche Adresse** eine Prüfung läuft.

## 6. Geheimnis im Klartext ausgegeben

`occ talk:signaling:list` zeigt das Signaling-Geheimnis ungefiltert.
**Lehre:** Bei Listen-Befehlen `| grep -v secret` anhängen. Ist ein Geheimnis sichtbar geworden
(Chat, Screenshot, Ticket): **rotieren**, siehe [Kapitel 8](08-talk-hpb.md).

## 7. `delete 0` löscht nichts

`occ talk:signaling:delete 0` → *„There is nothing to delete.“* Danach stand der Server doppelt in der Liste.
**Lehre:** Der Befehl erwartet die URL. Nach jeder Änderung die Liste kontrollieren.

## 8. Portfreigabe nur halb angelegt

In der FRITZ!Box stand nur „Talk TURN TCP“, die UDP-Freigabe fehlte.
**Lehre:** Nach dem Speichern die Übersicht ansehen. UDP ist für Anrufe der wichtigere Weg.

## 9. NAT-Loopback verfälscht die Absender-IP

Der Push-Dienst erreichte Nextcloud über die öffentliche IP, also über die FRITZ!Box zurück.
Nextcloud sah die öffentliche IP als Absender.
**Lehre:** Dienste auf demselben Host sollen sich **lokal** erreichen: `/etc/hosts` mit `127.0.0.1` und `::1`.
Niemals eine dynamische öffentliche IP als trusted proxy eintragen.

## 10. `tee` ohne `-a` auf Systemdateien

Nicht passiert, aber knapp: `… | sudo tee /etc/hosts` **ohne** `-a` hätte die Datei überschrieben.
**Lehre:** Bei bestehenden Dateien immer `tee -a`.

## 11. Ergebnis kopiert statt Ausgabe

Mehrmals kam nur der Befehl selbst zurück, ohne Ausgabe.
**Lehre:** Immer ab der Eingabezeile bis zur **nächsten** Eingabezeile kopieren. Kommt gar keine neue
Eingabezeile, läuft der Befehl noch oder wartet auf Eingabe.

## 12. Pull Request versehentlich zurückgenommen

Nach dem Zusammenführen der ersten Dokumentation auf GitHub wurde der Button **„Revert“** geklickt.
Das erzeugt einen neuen Pull Request, der alle Änderungen wieder entfernt, und der wurde ebenfalls
zusammengeführt. Folge: `main` war wieder leer, der nächste Pull Request hatte Merge-Konflikte.
**Lehre:** Nach „Merge pull request“ → „Confirm merge“ darf **„Delete branch“** geklickt werden, **„Revert“ nicht**.
Behoben wurde es, indem `main` in den Branch gemergt und die Dateien des Branches behalten wurden.

## 13. `Remv` vs. `Purg` in der apt-Simulation

Bei der Simulation `apt purge -s …` wurde mit `grep -c '^Remv'` gezählt: Ergebnis **0**. In
Wirklichkeit standen über 600 Pakete auf der Liste, denn bei `purge` beginnen die Zeilen mit **`Purg`**.
**Lehre:** `grep -E '^(Purg|Remv)'`. Und eine überraschende **0** ist kein gutes Zeichen, sondern ein Grund zum Nachsehen.

## 14. `sudo`-Passwort verschwindet in der Ausgabe

Nach einem Neustart fehlte bei einer Befehlskette die Docker-Tabelle. `sudo` wartete auf das Passwort,
und die Abfrage ging zwischen den anderen Ausgaben unter.
**Lehre:** Fehlt das Ergebnis des letzten Befehls einer Kette, auf `[sudo] password for …` achten.

## 15. Hypothese aufgestellt, Hypothese widerlegt

„Die Locked-Fehler kommen vom Datenbank-Locking vor Redis“ war plausibel, aber falsch. Die Zählung
pro Tag zeigte das sofort.
**Lehre:** Jede Hypothese mit einer Messung prüfen, **bevor** man etwas ändert.
