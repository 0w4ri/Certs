# 03 – Introduction to Networking

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 3 von 20 |
| Schwierigkeit / Typ | Fundamental / Allgemein |
| Abschnitte | 21 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/introduction-to-networking) |
| Status | ✅ fertig (laut Academy, Stand 2026-12-05) |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [x] 01 Networking Overview
- [x] 02 Network Types
- [x] 03 Networking Topologies
- [x] 04 Proxies
- [x] 05 Networking Models
- [x] 06 The OSI Model
- [x] 07 The TCP/IP Model
- [x] 08 Network Layer
- [x] 09 IPv4 Addresses
- [x] 10 Subnetting
- [x] 11 MAC Addresses
- [x] 12 IPv6 Addresses
- [x] 13 Networking Key Terminology
- [x] 14 Common Protocols
- [x] 15 Wireless Networks
- [x] 16 Virtual Private Networks
- [x] 17 Vendor Specific Information
- [x] 18 Key Exchange Mechanisms
- [x] 19 Authentication Protocols
- [x] 20 TCP/UDP Connections
- [x] 21 Cryptography

## Kernaussagen (eigene Worte)

> Vorbereitet beim erneuten Lesen der Academy-Abschnitte (2026-12-05), in eigenen Worten. Modul ist laut Academy abgeschlossen; die Notizen dienen als Wiederholung. Stellen mit „Hinweis“ sind eigene Ergänzungen bzw. Korrekturen, keine Academy-Aussagen.

**Warum Netzwerkwissen für Security zählt**
- Netzwerkfehler sind oft still: Wer die Topologie nicht versteht, hält ein Ziel für „offline“, obwohl es nur in einem anderen Subnetz liegt (Beispiel im Modul: Pentester mit falscher /24-Maske in einem /25-Netz).
- Segmentierung ist Verteidigung: kleine Netze mit ACLs dazwischen machen ungewöhnlichen Verkehr sichtbar („Warum spricht das Druckernetz mit dem Internet?“).
- Empfohlene Trennung: Webserver in die DMZ, Workstations in ein eigenes Netz (ideal mit Host-Firewall untereinander), Switches/Router in ein Admin-Netz, IP-Telefone eigenes Netz (Abhören, Latenz/QoS), Drucker eigenes Netz (Drucker können Windows-Clients zur NTLM-Anmeldung bringen und sind gute Persistenz-Orte).

**Netztypen, Topologien, Proxies**
- Praxisbegriffe: WAN, LAN, WLAN, VPN. Buchbegriffe: GAN, MAN, PAN/WPAN (Bluetooth, ZigBee, Z-Wave).
- VPN-Arten: Site-to-Site (Netz zu Netz), Remote Access (virtuelles Interface, z. B. OpenVPN-TUN für die HTB-Labs), SSL-VPN (im Browser, z. B. Pwnbox). Split-Tunnel: nur bestimmte Netze laufen durchs VPN – praktisch für Labs, für Firmen riskant, weil Malware-Verkehr am Monitoring vorbeigeht.
- Topologien: Punkt-zu-Punkt, Bus, Stern, Ring (Token), Mesh (voll/teilweise), Baum, Hybrid, Daisy Chain. Physische und logische Topologie können sich unterscheiden.
- Proxy = Vermittler, der den Inhalt sieht (sonst nur Gateway), meist Schicht 7. Forward Proxy (ausgehend, Webfilter), Reverse Proxy (eingehend, z. B. Cloudflare, WAF wie ModSecurity), transparent oder explizit konfiguriert.

**Modelle und Kapselung**
- OSI (7 Schichten, Referenz) vs. TCP/IP (4 Schichten, Praxis). Jede Schicht ergänzt beim Senden ihren Header (PDU), der Empfänger entfernt sie in umgekehrter Reihenfolge.
- TCP/IP-Aufgaben: Adressierung und Routing (IP), Fehler- und Flusskontrolle (TCP), Anwendungsunterscheidung (Ports), Namensauflösung (DNS).

![OSI als Denkmodell, TCP/IP als gelebte Praxis – mit Protokollen, Geräten und Dateneinheit je Schicht.](img/osi-tcpip.svg)
*Abb.: OSI als Denkmodell, TCP/IP als gelebte Praxis – mit Protokollen, Geräten und Dateneinheit je Schicht.*

![Kapselung: Jede Schicht setzt ihren Header vor die Daten der Schicht darüber.](img/kapselung.svg)
*Abb.: Kapselung: Jede Schicht setzt ihren Header vor die Daten der Schicht darüber.*

