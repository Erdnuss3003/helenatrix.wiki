[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Monitor) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Transfers, Monitoring und Syslog

![Transfers, Monitoring und Syslog](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-transfers.png)

**Live:** Protokoll, Richtung, Client, übertragene Bytes, Fortschritt, Geschwindigkeit und Startzeit verfolgen. Bei unbekannter Gesamtgröße den Bytezähler verwenden. **Historie:** zugehörigen Abschluss oder Fehler suchen. Eine erfolgreiche Anmeldung ist noch kein erfolgreicher Upload.

Das Dashboard zeigt fünf Minuten Dienstmetriken, nicht die gesamte Hostlast. Vergleiche dieselbe Last mit docker stats helenatrix und dem freien Speicher des Hosts. Eine flache Kurve im Leerlauf ist normal. Bei allgemeinen Engpässen Bandbreite und Datenträger prüfen, bei einzelnen Clients Route und ACL vergleichen.

## Syslog

1. Ziel, Transport, Port und Facility passend zum Empfänger wählen. Speichern und Test senden.

2. Beim Empfänger Zeitstempel, Quelle und Meldung prüfen, dann eine harmlose Übertragung auslösen. Eingang und Zeitfenster kontrollieren. UDP bestätigt keine Zustellung.

3. Für regelmäßige Kontrollen externen Client, separaten Testspeicher und kleine Datei nutzen. Prüfsummen, Laufzeit und Fehlerrate vergleichen. Wiederholte Fehler oder verpasste Sicherungen melden. Ein integrierter Lasttestclient ist nicht erforderlich.


## Protokollierung nachweisen

![Protokollierung nachweisen](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-syslog.png)

Notiere die Uhrzeit und sende eine Testmeldung. Suche am Empfänger nach Absender und Zeitfenster. Vergleiche bei fehlender Meldung Zielport, Transport und Zeitzone. Prüfe danach, ob auch ein echter Testtransfer am Ziel nachvollziehbar ist.

---

[Single Sign-on mit OIDC](https://github.com/Erdnuss3003/helenatrix/wiki/DE-SSO) · [Sicherung und Wiederherstellung](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Backup)
