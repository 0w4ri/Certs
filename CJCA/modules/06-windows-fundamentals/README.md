# 06 – Windows Fundamentals

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 6 von 20 |
| Schwierigkeit / Typ | Fundamental / Allgemein |
| Abschnitte | 15 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/windows-fundamentals) |
| Status | ⬜ offen |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [ ] 01 Introduction to Windows
- [ ] 02 Operating System Structure
- [ ] 03 File System
- [ ] 04 NTFS vs. Share Permissions
- [ ] 05 Windows Registry
- [ ] 06 Windows Services & Processes
- [ ] 07 Service Permissions
- [ ] 08 Windows Sessions
- [ ] 09 Interacting with the Windows Operating System
- [ ] 10 Windows Management Instrumentation (WMI)
- [ ] 11 Microsoft Management Console (MMC)
- [ ] 12 Windows Subsystem for Linux (WSL)
- [ ] 13 Desktop Experience vs. Server Core
- [ ] 14 Windows Security
- [ ] 15 Skills Assessment - Windows Fundamentals

## Kernaussagen (eigene Worte)

> Vorbereitet am 2026-12-05 anhand der Abschnitte (Gliederung, Tabellen, gezeigte Befehle) und in eigenen Worten erklärt. Lab-Zugangsdaten und Lösungen zum Skills Assessment stehen bewusst nicht hier.

**Versionen und Zugriff**
- Windows-Versionen lassen sich über die Build-Nummer zuordnen (Windows 10 / Server 2016/2019 teilen sich die Versionsnummer 10.0, unterscheiden sich im Build). Abfrage z. B. über WMI.
- Zugriff lokal (direkt am Gerät) oder remote. Das wichtigste Remote-Protokoll ist RDP (Port 3389); von Linux aus mit `xfreerdp`.

**Aufbau und Dateisystem**
- Wichtige Ordner: `C:\Windows\System32` (64-Bit-Systemdateien), `SysWOW64` (32-Bit-Kompatibilität), `WinSxS` (Komponentenspeicher), `Program Files` / `Program Files (x86)`, `ProgramData` (versteckt, programmweite Daten), `Users\<name>\AppData` (benutzerbezogene Programmdaten, versteckt), `Users\Public`, `Users\Default` (Vorlage für neue Profile), `PerfLogs`.
- NTFS ist Standard (Rechte, Journaling, große Dateien); FAT32/exFAT kennen keine Berechtigungen.
- NTFS-Rechte: Vollzugriff, Ändern, Lesen & Ausführen, Ordnerinhalt anzeigen, Lesen, Schreiben, plus feinere Spezialrechte. Vererbung von übergeordneten Ordnern; anzeigen und ändern mit `icacls` (Kürzel z. B. `(F)` Vollzugriff, `(M)` Ändern, `(RX)` Lesen/Ausführen, `(OI)(CI)` Vererbung).
- **Freigabe- vs. NTFS-Rechte:** Freigaberechte (Vollzugriff, Ändern, Lesen) gelten nur beim Zugriff über das Netzwerk (SMB), NTFS-Rechte immer. Über das Netz gilt jeweils die restriktivere der beiden Ebenen. Zugriff testen von Linux mit `smbclient`, einbinden mit `mount -t cifs`; die Windows-Firewall muss SMB zulassen. Freigaben anzeigen mit `net share`, Zugriffe verfolgen über Computerverwaltung und Ereignisanzeige.

![Über das Netz gelten Freigabe- und NTFS-Rechte gemeinsam – die strengere Ebene gewinnt. Lokal zählt nur NTFS.](img/freigabe-ntfs.svg)
*Abb.: Über das Netz gelten Freigabe- und NTFS-Rechte gemeinsam – die strengere Ebene gewinnt. Lokal zählt nur NTFS.*

