# 16 – Intro to Network Traffic Analysis

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 16 von 20 |
| Schwierigkeit / Typ | Medium / Allgemein |
| Abschnitte | 15 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/intro-to-network-traffic-analysis) |
| Status | ⬜ offen |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [ ] 01 Network Traffic Analysis
- [ ] 02 Networking Primer - Layers 1-4
- [ ] 03 Networking Primer - Layers 5-7
- [ ] 04 The Analysis Process
- [ ] 05 Analysis in Practice
- [ ] 06 Tcpdump Fundamentals
- [ ] 07 Capturing With Tcpdump (Fundamentals Labs)
- [ ] 08 Tcpdump Packet Filtering
- [ ] 09 Interrogating Network Traffic With Capture and Display Filters
- [ ] 10 Analysis with Wireshark
- [ ] 11 Familiarity With Wireshark
- [ ] 12 Wireshark Advanced Usage
- [ ] 13 Packet Inception, Dissecting Network Traffic With Wireshark
- [ ] 14 Guided Lab: Traffic Analysis Workflow
- [ ] 15 Decrypting RDP connections

## Kernaussagen (eigene Worte)

> Vorbereitet am 2026-12-05 anhand der Abschnitte (Gliederung, Listen, gezeigte Befehle) und in eigenen Worten erklärt. Lab-Zugangsdaten, IPs, Task-Antworten und Funde aus den PCAPs stehen bewusst nicht hier.

**Wozu Network Traffic Analysis (NTA)**
- Verkehr mitschneiden und auswerten, um eine **Baseline** des Normalbetriebs zu kennen, Abweichungen zu erkennen (z. B. Malware-Kommunikation, Scans, unerlaubte Protokolle) und Vorfälle nachträglich zu untersuchen.
- Werkzeuge: tcpdump, TShark, Wireshark, Termshark, ngrep, tcpick; Zugang zum Verkehr über Network TAPs oder SPAN-/Mirror-Ports; Weiterverarbeitung in Elastic Stack/SIEM.
- **BPF-Syntax** (Berkeley Packet Filter) ist die gemeinsame Filtersprache für Mitschnitte (tcpdump und Capture-Filter in Wireshark).
- **NTA-Ablauf:** 1. Verkehr erfassen → 2. Rauschen herausfiltern → 3. Analysieren und erkunden → 4. Erkennen und alarmieren → 5. Beheben und weiter beobachten.
- Leitfragen: verschlüsselt oder Klartext? Versuchen Benutzer, verbotene Ziele zu erreichen? Sprechen Hosts miteinander, die das nicht sollten? Gibt es Fehler oder auffällige Wiederholungen?

![Der Arbeitsablauf der Netzwerkverkehrsanalyse – ein Kreislauf, kein einmaliger Schritt.](img/nta-workflow.svg)
*Abb.: Der Arbeitsablauf der Netzwerkverkehrsanalyse – ein Kreislauf, kein einmaliger Schritt.*

**Netzwerk-Wiederholung (Schichten 1–7)**
- OSI/TCP-IP, PDUs und Kapselung, MAC- und IP-Adressierung (Unicast, Anycast, Multicast, Broadcast), IPv6-Verbreitung.
- TCP vs. UDP; **Drei-Wege-Handshake** (SYN → SYN/ACK → ACK) und **Verbindungsabbau** (FIN/ACK in beide Richtungen, abschließendes ACK). Diese Flags sind beim Lesen eines Mitschnitts die wichtigste Orientierung.
- Anwendungsprotokolle im Mitschnitt: HTTP-Methoden (HEAD, GET, POST, PUT, DELETE, TRACE, OPTIONS, CONNECT), HTTPS mit TLS-Handshake (Hello-Nachrichten, Schlüsselaustausch, Zertifikate, Master Secret, Wechsel auf verschlüsselte Übertragung), FTP-Befehle (USER, PASS, PORT, PASV, LIST, CWD, PWD, SIZE, RETR, QUIT – alles Klartext), SMB.

![Verbindungsauf- und -abbau bei TCP – die Flags sind die wichtigste Orientierung im Mitschnitt.](img/tcp-handshake.svg)
*Abb.: Verbindungsauf- und -abbau bei TCP – die Flags sind die wichtigste Orientierung im Mitschnitt.*

**Analyse-Prozess**
- Voraussetzungen: Erlaubnis, Zugang (Mirror-Port, TAP, Inline-Platzierung oder Host mit mehreren NICs), passendes Werkzeug, genug Speicher und Rechenleistung.
- Analysearten: deskriptiv (was ist passiert?), diagnostisch (warum?), prädiktiv (was wird passieren?), präskriptiv (was tun?).
- Erfolgsfaktoren: Umgebung kennen, Mitschnittpunkt richtig wählen, dranbleiben.
- Vorgehen in der Praxis: Problem benennen → Scope und Ziel festlegen (was, wann, welche Hosts) → Ziele definieren → Verkehr erfassen → Rauschen filtern → verstehen, was normal ist → Auffälliges vertiefen → **alles notieren** (Zeitfenster, verdächtige Hosts/Ports, relevante Unterhaltungen) → Ergebnis zusammenfassen, denn darauf bauen Entscheidungen auf.

