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

## Docker CLI rollback

For the unmodified CLI example only. Stop **all** writes, verify an independent backup and reserve space for a full copy. Check the container name helenatrix and volume helenatrix-data. The names helenatrix-before, helenatrix-failed and the local image tag must be unused. Run each block separately in Bash. Stop on errors and never use an incomplete copy.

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

Only after a successful copy, rename the old container (docker rename helenatrix helenatrix-previous), disable its restart policy with docker update --restart=no helenatrix-previous and start the upgrade as helenatrix. **Only run the next block if the upgrade fails.** Changes since the snapshot will not be carried over.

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

Wait for healthy and check login, ACLs and a download. The upgraded data stays in the original volume. Record helenatrix-before as the new active volume.

### Compose instead of CLI

Use the original project. Stop the service, prepare the verified pre-upgrade snapshot in a separate volume and set its name and the previous image digest in your shell. Keep using the override file for subsequent starts.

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

[Backup and recovery](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Backup) · [Security and troubleshooting](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Security)
