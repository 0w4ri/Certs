# 09 – Introduction to Web Applications

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 9 von 20 |
| Schwierigkeit / Typ | Fundamental / Allgemein |
| Abschnitte | 17 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/introduction-to-web-applications) |
| Status | ⬜ offen |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [ ] 01 Introduction
- [ ] 02 Web Application Layout
- [ ] 03 Front End vs. Back End
- [ ] 04 HTML
- [ ] 05 Cascading Style Sheets (CSS)
- [ ] 06 JavaScript
- [ ] 07 Sensitive Data Exposure
- [ ] 08 HTML Injection
- [ ] 09 Cross-Site Scripting (XSS)
- [ ] 10 Cross-Site Request Forgery (CSRF)
- [ ] 11 Back End Servers
- [ ] 12 Web Servers
- [ ] 13 Databases
- [ ] 14 Development Frameworks & APIs
- [ ] 15 Common Web Vulnerabilities
- [ ] 16 Public Vulnerabilities
- [ ] 17 Next Steps

## Kernaussagen (eigene Worte)

> Vorbereitet am 2026-12-05 anhand der Abschnitte (Gliederung, Tabellen, Listen) und in eigenen Worten erklärt. Keine Payloads aus den Übungen, keine Antworten.

**Was eine Webanwendung ausmacht**
- Webanwendung = interaktive Anwendung im Browser mit Server-Logik und Daten (im Gegensatz zu einer rein statischen Website). Vorteile: plattformunabhängig, zentral aktualisierbar. Nachteil aus Security-Sicht: sie ist aus dem Internet erreichbar und bietet viel Angriffsfläche.
- Typische Schwachstellenklassen, die das Modul zur Einordnung nennt: SQL-Injection, File Inclusion, ungeprüfter Datei-Upload, fehlerhafte Zugriffskontrolle.

**Aufbau**
- *Infrastruktur*: Client-Server; ein Server für alles; mehrere Server mit einer Datenbank; mehrere Server mit mehreren Datenbanken (Ausfallsicherheit, Trennung).
- *Komponenten*: Client, Server (Webserver, Anwendungslogik, Datenbank), Dienste (Microservices, Drittanbieter-Integrationen), Funktionen (Serverless).
- *Architektur*: drei Schichten – Präsentation (Browser), Anwendung (Logik, Zugriffskontrolle), Daten (Datenbank). Moderne Varianten: Microservices (viele kleine, unabhängige Dienste) und Serverless (Funktionen beim Cloud-Anbieter, keine eigene Server-Pflege).
- Sicherheitsprobleme entstehen oft nicht im Code, sondern in der Architektur, etwa wenn Zugriffskontrolle fehlt oder an der falschen Stelle sitzt.

**Front End**
- HTML (Struktur), CSS (Aussehen), JavaScript (Verhalten); dazu Frameworks wie React, Angular, Vue bzw. Bootstrap/Tailwind für CSS.
- URL-Kodierung: Sonderzeichen werden als `%XX` übertragen (z. B. Leerzeichen `%20` oder `+`, `'` = `%27`, `#` = `%23`). Wichtig, weil Payloads in URLs immer kodiert werden müssen.
- **Front-End-Schwachstellen:**
  - *Sensitive Data Exposure*: Kommentare, Zugangsdaten, interne Pfade oder Schlüssel im Quelltext der Seite (`Ctrl+U` / „Seitenquelltext“ lohnt sich immer). Gegenmittel: vor Auslieferung bereinigen, nichts Geheimes ins Front End.
  - *HTML-Injection*: ungefilterte Eingabe wird als HTML in die Seite übernommen (z. B. gefälschtes Login-Formular).
  - *XSS*: dasselbe mit JavaScript; Varianten reflected (über Parameter, sofort zurückgespielt), stored (im Server gespeichert, trifft alle Besucher), DOM-basiert (nur im Browser, über clientseitige Verarbeitung). Folge u. a. Cookie-Diebstahl.
  - *CSRF*: Eine fremde Seite lässt den Browser des angemeldeten Opfers eine Aktion auf der Zielanwendung ausführen. Schutz: Anti-CSRF-Tokens, SameSite-Cookies, Re-Authentifizierung bei kritischen Aktionen.
  - Grundprinzip der Abwehr: Eingaben **validieren** (stimmt das Format?) und **bereinigen/escapen** (unschädlich machen), zusätzlich Content Security Policy.

![Drei Schichten einer Webanwendung und die typischen Schwachstellen je Schicht.](img/architektur.svg)
*Abb.: Drei Schichten einer Webanwendung und die typischen Schwachstellen je Schicht.*

