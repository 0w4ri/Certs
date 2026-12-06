# CJCA – HTB Certified Junior Cybersecurity Associate

Einstiegszertifikat von Hack The Box mit Rot- und Blau-Anteil: praktische Angriffs- und Verteidigungsgrundlagen, geprüft in einer Hands-on-Umgebung samt Report. Dieser Ordner enthält Plan, Status und meine Notizen zu den 20 Modulen des zugehörigen Pfads „Junior Cybersecurity Analyst“.

- Fortschritt: [STATUS.md](STATUS.md)
- Module und Inhalte: [MODULES.md](MODULES.md)

## Auf einen Blick

| Feld | Wert |
|---|---|
| Anbieter | Hack The Box (HTB Academy) |
| Pfad | Junior Cybersecurity Analyst (Job Role Path), Level Easy |
| Umfang | 20 Module, 318 Abschnitte (Pfadseite: Required 810, Reward +250, vermutlich Cubes) |
| Voraussetzung | Alle Module des Pfads zu 100 % abgeschlossen (inkl. Skills Assessments) |
| Prüfung | praktisch, kein Multiple Choice: Gray-Box-Pentest und Validierung von SIEM-Alerts in einem Unternehmensnetz, dazu ein Report in kommerzieller Qualität |
| Prüfungsumgebung | im Browser über Pwnbox oder per VPN mit eigener VM |
| Dauer, Kosten | Academy-Seite nennt 490 $ inkl. Prüfung (Stand 2026-10-06); Dauer laut HTB Help Center (Stand 2026-09-14) 5 Tage, vor der Buchung neu prüfen |
| Quellen | [Zertifikatsseite](https://academy.hackthebox.com/preview/certifications/htb-certified-junior-cybersecurity-associate), [Pfadseite](https://academy.hackthebox.com/path/preview/junior-cybersecurity-analyst) |

## Prüfungsrelevante Themenfelder
Laut Zertifikatsseite deckt die Prüfung unter anderem ab:

- Penetration-Testing-Prozesse und Methodik, Information Gathering und Reconnaissance
- Angriffe auf Windows und Linux, Web-Application-Pentesting, Vulnerability Scanning
- Manuelle und automatisierte Exploitation, Lateral Movement, Post-Exploitation-Enumeration
- Privilege Escalation unter Windows und Linux
- Kommunikation von Schwachstellen und Risiken, Reporting
- Netzwerkverkehr-Analyse, SOC-Prozesse, Security Monitoring, Log-Analyse, Intrusion Detection
- SIEM-gestützte Log-Analyse mit Elastic

Welches Modul zu welchem Themenfeld beiträgt, steht (als eigene Einschätzung) in [MODULES.md](MODULES.md).

## Zugang und Plan
- **Jetzt:** Free-Account. Im eigenen Account (Stand 2026-12-05) sind 13 der 20 Module Tier 0 und kostenlos freigeschaltet; 7 Module brauchen Cubes (Tier I: 50, Tier II: 100). Details und Liste in [STATUS.md](STATUS.md#zugang--stand-im-eigenen-account-2026-12-05). Free-Nutzer bekommen laut FAQ einen Pwnbox-Start pro Tag mit zwei Stunden Laufzeit.
- **Später:** Monatsplan für alles, was im Free-Zugang nicht möglich ist, und für die Prüfung.
- Reihenfolge-Empfehlung und Prüfpunkte: [STATUS.md](STATUS.md)

## Module

Reihenfolge wie im Pfad. Die Abschnitte stehen als Lern-Checkliste in der README des jeweiligen Moduls; für die 13 freigeschalteten Module sind dort auch Notizen (Kernaussagen, Begriffe, Befehle) vorbereitet. Tier und Fortschritt je Modul: [STATUS.md](STATUS.md). Die Abbildungen in `modules/*/img/` sind eigene Darstellungen (SVG), keine Grafiken der Academy. Alles zusammen als Abendlektüre: [CJCA-Lernskript.pdf](CJCA-Lernskript.pdf).

| # | Modul | Level | Typ | Abschnitte |
|---|---|---|---|---|
| 01 | [Introduction to Information Security](modules/01-introduction-to-information-security/) | Fundamental | Allgemein | 24 |
| 02 | [Network Foundations](modules/02-network-foundations/) | Fundamental | Allgemein | 12 |
| 03 | [Introduction to Networking](modules/03-introduction-to-networking/) | Fundamental | Allgemein | 21 |
| 04 | [Linux Fundamentals](modules/04-linux-fundamentals/) | Fundamental | Allgemein | 30 |
| 05 | [Introduction to Bash Scripting](modules/05-introduction-to-bash-scripting/) | Easy | Allgemein | 10 |
| 06 | [Windows Fundamentals](modules/06-windows-fundamentals/) | Fundamental | Allgemein | 15 |
| 07 | [Introduction to Windows Command Line](modules/07-introduction-to-windows-command-line/) | Easy | Allgemein | 23 |
| 08 | [Web Requests](modules/08-web-requests/) | Fundamental | Allgemein | 8 |
| 09 | [Introduction to Web Applications](modules/09-introduction-to-web-applications/) | Fundamental | Allgemein | 17 |
| 10 | [Introduction to Penetration Testing](modules/10-introduction-to-penetration-testing/) | Fundamental | Offensiv | 21 |
| 11 | [Pentest in a Nutshell](modules/11-pentest-in-a-nutshell/) | Easy | Offensiv | 24 |
| 12 | [Network Enumeration with Nmap](modules/12-network-enumeration-with-nmap/) | Easy | Offensiv | 12 |
| 13 | [Footprinting](modules/13-footprinting/) | Medium | Offensiv | 21 |
| 14 | [Hacking WordPress](modules/14-hacking-wordpress/) | Easy | Offensiv | 16 |
| 15 | [Using the Metasploit Framework](modules/15-using-the-metasploit-framework/) | Easy | Offensiv | 15 |
| 16 | [Intro to Network Traffic Analysis](modules/16-intro-to-network-traffic-analysis/) | Medium | Allgemein | 15 |
| 17 | [Incident Handling Process](modules/17-incident-handling-process/) | Easy | Allgemein | 11 |
| 18 | [Windows Event Logs & Finding Evil](modules/18-windows-event-logs--finding-evil/) | Medium · Mini-Modul | Defensiv | 6 |
| 19 | [Security Monitoring & SIEM Fundamentals](modules/19-security-monitoring--siem-fundamentals/) | Easy | Defensiv | 11 |
| 20 | [Introduction to Threat Hunting & Hunting With Elastic](modules/20-introduction-to-threat-hunting--hunting-with-elastic/) | Medium · Mini-Modul | Defensiv | 6 |

Summe: 20 Module, 318 Abschnitte.
