# 07 – Introduction to Windows Command Line

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 7 von 20 |
| Schwierigkeit / Typ | Easy / Allgemein |
| Abschnitte | 23 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/introduction-to-windows-command-line) |
| Status | ⬜ offen |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [ ] 01 Introduction
- [ ] 02 Command Prompt Basics
- [ ] 03 Getting Help
- [ ] 04 System Navigation
- [ ] 05 Working with Directories and Files - CMD
- [ ] 06 Gathering System Information
- [ ] 07 Finding Files and Directories
- [ ] 08 Environment Variables
- [ ] 09 Managing Services
- [ ] 10 Working With Scheduled Tasks
- [ ] 11 CMD Vs. PowerShell
- [ ] 12 All About Cmdlets and Modules
- [ ] 13 User and Group Management
- [ ] 14 Working with Files and Directories - PowerShell
- [ ] 15 Finding & Filtering Content
- [ ] 16 Working with Services
- [ ] 17 Working with the Registry
- [ ] 18 Working with the Windows Event Log
- [ ] 19 Networking Management from The CLI
- [ ] 20 Interacting with The Web
- [ ] 21 PowerShell Scripting and Automation
- [ ] 22 Skills Assessment
- [ ] 23 Beyond This Module

## Kernaussagen (eigene Worte)

> Vorbereitet am 2026-12-05 anhand der Abschnitte (Gliederung, Tabellen, gezeigte Befehle) und in eigenen Worten erklärt. Werte aus den Lab-Beispielen (Passwörter, Flags, IPs) und Antworten zum Skills Assessment stehen bewusst nicht hier.

**CMD und PowerShell**
- CMD ist textbasiert und alt, aber überall vorhanden (auch in der Wiederherstellungsumgebung). PowerShell (seit 2006, heute auch auf Linux) arbeitet mit **Objekten** statt Text, hat Aliase, Module und ist die erste Wahl für Verwaltung und Automatisierung.
- Hilfe: CMD `help`, `<befehl> /?`; PowerShell `Get-Help <cmdlet>` (vorher `Update-Help`), `Get-Command -Verb/-Noun`, `Get-Member` (zeigt Eigenschaften und Methoden eines Objekts).
- Verlauf: CMD `doskey /history`, F7; PowerShell `Get-History` (nur Sitzung) und die PSReadLine-Datei `ConsoleHost_history.txt` (sitzungsübergreifend – Fundort für versehentlich eingetippte Passwörter).

**Dateisystem**
- CMD: `dir`, `cd`, `tree /F`, `md`, `rd /S`, `move`, `copy`, `xcopy`, `robocopy` (u. a. `/MIR` spiegeln, Backup-Modus braucht Rechte), `type`, `more`, `echo > / >>`, `fsutil file createNew`, `ren`, `del`/`erase` (mit `/A:R` für schreibgeschützte, `/A:H` für versteckte Dateien).
- PowerShell: `Get-ChildItem`, `Get-Item`, `New-Item -ItemType File|Directory`, `Copy-/Move-/Rename-/Remove-Item`, `Get-/Set-/Add-/Clear-Content`, `Compare-Object`.
- Suchen: CMD `where /R`, `find` (`/N /I /V`), `findstr` (Regex), `comp`, `fc`, `sort /unique`; PowerShell `Get-ChildItem -Recurse -Include …` und `Select-String` (das grep-Gegenstück).
- Verkettung in CMD: `&` (immer), `&&` (bei Erfolg), `||` (bei Fehler), `|` (Pipe), `<`/`>`/`>>`.

**System erkunden (Situational Awareness)**
- Grundpaket nach dem ersten Zugriff: `systeminfo`, `hostname`, `ver`, `ipconfig /all`, `arp -a`, `whoami` (`/priv`, `/groups`, `/all`), `net user`, `net localgroup`, `net group` (Domäne), `net share`, `net view`.
- Umgebungsvariablen: Gültigkeit System / Benutzer / Prozess. `set` ändert nur die aktuelle Sitzung, `setx` dauerhaft (Registry). Wichtig: `%PATH%`, `%SYSTEMROOT%`, `%USERPROFILE%`, `%TEMP%`, `%LOGONSERVER%` (verrät den anmeldenden DC), `%ProgramFiles%`.

