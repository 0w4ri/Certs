# 08 – Web Requests

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 8 von 20 |
| Schwierigkeit / Typ | Fundamental / Allgemein |
| Abschnitte | 8 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/web-requests) |
| Status | ⬜ offen |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [ ] 01 HyperText Transfer Protocol (HTTP)
- [ ] 02 Hypertext Transfer Protocol Secure (HTTPS)
- [ ] 03 HTTP Requests and Responses
- [ ] 04 HTTP Headers
- [ ] 05 HTTP Methods and Codes
- [ ] 06 GET
- [ ] 07 POST
- [ ] 08 CRUD API

## Kernaussagen (eigene Worte)

> Vorbereitet am 2026-12-05 anhand der Abschnitte (Gliederung, Tabellen, gezeigte Befehle) und in eigenen Worten erklärt. Beispiele mit Platzhaltern statt Lab-Adressen und ohne Antworten.

- **HTTP** ist ein zustandsloses Anfrage-Antwort-Protokoll auf Schicht 7 (Standardport 80). Jede Anfrage steht für sich; „Zustand“ entsteht erst über Cookies, Tokens oder Sessions.
- **URL-Aufbau:** Schema (`http://`) · Benutzerangaben (`user:pass@`, selten und unsicher) · Host · Port · Pfad · Query-String (`?a=1&b=2`) · Fragment (`#teil`, wird nie an den Server geschickt).
- **Ablauf:** DNS-Auflösung (vorher Blick in `/etc/hosts` bzw. Cache) → Verbindung zum Port → Anfrage → Antwort mit Statuscode.
- **HTTPS** = HTTP in TLS (Port 443): Inhalte sind verschlüsselt, der Zielhost ist über DNS bzw. SNI aber weiterhin sichtbar. Beim Verbindungsaufbau wird das Zertifikat geprüft; `curl -k` überspringt die Prüfung (nur im Lab sinnvoll). HTTP-Downgrade-Angriffe sind ein Grund für HSTS.
- **Anfrage:** erste Zeile = Methode, Pfad, Version; dann Header; dann optional ein Body. **Antwort:** Version, Statuscode, Header, Body.
- **Header-Gruppen:**
  - allgemein: `Date`, `Connection`, `Cache-Control`
  - Inhalt (Entity): `Content-Type`, `Content-Length`, `Content-Encoding`, `Transfer-Encoding`, Boundary bei Multipart
  - Anfrage: `Host`, `User-Agent`, `Referer`, `Accept`, `Cookie`, `Authorization`, `X-Forwarded-For`
  - Antwort: `Server`, `Location`, `Set-Cookie`, `WWW-Authenticate`
  - Sicherheit: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `Access-Control-Allow-Origin` (CORS), `Referrer-Policy`
- **Methoden:** GET (lesen, Parameter in der URL), POST (Daten im Body), HEAD (nur Header), PUT (anlegen/ersetzen), PATCH (teilweise ändern), DELETE, OPTIONS (erlaubte Methoden erfragen).
- **Statuscodes:** 1xx Info, 2xx Erfolg (200), 3xx Umleitung (302 + `Location`), 4xx Client-Fehler (400, 401, 403, 404), 5xx Server-Fehler (500).
- **Authentifizierung:**
  - *Basic Auth*: Benutzer:Passwort Base64-kodiert im `Authorization`-Header – nur Kodierung, keine Verschlüsselung, also nur über HTTPS akzeptabel.
  - *Formular-Login + Cookie*: Server setzt nach erfolgreichem POST ein Session-Cookie; wer das Cookie hat, ist angemeldet (Grundlage für Session-Hijacking).
