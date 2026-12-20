[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Protocols) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# TFTP, FTP, FTPS und SFTP

## TFTP

Nur in begrenzten Gerätenetzen verwenden. Keine Benutzeranmeldung oder Verschlüsselung. Als Bind-Adresse eine lokale Schnittstelle wählen, nicht die erlaubte Client-IP. Die ACL regelt den Zugriff. UDP 69 und separaten Antwortport prüfen.

- Vorgaben: 20 Transfers, 3 Sekunden je Antwort und Wiederholungswert 5. Die maximale Transferdauer begrenzt den gesamten Vorgang. Null deaktiviert diese Zeitgrenze.
- Downloadlimits für Server und einzelne Verbindung verwenden MiB/s. Erst einzeln, dann parallel testen. Bei der Zeitgrenze Dateigröße und geteilte Bandbreite berücksichtigen.
- Für Schreibzugriffe Uploads ausdrücklich einschalten, separaten beschreibbaren Storage verwenden und Upload in der ACL erlauben. Der Dienst begrenzt einen Upload auf 1 GiB. Überschreiben nur bei Bedarf aktivieren.
## FTP / FTPS

1. Transferkonto mit Speicher und Stammverzeichnis anlegen, Konto aktivieren und nur benötigte Lese- und Schreibrechte erteilen. Dies ist kein Webkonto.

2. Unter Konfiguration Listener und Steuerport wählen. Der Passivbereich darf den Steuerport nicht enthalten. Datenports müssen vom Client erreichbar sein; die Anmeldung allein testet sie nicht.

3. Für explizites FTPS **erforderlich** wählen und passendes Zertifikat mit Schlüssel einrichten. Optional erlaubt auch Klartext-FTP. Deaktiviert bietet kein TLS. Im Client kein implizites FTPS auswählen.

4. Speichern, Dienst starten und Status prüfen. Vorgaben: 100 Verbindungen, 1024 MiB Dateigrenze, 300 s Leerlauf, 30 s Verbindungszeitlimit; fünf Anmeldeversuche in 300 s mit 900 s Sperre. Tatsächliche Werte kontrollieren.

## SFTP

SFTP nutzt SSH, nicht FTP mit TLS. Den eigenen Listener aktivieren, normalerweise TCP 2222, und die gemeinsamen Transferkonten verwenden. Vorgaben sind 100 Verbindungen und 300 s für das Zeitlimit. SHA256-Hostfingerabdruck vor der Annahme über einen vertrauenswürdigen Weg vergleichen.

~~~bash
sftp -P 2222 operator@files.example.org
~~~

Auflisten, Download und Upload gemäß Freigaben testen. Für die Verzeichnisliste ist ein eigenes ACL-Recht nötig. Bei unerwartetem Fingerabdruckwechsel abbrechen und Identität klären. Ausgehende SFTP-Sicherungskopien werden getrennt eingerichtet.


---

[Zugriffsregeln und erster Transfer](https://github.com/Erdnuss3003/helenatrix/wiki/DE-ACL) · [Benutzer und Administration](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Users)
