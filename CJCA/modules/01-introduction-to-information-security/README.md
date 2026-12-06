# 01 – Introduction to Information Security

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 1 von 20 |
| Schwierigkeit / Typ | Fundamental / Allgemein |
| Abschnitte | 24 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/introduction-to-information-security) |
| Status | ⬜ offen |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet, Modul in der Academy freigeschaltet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [ ] 01 Structure of InfoSec
- [ ] 02 Principles of Information Security
- [ ] 03 Network Security
- [ ] 04 Application Security
- [ ] 05 Operational Security
- [ ] 06 Disaster Recovery and Business Continuity
- [ ] 07 Cloud Security
- [ ] 08 Physical Security
- [ ] 09 Mobile Security
- [ ] 10 Internet of Things Security
- [ ] 11 Distributed Denial of Service
- [ ] 12 Ransomware
- [ ] 13 Social Engineering
- [ ] 14 Insider Threat
- [ ] 15 Advanced Persistent Threats
- [ ] 16 Threat Actors
- [ ] 17 Red Team
- [ ] 18 Blue Team
- [ ] 19 Purple Team
- [ ] 20 Chief Information Security Officer
- [ ] 21 Penetration Testers
- [ ] 22 Security Operations Center
- [ ] 23 Bug Bounty Hunter
- [ ] 24 Recommendations

## Kernaussagen (eigene Worte)

> Vorbereitet beim Lesen der Academy-Abschnitte (2026-12-05), in eigenen Worten. Beim eigenen Durcharbeiten prüfen, kürzen, ergänzen.

**Grundbegriffe**
- InfoSec schützt Informationen und Systeme vor unbefugtem Lesen, Ändern und Zerstören. Mit der Digitalisierung wächst die Angriffsfläche und damit der Bedarf.
- **Risiko** = möglicher Schaden (Eintrittswahrscheinlichkeit × Auswirkung). **Bedrohung** = was den Schaden auslösen kann (Mensch, Naturereignis). **Schwachstelle** = die Lücke, über die die Bedrohung wirkt. Ohne passende Bedrohung bleibt eine Schwachstelle ein theoretisches Risiko.
- Prinzipien: Vertraulichkeit, Integrität, Verfügbarkeit (CIA) plus Nichtabstreitbarkeit, Authentifizierung und Datenschutz. Jedes Prinzip hat typische Werkzeuge (siehe Begriffe).
- Prozesskreislauf: Risiko bewerten → planen → Kontrollen umsetzen (präventiv und detektiv) → überwachen → auf Vorfälle reagieren → wiederherstellen → aus Vorfällen lernen.

![Risiko entsteht erst, wenn eine Bedrohung auf eine passende Schwachstelle trifft.](img/risiko.svg)
*Abb.: Risiko entsteht erst, wenn eine Bedrohung auf eine passende Schwachstelle trifft.*

**Sicherheitsbereiche (Domains)**
- *Netzwerk*: Firewall, IDS/IPS, VPN, Zugriffskontrolle, Verschlüsselung. Eine Firewall ist nur die erste Linie, nicht der ganze Schutz.
- *Anwendung*: Sicherheit über den gesamten Lebenszyklus („Security by Design“): Threat Modeling, Code-Reviews, statische/dynamische Analyse, Fuzzing, laufendes Patchen. Zeitdruck beim Release ist ein häufiger Grund für Lücken.
- *Betrieb (OpSec)*: Assets kennen, Bedrohungen und Schwachstellen bewerten, Zugriffe vergeben und regelmäßig entziehen, Änderungen kontrolliert einführen (Change Management), Mitarbeitende schulen.
- *Disaster Recovery / Business Continuity*: DR stellt Systeme und Daten nach einem Ausfall wieder her, BC hält das Geschäft während der Störung am Laufen (der breitere Plan). Kennzahlen RTO und RPO. Pläne regelmäßig üben (Tabletop bis echter Failover).
- *Cloud*: Shared-Responsibility-Modell – der Anbieter sichert die Infrastruktur, der Kunde Konten, Daten und Konfiguration. Typische Fehler: offene Speicher, unsichere APIs, gekaperte Konten.
- *Physisch*: Schichten nach dem Muster abschrecken → erkennen → verzögern → reagieren (Defense in Depth). Wer physisch an den Server kommt, umgeht viele digitale Schutzmaßnahmen.
- *Mobil*: vier Ebenen – Gerät, Daten, Netz, Apps.
- *IoT*: wenig Rechenleistung, viele Geräte, schlechte Update-Versorgung; ein unscheinbares Gerät kann der Einstieg ins ganze Netz sein → Segmentierung.

