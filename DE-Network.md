[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Network) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Ports und HTTPS

|Dienst|Vorgabe|Erreichbarkeit|
|---|---|---|
|Web|TCP 8080 / 8443|Nur Verwaltungsnetz|
|TFTP|UDP 69|Erstanfrage; separater UDP-Datenport|
|FTP / explicit FTPS|TCP 21 + 50000–50100|Steuerung und passive Daten|
|SFTP|TCP 2222|SSH-Dateitransfer, getrennt von Host-SSH|
|API|TCP 8081|Nur Loopback, nie weiterleiten|

Die Tabelle nennt Vorgaben, keine pauschalen Firewallfreigaben. Erlaube nur benötigte Dienste aus konkreten Clientnetzen. MariaDB im All-in-One-Container nutzt einen Unix-Socket und braucht keine Portfreigabe.

## HTTPS

1. Halte einen lokalen Rückweg offen. Prüfe zuerst TCP 8443 und das Zertifikat für den tatsächlich verwendeten Namen oder die IP.

2. Beim Erststart wird bei Bedarf ein selbstsigniertes Zertifikat erzeugt. HELENATRIX_TLS_IP ergänzt bei der Erstellung eine IP, ersetzt aber später kein Zertifikat. Für vertrauenswürdiges HTTPS die bisherigen Dateien sichern, passendes Paar server.crt und server.key in /data/tls mit restriktiven Rechten bereitstellen und im Wartungsfenster neu starten.

3. In der Konfiguration das Webprotokoll auf HTTPS setzen. https://console.example.org:8443 mit eigenem Hostnamen aufrufen, Vertrauenskette prüfen und erneut anmelden. API-Zugriff testen und OIDC-Rücksprungadressen aktualisieren.

Bei einem Reverse Proxy öffentlichen Host, Port, Schema, Umleitungen und Uploadgrenzen prüfen. Port 8081 nie weiterleiten. HTTPS und FTPS haben getrennte Zertifikate.


## HTTPS vom Arbeitsplatz testen

![HTTPS vom Arbeitsplatz testen](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-https.png)

Notiere vor der Umstellung Hostnamen und Zielport. Prüfe, ob der Name im Zertifikat steht. Öffne anschließend die neue HTTPS-Adresse mit Port in einem zweiten Fenster. Bei Zeitüberschreitung prüfe zuerst Firewall und Listener, bei Zertifikatswarnungen Namen und Vertrauenskette.

---

[Installation mit Docker](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Install) · [Dateimanager und Speicher](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Files)
