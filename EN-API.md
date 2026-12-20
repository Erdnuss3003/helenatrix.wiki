[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-API) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# API examples and authentication

Use the web console origin plus **/api/v1**. The PHP web layer authenticates the token and forwards permitted requests. The internal Go API is not the integration endpoint.

1. In Users create an expiring access token for a dedicated integration with just system:read. Copy it once to a secret store. Supply HELENATRIX_TOKEN from that store, never from committed scripts.

2. Replace the example hostname and use a trusted certificate.

~~~bash
base=https://console.example.org:8443/api/v1
curl -fsS -H "Authorization: Bearer ${HELENATRIX_TOKEN}" "$base/system/status"
~~~

~~~powershell
$base = 'https://console.example.org:8443/api/v1'
$headers = @{ Authorization = "Bearer $env:HELENATRIX_TOKEN" }
Invoke-RestMethod -Uri "$base/system/status" -Headers $headers
~~~

3. A token must be active, unexpired and owned by an active account. Standard owners are restricted to system:read, transfers:read, files:read, files:write and storages:read. Grant only the subset needed. Disable unused tokens and delete obsolete ones.

## Backup example

Use a separate administrator-owned token with backups:write and backups:read. The POST starts a real job. Poll the operation before checking the archive list.

~~~bash
curl -fsS -H "Authorization: Bearer $HELENATRIX_TOKEN" -H 'Content-Type: application/json' -d '{"action":"create"}' "$base/backups/actions"
curl -fsS -H "Authorization: Bearer $HELENATRIX_TOKEN" "$base/backups/operation"
curl -fsS -H "Authorization: Bearer $HELENATRIX_TOKEN" "$base/backups"
~~~

## Errors

401: token missing, expired or inactive. 403: scope or owner role insufficient. 404: check method and route. 413: body too large. 428: confirmation or idempotency key missing. 409: conflict or repeated key. 429: more than 600 requests per token per minute; respect Retry-After. Do not blindly retry destructive requests.


## Test a read-only token

![Test a read-only token](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-token.png)

For a status check grant only `system:read` and set an expiry date. Test `GET system/status`. With the same token verify that `GET users` returns no user data. Disable the test token when done.

---

[Security and troubleshooting](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Security) · [API routes and permissions](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Routes)