![RPO misst rückwärts bis zum letzten Backup, RTO vorwärts bis zum Wiederanlauf.](img/rpo-rto.svg)
*Abb.: RPO misst rückwärts bis zum letzten Backup, RTO vorwärts bis zum Wiederanlauf.*

**Bedrohungen**
- *DDoS*: Botnetz überlastet ein Ziel; kann als Ablenkung für den eigentlichen Angriff dienen. Beispiel: Mirai-Botnetz aus IoT-Geräten gegen Dyn (2016).
- *Ransomware*: Einstieg meist über Phishing oder ungepatchte Lücken, dann Verschlüsselung und Erpressung. Zahlen garantiert nichts. Beispiel: WannaCry (2017). Gegenmittel: Patches, getrennte Backups.
- *Social Engineering*: nutzt Hilfsbereitschaft und Vertrauen statt Technik.
- *Insider*: böswillig, fahrlässig oder kompromittiert; schwer zu erkennen, weil der Zugriff legitim ist.
- *APT*: lange, gut finanzierte, verdeckte Kampagnen; Beispiel SolarWinds (2020) als Supply-Chain-Angriff über ein manipuliertes Update.

**Rollen und Teams**
- *Red Team*: verdeckte, ganzheitliche Angriffssimulation (Technik, Mensch, Gebäude) über Wochen bis Monate, Ergebnis ist ein Bericht an die Leitung.
- *Blue Team*: Analysten, Incident Responder, Threat Hunter, Security Engineers; Zentrale ist das SOC (rund um die Uhr).
- *Purple Team*: Red und Blue üben gemeinsam und tauschen Wissen aus, statt gegeneinander zu arbeiten.
- *CISO*: verantwortet Strategie, Risikoakzeptanz, Richtlinien, Incident-Leitung und Abstimmung mit der Geschäftsführung.
- *Pentester*: findet Schwachstellen mit Auftrag, bewertet das Risiko, berichtet verständlich – Berichtsfähigkeit gehört zum Job.
- *SOC*: Analysten in Stufen (Tier 1 Triage, Tier 2 tiefere Analyse, Tier 3 kritische Fälle/Incident Response), dazu SOC-Manager, Threat Hunter, Engineers.
- *Bug Bounty*: unabhängige Forscher testen innerhalb von Scope und Rules of Engagement und werden nach Schwere bezahlt; Kern ist die verantwortungsvolle Meldung (Responsible Disclosure).

![Rollen im Überblick: Angriff simulieren, verteidigen, gemeinsam lernen.](img/teams.svg)
*Abb.: Rollen im Überblick: Angriff simulieren, verteidigen, gemeinsam lernen.*

