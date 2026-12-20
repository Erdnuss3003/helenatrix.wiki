[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-SSO) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Single Sign-on mit OIDC

SSO betrifft das Webinterface, nicht die Transferclients. Während der Einrichtung ein funktionierendes lokales Administratorkonto und eine zweite Browsersitzung bereithalten.

1. Vertraulichen Webclient mit Authorization Code Flow und RS256-signierten ID-Tokens registrieren. Die exakte öffentliche Callback-URL eintragen, etwa https://console.example.org:8443/oidc-callback.php. Tatsächliches Pfadpräfix berücksichtigen und bei Standard-HTTPS den Port weglassen.

2. **Keycloak:** Realm-Issuer nutzen, etwa https://id.example.org/realms/network. Gruppenmitgliedschaften ins ID-Token übernehmen. **authentik:** OAuth2/OIDC-Provider mit der Anwendung verbinden. Tatsächlichen Issuer aus Discovery übernehmen; er kann /application/o/helenatrix/ enthalten. Nicht den Autorisierungsendpunkt eintragen.

3. Issuer, Client-ID, Secret und Schaltflächentext unter Konfiguration → SSO eintragen. Mit openid profile email beginnen. Vorgaben: preferred_username, name, email und groups. Gruppen dürfen als Liste oder mit Leerzeichen bzw. Kommas getrennt vorliegen. Administratorgruppe einschließlich eines etwaigen führenden Schrägstrichs exakt abgleichen.

4. Discovery testen, speichern und in einem privaten Fenster normalen Benutzer und Gruppenmitglied anmelden. Die Rolle wird bei Anmeldung neu bestimmt. Leere Administratorgruppe vergibt keine automatische Adminrolle. Mitgliedschaft entfernen und nach neuer Anmeldung den Rechteentzug prüfen. Auch ein deaktiviertes Konto und lokalen Notzugang testen.

Uhrzeit, Issuer, Zertifikatsvertrauen, Callback und Claims getrennt prüfen. Ein Anbieterwechsel kann das Paar aus Issuer und Subject ändern; keine automatische Zusammenführung per E-Mail voraussetzen. Niemals echte Tokens oder Secrets in Supportanfragen aufnehmen.


## Rollenzuordnung prüfen

![Rollenzuordnung prüfen](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-sso.png)

Halte eine lokale Administratorsitzung offen. Teste in einem privaten Fenster zunächst einen normalen Benutzer, danach die vorgesehene Administratorgruppe. Stimmt die Rolle trotz erfolgreicher Anmeldung nicht, vergleiche Claim-Namen, Gruppenpfad und Synchronisierung. Teste nach jeder Änderung mit einer neuen Anmeldung.

---

[Benutzer und Administration](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Users) · [Transfers, Monitoring und Syslog](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Monitor)
