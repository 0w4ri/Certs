# 02 – Network Foundations

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 2 von 20 |
| Schwierigkeit / Typ | Fundamental / Allgemein |
| Abschnitte | 12 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/network-foundations) |
| Status | ⬜ offen |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [ ] 01 Introduction to Networks
- [ ] 02 Network Concepts
- [ ] 03 Components of a Network
- [ ] 04 Network Communication
- [ ] 05 Dynamic Host Configuration Protocol (DHCP)
- [ ] 06 Network Address Translation (NAT)
- [ ] 07 Domain Name System (DNS)
- [ ] 08 Internet Architecture
- [ ] 09 Wireless Networks
- [ ] 10 Network Security
- [ ] 11 Data Flow Example
- [ ] 12 Skills Assessment

## Kernaussagen (eigene Worte)

> Vorbereitet beim Lesen der Academy-Abschnitte (2026-12-05), in eigenen Worten. Beim eigenen Durcharbeiten prüfen, kürzen, ergänzen.

**Grundlagen**
- Ein Netz besteht aus Knoten (Geräte), Verbindungen (Kabel oder Funk) und dem Zweck, Daten auszutauschen.
- LAN: kleiner Bereich, ein Betreiber, schnell. WAN: verbindet viele LANs über große Distanzen, viele Betreiber, langsamer. Das Internet ist das größte WAN. Das Modem ist die Brücke vom Heimnetz zum Netz des Providers.

**Schichtenmodelle**
- OSI (7 Schichten) ist das Denkmodell, TCP/IP (4 Schichten) das, was tatsächlich läuft. Merkhilfe für die Zuordnung: Link = OSI 1+2, Internet = 3, Transport = 4, Anwendung = 5–7.
- Jedes Gerät „lebt“ auf einer Schicht: Hub L1 (sendet an alle, veraltet), Switch L2 (leitet per MAC gezielt weiter), Router L3 (leitet per IP zwischen Netzen weiter).
- Beim Senden wird von oben nach unten verpackt (HTTP → TCP-Segment → IP-Paket → Ethernet/WLAN-Frame), beim Empfang in umgekehrter Reihenfolge ausgepackt.

**Adressen und Ports**
- MAC (L2, 48 Bit, hexadezimal): erste Hälfte = Hersteller (OUI), zweite Hälfte = Gerät. Gilt nur im lokalen Segment.
- IP (L3): IPv4 32 Bit, IPv6 128 Bit. Wird zugewiesen und kann wechseln.
- ARP verbindet beide Welten: „Wer hat IP x? Sag mir deine MAC.“ Für Ziele außerhalb des eigenen Netzes fragt der Rechner nach der MAC des Standard-Gateways.
- Ports (L4) trennen Dienste auf derselben IP: 0–1023 well-known, 1024–49151 registriert, 49152–65535 dynamisch (vom Client für die Antwort genutzt).

**Netzdienste**
- DHCP verteilt IP, Subnetzmaske, Gateway und DNS automatisch, Ablauf DORA, Adresse nur geliehen (Lease).
- NAT: private Adressen (RFC 1918) werden am Router auf die öffentliche IP umgeschrieben; die NAT-Tabelle merkt sich IP:Port-Paare für den Rückweg. Zuhause fast immer PAT (viele Geräte, eine IP). Nebeneffekt: Geräte sind von außen nicht direkt erreichbar – für einen eigenen Server braucht es Port-Forwarding.
- DNS: Namensauflösung über Cache → rekursiver Resolver → Root → TLD → autoritativer Server.

![PAT/NAT: Viele private Geräte teilen sich eine öffentliche IP – die Tabelle merkt sich, wer was angefragt hat.](img/nat.svg)
*Abb.: PAT/NAT: Viele private Geräte teilen sich eine öffentliche IP – die Tabelle merkt sich, wer was angefragt hat.*

**Architekturen**
- P2P (jeder ist Client und Server), Client-Server mit Schichten (1-, 2-, 3-, N-Tier), Hybrid (zentrale Anmeldung, Daten direkt zwischen Teilnehmern), Cloud (fünf NIST-Merkmale), SDN (Steuerung zentral im Controller, Weiterleitung in den Geräten).
- Kernabwägung immer: zentrale Kontrolle und einfache Verwaltung vs. Single Point of Failure.

**Funk**
- WLAN-Router = Router + Access Point. 2,4 GHz: mehr Reichweite, mehr Störungen. 5 GHz: schneller, kürzere Reichweite. Grundregel: niedrige Frequenz = weit, wenig Daten; hohe Frequenz = kurz, viel Daten.
- Mobilfunk: Zellen pro Mast, Übergabe zwischen Zellen (Base Station Controller), Makro- vs. Kleinzellen; Hotspot teilt Mobilfunk per WLAN.