**Fazit des Moduls:** Die Richtung (Red, Blue, Purple) ist zweitrangig – wer verteidigt, muss Angriffe verstehen, und umgekehrt. Wichtiger ist, das eigene Ziel klar zu benennen.

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| CIA-Triade | Vertraulichkeit (Verschlüsselung, Zugriffskontrolle), Integrität (Hashes, Signaturen), Verfügbarkeit (Redundanz, Notfallplanung) |
| Nichtabstreitbarkeit | Niemand kann eine Signatur oder gesendete Nachricht später abstreiten; über digitale Signaturen und Audit-Logs |
| Authentifizierung / Autorisierung | Wer bist du? / Was darfst du? |
| RTO / RPO | Recovery Time Objective: maximale Ausfallzeit · Recovery Point Objective: maximal tolerierbarer Datenverlust (zeitlich) |
| Defense in Depth | Mehrere unabhängige Schutzschichten, damit der Ausfall einer Schicht nicht alles öffnet |
| Shared Responsibility | Aufteilung der Sicherheitsverantwortung zwischen Cloud-Anbieter und Kunde |
| Botnetz | Viele kompromittierte Geräte, zentral gesteuert (z. B. für DDoS) |
| Phishing / Pretexting / Baiting / Tailgating / Quid pro quo | Täuschende Nachricht · erfundene Rolle oder Geschichte · Köder (z. B. USB-Stick) · Hinterherlaufen durch gesicherte Tür · Gegenleistung gegen Zugangsdaten |
| Insider-Kill-Chain | Motivation → Planung → Vorbereitung → Ausführung → Verschleierung |
| APT-Ablauf | Aufklärung → Erstzugang → Fuß fassen → laterale Bewegung/Rechteausweitung → Exfiltration → Persistenz |
| Supply-Chain-Angriff | Angriff über einen vertrauenswürdigen Lieferanten bzw. dessen Software-Update |
| SIEM / IDS / IPS / EDR | Zentrale Log-Auswertung · Erkennung verdächtigen Verkehrs · Erkennung plus Blockieren · Erkennung und Reaktion auf Endgeräten |
| SOC-Tiers | Tier 1 Triage, Tier 2 Vertiefung, Tier 3 kritische Fälle und fortgeschrittene Analyse |
| Scope / Rules of Engagement | Was getestet werden darf / wie (erlaubte und verbotene Handlungen) |
| Threat Actor | Einzelner oder Gruppe mit Angriffsabsicht; Motive Geld, Spionage, Störung, Ideologie, Rache |

## Befehle und Tools (Merkzettel)

Reines Theoriemodul ohne Befehle. Werkzeugkategorien, die später vertieft werden:
- Netzwerk: Firewall, IDS/IPS, VPN · Überwachung: SIEM, EDR · Prüfung: Schwachstellenscanner
- Pentest-Werkzeuge, die im Pfad noch kommen: Nmap (Scannen), Wireshark (Protokollanalyse), Metasploit (Exploitation-Framework), Burp Suite (Web), John the Ripper (Passwörter)
- Grundsatz: Werkzeuge nur mit ausdrücklicher Autorisierung und innerhalb des Scopes einsetzen.

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

- Risiko-Dreiklang an einem eigenen Beispiel: Schwachstelle = Web-Login ohne Rate-Limit, Bedrohung = automatisiertes Passwortraten, Risiko = Kontoübernahme × Wert der Daten dahinter.
- DR vs. BC an einem Ausfall durchspielen: DR = Server aus dem Backup neu aufsetzen; BC = was tue ich in den Stunden dazwischen (manueller Ersatzprozess, Kommunikation)?

## Bezug zu Studium und Projekten

- Homelab: nächtliches Backup um 04:00 → das RPO liegt damit bei bis zu 24 Stunden; das RTO hängt am Wiederherstellungs-Runbook. Lohnt sich, beides einmal bewusst festzulegen und zu testen.
- Homelab: TLS über Caddy (Vertraulichkeit in transit), Basic Auth vor dem Cockpit (Authentifizierung), Regel „keine Secrets im Vault“ (Vertraulichkeit), Chat-ID-Allowlist bei Alfred (Zugriffskontrolle).
- Cloud-VPS bei IONOS = Shared Responsibility: Rechenzentrum und Hypervisor beim Anbieter, Betriebssystem, Docker, Konten und Konfiguration bei mir.

## Offene Fragen

_noch offen_
