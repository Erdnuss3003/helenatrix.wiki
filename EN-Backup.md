[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Backup) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Backup and recovery

## Choose the correct copy

- **Configuration export:** use YAML to review or transfer settings. Inspect the proposed import before applying it. Protect it like a secret; it is not a copy of the stored files.
- **Application archive:** database, configuration, installation identity, storage, uploads and FTP data. It is not a complete host image.
- **Disaster recovery:** additionally snapshot the entire stopped /data volume including /data/web, /data/tls, database credentials and /data/backup.key. Back up external mounts separately. Keep the key separately from encrypted archives.
## Create and verify

1. Under Configuration → Backups choose encryption and a directory under the backup root (. means the root). The all-in-one root is /data/backups. Plain archives expose sensitive data.

2. In Backups start a manual backup. Wait for the background job to finish. Check name, time, protection and size. Download a separate copy and use Verify on the selected archive.

3. Set automatic backup time, retention days and daily, weekly and monthly copies. Enable restore rehearsal independently and set weekday and time. Check actual run timestamps after the first cycle. Retention is not an off-site copy.

## Off-site

For SFTP configure host, port, user, remote path, private key, timeout and verified SHA256 server fingerprint. Test the connection and verify a new file on the destination. For SMB/NFS mount on the host first, expose the intended directory under /data/external-backups in Docker and select the mounted target in Configuration. Confirm the remote mount is present before writing: an empty mount directory may be local.

## Restore

Pause writes, save the current state and test the trusted archive on an isolated copy first. In Backups select the exact filename, verify it, then confirm Restore only during maintenance. Expect interruption. Check login, users, roles, storage IDs, ACL order, file hashes, service status and a complete transfer. If it fails, keep both copies and investigate the job log before retrying.


---

[Transfers, monitoring and syslog](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Monitor) · [Updates and migration](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Upgrade)