**Adressierung**
- IPv4: 32 Bit, Netz- und Hostteil, Netzadresse (Hostbits 0), Broadcast (Hostbits 1), Gateway meist erste oder letzte nutzbare Adresse. Klassen A–E sind historisch, heute CIDR.
- Subnetting im Kopf: am CIDR-Wert ablesen, welches Oktett sich ändert (/8, /16, /24, /32 als Grenzen); Rest = CIDR mod 8; Blockgröße = 256 / 2^Rest. Nutzbare Hosts = Blockgröße − 2.
- MAC: 48 Bit, OUI + Geräteteil; Bits im ersten Oktett unterscheiden Unicast/Multicast und global/lokal verwaltet. MAC-Adressen sind fälschbar → nie alleinige Sicherheitsgrundlage.
- ARP löst IP zu MAC auf und ist manipulierbar (ARP-Spoofing → Man-in-the-Middle). Schutz: verschlüsselte Protokolle, Erkennung im Netz.
- IPv6: 128 Bit, Präfix + Interface-ID, Standard /64, kein Broadcast (dafür Multicast), Anycast, SLAAC, Kurzschreibweise nach RFC 5952 („::“ nur einmal).

![Eigenes Beispiel: ein /26 wird in vier /28 geteilt – zwei zusätzliche Netzbits, Blockgröße 16.](img/subnetting.svg)
*Abb.: Eigenes Beispiel: ein /26 wird in vier /28 geteilt – zwei zusätzliche Netzbits, Blockgröße 16.*

**Protokolle**
- TCP verbindungsorientiert (Drei-Wege-Handshake, zuverlässig), UDP verbindungslos (schnell, ohne Zustellgarantie).
- ICMP für Status und Fehler; TTL wird je Router um 1 verringert. Standard-TTLs (Windows 128, Linux/macOS 64, Solaris 255) geben einen Hinweis aufs Betriebssystem, sind aber änderbar.
- IP-ID-Feld: fortlaufende IDs von zwei verschiedenen IP-Adressen deuten auf denselben Host hin.
- Traceroute nutzt steigende TTL-Werte und wertet die „Time Exceeded“-Antworten aus. *Hinweis:* Linux-`traceroute` sendet standardmäßig UDP, Windows-`tracert` ICMP Echo; TCP-SYN ist eine Option.
- VoIP/SIP (5060/5061): Methoden INVITE, ACK, BYE, CANCEL, REGISTER, OPTIONS; OPTIONS eignet sich zur Benutzer-Enumeration. Cisco-Telefonkonfigurationen (`SEP….cnf`) können Details verraten.

**WLAN, VPN, Hersteller**
- WEP ist gebrochen (kleiner IV, RC4, CRC über Klartext). Mindestens WPA2, besser WPA3; im Unternehmen WPA-Enterprise mit RADIUS. EAP-Varianten: LEAP schwach, PEAP mit TLS-Tunnel besser, EAP-TLS mit Zertifikaten am stärksten.
- Ein versteckter SSID-Name ist kein echter Schutz (steht trotzdem in Verbindungsframes), MAC-Filter lassen sich mit gefälschten MACs umgehen. Deauth/Disassociation-Frames trennen Clients und bereiten MITM vor.
- IPsec: AH = Integrität ohne Verschlüsselung (IP-Protokoll 51), ESP = Verschlüsselung (IP-Protokoll 50, mit NAT-T in UDP 4500), IKE über UDP 500. Transport-Modus schützt nur die Nutzlast, Tunnel-Modus das ganze Paket. PPTP (TCP 1723) gilt als unsicher.
- VLANs teilen einen Switch logisch in Broadcast-Domänen; je VLAN ein Subnetz. Access-Port = ein VLAN, Trunk = mehrere (802.1Q-Tag, 12-Bit-VLAN-ID → 4094 nutzbare IDs). Angriffe: VLAN Hopping über DTP (Host spielt Switch) und Double Tagging (nur aus dem Native VLAN). VXLAN erweitert auf 16 Mio. Segmente.
- CDP-Pakete verraten Gerätename, IP, Port, IOS-Version und Plattform – Recon-Goldgrube, wenn nicht abgeschaltet.

