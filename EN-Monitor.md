[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Monitor) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Transfers, monitoring and syslog

![Transfers, monitoring and syslog](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-transfers.png)

**Live:** follow protocol, direction, client, transferred bytes, progress, speed and start time. If the total size is unknown, use the byte counter. **History:** look for matching completion or failure. A successful login is not a successful upload.

The dashboard shows five minutes of service metrics, not all host activity. Compare the same workload with docker stats helenatrix and disk space on the host. A flat chart while idle is normal. If all clients slow down, check shared bandwidth and disk; for one client compare its route and ACL.

## Syslog

1. Set destination, transport, port and facility to match the receiver. Save and send a test.

2. Check the receiver for timestamp, source and message, then trigger a harmless transfer. Check the selected input and time range before assuming loss. UDP has no delivery acknowledgement.

3. For recurring checks use an external client with a dedicated test storage and a small file. Compare checksums, latency and error rate. Alert on repeated failures or missed backups. No integrated load-test client is required.


## Verify log delivery

![Verify log delivery](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-syslog.png)

Record the time and send a test message. Search the receiver by sender and time window. If missing, compare destination port, transport and time zone. Then check whether a real test transfer can also be traced at the destination.

---

[Single sign-on with OIDC](https://github.com/Erdnuss3003/helenatrix/wiki/EN-SSO) · [Backup and recovery](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Backup)
