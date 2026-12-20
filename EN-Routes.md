[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Routes) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# API routes and permissions

Paths below are relative to /api/v1. Each row is a method and required scope. Use JSON for management requests. GET files/content requires path and accepts storage; POST files uses multipart field file and optional storage query. GET backups/content requires name.

|Method and path|Scope|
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

## Critical requests

Send both **X-Helenatrix-Confirm** with the corresponding value below and a fresh **Idempotency-Key** of 16–128 letters, digits or . _ : - for each intended operation. A repeated key can return 409, not the original result. Verify prior state before creating a new key.

- DELETE users/{id} → delete-user
- POST configuration/restore → restore-configuration
- POST backups/actions → restore-backup (action = restore)
Use action create for a new backup, verify with name for a check, restore with name for recovery. Never grant restore rights to a monitoring token.


## Identify a backup job

![Identify a backup job](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-backups.png)

After starting a job compare `GET backups/operation` with the background task in the UI. Check the new archive name in the list after completion. If a timeout occurs, read the status before resubmitting.

---

[API examples and authentication](https://github.com/Erdnuss3003/helenatrix/wiki/EN-API)
