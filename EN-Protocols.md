[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Protocols) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# TFTP, FTP, FTPS and SFTP

## TFTP

Use only on restricted device networks. No user login or encryption. Set the bind address to a local interface, not the permitted client IP. The ACL determines who can connect. Check UDP 69 and the separate reply port.

- Defaults: 20 transfers, 3 seconds per response and a retry setting of 5. The maximum transfer duration is a separate overall limit. Zero disables that duration limit.
- Global and per-connection download limits use MiB/s. Start with one transfer and then test concurrent clients. A duration limit must allow for file size and shared bandwidth.
- For writes enable uploads explicitly, use a separate writable storage and grant upload in the ACL. The service caps an upload at 1 GiB. Keep overwrite off unless needed.
## FTP / FTPS

1. Create a transfer account with a storage and root directory, enable the account and assign only the required read/write permissions. This is not a web account.

2. In Configuration select the listener and control port. The passive range must not contain the control port. Make the data ports reachable from clients; a successful login alone does not test them.

3. Choose **required** for explicit FTPS and install a matching certificate and key. Optional also permits plaintext FTP. Disabled offers no TLS. Do not select implicit FTPS in the client.

4. Save, start the service and check status. Defaults: 100 connections, 1024 MiB file limit, 300 s idle, 30 s connection timeout; five login attempts in 300 s with 900 s blocking. Check the actual configured values.

## SFTP

SFTP uses SSH, not FTP over TLS. Enable the separate listener, normally TCP 2222, and use the shared transfer accounts. Defaults are 100 connections and 300 s for the timeout setting. Compare the SHA256 host fingerprint over a trusted channel before accepting it.

~~~bash
sftp -P 2222 operator@files.example.org
~~~

Test directory listing, download and upload only as permitted. A list operation needs its own ACL permission. If the fingerprint changes unexpectedly, stop and verify server identity. Outgoing SFTP backup copies are configured separately.


## TFTP: check service and access separately

![TFTP: check service and access separately](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-tftp.png)

Check the bind address and UDP port. Request a known file from the permitted network. If downloads work but uploads fail, check upload enablement, the upload ACL and target write protection.

## FTPS: login and data channel

![FTPS: login and data channel](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-ftp.png)

Verify the certificate in the client and list a directory after login. If only listing stalls, compare the passive port range with the firewall rules. Transfer a small file and compare sizes.

## SFTP: verify server identity

![SFTP: verify server identity](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-sftp.png)

Confirm the SSH host key fingerprint with the administrator over an independent channel. Reconnect after a restart. If the key changes unexpectedly, stop and check host key persistence.

---

[Access rules and first transfer](https://github.com/Erdnuss3003/helenatrix/wiki/EN-ACL) · [Users and administration](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Users)
