# 10 – Introduction to Penetration Testing

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 10 von 20 |
| Schwierigkeit / Typ | Fundamental / Offensiv |
| Abschnitte | 21 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/introduction-to-penetration-testing) |
| Status | ⬜ offen |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [ ] 01 Introduction
- [ ] 02 Types of Penetration Tests
- [ ] 03 Areas and Domains of Testing
- [ ] 04 Penetration Test Benefits
- [ ] 05 Compliance and Penetration Testing
- [ ] 06 Ethics of a Penetration Test
- [ ] 07 Penetration Testing vs. Vulnerability Assessment
- [ ] 08 Structure of a Penetration Test
- [ ] 09 Prerequisites for a Penetration Test
- [ ] 10 Required Skills
- [ ] 11 Methodologies & Frameworks
- [ ] 12 Web App Pentesting
- [ ] 13 Network Security Testing
- [ ] 14 Cloud Security Testing
- [ ] 15 Physical Security Testing
- [ ] 16 Social Engineering
- [ ] 17 Mobile Security Testing
- [ ] 18 Reverse Engineering
- [ ] 19 Utilization of Penetration Testing Results
- [ ] 20 Daily Routine of a Penetration Tester
- [ ] 21 Penetration Testing as a Profession

## Kernaussagen (eigene Worte)

> Vorbereitet am 2026-12-05 anhand der Abschnitte (Gliederung, Listen, Tabellen) und in eigenen Worten erklärt. Reines Theoriemodul – viele Punkte sind sinngemäß zusammengefasst; beim Durcharbeiten die Details ergänzen.

**Was ein Pentest ist und soll**
- Ein Pentest ist ein autorisierter, simulierter Angriff mit klarem Auftrag. Ablauf grob: Aufklärung → Schwachstellenbewertung → Ausnutzung → Post-Exploitation → Bericht.
- Ziele: Schwachstellen finden, Schutzmaßnahmen und Erkennung prüfen, reale Auswirkung zeigen, Behebung priorisieren, Compliance belegen, Patch-Management und neue Technik prüfen, eine Ausgangsbasis für Verbesserungen schaffen.
- **Testarten nach Vorwissen:** Black Box (keine Infos, wie ein externer Angreifer), White Box (voller Einblick inkl. Code/Architektur, gründlichster Test), Gray Box (teilweise Infos, z. B. ein normales Benutzerkonto – häufigster Kompromiss).
- **Bereiche:** Netzwerk-Infrastruktur, Webanwendungen, mobile Apps, Cloud, physische Sicherheit/Social Engineering, WLAN, Software (Reverse Engineering).
- **Nutzen für Unternehmen:** bessere Sicherheitslage, Compliance und Risikomanagement, günstiger als ein echter Vorfall, Schutz von Betrieb und Ruf, Kontrolle der Sicherheitsmaßnahmen, laufende Verbesserung.

![Wie viel Vorwissen der Tester bekommt, bestimmt Aufwand, Tiefe und Realismus.](img/box-tests.svg)
*Abb.: Wie viel Vorwissen der Tester bekommt, bestimmt Aufwand, Tiefe und Realismus.*

**Recht, Compliance, Ethik**
- Regulatorik fordert Tests direkt oder indirekt: PCI DSS (jährlich und nach größeren Änderungen), HIPAA, SOC 2, GLBA (USA); DSGVO und NIS(2) in der EU; Data Protection Act 2018 (UK); RBI-Vorgaben (Indien); LGPD (Brasilien).
- Compliance-Tests brauchen sauberes Scoping, Dokumentation passend zum Standard und Nachweise für Auditoren; Risiko: „Häkchen-Mentalität“ statt echter Sicherheit.
- Ethik: „Do no harm“, Vertraulichkeit, nur nötige Daten entnehmen, gesammelte Daten schützen und nach Projektende vollständig löschen, nie für eigene Zwecke nutzen, Datenschutzrecht beachten. Social Engineering besonders sensibel (Menschen nicht bloßstellen).
- **Ohne schriftliche Autorisierung kein Test.** Grundlage sind Rahmenvertrag (MSA: allgemeine Bedingungen, Haftung) und Leistungsbeschreibung (SOW: konkreter Auftrag, Scope, Zeitraum), dazu Rules of Engagement.

**Vulnerability Assessment vs. Pentest**
- Assessment: möglichst viele Schwachstellen finden und dokumentieren, meist automatisiert (z. B. OpenVAS, Nessus), breit, nicht ausnutzend.
- Pentest: gezielt ausnutzen, Ketten bilden, tatsächliche Auswirkung zeigen, mehr Handarbeit. Beide ergänzen sich.

**Ablauf eines Pentests (Phasen)**
1. Pre-Engagement (Scope, Verträge, Kontakte, Notfallwege)
2. Information Gathering (passiv/aktiv, z. B. Nmap)
3. Vulnerability Assessment
4. Exploitation
5. Post-Exploitation (Rechte ausweiten, Daten/Zugänge sichten)
6. Lateral Movement (weitere Systeme)
7. Proof of Concept (nachvollziehbarer Nachweis)
8. Post-Engagement (Bericht, Aufräumen, Besprechung)
9. Unterstützung bei der Behebung und Nachtest