- **GET- vs. POST-Parameter:** GET-Parameter landen in URL, Verlauf und Server-Logs; POST transportiert im Body (auch JSON, dann `Content-Type: application/json`).
- **APIs und CRUD:** REST-artige APIs bilden Create/Read/Update/Delete auf POST/GET/PUT(PATCH)/DELETE ab. Ohne saubere Zugriffskontrolle kann jeder Daten ändern oder löschen – genau das macht APIs zu einem lohnenden Prüfziel.
- **Werkzeuge:** cURL für alles Skriptbare, Browser-DevTools (Netzwerk-Tab, „Copy as cURL“, Storage/Cookies, Konsole) zum Beobachten und Nachbauen von Anfragen.

![Bestandteile einer URL – das Fragment verlässt den Browser nie.](img/url.svg)
*Abb.: Bestandteile einer URL – das Fragment verlässt den Browser nie.*

![Anfrage und Antwort haben denselben Aufbau: Startzeile, Header, Leerzeile, Body.](img/http.svg)
*Abb.: Anfrage und Antwort haben denselben Aufbau: Startzeile, Header, Leerzeile, Body.*

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| URL / Query-String / Fragment | Adresse / `?`-Parameter / `#`-Teil (bleibt im Browser) |
| TLS-Handshake | Aushandlung von Verschlüsselung und Zertifikatsprüfung vor HTTP |
| HSTS | Header, der den Browser zwingt, nur HTTPS zu nutzen |
| Cookie / Session-ID | Kleine Daten beim Client / Kennung der Server-Sitzung |
| Basic Auth | Benutzer:Passwort Base64-kodiert im Authorization-Header |
| CRUD | Create, Read, Update, Delete |
| CORS | Regeln, welche fremden Ursprünge per Browser auf eine API zugreifen dürfen |
| X-Forwarded-For | Header mit der ursprünglichen Client-IP hinter Proxies (fälschbar) |

## Befehle und Tools (Merkzettel)

```bash
curl http://<ziel>/                       # GET, Body ausgeben
curl -O http://<ziel>/datei               # Datei unter gleichem Namen speichern
curl -s ...                               # ohne Fortschrittsanzeige
curl -I http://<ziel>/                    # nur Header (HEAD)
curl -i http://<ziel>/                    # Header + Body
curl -v http://<ziel>/                    # ausführlich: Anfrage und Antwort
curl -k https://<ziel>/                   # Zertifikatsprüfung aus (nur Lab)
curl -A 'Mozilla/5.0' http://<ziel>/      # User-Agent setzen
curl -u <user>:<pass> http://<ziel>/      # Basic Auth
curl -H 'Authorization: Basic <base64>' http://<ziel>/
curl 'http://<ziel>/search.php?q=wert'    # GET-Parameter
curl -X POST -d 'feld1=a&feld2=b' http://<ziel>/          # Formular-POST
curl -b 'PHPSESSID=<wert>' http://<ziel>/                 # Cookie mitsenden
curl -X POST -H 'Content-Type: application/json' -d '{"k":"v"}' http://<ziel>/api
curl -s http://<ziel>/api/objekt | jq                     # JSON lesbar machen
curl -X PUT|PATCH|DELETE ...                              # weitere CRUD-Methoden
```

Browser: `F12` → Netzwerk-Tab (Anfragen, Statuscodes, Header), Rechtsklick „Copy as cURL“, Storage → Cookies, Konsole.

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

- `echo -n 'user:pass' | base64` und zurück mit `base64 -d` zeigt, warum Basic Auth ohne TLS praktisch Klartext ist.
- Übung: eine öffentliche Test-API (z. B. eine eigene kleine API im Homelab) mit allen CRUD-Methoden per cURL ansprechen und die Statuscodes notieren.

## Bezug zu Studium und Projekten

- Homelab: Die n8n-Webhooks und die Cockpit-API sind genau solche HTTP-Schnittstellen; Header-Auth (`X-Alfred-Key`) und Basic Auth vor dem Cockpit sind Beispiele für die Authentifizierungsarten aus dem Modul. Werte gehören nie ins Repo.
- Homelab: Caddy setzt HTTPS automatisch; mit `curl -I` lassen sich die eigenen Sicherheits-Header prüfen.

## Offene Fragen

_noch offen_
