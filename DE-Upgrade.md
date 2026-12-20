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

## Rollback mit Docker CLI

Nur für die unveränderte CLI-Installation aus dem Wiki. Vorher **alle** Schreibzugriffe stoppen, Backup extern prüfen und Platz für eine vollständige Kopie einplanen. Containername helenatrix und Volume helenatrix-data prüfen. Die Namen helenatrix-before, helenatrix-failed und das lokale Image-Tag müssen frei sein. Jeden Block separat in Bash ausführen. Bei Fehlern abbrechen, keine unvollständige Kopie verwenden.

~~~bash
# Before upgrade
set -eu
old=$(docker inspect -f '{{.Image}}' helenatrix)
docker image tag "$old" helenatrix-local:before-upgrade
docker stop -t 60 helenatrix
docker run --rm --network none --user 0 --entrypoint sh \
  --mount type=volume,src=helenatrix-data,dst=/source,readonly \
  --mount type=volume,src=helenatrix-before,dst=/copy \
  "$old" -ec 'test -d /source/mysql && test -s /source/backup.key &&
    test -z "$(ls -A /copy)" && cp -a /source/. /copy/ && sync'
~~~

Erst nach erfolgreicher Kopie den alten Container umbenennen (docker rename helenatrix helenatrix-previous), seine Neustartregel mit docker update --restart=no helenatrix-previous deaktivieren und das Update unter dem Namen helenatrix starten. **Nur bei fehlgeschlagenem Update** den nächsten Block ausführen. Änderungen seit der Kopie werden nicht übernommen.

~~~bash
# Only if rollback is needed
set -eu
docker volume inspect helenatrix-before >/dev/null
docker run --rm --network none --user 0 --entrypoint sh \
  -v helenatrix-before:/copy:ro helenatrix-local:before-upgrade \
  -ec 'test -d /copy/mysql && test -s /copy/backup.key'
docker stop -t 60 helenatrix
docker rename helenatrix helenatrix-failed
docker update --restart=no helenatrix-failed
docker run -d --name helenatrix --restart unless-stopped --stop-timeout 60 \
  --network host -e TZ=Europe/Berlin -v helenatrix-before:/data \
  helenatrix-local:before-upgrade
docker inspect -f '{{.State.Health.Status}}' helenatrix
docker logs --tail 50 helenatrix
~~~

Warte auf healthy und prüfe Login, ACLs und einen Download. Die aktualisierten Daten bleiben im ursprünglichen Volume. Dokumentiere helenatrix-before als jetzt aktives Volume.

### Compose statt CLI

Verwende das ursprüngliche Projekt. Stoppe den Dienst, stelle den vorab geprüften Snapshot in einem separaten Volume bereit und setze dessen Namen und den alten Image-Digest in der Shell. Nutze dieselbe Override-Datei auch bei späteren Starts.

~~~yaml
# rollback.yaml
volumes:
  data:
    external: true
    name: ${ROLLBACK_VOLUME:?Required}
~~~

~~~bash
set -eu
docker compose -f compose.aio.yaml stop
docker volume inspect "${ROLLBACK_VOLUME:?Required}" >/dev/null
export HELENATRIX_IMAGE="${PREVIOUS_IMAGE_DIGEST:?Use repository@sha256:digest}"
docker compose -f compose.aio.yaml -f rollback.yaml config --quiet
docker compose -f compose.aio.yaml -f rollback.yaml up -d --no-build
docker compose -f compose.aio.yaml -f rollback.yaml ps
~~~


---

[Sicherung und Wiederherstellung](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Backup) · [Sicherheit und Fehlerbehebung](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Security)