**Krypto und Authentifizierung**
- Symmetrisch (ein Schlüssel; DES veraltet mit effektiv 56 Bit, 3DES Übergang, AES-128/192/256 Standard) vs. asymmetrisch (Schlüsselpaar; RSA, ECC; löst das Schlüsselverteilungsproblem, ermöglicht Signaturen).
- Schlüsselaustausch: Diffie-Hellman ohne Authentifizierung MITM-anfällig; ECDH effizienter, mit Forward Secrecy. IKE Main Mode (mit Identitätsschutz) vs. Aggressive Mode (schneller, ohne Identitätsschutz).
- Betriebsarten: ECB vermeiden (Muster bleiben sichtbar), CBC, CFB, OFB, CTR, GCM (Vertraulichkeit + Integrität). *Hinweis:* Moderne TLS-Verbindungen nutzen meist AES-GCM oder ChaCha20-Poly1305; BitLocker nutzt AES-CBC bzw. seit Windows 10 XTS-AES – die Zuordnungen im Modul sind teils ungenau, beim Lernen auf das Prinzip achten.
- Authentifizierungsverfahren im Überblick: Kerberos (Tickets, KDC), TLS, OAuth (Autorisierung), OpenID/SAML (Identität/SSO), MFA/2FA, FIDO, PKI, PAP (Klartext!), CHAP, EAP.

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| FQDN / URL | Vollständiger Hostname / vollständige Adresse einer Ressource inkl. Schema, Pfad, Parametern |
| DMZ | Netzsegment für aus dem Internet erreichbare Dienste |
| Split-Tunnel | Nur ausgewählte Routen laufen durch das VPN |
| PDU / Kapselung | Dateneinheit einer Schicht / Header je Schicht beim Senden hinzufügen |
| CIDR | Präfixlänge statt Netzklasse, z. B. /26 |
| OUI | Herstellerkennung in der MAC (erste 24 Bit) |
| ARP-Spoofing | Gefälschte ARP-Antworten lenken Verkehr über den Angreifer |
| SLAAC | Automatische IPv6-Adresskonfiguration ohne DHCP |
| Anycast | Eine Adresse, mehrere Empfänger, der nächstgelegene antwortet |
| TTL | Lebensdauer eines Pakets in Hops |
| IP-ID | 16-Bit-Kennung im IP-Header (Fragmente; Hinweis auf gleiche Hosts) |
| ISN | Anfangs-Sequenznummer einer TCP-Verbindung (Ziel von Blind Spoofing) |
| Access-/Trunk-Port | Ein VLAN / mehrere VLANs über einen Link |
| 802.1Q | Standard für VLAN-Tags im Ethernet-Frame |
| DTP | Cisco-Protokoll zur automatischen Trunk-Aushandlung (Angriffsfläche für VLAN Hopping) |
| AH / ESP | IPsec-Integrität / IPsec-Verschlüsselung |
| Forward Secrecy | Alte Sitzungen bleiben sicher, auch wenn ein Langzeitschlüssel später kompromittiert wird |
| PSK | Vorab geteilter Schlüssel |

## Befehle und Tools (Merkzettel)

```bash
# Linux
ip a                                        # Interfaces und Adressen
sudo modprobe 8021q && lsmod | grep 8021    # VLAN-Modul laden/prüfen
sudo ip link add link eth0 name eth0.20 type vlan id 20   # VLAN-Interface anlegen
sudo ip addr add <IP>/<CIDR> dev eth0.20 && sudo ip link set up eth0.20
ping -c 1 -R <ziel>                         # Record-Route-Option anzeigen
traceroute <ziel>                           # Weg über die Hops
tshark -r <datei.pcapng> -T fields -e vlan.id | sort -n -u   # VLAN-IDs in einem Mitschnitt
telnet <ziel>                               # Banner prüfen (z. B. Cisco "User Access Verification")
```

```powershell
# Windows
Get-NetAdapter | Format-Table -AutoSize
Get-NetAdapterAdvancedProperty -DisplayName "vlan id"
Set-NetAdapter -Name "<Adapter>" -VlanID <ID>
```

- Wireshark-Filter: `vlan`, `vlan.id == <ID>`
- Werkzeuge, die genannt werden: Wireshark/tshark, tcpdump, Ettercap (ARP-Spoofing), Yersinia (VLAN/DTP), Scapy (Pakete bauen), Burp Suite (Proxy), Chisel/sshuttle (Pivoting), Suricata/Snort (IDS).

**Ports zum Auswendiglernen:** FTP 20/21 · SSH/SCP 22 · Telnet 23 · SMTP 25 · DNS 53 · DHCP 67/68 · TFTP 69 · HTTP 80 · Kerberos 88 · POP3 110 · NFS 111/2049 · NTP 123 · RPC/NetBIOS 135, 137–139 · IMAP 143 · SNMP 161/162 · LDAP 389 · HTTPS 443 · SMB 445 · IKE 500 · Syslog 514 · MSSQL 1433/1434 · Oracle 1521 · PPTP 1723 · MySQL 3306 · RDP 3389 · SIP 5060/5061 · PostgreSQL 5432 · VNC 5900 · X11 6000+

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

- Subnetting üben: Für zufällige Adressen mit /25 bis /30 Netz, Broadcast, ersten/letzten Host und Hostzahl im Kopf bestimmen und mit `ipcalc` gegenprüfen.
- Eigenes Beispiel /27: Blockgröße 32 → Netze bei .0, .32, .64, … ; je 30 nutzbare Hosts.
- Hex/Binär-Umrechnung einmal von Hand für die eigene IP und Subnetzmaske durchspielen.

## Bezug zu Studium und Projekten

- Homelab: Die Docker-Netze auf dem VPS sind ein kleines Segmentierungsbeispiel – nur Caddy ist nach außen offen, n8n und Postgres hängen dahinter (Reverse Proxy + interne Dienste).
- Homelab: Der VPS-Zugang per SSH (Port 22) und HTTPS (443) entspricht genau den Diensten, die von außen sichtbar sein sollten; alles andere gehört hinter die Firewall.

## Offene Fragen

_noch offen_
