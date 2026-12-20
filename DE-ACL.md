[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-ACL) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Zugriffsregeln und erster Transfer

![Zugriffsregeln und erster Transfer](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-acl.png)

**Der erste Treffer entscheidet. Ohne Treffer wird blockiert.** Unter Dateien spezielle Regeln vor allgemeine setzen. Priorität am Griff verschieben, speichern und Reihenfolge nach erneutem Öffnen prüfen.

- Regel benennen und aktivieren. Maßgeblich ist die vom Server gesehene Quelladresse, gegebenenfalls nach NAT. Ein CIDR-Präfix umfasst ein Netz.
- Storage, Protokoll und Aktionen wählen: Download, Upload, Auflisten oder Ändern/Löschen. Erlauben oder Blockieren gilt für die markierten Aktionen. Nicht markierte Aktionen können spätere Regeln treffen.
- Bei TFTP bestimmt die passende Regel das Ziel. Wähle einen konkreten Storage. Bei FTP, FTPS und SFTP gelten zusätzlich Kontenverzeichnis, Kontenrechte und Storage-Grenzen.
## Abnahmetest

1. Über die Weboberfläche hello.txt in einen Testspeicher hochladen. Nur TFTP-Download von einem Testgerät auf diesen Storage erlauben. Die Beispieladresse unten durch den Server ersetzen.

~~~bash
curl --fail --max-time 30 tftp://192.0.2.10/hello.txt -o received.txt
sha256sum hello.txt received.txt
~~~

2. curl mit TFTP-Unterstützung verwenden. Original und Download vergleichen und Transfers prüfen. Von einem nicht erlaubten Testgerät wiederholen: Es darf die Datei nicht erhalten. Andernfalls übergeordnete Freigaben und NAT prüfen.


## Ausnahme vor Netzfreigabe

Sperre zuerst den TFTP-Download für 192.0.2.25. Erlaube darunter den Download für 192.0.2.0/24 auf demselben Speicher. Speichere und kontrolliere die Reihenfolge. Im Testnetz muss .25 scheitern und .26 dieselbe Datei erhalten. Ersetze beide Beispieladressen durch die tatsächlichen Quellen.

---

[Dateimanager und Speicher](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Files) · [TFTP, FTP, FTPS und SFTP](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Protocols)
