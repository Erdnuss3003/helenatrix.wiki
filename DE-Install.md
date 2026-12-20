[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Install) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Installation mit Docker

Beginne mit einem isolierten Linux-x86-64-Host, Docker Engine und einem leeren Volume. Plane Platz für Dateien, Datenbank, Sicherungen und eine temporäre Wiederherstellung ein. Weder eine separate Datenbankinstallation noch eine Lizenzaktivierung ist nötig.

## 1. Host prüfen

Das Hostnetz nutzt die Ports des Servers direkt. Beschränke die Ersteinrichtung **vor dem Start** auf den Administrator. Prüfe Portkonflikte mit vorhandenen Diensten. Die interne API darf nicht veröffentlicht werden.

~~~bash
docker version
docker compose version
ss -lntu
df -h
~~~

## 2. Eine Installationsart wählen

**Docker CLI** · Containername und Volume aus diesem Beispiel gelten für die weiteren Anleitungen. Passe die Zeitzone bei Bedarf an.

~~~bash
docker pull erdnuss3003/helenatrix:latest
docker run -d --name helenatrix --restart unless-stopped --stop-timeout 60 \
--network host -e TZ=Europe/Berlin -v helenatrix-data:/data \
erdnuss3003/helenatrix:latest
docker ps --filter name=helenatrix
~~~

**Docker Compose** · Alternativ die [Compose-Datei](https://github.com/Erdnuss3003/helenatrix/blob/main/compose.aio.yaml) als compose.aio.yaml in einem eigenen Ordner speichern. Projekt und Volume beibehalten. Nicht beide Varianten parallel starten.

~~~bash
docker compose -f compose.aio.yaml up -d --pull always
docker compose -f compose.aio.yaml ps
~~~

Warte auf **healthy**. Bei Compose verwende den Dienstnamen helenatrix mit compose exec/logs. Bei der CLI prüfe docker logs --tail 50 helenatrix. Ein gesunder Prozess bestätigt noch keinen Dateitransfer aus dem Clientnetz.

## 3. Erstes Konto anlegen

Öffne auf dem Host http://127.0.0.1:8080. Bei einem entfernten Server starte auf dem Arbeitsplatz den folgenden Tunnel mit deinem SSH-Ziel statt user@server. Lass ihn geöffnet und rufe http://127.0.0.1:18080 auf.

~~~bash
ssh -N -L 127.0.0.1:18080:127.0.0.1:8080 user@server
~~~

Lege ein persönliches lokales Administratorkonto an, hinterlege das Passwort sicher und richte HTTPS ein. Erscheint bei einem bestehenden System die Ersteinrichtung, **brich ab** und überprüfe zuerst das Volume.


## Erstes Administratorkonto

![Erstes Administratorkonto](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-setup.png)

Trage Anzeigename und Anmeldename getrennt ein. Melde dich ab und mit dem Anmeldenamen erneut an. Starte den Container vor der ersten Nutzung mit „docker restart helenatrix“ neu (CLI-Beispiel). Warte auf „healthy“ und prüfe, ob dasselbe Konto funktioniert. Erscheint der Einrichtungsdialog erneut, prüfe die Einbindung von /data.

---

[Ports und HTTPS](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Network)
