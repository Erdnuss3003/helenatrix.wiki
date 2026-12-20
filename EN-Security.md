[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Security) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Security and troubleshooting

Keep admin traffic separate from device traffic. Prefer SFTP or FTPS with verified keys or certificates. Limit TFTP and plaintext FTP to trusted segments. Restrict write access, use independent credentials and keep a protected offline backup.

## Symptom → check

- **No console:** check container health, logs, port conflicts and the correct scheme. If setup appears unexpectedly verify the original volume. For session expiry check cookies, browser origin, proxy and clock before resetting a password.
- **API offline:** compare direct and proxied access. Check the web service and local backend. Do not solve this by opening TCP 8081.
- **Download denied:** check observed IP, protocol, account, first matching rule, target and case-sensitive path. **Upload fails:** also check the upload switch, quota, disk space, write access, size and overwrite policy.
- **FTP login works but listing stalls:** check passive addresses, NAT, port range and list permission. **SFTP stops at login:** verify the listener, account, fingerprint and connection limit.
- **Backup missing:** check the configured subdirectory, job result, available space, mount and permissions. A successful local archive does not prove a remote upload or a restore succeeded.
## Incident

Record time zone, version, symptoms and affected protocols. Restrict the affected access, preserve evidence and rotate compromised credentials. Administrators can open /support.php directly; it is no longer in the menu. Review the preview and downloaded archive manually. Do not post secrets, internal addresses or private logs to public issues.


## Narrow down an incident

![Narrow down an incident](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-index.png)

Record the time, service status and active transfers. Compare the last backup timestamp with the last successful recovery test. An older test does not validate a newer archive. Redact internal names and addresses before sharing screenshots.

---

[Updates and migration](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Upgrade) · [API examples and authentication](https://github.com/Erdnuss3003/helenatrix/wiki/EN-API)
