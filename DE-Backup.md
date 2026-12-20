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

## Wiederherstellen

Schreibzugriffe pausieren, aktuellen Stand sichern und vertrauenswürdiges Archiv zuerst isoliert testen. Unter Backups exakten Dateinamen wählen, prüfen und Wiederherstellen erst im Wartungsfenster bestätigen. Unterbrechung einplanen. Anmeldung, Benutzer, Rollen, Storage-IDs, ACL-Reihenfolge, Dateiprüfsummen, Dienste und vollständigen Transfer prüfen. Bei Fehler beide Stände erhalten und Auftragsprotokoll vor erneutem Versuch auswerten.


---

[Transfers, Monitoring und Syslog](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Monitor) · [Updates und Migration](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Upgrade)
