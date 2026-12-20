[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Upgrade) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Updates und Migration

Diese Public Beta hat keinen integrierten Updater, keine Editionswahl und keine Lizenzaktivierung. Neuinstallationen verwenden **latest**. Für reproduzierbare Installationen Tag und Digest festhalten. Ein Pull ersetzt keinen laufenden Container.

1. [Release Notes](https://github.com/Erdnuss3003/helenatrix/releases) lesen. Architektur, Platz und Kompatibilität prüfen. Volume-Name, Umgebung, Mounts, Image-Digest und Ports festhalten.

~~~bash
docker pull erdnuss3003/helenatrix:latest
docker image inspect erdnuss3003/helenatrix:latest --format '{{json .RepoDigests}}'
~~~

2. Digest mit dem vorgesehenen Release vergleichen, nicht mit einem anderen Tag. Ein Digest identifiziert den Image-Inhalt, ist aber keine Herausgebersignatur. Mit isolierter Volume-Kopie testen. Niemals ein aktives Datenbankverzeichnis gemeinsam nutzen.

3. Transfers und geplante Schreibzugriffe pausieren. Anwendungssicherung prüfen, Container stoppen und vollständiges Volume sichern. Bei Compose ursprüngliches Projekt und compose.aio.yaml verwenden. Über HELENATRIX_IMAGE die geprüfte Referenz vor dem Neuerstellen festlegen.

~~~bash
docker compose -f compose.aio.yaml up -d --no-build
docker compose -f compose.aio.yaml ps
~~~

4. Bei docker run den alten Container gestoppt umbenennen und mit den dokumentierten Optionen neu erstellen. HTTPS, SSO, Fingerabdrücke, Rechte, Transfers und Sicherungen prüfen. Für den Rückweg neuen Container stoppen und altes Image mit der Datenkopie vor dem Upgrade verwenden. Keine ältere Version gegen migrierte Tabellen starten.

Die alte Drei-Container-Installation nutzt getrennte Volumes. Ihre Datenbank nicht als /data einhängen. Export, Schemavergleich, Import und Abnahme gesondert planen. Eine allgemeine direkte Migration ist nicht zugesichert.


## Freigabekriterien vor dem Update

![Freigabekriterien vor dem Update](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-backups.png)

Notiere die laufende Image-ID und den Volumenamen. Erstelle eine Sicherung, prüfe sie und kopiere sie vom Host. Brich bei fehlgeschlagener Prüfung ab. Prüfe nach dem Wechsel Anmeldung, Speicher und einen Download mit bekannter Prüfsumme.

---

[Sicherung und Wiederherstellung](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Backup) · [Sicherheit und Fehlerbehebung](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Security)