**Registry**
- Hierarchische Datenbank für System- und Benutzereinstellungen: Hives (HKLM = Maschine, HKCU = aktueller Benutzer, HKU, HKCR, HKCC) → Keys → Subkeys → Values (Name, Typ, Daten).
- Wichtige Typen: `REG_SZ` (Text), `REG_EXPAND_SZ` (Text mit Variablen), `REG_MULTI_SZ` (Textliste), `REG_DWORD`/`REG_QWORD` (32/64-Bit-Zahl), `REG_BINARY`.
- Bearbeiten mit `regedit` oder `reg.exe` (`query`, `add`, `delete`; Schalter `/v` Wertname, `/t` Typ, `/d` Daten, `/f` ohne Rückfrage). HKLM-Änderungen brauchen Adminrechte (UAC).
- Security-relevant: die `Run`- und `RunOnce`-Schlüssel in HKLM und HKCU starten Programme bei der Anmeldung – beliebter Ort für Persistenz.

![Aufbau der Registry am Beispiel eines Autostart-Eintrags.](img/registry.svg)
*Abb.: Aufbau der Registry am Beispiel eines Autostart-Eintrags.*

**Dienste, Prozesse, Sitzungen**
- Dienste laufen im Hintergrund, verwaltet über `services.msc`, `sc` oder PowerShell (`Get-Service`). Kritische Systemprozesse: `smss.exe`, `csrss.exe`, `wininit.exe`, `winlogon.exe`, `services.exe`, `lsass.exe`, `svchost.exe`.
- **LSASS** prüft Anmeldungen und hält Anmeldeinformationen im Speicher – deshalb ein Hauptziel für Credential-Dumping (z. B. Speicherabbild mit `procdump`). Schutzmaßnahmen und Erkennung kommen in späteren Modulen.
- **Dienstberechtigungen** sind ein typischer Fehlkonfigurationspunkt: Wer einen Dienst umkonfigurieren darf (z. B. `binPath` ändern), kann beliebigen Code mit den Rechten des Dienstkontos ausführen. Prüfen mit `sc qc`, `sc sdshow` (SDDL) und `Get-Acl` auf den Dienst-Schlüssel in der Registry.
- Eingebaute Dienstkonten: LocalSystem (höchste Rechte), LocalService (eingeschränkt, anonym im Netz), NetworkService (eingeschränkt, Maschinenkonto im Netz).
- Sitzungen: interaktiv (lokale Anmeldung, RDP, `runas`) vs. nicht interaktiv (Dienstkonten ohne Passwort-Login).
- Sysinternals-Suite (Process Explorer, Procmon, Procdump …) gehört in jeden Werkzeugkasten; Task-Manager-Reiter kennen.

**Verwaltung**
- CMD für Klassiker (`help`, `ipconfig /all`, `dir`, `tree`), PowerShell für alles Weitere: Cmdlets nach dem Muster Verb-Nomen, Aliase (`Get-Alias`, `New-Alias`), Module, Skripte.
- **Execution Policy** (Restricted, AllSigned, RemoteSigned, Unrestricted, Bypass, Undefined) ist eine Komfortbremse, keine Sicherheitsgrenze – sie lässt sich z. B. pro Prozess umgehen (`-Scope Process`).
- WMI: Verwaltungsschnittstelle für Abfragen und Aktionen (lokal und remote) über `wmic` (veraltet) oder `Get-WmiObject`/`Get-CimInstance` und `Invoke-WmiMethod`. Wird von Admins und Angreifern gleichermaßen genutzt.
- MMC: Rahmen für Snap-ins (Dienste, Computerverwaltung, Gruppenrichtlinien …), auch für entfernte Rechner.
- WSL: Linux-Umgebung unter Windows – praktisch, aber auch ein Ort, an dem sich Werkzeuge an Windows-Schutzmechanismen vorbei ausführen lassen.
- Server Core: Windows Server ohne Desktop; Verwaltung über Kommandozeile, PowerShell und Remote-Werkzeuge; viele GUI-Tools fehlen.