**tcpdump**
- Wichtige Schalter: `-D` (Interfaces), `-i` (Interface), `-n`/`-nn` (keine Namens-/Portauflösung), `-e` (Ethernet-Header), `-X`/`-XX` (Hex+ASCII), `-v/-vv/-vvv` (ausführlicher), `-c` (Anzahl), `-s` (Snaplen), `-w` (in PCAP schreiben), `-r` (PCAP lesen), `-S` (absolute Sequenznummern), `-A` (nur ASCII).
- Ausgabe lesen: Zeitstempel, Protokoll, Quelle → Ziel (IP.Port), Flags, Sequenz-/ACK-Nummern, Optionen.
- Filter: `host`, `src`/`dst`, `net`, `proto`/Protokollnamen, `port`, `portrange`, `less`/`greater`, verknüpft mit `and`/`or`/`not`. Capture-Filter verkleinern den Mitschnitt (Daten gehen verloren), Display-/Nachfilter lassen das Original intakt.
- Tricks: Ausgabe mit `-l` in `grep` pipen; TCP-Flags gezielt filtern (z. B. nur SYN-Pakete); bei Unklarheiten die RFCs zu IP, ICMP, TCP, UDP nachlesen.

**Wireshark / TShark / Termshark**
- Wireshark: grafisch, Deep Packet Inspection für sehr viele Protokolle, Entschlüsselung (z. B. TLS mit Schlüssel), Statistiken. TShark: dasselbe auf der Kommandozeile. Termshark: Wireshark-ähnliche Oberfläche im Terminal.
- **Capture-Filter** (BPF, vor dem Mitschnitt) vs. **Display-Filter** (Wireshark-Syntax, z. B. `ip.addr == x`, `tcp.port == 80`, `http`, `ftp.request.command`, `ftp-data`, `tcp.stream eq 3`).
- Fortgeschritten: Menüs *Statistics* (Conversations, Endpoints, Protocol Hierarchy, IO Graph) und *Analyze* (Expert Info, Follow Stream), **Follow TCP Stream** zum Lesen einer ganzen Unterhaltung, **Export Objects** (HTTP, SMB, DICOM …) bzw. Rohdaten eines Streams speichern, um übertragene Dateien zu rekonstruieren.
- RDP entschlüsseln: Mit dem privaten Schlüssel des Servers (Einstellungen → Protokolle → TLS → RSA-Schlüssel für IP, Port 3389) wird RDP-Verkehr im Mitschnitt lesbar – zeigt, warum Server-Schlüssel besonders geschützt sein müssen.

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| NTA | Erfassung und Auswertung von Netzwerkverkehr |
| Baseline | Bild des normalen Verkehrs als Vergleichsmaßstab |
| TAP / SPAN-Port | Hardware-Abgriff / gespiegelter Switch-Port für Mitschnitte |
| PCAP | Dateiformat für Mitschnitte |
| BPF | Filtersprache für Mitschnitte (tcpdump, Capture-Filter) |
| Capture- vs. Display-Filter | Filtert beim Aufzeichnen / nur in der Anzeige |
| Drei-Wege-Handshake | SYN, SYN/ACK, ACK |
| Follow TCP Stream | Gesamte Unterhaltung einer Verbindung als Text anzeigen |
| Export Objects | Übertragene Dateien aus einem Mitschnitt extrahieren |

## Befehle und Tools (Merkzettel)

```bash
which tcpdump || sudo apt install tcpdump
sudo tcpdump -D
sudo tcpdump -i eth0 -nn                      # ohne Namensauflösung
sudo tcpdump -i eth0 -nnvXX                   # ausführlich, Hex+ASCII inkl. Ethernet
sudo tcpdump -i eth0 -w ~/mitschnitt.pcap     # speichern
sudo tcpdump -r ~/mitschnitt.pcap             # lesen
sudo tcpdump -i eth0 host <ip>
sudo tcpdump -i eth0 src host <ip>
sudo tcpdump -i eth0 tcp src port 80
sudo tcpdump -i eth0 dst net <netz>/<cidr>
sudo tcpdump -i eth0 portrange 20-25
sudo tcpdump -i eth0 greater 500
sudo tcpdump -i eth0 'host <ip> and port 443'
sudo tcpdump -i eth0 'not icmp'
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0'   # nur Pakete mit SYN-Flag
sudo tcpdump -Ar <datei.pcap> -l | grep -i 'user\|pass'

tshark -D
tshark -i eth0 -w <datei.pcap>
tshark -r <datei.pcap> -Y 'http.request'
termshark -r <datei.pcap>
```

Wireshark-Display-Filter zum Merken: `ip.addr == <ip>`, `tcp.port == 443`, `tcp.flags.syn == 1 && tcp.flags.ack == 0`, `http.request.method == "POST"`, `dns`, `ftp.request.command`, `ftp-data`, `tcp.stream eq <n>`, `!(arp or dns)`.

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

- Übung: Den eigenen Aufruf einer HTTP-Seite (nicht HTTPS) im Heimnetz mitschneiden und Handshake, Anfrage, Antwort und Verbindungsabbau einzeln markieren.
- Eigene Analyse-Vorlage: Problem · Scope/Zeitfenster · Ziele · Datenquelle · Filter · Beobachtungen (mit Zeitstempel) · verdächtige Hosts/Ports · Ergebnis · Empfehlung.
- Die Lab-Aufgaben und PCAP-Fragen bleiben außerhalb des Repos.

## Bezug zu Studium und Projekten

- Homelab: Mit `tcpdump -i any port 443` auf dem VPS lässt sich nachvollziehen, welche Verbindungen Caddy annimmt; im Docker-Netz zeigt ein Mitschnitt den unverschlüsselten Verkehr zwischen n8n und Postgres (gutes Argument dafür, dieses Netz nicht nach außen zu öffnen).

## Offene Fragen

_noch offen_
