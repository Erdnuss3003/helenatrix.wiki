[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Routes) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# API-Endpunkte und Berechtigungen

Alle Pfade beziehen sich auf /api/v1. Jede Zeile nennt Methode und benötigtes Recht. Verwaltungsanfragen verwenden JSON. GET files/content benötigt path und akzeptiert storage; POST files nutzt das Multipart-Feld file und optional den Parameter storage. GET backups/content benötigt name.

|Methode und Pfad|Scope|
|---|---|
|`GET audit`|`audit:read`|
|`GET backup-status`|`backups:read`|
|`GET backups`|`backups:read`|
|`POST backups/actions (create/verify)`|`backups:write`|
|`POST backups/actions (restore)`|`backups:restore`|
|`GET backups/content`|`backups:read`|
|`POST backups/mounted/test`|`backups:write`|
|`POST backups/mounted/upload`|`backups:write`|
|`GET backups/operation`|`backups:read`|
|`POST backups/sftp/test`|`backups:write`|
|`POST backups/sftp/upload`|`backups:write`|
|`GET configuration`|`config:read`|
|`PUT configuration`|`config:write`|
|`GET configuration/backup`|`config:read`|
|`POST configuration/backup`|`config:read`|
|`POST configuration/inspect`|`config:read`|
|`POST configuration/restore`|`backups:restore`|
|`GET files`|`files:read`|
|`PATCH files`|`files:write`|
|`DELETE files`|`files:delete`|
|`POST files`|`files:write`|
|`GET files/content`|`files:read`|
|`GET services/ftp/certificate`|`config:read`|
|`POST services/ftp/certificate/generate`|`config:write`|
|`POST services/ftp/certificate/import`|`config:write`|
|`GET services/ftp/configuration`|`config:read`|
|`PUT services/ftp/configuration`|`config:write`|
|`POST services/ftp/restart`|`services:control`|
|`POST services/ftp/start`|`services:control`|
|`GET services/ftp/status`|`system:read`|
|`POST services/ftp/stop`|`services:control`|
|`GET services/ftp/users`|`users:read`|
|`POST services/ftp/users`|`users:write`|
|`DELETE services/ftp/users`|`users:delete`|
|`GET services/sftp/configuration`|`config:read`|
|`PUT services/sftp/configuration`|`config:write`|
|`POST services/sftp/restart`|`services:control`|
|`POST services/sftp/start`|`services:control`|
|`GET services/sftp/status`|`system:read`|
|`POST services/sftp/stop`|`services:control`|
|`POST services/tftp/restart`|`services:control`|
|`POST services/tftp/start`|`services:control`|
|`POST services/tftp/stop`|`services:control`|
|`GET sso/configuration`|`config:read`|
|`PUT sso/configuration`|`security:write`|
|`POST sso/test`|`security:write`|
|`GET storages`|`storages:read`|
|`PUT storages`|`storages:write`|
|`GET support/bundle`|`support:read`|
|`GET support/preview`|`support:read`|
|`POST syslog/test`|`config:write`|
|`GET system/metrics`|`system:read`|
|`GET system/status`|`system:read`|
|`GET transfers`|`transfers:read`|
|`GET transfers/active`|`transfers:read`|
|`GET users`|`users:read`|
|`POST users`|`users:write`|
|`PATCH users/{id}`|`users:write`|
|`DELETE users/{id}`|`users:delete`|

## Kritische Anfragen

Sende **X-Helenatrix-Confirm** mit dem passenden Wert und pro beabsichtigtem Vorgang einen neuen **Idempotency-Key** aus 16–128 Buchstaben, Ziffern oder . _ : -. Ein wiederholter Schlüssel kann 409 statt des ursprünglichen Ergebnisses liefern. Vor einem neuen Schlüssel zuerst den tatsächlichen Zustand prüfen.

- DELETE users/{id} → delete-user
- POST configuration/restore → restore-configuration
- POST backups/actions → restore-backup (action = restore)
Mit action create neu sichern, mit verify und name prüfen, mit restore und name wiederherstellen. Ein Monitoring-Token benötigt keine Wiederherstellungsrechte.


## Backup-Auftrag zuordnen

![Backup-Auftrag zuordnen](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-backups.png)

Vergleiche nach dem Start den Status aus `GET backups/operation` mit dem Hintergrundauftrag in der Oberfläche. Prüfe erst nach Abschluss den neuen Archivnamen in der Liste. Bei einem Timeout zuerst den Status abrufen, bevor du den Auftrag erneut sendest.

---

[API-Beispiele und Authentifizierung](https://github.com/Erdnuss3003/helenatrix/wiki/DE-API)
