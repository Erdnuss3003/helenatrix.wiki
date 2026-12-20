[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Users) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Users and administration

![Users and administration](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-users.png)

## Accounts

- **Users:** create a named account, set a display name, username, initial password and account type. Use a standard account unless administration is needed. Verify access in a separate session.
- Disable an account to suspend access. Review its tokens and automated jobs before deleting it. Keep a second tested local administrative route. Review the audit log after password, account or permission changes.
- **Configuration:** choose English or German, save and reload. Change one service at a time. Stop accepting requests before maintenance and wait for active transfers to finish. A service restart is not a container restart.
## Routine

Daily: compare completed transfers with scheduled jobs, investigate failures and check the age of both backup and restore test. Weekly: verify free space, access rules, certificates and expiring tokens. After changes: test one allowed and one denied operation.


## Verify a user account

Create a test account of type User. Sign in in a private window and check that user administration is unavailable. Disable the account in the administrator window and attempt a fresh login. It must fail.

---

[TFTP, FTP, FTPS and SFTP](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Protocols) · [Single sign-on with OIDC](https://github.com/Erdnuss3003/helenatrix/wiki/EN-SSO)