![Die neun Phasen eines Pentests – in der Praxis eine Schleife, kein Fließband.](img/phasen.svg)
*Abb.: Die neun Phasen eines Pentests – in der Praxis eine Schleife, kein Fließband.*

**Voraussetzungen**
- Rechtliche Freigabe, klarer Scope mit Grenzen, technische Vorinformationen, Kommunikationswege und Notfallprozedur, vorbereitete Testumgebung, Backups beim Kunden, Berichtsanforderungen, Berufshaftpflicht, Vertraulichkeit.

**Fähigkeiten und Methodik**
- Betriebssysteme, Netzwerk, Web, Security-Konzepte und Tools; Dokumentation und Kommunikation; analytisches Denken; ständiges Lernen; Recht/Ethik; Soft Skills.
- Bekannte Frameworks als Gerüst: PTES, NIST (SP 800-115), OWASP (Web), MITRE ATT&CK (Angreifertechniken). Daraus eine eigene Methodik entwickeln: gute Notizen, Checklisten je Zieltyp, bewährte Techniken und Skripte sammeln, regelmäßig überarbeiten.

**Einblick in die Testgebiete**
- *Web*: drei Schichten (Front End, Back End, Datenbank); typische Funde Injection, Authentifizierung/Session, XSS; zentrales Werkzeug Burp Suite (Proxy zum Abfangen).
- *Netzwerk*: falsch konfigurierte Dienste, fehlende Patches, schwache Anmeldung, unsichere Protokolle, schlechte Segmentierung, offene Management-Oberflächen, fehlende Kontrollen. Werkzeuge: Nmap, Nessus/OpenVAS, Metasploit, Wireshark, John/Hashcat; WLAN mit der Aircrack-ng-Suite.
- *Cloud*: IaaS/PaaS/SaaS und geteilte Verantwortung; Ablauf Recon → Zugriffskontrollen → Konfiguration → Netzwerk → Datensicherheit → Anwendungen.
- *Physisch* und *Social Engineering*: psychologische Hebel Autorität, Dringlichkeit, Angst, Neugier, Vertrauen.
- *Mobil*: Testumgebung aufbauen, statische Analyse (z. B. JADX für Android), dynamische Analyse (z. B. Frida), Proxy für den Verkehr; typische Prüfpunkte Datenspeicherung, Zertifikats-Pinning, URL-Schemes, Biometrie.
- *Reverse Engineering*: statisch (Code ansehen, z. B. IDA) vs. dynamisch (Programm beobachten).

**Ergebnisse nutzbar machen**
- Ein guter Befund hat: technische Beschreibung, Auswirkung aufs Geschäft, Risikobewertung und Priorität, nachvollziehbare Schritte, konkrete Behebung. Danach Unterstützung bei der Behebung, Nachtest, langfristige Maßnahmen (Awareness, sichere Entwicklung, Monitoring, Incident-Response-Plan).
- Beruf: viel Dokumentation und Kommunikation, ständiges Lernen; Tagesablauf mischt Testen, Notizen, Abstimmung und Berichtsarbeit.

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| Black/Gray/White Box | Kein / teilweises / volles Vorwissen des Testers |
| Scope | Was getestet werden darf (und was nicht) |
| MSA / SOW | Rahmenvertrag / konkrete Leistungsbeschreibung eines Auftrags |
| Rules of Engagement | Regeln zur Durchführung (Zeiten, Methoden, Kontakte, Verbote) |
| Vulnerability Assessment | Breite, meist automatisierte Schwachstellensuche ohne Ausnutzung |
| Lateral Movement | Ausbreitung auf weitere Systeme nach dem ersten Zugriff |
| PoC | Nachweis, dass eine Schwachstelle real ausnutzbar ist |
| PTES / NIST SP 800-115 / OWASP / MITRE ATT&CK | Gängige Methodik- und Referenzrahmen |

## Befehle und Tools (Merkzettel)

Kein Befehlsmodul. Werkzeugübersicht, die im Pfad vertieft wird:

| Gebiet | Werkzeuge |
|---|---|
| Recon / Scan | Nmap |
| Schwachstellenscanner | OpenVAS, Nessus |
| Exploitation | Metasploit |
| Web | Burp Suite |
| Verkehr | Wireshark |
| Passwörter | John the Ripper, Hashcat |
| WLAN | Aircrack-ng |
| Mobil | JADX, Frida, Burp Suite Mobile Assistant |
| Reverse Engineering | IDA, Ghidra |

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

- Übung: Für ein fiktives Mini-Projekt (z. B. „Homelab-Cockpit testen“) eine einseitige Scope-Beschreibung mit Zielen, Grenzen, Zeitfenster und Notfallkontakt schreiben.
- Eigene Befundvorlage: Titel · Schweregrad (CVSS) · betroffene Systeme · Beschreibung · Auswirkung · Nachweisschritte · Empfehlung · Referenzen.

## Bezug zu Studium und Projekten

- Freelance-Plan (IT/AI): Die Abschnitte zu MSA/SOW, Haftpflicht und Datenhandling passen direkt zu den Vertrags- und Angebotsfragen dort.
- Praktikum KI-Agenten Bw: Die Bewertungslogik (Risiko, Auswirkung, Priorisierung) lässt sich auf die Bewertungsmatrix übertragen – ohne interne Inhalte hier abzulegen.

## Offene Fragen

_noch offen_
