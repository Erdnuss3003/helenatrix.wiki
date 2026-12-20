[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Upgrade) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Updates and migration

There is no integrated updater, edition selection or license activation in this public beta. New installations use **latest**. For repeatable deployments record the exact tag and digest. Pulling an image does not replace a running container.

1. Read the [release notes](https://github.com/Erdnuss3003/helenatrix/releases). Confirm architecture, available space and compatibility. Record the volume name, environment, mounts, image digest and port assignments.

~~~bash
docker pull erdnuss3003/helenatrix:latest
docker image inspect erdnuss3003/helenatrix:latest --format '{{json .RepoDigests}}'
~~~

2. Compare the digest with the intended release, not with a different tag. A digest identifies image content; it is not a publisher signature. Test with an isolated volume copy. Never share a live database directory.

3. Pause transfers and scheduled writes. Verify an application backup, stop the container and snapshot the whole volume. With Compose use the original project and compose.aio.yaml. Pin the verified reference via HELENATRIX_IMAGE before recreating.

~~~bash
docker compose -f compose.aio.yaml up -d --no-build
docker compose -f compose.aio.yaml ps
~~~

4. With docker run keep the old container stopped under another name and recreate from the recorded options. Check HTTPS, SSO, fingerprints, permissions, transfers and backups. For rollback stop the new container and use the original image with the pre-upgrade data copy. Do not downgrade against migrated tables.

The old three-container installation uses separate volumes. Do not attach its database as /data. Plan a separate export, schema comparison, import and acceptance test. No generic in-place migration is promised.


## Pre-upgrade checks

![Pre-upgrade checks](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-backups.png)

Record the running image ID and volume name. Create a backup, verify it and copy it off the host. Stop if verification fails. After upgrading check login, storage and a download with a known checksum.

---

[Backup and recovery](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Backup) · [Security and troubleshooting](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Security)
