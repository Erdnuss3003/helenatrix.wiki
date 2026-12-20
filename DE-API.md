[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [English](https://github.com/Erdnuss3003/helenatrix/wiki/EN-API) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# API-Beispiele und Authentifizierung

Verwende die Adresse der Weboberfläche plus **/api/v1**. Die PHP-Webschicht authentifiziert das Token und leitet erlaubte Anfragen weiter. Die interne Go-API ist kein Kundenendpunkt.

1. Unter Benutzer ein befristetes Zugriffstoken für die Integration nur mit system:read erzeugen. Einmalig in einen Secret-Speicher kopieren. HELENATRIX_TOKEN daraus bereitstellen, nicht in Skripten einchecken.

2. Beispielhost durch den tatsächlichen Namen ersetzen und ein vertrauenswürdiges Zertifikat verwenden.

~~~bash
base=https://console.example.org:8443/api/v1
curl -fsS -H "Authorization: Bearer ${HELENATRIX_TOKEN}" "$base/system/status"
~~~

~~~powershell
$base = 'https://console.example.org:8443/api/v1'
$headers = @{ Authorization = "Bearer $env:HELENATRIX_TOKEN" }
Invoke-RestMethod -Uri "$base/system/status" -Headers $headers
~~~

3. Token und Besitzer müssen aktiv sein, das Ablaufdatum darf nicht überschritten sein. Für normale Benutzer sind nur system:read, transfers:read, files:read, files:write und storages:read möglich. Nur nötige Teilmenge vergeben. Ungenutzte Tokens deaktivieren, überholte löschen.

## Beispiel Sicherung

Separates Token eines Administrators mit backups:write und backups:read verwenden. POST startet eine echte Sicherung. Erst Auftragsstatus, dann Archivliste prüfen.

~~~bash
curl -fsS -H "Authorization: Bearer $HELENATRIX_TOKEN" -H 'Content-Type: application/json' -d '{"action":"create"}' "$base/backups/actions"
curl -fsS -H "Authorization: Bearer $HELENATRIX_TOKEN" "$base/backups/operation"
curl -fsS -H "Authorization: Bearer $HELENATRIX_TOKEN" "$base/backups"
~~~

## Fehler

401: Token fehlt, abgelaufen oder inaktiv. 403: Recht oder Besitzerrolle fehlt. 404: Methode und Pfad prüfen. 413: Inhalt zu groß. 428: Bestätigung oder Idempotenzschlüssel fehlt. 409: Konflikt oder wiederholter Schlüssel. 429: mehr als 600 Anfragen pro Token und Minute; Retry-After beachten. Destruktive Aktionen nicht blind wiederholen.


## Lesetoken testen

![Lesetoken testen](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/de-token.png)

Vergib für eine Statusabfrage nur `system:read` und ein Ablaufdatum. Teste `GET system/status`. Prüfe danach mit demselben Token, dass `GET users` keine Benutzerdaten liefert. Deaktiviere das Testtoken nach Abschluss.

---

[Sicherheit und Fehlerbehebung](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Security) · [API-Endpunkte und Berechtigungen](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Routes)