**Benutzer, Gruppen, AD**
- Eingebaute lokale Konten: Administrator, Guest, DefaultAccount, WDAGUtilityAccount. Lokale Konten gelten nur auf dem Rechner, Domänenkonten in der ganzen Domäne.
- Lokal: `Get-LocalUser`, `New-LocalUser`, `Set-LocalUser` (Passwort als SecureString), `Get-LocalGroup`, `Get-LocalGroupMember`, `Add-LocalGroupMember`.
- Domäne: RSAT/ActiveDirectory-Modul mit `Get-ADUser` (`-Identity`, `-Filter`), `New-ADUser`, `Set-ADUser`. Benutzer- und Gruppenaufzählung ist der Ausgangspunkt fast jedes AD-Angriffs.

**Filtern in PowerShell**
- `Select-Object` (Spalten), `Where-Object` mit `-eq`, `-like` (Wildcards), `-match` (Regex), `-contains`, `-not`; `Sort-Object`, `Group-Object`, `Measure-Object`; Ausgabe mit `Format-Table`/`Format-List` (`ft`/`fl`) erst ganz am Ende, weil danach keine Objekte mehr weiterlaufen.
- PowerShell 7 kennt `&&` und `||` auch in der Pipeline.

![PowerShell reicht Objekte durch die Pipeline – formatiert wird erst ganz am Ende.](img/pipeline.svg)
*Abb.: PowerShell reicht Objekte durch die Pipeline – formatiert wird erst ganz am Ende.*

**Dienste, Aufgaben, Registry, Ereignisse**
- Dienste: `sc query`, `sc stop/start`, `sc config <dienst> start= disabled`, `tasklist /svc`, `net start`; PowerShell `Get-Service`, `Start-/Stop-/Restart-Service`, `Set-Service -StartType`, remote mit `-ComputerName` oder `Invoke-Command`. Manche Dienste (z. B. Defender) lassen sich selbst als Admin nicht einfach stoppen.
- Geplante Aufgaben (`schtasks /query|/create|/change|/delete`): Auslöser wie Systemstart, Anmeldung, Uhrzeit, Ereignis. Für Admins Automatisierung, für Angreifer klassische Persistenz – beim Verteidigen genau hier nachsehen.
- Registry mit PowerShell: Laufwerke `HKLM:` / `HKCU:`, `Get-Item`, `Get-ChildItem -Recurse`, `Get-ItemProperty`, `New-Item`, `New-ItemProperty`, `Set-ItemProperty`, `Remove-ItemProperty`. Die Hive-Dateien liegen unter `C:\Windows\System32\config\` bzw. `NTUSER.DAT` im Profil. Mit `reg query … /f <text> /s` lässt sich die Registry nach Begriffen durchsuchen (z. B. nach gespeicherten Zugangsdaten bei Audits).
- Ereignisprotokolle: Kategorien System, Security, Application, Setup, Forwarded Events; Typen Error, Warning, Information, Success/Failure Audit. Dateien unter `C:\Windows\System32\winevt\Logs`. Werkzeuge: `wevtutil` (`el`, `gl`, `qe … /c:5 /rd:true /f:text`, `epl`) und `Get-WinEvent` (z. B. Filter auf fehlgeschlagene Anmeldungen, Event-ID 4625).

**Netzwerk und Fernzugriff**
- Protokolle im Windows-Netz: SMB, NetBIOS, LDAP, LLMNR, DNS, HTTP(S), Kerberos, WinRM, RDP, SSH.
- Abfragen: `ipconfig`, `arp -a`, `nslookup`, `netstat -ano`; PowerShell `Get-NetIPInterface`, `Get-NetIPAddress`, `Get-NetNeighbor`, `Get-NetRoute`, `Set-NetIPAddress`, `Restart-NetAdapter`, `Test-NetConnection`.
- Fernzugriff einrichten: OpenSSH-Server (Dienst `sshd` starten und auf automatisch stellen), WinRM (`winrm quickconfig`, Test mit `Test-WSMan`), PowerShell-Remoting mit `Enter-PSSession` (auch von Linux mit `pwsh`).
- Web: `Invoke-WebRequest` (GET, Inhalte filtern, Dateien herunterladen) bzw. `(New-Object Net.WebClient).DownloadFile(...)` als Alternative. Typischer Lab-Ablauf: Werkzeug auf dem Angreiferhost mit `python3 -m http.server` bereitstellen, auf dem Ziel herunterladen.

**Skripting**
- Endungen: `.ps1` Skript, `.psm1` Modul, `.psd1` Manifest. Ein eigenes Modul besteht aus Ordner + Manifest (`New-ModuleManifest`) + Skriptdatei, Kommentar-Hilfe (`<# .SYNOPSIS … #>`), `Export-ModuleMember` für die öffentlichen Funktionen. Gültigkeitsbereiche: Global, Script, Local.

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| Cmdlet | PowerShell-Befehl nach Muster Verb-Nomen |
| Objekt-Pipeline | Zwischen Befehlen werden Objekte, nicht Text weitergegeben |
| PSReadLine-History | Dauerhafte Befehlshistorie der PowerShell pro Benutzer |
| `set` / `setx` | Variable für die Sitzung / dauerhaft setzen |
| RSAT | Verwaltungswerkzeuge für AD und Server |
| Scheduled Task | Geplante Aufgabe mit Auslöser und Aktion |
| WinRM | Windows-Fernverwaltung (HTTP 5985 / HTTPS 5986), Basis für PS-Remoting |
| Event-ID 4624 / 4625 | Erfolgreiche / fehlgeschlagene Anmeldung |
| Execution Policy | Ausführungsregel für Skripte (keine Sicherheitsgrenze) |

