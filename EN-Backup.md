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

## Which checks change data?

| Action | What happens? |
|---|---|
| Verify | Checks the selected archive, including decryption when needed, checksums and archive structure. No database import. |
| Automatic restore rehearsal | Imports the latest backup into a temporary database, queries the users table and extracts the included data directories for validation. Does not replace production data. |
| Restore | Replaces the database and backed-up directories with the selected state. More recent changes can be lost. |

A successful rehearsal does not demonstrate SSO login or an end-to-end file transfer. Test both on an isolated copy. Back up external storage separately. Decrypting on another installation requires the original key from `/data/backup.key`. Do not replace the key of a running system.


## Restore

Pause writes, save the current state and test the trusted archive on an isolated copy first. In Backups select the exact filename, verify it, then confirm Restore only during maintenance. Expect interruption. Check login, users, roles, storage IDs, ACL order, file hashes, service status and a complete transfer. If it fails, keep both copies and investigate the job log before retrying.


## Check the schedule

![Check the schedule](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-schedule.png)

Schedule the backup outside peak load and the recovery test afterwards. After the first run check the timestamp against the expected window and inspect file size. Verify both results separately.

## Mounted share

![Mounted share](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-mounted.png)

For SMB or NFS first check the host has mounted the intended share. After the job check the archive directly on the NAS. A local folder with the same name is not proof of delivery.

## Off-site copy over SFTP

![Off-site copy over SFTP](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-offsite.png)

Verify the host key, test the connection and transfer a test archive. Compare the remote filename and size. Keep the passphrase separate from the archive.

## Select an archive

![Select an archive](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-backups.png)

Identify the desired point in time by date and filename. Use **Verify** first. Rehearse recovery on an isolated instance and compare users, ACL order, storage and a known file with the original state.

---

[Transfers, monitoring and syslog](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Monitor) · [Updates and migration](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Upgrade)
