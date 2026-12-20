[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Install) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Install with Docker

Start with an isolated Linux x86-64 host, Docker Engine and an empty volume. Reserve space for files, the database, backups and a temporary restore copy. There is no separate database setup or license activation.

## 1. Check the host

Host networking uses host ports directly. Restrict setup to the administrator **before** starting. Check for conflicts with existing services. Do not publish the internal API.

~~~bash
docker version
docker compose version
ss -lntu
df -h
~~~

## 2. Choose one installation method

**Docker CLI** · The container name and volume below are used throughout this guide. Replace the time zone if needed.

~~~bash
docker pull erdnuss3003/helenatrix:latest
docker run -d --name helenatrix --restart unless-stopped --stop-timeout 60 \
--network host -e TZ=Europe/Berlin -v helenatrix-data:/data \
erdnuss3003/helenatrix:latest
docker ps --filter name=helenatrix
~~~

**Docker Compose** · Alternatively, save the [Compose file](https://github.com/Erdnuss3003/helenatrix/blob/main/compose.aio.yaml) as compose.aio.yaml in its own directory. Keep the same project and volume. Do not start both variants.

~~~bash
docker compose -f compose.aio.yaml up -d --pull always
docker compose -f compose.aio.yaml ps
~~~

Wait for **healthy**. For Compose use the service name helenatrix with compose exec/logs. For CLI inspect docker logs --tail 50 helenatrix. A healthy process does not prove that the client network can transfer files.

## 3. Claim the first account

Open http://127.0.0.1:8080 on the host. For a remote server run this on your workstation, replacing user@server. Keep the tunnel open and visit http://127.0.0.1:18080.

~~~bash
ssh -N -L 127.0.0.1:18080:127.0.0.1:8080 user@server
~~~

Create a named local administrator, store the password separately and configure HTTPS. If setup appears on an existing instance, **stop** and verify the volume before creating an account.


## First administrator account

![First administrator account](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-setup.png)

Enter the display name and login separately. Sign out and sign back in with the login. Before putting the server into service, run “docker restart helenatrix” for the CLI example. Wait for healthy and verify the same account works. If setup appears again, inspect the /data mount.

---

[Ports and HTTPS](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Network)
