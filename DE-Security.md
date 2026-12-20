[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Security) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Sicherheit und Fehlerbehebung

Verwaltungs- und Geräteverkehr trennen. SFTP oder FTPS mit geprüften Schlüsseln bzw. Zertifikaten bevorzugen. TFTP und Klartext-FTP auf vertrauenswürdige Segmente begrenzen. Schreibrechte einschränken, getrennte Zugangsdaten nutzen und geschützte Offline-Kopie aufbewahren.

## Symptom → Prüfung

- **Keine Oberfläche:** Containerzustand, Logs, Portkonflikte und Protokoll prüfen. Bei unerwarteter Ersteinrichtung ursprüngliches Volume kontrollieren. Bei Sitzungsablauf Cookies, Browseradresse, Proxy und Uhr vor einem Passwortwechsel prüfen.
- **API offline:** direkten und weitergeleiteten Zugriff vergleichen. Webdienst und lokales Backend prüfen. Nicht TCP 8081 öffnen.
- **Download verweigert:** sichtbare IP, Protokoll, Konto, erste passende Regel, Ziel und Groß-/Kleinschreibung prüfen. **Upload scheitert:** zusätzlich Upload-Schalter, Quota, freien Platz, Schreibrecht, Größe und Überschreibschutz prüfen.
- **FTP-Anmeldung klappt, Liste hängt:** Passivadresse, NAT, Portbereich und Listenrecht prüfen. **SFTP-Anmeldung scheitert:** Listener, Konto, Fingerabdruck und Verbindungslimit kontrollieren.
- **Sicherung fehlt:** Unterordner, Auftragsergebnis, freien Platz, Mount und Rechte prüfen. Ein lokales Archiv belegt weder externe Übertragung noch Wiederherstellung.
## Vorfall

Zeitzone, Version, Symptome und betroffene Protokolle notieren. Zugriff eingrenzen, Nachweise sichern und betroffene Zugangsdaten austauschen. Administratoren können /support.php direkt öffnen; der Menüeintrag entfällt. Vorschau und heruntergeladenes Archiv manuell prüfen. Keine Secrets, internen Adressen oder privaten Logs in öffentliche Issues stellen.


## Störung eingrenzen

![Störung eingrenzen](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-index.png)

Notiere Zeitpunkt, Dienststatus und aktive Transfers. Vergleiche den letzten Backup-Zeitpunkt mit dem letzten erfolgreichen Wiederherstellungstest. Ein älterer Test bestätigt kein neueres Archiv. Entferne vor der Weitergabe von Screenshots interne Namen und Adressen.

---

[Updates und Migration](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Upgrade) · [API-Beispiele und Authentifizierung](https://github.com/Erdnuss3003/helenatrix/wiki/DE-API)