## Befehle und Tools (Merkzettel)

```bat
:: CMD
help & doskey /history
dir /a & tree /F & where /R C:\ *.txt
find /N /I "text" datei.txt & findstr /S /I "muster" *.txt
fc /N a.txt b.txt & sort datei.txt /unique
robocopy quelle ziel /MIR
systeminfo & hostname & ver & ipconfig /all & arp -a
whoami /priv & whoami /groups
net user & net localgroup & net share & net view
set VAR=wert & setx VAR wert
sc query type= service & sc query <dienst> & sc stop <dienst>
tasklist /svc & net start
schtasks /query /v /fo list
wevtutil el & wevtutil qe Security /c:5 /rd:true /f:text
netstat -ano & nslookup <name>
```

```powershell
# PowerShell
Get-Help <cmdlet> -Full; Get-Command -Verb Get -Noun *Service*; <objekt> | Get-Member
Get-Content (Get-PSReadLineOption).HistorySavePath
Get-ChildItem -Recurse -Include *.txt,*.ini -ErrorAction SilentlyContinue | Select-String -Pattern "pass"
Get-LocalUser; Get-LocalGroupMember -Group Administrators
Get-ADUser -Filter * -Properties *
Get-Service | Where-Object DisplayName -like "*Defender*" | ft DisplayName,Status
Set-Service -Name <dienst> -StartType Disabled
Invoke-Command -ComputerName <host> -ScriptBlock { Get-Service }
Get-ItemProperty -Path HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
Get-WinEvent -LogName Security -MaxEvents 5
Get-WinEvent -FilterHashtable @{LogName='Security';ID=4625}
Get-NetIPAddress; Get-NetNeighbor; Test-NetConnection <host> -Port 445
Invoke-WebRequest -Uri <url> -OutFile <datei>
Enter-PSSession -ComputerName <host> -Credential <user>
Get-Module -ListAvailable; Import-Module .\modul.psd1; Find-Module <name>
```

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

- Übung: denselben Arbeitsschritt einmal in CMD und einmal in PowerShell lösen (z. B. „alle `.log`-Dateien größer 1 MB im Profil finden“) und die Objekt-Pipeline bewusst nutzen.
- Übung: ein kleines eigenes Modul `meine-recon` bauen, das `hostname`, IP-Adressen und lokale Admins als Objekt ausgibt – mit Kommentar-Hilfe und Export nur der Hauptfunktion.
- Das Skills Assessment besteht aus mehreren Stufen mit eigenen Zugängen; Zugangsdaten und Antworten bleiben außerhalb des Repos.

## Bezug zu Studium und Projekten

- Laptop (Windows): `Get-ScheduledTask`, `Get-Service` und die Run-Keys sind der schnellste Weg, um nachzuvollziehen, was Gustav, Docker Desktop oder Obsidian beim Start automatisch ausführen.

## Offene Fragen

_noch offen_