**Back End**
- Back-End-Server mit Betriebssystem und Webserver, Datenbank und Framework. Bekannte Stacks: LAMP (Linux, Apache, MySQL, PHP), WAMP (Windows statt Linux), XAMPP (plattformübergreifend), MAMP (macOS), „WINS“ (Windows, IIS, .NET, SQL Server).
- Webserver: Apache (verbreitet, Module, oft mit PHP), NGINX (sehr performant, oft als Reverse Proxy), IIS (Windows, .NET). Statuscodes zum Merken: 200, 301, 302, 400, 401, 403, 404, 405, 408, 500, 502, 504.
- Datenbanken: relational/SQL (MySQL, MSSQL, Oracle, PostgreSQL; Tabellen, Schlüssel, Beziehungen) vs. NoSQL (MongoDB, Elasticsearch, Cassandra; Key-Value, Dokumente, Wide-Column, Graph).
- Frameworks (Laravel, Express, Django, Rails …) und APIs: Query-Parameter, SOAP (XML, streng strukturiert) und REST (Ressourcen über URL-Pfade und HTTP-Methoden, meist JSON).
- **Back-End-Schwachstellen:** fehlerhafte Authentifizierung/Zugriffskontrolle, bösartiger Datei-Upload (z. B. Web-Shell), Command Injection (Eingabe landet in einem Systembefehl), SQL-Injection (Eingabe landet in einer Datenbankabfrage).
- **Öffentliche Schwachstellen:** veraltete Komponenten haben oft bekannte CVEs mit öffentlichen Exploits. Bewertung über CVSS (v3: None 0, Low 0,1–3,9, Medium 4–6,9, High 7–8,9, Critical 9–10).
- Häufige Entwicklerfehler (Liste im Modul, sinngemäß): ungeprüfte Daten in die DB lassen, Sicherheit erst am Ende, Klartext-Passwörter, schwache Passwörter, unverschlüsselte Daten, zu viel Vertrauen in den Client, ungeprüfter Fremdcode, fest eingebaute Hintertür-Konten, „Layer 8“ (Mensch) ignorieren, WAF falsch konfiguriert.
- OWASP Top 10 als Referenzliste (u. a. Broken Access Control, Cryptographic Failures, Injection, Insecure Design, Security Misconfiguration, Vulnerable and Outdated Components, Identification and Authentication Failures, Software and Data Integrity Failures, Security Logging and Monitoring Failures, SSRF).

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| Front End / Back End | Was im Browser läuft / was auf dem Server läuft |
| Microservice | Kleiner, eigenständiger Dienst mit einer Aufgabe |
| Serverless | Code-Funktionen beim Cloud-Anbieter ohne eigene Serververwaltung |
| URL-Kodierung | Sonderzeichen als `%XX` |
| XSS (reflected/stored/DOM) | Eingeschleustes JavaScript, sofort / gespeichert / nur im Browser verarbeitet |
| CSRF | Fremdgesteuerte Aktion im Namen eines angemeldeten Nutzers |
| SQLi / Command Injection | Eingabe wird Teil einer DB-Abfrage / eines Systembefehls |
| Web-Shell | Hochgeladenes Skript, das Befehle auf dem Server ausführt |
| CVE / CVSS | Kennung einer bekannten Schwachstelle / Schweregrad-Bewertung |
| SOAP / REST | XML-basierte Schnittstelle / ressourcenorientierte HTTP-Schnittstelle |
| OWASP Top 10 | Rangliste der häufigsten Web-Risiken |

## Befehle und Tools (Merkzettel)

```bash
curl -I https://<ziel>        # Server-Header, Statuscode
curl https://<ziel>           # Quelltext holen
```

- Browser: `Ctrl+U` (Quelltext), `F12` (DevTools: Elemente, Konsole, Netzwerk, Storage).
- URL kodieren/dekodieren: Burp Decoder, CyberChef oder z. B. `python3 -c "import urllib.parse,sys;print(urllib.parse.quote(sys.argv[1]))" "<text>"`.
- Nachschlagen: OWASP Top 10, CVE-Datenbanken, CVSS-Rechner.

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

- Übung: Quelltext einer eigenen Testseite auf vergessene Kommentare und Pfade prüfen.
- Übung: Für eine eigene Formularseite aufschreiben, welche Eingaben validiert (Format) und welche escaped (Ausgabe) werden müssen.

## Bezug zu Studium und Projekten

- Homelab: Das Cockpit (Caddy → n8n-Webhook → Vault) ist eine kleine Webanwendung mit Front End, API und „Datenebene“; Basic Auth und Header-Auth sind die Zugriffskontrolle. Lohnt sich als eigenes Übungsobjekt für die Fragen aus diesem Modul.
- WinfToSlay/CarShow-Projekte: Wo es Web-Oberflächen gibt, gelten dieselben Front-End-Regeln (keine Geheimnisse im Client).

## Offene Fragen

_noch offen_
