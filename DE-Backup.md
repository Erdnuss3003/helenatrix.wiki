[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Backup) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Sicherung und Wiederherstellung

## Richtige Sicherung wählen

- **Konfigurationsexport:** YAML zum Prüfen oder Übertragen der Einstellungen nutzen. Vor der Übernahme die Importvorschau prüfen. Wie ein Geheimnis schützen; die gespeicherten Dateien sind nicht enthalten.
- **Anwendungsarchiv:** Datenbank, Konfiguration, Installationskennung, Storage, Uploads und FTP-Daten. Es ist kein vollständiges Hostabbild.
- **Notfallwiederherstellung:** zusätzlich das gesamte Volume /data bei gestopptem Container einschließlich /data/web, /data/tls, Datenbankzugang und /data/backup.key sichern. Externe Mounts separat sichern. Den Schlüssel getrennt von verschlüsselten Archiven verwahren.
## Erstellen und prüfen

1. Unter Konfiguration → Backups Verschlüsselung und Unterordner im Backup-Bereich wählen (. bedeutet Hauptordner). Im All-in-One-Container ist das /data/backups. Unverschlüsselte Archive enthalten sensible Daten.

2. Unter Backups manuell sichern. Abschluss des Hintergrundauftrags abwarten. Name, Zeitpunkt, Schutz und Größe prüfen. Separate Kopie herunterladen und beim gewählten Archiv Prüfen auswählen.

3. Automatische Sicherungszeit, Aufbewahrungstage sowie tägliche, wöchentliche und monatliche Kopien einstellen. Wiederherstellungstest separat einschalten, Wochentag und Uhrzeit festlegen. Nach dem ersten Zyklus tatsächliche Laufzeiten prüfen. Aufbewahrung ersetzt keine externe Kopie.

## Externe Kopien

Für SFTP Host, Port, Benutzer, Zielpfad, privaten Schlüssel, Timeout und geprüften SHA256-Hostfingerabdruck hinterlegen. Verbindung testen und neue Datei auf dem Ziel nachweisen. SMB/NFS zuerst auf dem Host einbinden, vorgesehenen Ordner in Docker unter /data/external-backups verfügbar machen und das eingebundene Ziel konfigurieren. Vor dem Schreiben tatsächlichen Mount prüfen: Ein leerer Mountordner kann lokal sein.

## Welche Prüfung verändert Daten?

| Aktion | Was passiert? |
|---|---|
| Prüfen | Prüft das gewählte Archiv, bei Bedarf mit Entschlüsselung, Prüfsummen und Archivstruktur. Kein Datenbankimport. |
| Automatischer Wiederherstellungstest | Importiert die Datenbank der jüngsten Sicherung in eine temporäre Datenbank, liest die Benutzertabelle und entpackt die enthaltenen Datenverzeichnisse zur Prüfung. Ersetzt keine produktiven Daten. |
| Wiederherstellen | Ersetzt Datenbank und gesicherte Verzeichnisse durch den gewählten Stand. Neuere Änderungen können verloren gehen. |

Ein erfolgreicher Test belegt weder eine funktionierende SSO-Anmeldung noch einen vollständigen Dateitransfer. Prüfe beides auf einer isolierten Kopie. Sichere externe Storages separat. Zur Entschlüsselung auf einer anderen Installation benötigst du den ursprünglichen Schlüssel aus `/data/backup.key`. Ersetze den Schlüssel eines laufenden Systems nicht.


## Wiederherstellen

Schreibzugriffe pausieren, aktuellen Stand sichern und vertrauenswürdiges Archiv zuerst isoliert testen. Unter Backups exakten Dateinamen wählen, prüfen und Wiederherstellen erst im Wartungsfenster bestätigen. Unterbrechung einplanen. Anmeldung, Benutzer, Rollen, Storage-IDs, ACL-Reihenfolge, Dateiprüfsummen, Dienste und vollständigen Transfer prüfen. Bei Fehler beide Stände erhalten und Auftragsprotokoll vor erneutem Versuch auswerten.


## Zeitplan kontrollieren

![Zeitplan kontrollieren](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-schedule.png)

Plane das Backup außerhalb der Hauptlast und den Wiederherstellungstest danach. Vergleiche nach dem ersten Lauf Zeitstempel und Dateigröße mit dem erwarteten Zeitfenster. Prüfe beide Ergebnisse separat.

## Eingebundene Freigabe

![Eingebundene Freigabe](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-mounted.png)

Prüfe bei SMB oder NFS zuerst auf dem Host, ob die richtige Freigabe eingehängt ist. Kontrolliere nach dem Lauf direkt auf dem NAS, ob das Archiv dort liegt. Ein lokaler Ordner mit gleichem Namen reicht als Nachweis nicht aus.

## Externe Kopie per SFTP

![Externe Kopie per SFTP](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-offsite.png)

Prüfe den Hostschlüssel, teste die Verbindung und übertrage ein Testarchiv. Vergleiche den Dateinamen und die Größe am Ziel. Bewahre die Passphrase getrennt vom Archiv auf.

## Archiv auswählen

![Archiv auswählen](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-backups.png)

Wähle anhand von Datum und Dateiname den gewünschten Stand. Nutze zuerst **Prüfen**. Teste die Wiederherstellung auf einer isolierten Instanz und vergleiche Benutzer, ACL-Reihenfolge, Speicher und eine bekannte Datei mit dem Ausgangszustand.

---

[Transfers, Monitoring und Syslog](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Monitor) · [Updates und Migration](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Upgrade)