**Sicherheitsmechanismen**
- **SID**: eindeutige Kennung für Benutzer/Gruppen, Aufbau `S-1-5-21-<Domänen-/Rechnerteil>-<RID>` (z. B. RID 500 = eingebauter Administrator). Anzeigen mit `whoami /user`.
- SAM speichert lokale Konten; Zugriff wird über ACLs aus ACEs geregelt.
- UAC: Auch Admins arbeiten zunächst mit eingeschränktem Token, erhöhte Rechte erst nach Bestätigung.
- Application Whitelisting / AppLocker: nur erlaubte Programme laufen lassen; Gruppenrichtlinien (lokal mit `gpedit.msc`, in Domänen zentral); Windows Defender (Status mit `Get-MpComputerStatus`).

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| NTFS | Standard-Dateisystem mit Berechtigungen und Journaling |
| ACL / ACE | Berechtigungsliste / einzelner Eintrag darin |
| DACL / SACL | Wer darf was / was wird protokolliert |
| icacls | Kommandozeilenwerkzeug für NTFS-Rechte |
| Hive | Oberste Ebene der Registry (z. B. HKLM) |
| LSASS | Prozess für Anmeldung und Sicherheitsrichtlinien, hält Anmeldedaten im Speicher |
| SDDL | Textformat für Sicherheitsbeschreibungen (z. B. Dienstrechte) |
| SID / RID | Sicherheitskennung / relativer letzter Teil davon |
| SAM | Lokale Kontendatenbank |
| UAC | Bestätigung vor erhöhten Rechten |
| Execution Policy | Regel, ob/welche PowerShell-Skripte laufen (keine echte Sicherheitsgrenze) |
| WMI / CIM | Verwaltungsschnittstelle / zugrunde liegendes Datenmodell |
| MMC / Snap-in | Verwaltungskonsole / Modul darin |
| Server Core | Server-Installation ohne Desktop |

## Befehle und Tools (Merkzettel)

```bat
:: CMD
dir C:\ /a
tree "C:\Program Files (x86)\<Ordner>"
icacls C:\Users
icacls C:\Users /grant <user>:F
net share
reg query "HKCU\Software\<Key>" /v <Wert>
reg add "HKCU\Software\<Key>" /v <Wert> /t REG_SZ /d "<Daten>" /f
reg delete "HKCU\Software\<Key>" /f
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run
sc qc <dienst>
sc sdshow <dienst>
wmic os list brief
help <befehl>
ipconfig /all
```

```powershell
# PowerShell
Get-WmiObject -Class Win32_OperatingSystem | Select Version,BuildNumber
Get-Service | ? {$_.Status -eq "Running"} | Select -First 2 | fl
Get-Acl -Path HKLM:\System\CurrentControlSet\Services\<dienst> | fl
Get-Alias; New-Alias -Name "<Name>" <Cmdlet>
Get-Module | Select Name,ExportedCommands
Get-ExecutionPolicy -List; Set-ExecutionPolicy Bypass -Scope Process
Get-ChildItem -Hidden
whoami /user
Get-MpComputerStatus
```

```bash
# Von Linux aus
xfreerdp /v:<ziel> /u:<benutzer>          # RDP (Passwort nicht ins Repo!)
smbclient -L //<ziel> -U <benutzer>       # Freigaben auflisten
sudo apt install cifs-utils && sudo mount -t cifs //<ziel>/<freigabe> /mnt/<ordner> -o username=<benutzer>
```

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

- Das Skills Assessment übt eine typische Admin-Aufgabe: Freigabe mit Unterordner anlegen, Benutzer und Sicherheitsgruppe erstellen, Freigabe- und NTFS-Rechte vergeben, per PowerShell Dienstinfos abfragen. Lösungswerte gehören nicht ins Repo.
- Eigene Übung: Auf einer Test-VM einen Ordner freigeben und nacheinander „Freigabe: Lesen / NTFS: Ändern“ und „Freigabe: Ändern / NTFS: Lesen“ testen – in beiden Fällen gilt über das Netz „Lesen“.

## Bezug zu Studium und Projekten

- Gustav und Claude Desktop laufen auf dem Windows-Laptop; Autostart-Einträge (Run-Keys, Aufgabenplanung) und Dienste lassen sich mit den Befehlen hier nachvollziehen.

## Offene Fragen

_noch offen_
