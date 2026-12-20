[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Network) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Ports and HTTPS

|Service|Default|Reachability|
|---|---|---|
|Web|TCP 8080 / 8443|HTTP / HTTPS · management only|
|TFTP|UDP 69|Initial request; data uses a negotiated UDP port|
|FTP / explicit FTPS|TCP 21 + 50000–50100|Control + passive data|
|SFTP|TCP 2222|SSH file transfer; separate from host SSH|
|API|TCP 8081|Loopback only · never proxy|

The table lists defaults, not a firewall allowlist. Open only required services for specific client networks. Do not expose MariaDB: the all-in-one container uses a Unix socket.

## HTTPS

1. Keep a local recovery session open. Check TCP 8443 and the certificate for the exact hostname or IP first.

2. On first startup the container creates a self-signed certificate if none exists. HELENATRIX_TLS_IP can add an IP at creation; changing it later does not reissue the certificate. For trusted HTTPS provision matching server.crt and server.key in /data/tls with restricted permissions, back up the originals and restart during maintenance.

3. Set the web protocol to HTTPS in Configuration. Open https://console.example.org:8443 with your actual hostname, check the trust chain and sign in again. Test API access and update OIDC redirect URLs.

With a reverse proxy verify the public host, port and scheme, redirects and upload limits. Never forward port 8081. Web TLS and FTPS certificates are separate.


## Test HTTPS from your workstation

![Test HTTPS from your workstation](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-https.png)

Record the hostname and target port before switching. Check the name against the certificate. Open the new HTTPS URL including the port in a second window. For a timeout check the firewall and listener first; for certificate warnings check the name and chain of trust.

---

[Install with Docker](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Install) · [File manager and storage](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Files)
