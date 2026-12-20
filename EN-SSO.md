[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-SSO) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Single sign-on with OIDC

SSO applies to the web console, not transfer clients. Keep a working local administrator and a second browser session open throughout setup.

1. Register a confidential web client with authorization code flow and RS256 signed ID tokens. Register the exact public callback, for example https://console.example.org:8443/oidc-callback.php. Include any real path prefix and omit the port if the public URL uses standard HTTPS.

2. **Keycloak:** use the realm issuer, e.g. https://id.example.org/realms/network. Map group membership into the ID token. **authentik:** link the OAuth2/OIDC provider to the application. Copy the actual issuer from discovery; it may include /application/o/helenatrix/. Do not enter the authorization endpoint.

3. Enter issuer, client ID, secret and button label under Configuration → SSO. Start with openid profile email. Defaults: preferred_username, name, email and groups. Groups can be an array or a space/comma-separated string. Match the exact administrator group including a leading slash if present.

4. Test discovery, save and sign in privately with a normal user and a group member. The role is recalculated at sign-in. An empty administrator group grants no automatic admin role. Remove the membership and sign in again to check demotion. Also test a disabled account and the local fallback.

Check clock, issuer, certificate trust, callback and claims separately. A provider change can change the issuer/subject pair; do not assume accounts are merged by email. Never include a real token or secret in a support request.


## Verify role mapping

![Verify role mapping](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-sso.png)

Keep a local administrator session open. In a private window test a regular user first, then the intended administrator group. If login succeeds but the role is wrong, compare the claim name, group path and synchronization settings. Start a fresh login after each change.

---

[Users and administration](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Users) · [Transfers, monitoring and syslog](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Monitor)