**Netzwerksicherheit**
- Firewall-Arten: Paketfilter (L3/L4: IP, Port, Protokoll) → Stateful (kennt den Verbindungszustand, lässt nur Antworten auf eigene Anfragen herein) → Application/Proxy (bis L7, prüft Inhalte) → NGFW (alles plus DPI, IPS, App-Kontrolle).
- IDS erkennt und alarmiert, IPS erkennt und blockiert. Erkennung per Signatur (bekannte Muster) oder Anomalie (Abweichung vom Normalverhalten). Netzbasiert (NIDS/NIPS) oder hostbasiert (HIDS/HIPS). Platzierung: hinter der Firewall, in der DMZ oder auf dem Host.
- Best Practices: Least Privilege in den Regeln, Updates/Signaturen aktuell halten, Logs auswerten, Defense in Depth, regelmäßige Pentests.

**Gesamtablauf „Website aufrufen“** (der rote Faden des Moduls): WLAN verbinden (SSID, WPA2/3) → DHCP → DNS → Kapselung → ARP fürs Gateway → NAT am Router → Routing durchs Internet → Server-Firewall und Webserver → Antwort zurück, NAT rückwärts → Entkapseln → Browser rendert.

![Was beim Aufruf einer Website nacheinander passiert – der rote Faden von Network Foundations.](img/website-aufrufen.svg)
*Abb.: Was beim Aufruf einer Website nacheinander passiert – der rote Faden von Network Foundations.*

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| Knoten / Link | Gerät im Netz / Verbindung zwischen Geräten |
| ISP | Internetanbieter |
| OUI | Herstellerteil der MAC-Adresse (erste 24 Bit) |
| ARP | Ermittelt zur bekannten IP die MAC im lokalen Netz |
| DORA | DHCP-Ablauf Discover, Offer, Request, Acknowledge |
| Lease | Befristete Ausleihe einer IP-Adresse per DHCP |
| RFC 1918 | Private IPv4-Bereiche 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 |
| Static NAT / Dynamic NAT / PAT | 1:1 · aus einem Pool · viele Geräte über eine IP, unterschieden per Port |
| Rekursiver vs. autoritativer DNS-Server | Fragt für den Client herum / kennt die verbindliche Antwort für eine Zone |
| TLD | Top-Level-Domain (.com, .de) |
| Simplex / Halbduplex / Vollduplex | Nur eine Richtung · abwechselnd · gleichzeitig in beide Richtungen |
| Control Plane / Data Plane | Entscheidet, wohin Verkehr geht / leitet ihn tatsächlich weiter (SDN trennt beides) |
| DMZ | Eigenes Netzsegment für aus dem Internet erreichbare Server |
| NGFW | Next-Generation Firewall: Stateful plus Deep Packet Inspection, IPS, Anwendungskontrolle |
| SSID | Name eines WLANs |

## Befehle und Tools (Merkzettel)

| Zweck | Werkzeug |
|---|---|
| MAC-Adressen anzeigen (Windows) | `getmac` |
| Verbindungen und lauschende Ports anzeigen | `netstat` (Linux heute meist `ss`) |
| Host-Firewall unter Linux | `iptables` (z. B. Regel, die ICMP verwirft) |
| Router/Firewall-Distribution | pfSense |
| IDS/IPS | Suricata (beide Modi möglich) |

Standardports zum Auswendiglernen: HTTP 80, HTTPS 443, FTP 20/21, MSSQL 1433.

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

- Das Skills Assessment schaut sich die Netzwerktechnik der Academy-Labs selbst an (Loopback, Tunnel-Interface des VPN, Zielsystem). Antworten gehören nicht ins Repo.
- Eigene Übung: im Heimnetz die eigene Adresse, das Gateway und den DNS-Server ablesen und den Weg „Website aufrufen“ für den eigenen Laptop Schritt für Schritt mit echten Werten aufschreiben.

## Bezug zu Studium und Projekten

- Homelab: Der VPS hat eine öffentliche IP; Caddy nimmt 80/443 an und reicht an n8n weiter – ein kleines 3-Tier-Beispiel (Reverse Proxy → Anwendung → Postgres).
- Homelab: DuckDNS ist ein Beispiel für dynamisches DNS – der Name zeigt auf die IP des Servers.

## Offene Fragen

_noch offen_
