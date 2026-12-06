# 04 – Linux Fundamentals

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 4 von 20 |
| Schwierigkeit / Typ | Fundamental / Allgemein |
| Abschnitte | 30 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/linux-fundamentals) |
| Status | 🟨 in Arbeit (15 von 30 laut Academy, Stand 2026-12-05) |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [x] 01 Linux Structure
- [x] 02 Linux Distributions
- [x] 03 Introduction to Shell
- [x] 04 Prompt Description
- [x] 05 Getting Help
- [ ] 06 System Information
- [ ] 07 Navigation
- [ ] 08 Working with Files and Directories
- [ ] 09 Editing Files
- [ ] 10 Find Files and Directories
- [ ] 11 File Descriptors and Redirections
- [ ] 12 Filter Contents
- [ ] 13 Regular Expressions
- [ ] 14 Permission Management
- [ ] 15 User Management
- [ ] 16 Package Management
- [ ] 17 Service and Process Management
- [ ] 18 Task Scheduling
- [x] 19 Network Services
- [ ] 20 Working with Web Services
- [x] 21 Backup and Restore
- [ ] 22 File System Management
- [x] 23 Containerization
- [x] 24 Network Configuration
- [x] 25 Remote Desktop Protocols in Linux
- [x] 26 Linux Security
- [x] 27 Firewall Setup
- [x] 28 System Logs and Monitoring
- [x] 29 Solaris
- [x] 30 Shortcuts

## Kernaussagen (eigene Worte)

> Vorbereitet am 2026-12-05 anhand der Abschnitte (Struktur, behandelte Befehle und Tabellen) und in eigenen Worten erklärt. Die ersten fünf Abschnitte vollständig gelesen, ab Abschnitt 6 die Gliederung und die gezeigten Befehle ausgewertet. Beim Durcharbeiten prüfen und um eigene Erfahrungen ergänzen.

**Grundidee**
- Linux = Kernel; Distribution = Kernel + Werkzeuge + Paketverwaltung. Für Security relevant: Debian/Ubuntu (Server), RHEL/CentOS (Unternehmen), Parrot (Pwnbox) und Kali (Angreifer-Werkzeugkasten).
- Philosophie: alles ist eine Datei, kleine Programme mit einer Aufgabe, über Pipes verkettet, Konfiguration als Text. Daraus folgt der Arbeitsstil im ganzen Pfad: Ausgaben filtern und verketten statt GUI.
- Aufbau: Bootloader (GRUB) → Kernel → Daemons (Hintergrunddienste) → Shell → optional Grafik (X-Server, Desktop).
- Verzeichnisbaum nach FHS: `/etc` Konfiguration, `/var` veränderliche Daten und Logs, `/home` Benutzer, `/root` Home von root, `/tmp` temporär (wird geleert), `/dev` Geräte, `/opt` Fremdsoftware, `/usr` Programme und Bibliotheken, `/boot` Kernel.

**Shell-Grundlagen**
- Terminal(-Emulator) ist das Fenster, die Shell (meist Bash) der Interpreter. Multiplexer wie tmux teilen eine Sitzung in Fenster/Bereiche.
- Prompt: `$` normaler Benutzer, `#` root, `~` Home. Aussehen über die Variable `PS1` (z. B. `\u`, `\h`, `\w`, `\t`). In Reverse-Shells fehlt der Prompt oft, weil PS1 nicht gesetzt ist. Für Pentest-Dokumentation lohnt ein Prompt mit Uhrzeit, dazu `script` oder `.bash_history`.
- Hilfe: `man`, `--help`/`-h`, `apropos`, explainshell.com.

**Dateien und Text**
- Ein-/Ausgabe hat drei Kanäle: STDIN (0), STDOUT (1), STDERR (2). Mit `>`, `>>`, `2>`, `2>/dev/null`, `<`, Heredoc und Pipes lassen sich Ausgaben trennen, verwerfen und weiterreichen.
- `find` ist das Universalwerkzeug (nach Typ, Name, Besitzer, Größe, Datum, mit `-exec`), `locate` ist schneller, braucht aber eine aktuelle Datenbank (`updatedb`).
- Filterkette am Beispiel `/etc/passwd`: `grep -v` (Systemkonten raus) → `cut`/`tr` (Felder trennen) → `column -t` (Tabelle) → `awk` (Spalten auswählen) → `sed` (ersetzen) → `wc -l` (zählen). Regex mit `grep -E`: Gruppen `( )`, Alternativen `|`, „und“ über `.*` oder zwei Greps.

![Jeder Prozess hat drei Kanäle – Umleitungen und Pipes steuern, wohin sie fließen.](img/streams.svg)
*Abb.: Jeder Prozess hat drei Kanäle – Umleitungen und Pipes steuern, wohin sie fließen.*

**Rechte und Benutzer**
- `ls -l` lesen: Typ, dann je drei Bits für Besitzer/Gruppe/andere (r=4, w=2, x=1). Ändern mit `chmod` (symbolisch oder oktal), Besitz mit `chown user:gruppe`.
- Sonderrechte: SUID/SGID (Programm läuft mit den Rechten des Besitzers/der Gruppe – klassischer Ansatzpunkt für Rechteausweitung), Sticky Bit (in gemeinsamen Ordnern wie `/tmp` darf nur der Besitzer löschen).
- Benutzerverwaltung: `sudo`, `su`, `useradd`, `usermod`, `userdel`, `passwd`, Gruppen; `/etc/passwd` (Konten) vs. `/etc/shadow` (Hashes, nur root).

![Eine Zeile aus ls -l zerlegt: Typ, drei Rechte-Tripel und ihre Oktalwerte.](img/rechte.svg)
*Abb.: Eine Zeile aus ls -l zerlegt: Typ, drei Rechte-Tripel und ihre Oktalwerte.*

**System betreiben**
- Pakete: `apt` (Debian-Welt, Quellen in `sources.list(.d)`), `dpkg` für einzelne `.deb`, dazu `snap`, `pip`, `gem`, `git clone`.
- Dienste mit systemd: `systemctl start|stop|status|enable`, Logs mit `journalctl -u <dienst>`. Prozesse mit `ps aux`, beenden per Signal (`kill -l`; 15 = höflich beenden, 9 = hart beenden, 19/20 = anhalten). Jobsteuerung: `&`, `Ctrl+Z`, `jobs`, `bg`, `fg`. Verkettung: `;` (immer), `&&` (nur bei Erfolg), `|` (Ausgabe weiterreichen).
- Zeitsteuerung: Cron (fünf Zeitfelder: Minute, Stunde, Tag, Monat, Wochentag) oder systemd-Timer (`.timer` + `.service`, danach `daemon-reload`).
- Netzdienste: OpenSSH, NFS (Freigaben in `/etc/exports`; `no_root_squash` ist gefährlich, weil root auf dem Client auch root auf der Freigabe bleibt), Apache, schneller Webserver mit `python3 -m http.server`, OpenVPN.
- Backup: `rsync` (lokal, auf Server, mit `-e ssh` verschlüsselt, mit `--delete` gespiegelt), Automatisierung per Skript + Cron, Anmeldung per SSH-Schlüssel (`ssh-keygen`, `ssh-copy-id`).
- Dateisysteme: Inodes (`ls -i`), Links, `fdisk -l`, `mount`/`umount`, dauerhafte Einhängepunkte in `/etc/fstab`, Swap.
- Container: Docker (Image aus Dockerfile bauen, `run`, `ps`, `stop`, `rm`, `rmi`, `logs`) und LXC (Systemcontainer, `lxc-*`-Befehle). Container sind keine VMs – Isolation hängt am Kernel und an der Konfiguration (z. B. Mitglieder der Gruppe `docker` sind praktisch root).

**Netz und Sicherheit**
- Netzwerk konfigurieren: `ip`/`ifconfig`, Route/Gateway, DNS in `/etc/resolv.conf`, Interfaces in `/etc/network/interfaces`. Fehlersuche mit `ping`, `traceroute`, `netstat`/`ss`.
- Zugriffsmodelle: DAC (Besitzer entscheidet, klassische Unix-Rechte), MAC (System erzwingt Regeln: SELinux, AppArmor), RBAC (Rechte nach Rolle).
- Härtung: Updates (`apt update && apt dist-upgrade`), TCP Wrappers (`/etc/hosts.allow`, `/etc/hosts.deny` – erst allow, dann deny), Firewall mit iptables: Tabellen (filter, nat, mangle), Chains (INPUT, OUTPUT, FORWARD …), Regeln mit Matches (`-p`, `--dport`, `-s`, `-m state` …) und Targets (ACCEPT, DROP, REJECT, LOG, NAT-Ziele).
- Logs: Kernel-, System- (syslog), Authentifizierungs- (`auth.log`), Anwendungs- und Sicherheitslogs; typische Orte unter `/var/log/` (Apache, Nginx, SSH, Datenbanken, systemd-Journal).
- Remote-Desktop: X11-Forwarding über SSH (`ssh -X`), XDMCP (unsicher, unverschlüsselt), VNC – am besten nur über einen SSH-Tunnel (`ssh -L`).
- Solaris als Unix-Verwandter: andere Befehle für dieselben Aufgaben (`showrev`, `pkgadd`, `share`, `pfiles`, `truss` statt `strace`).

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| Kernel / Distribution | Kern des Systems / Kernel plus Software-Auswahl und Paketverwaltung |
| Daemon | Hintergrunddienst |
| FHS | Standard für die Verzeichnisstruktur |
| PS1 | Variable, die den Prompt formt |
| STDIN/STDOUT/STDERR | Eingabe (0), Ausgabe (1), Fehlerausgabe (2) |
| SUID / SGID / Sticky Bit | Ausführung mit Besitzer-/Gruppenrechten / Löschschutz in gemeinsamen Ordnern |
| Signal | Nachricht an einen Prozess (z. B. SIGTERM 15, SIGKILL 9) |
| systemd-Timer | systemd-Alternative zu Cron |
| no_root_squash | NFS-Option, die root vom Client nicht herabstuft (Risiko) |
| Inode | Verwaltungseintrag einer Datei im Dateisystem |
| fstab | Liste der beim Start einzuhängenden Dateisysteme |
| DAC / MAC / RBAC | Zugriffskontrolle nach Besitzer / Systemregel / Rolle |
| TCP Wrappers | Zugriffslisten pro Dienst über hosts.allow/hosts.deny |
| Chain / Target (iptables) | Regelkette eines Verkehrswegs / Aktion bei Treffer |

## Befehle und Tools (Merkzettel)

```bash
# System kennenlernen
whoami; id; hostname; uname -a; uname -r; ip a; ss -tulpn; ps aux; env; lsblk; lsusb; lspci; lsof

# Navigation und Dateien
pwd; ls -la; cd -; touch f; mkdir -p a/b/c; tree; mv alt neu; cp quelle ziel

# Suchen
which <prog>
find / -type f -name "*.conf" -user root -size +20k -newermt 2020-03-03 -exec ls -al {} \; 2>/dev/null
sudo updatedb && locate <muster>

# Umleiten und filtern
cmd 2>/dev/null > out.txt; cmd 2> err.txt 1> out.txt; cmd >> out.txt
grep -v "nologin\|false" /etc/passwd | cut -d":" -f1
cat /etc/passwd | tr ":" " " | column -t | awk '{print $1, $NF}' | sed 's/bin/XYZ/g' | wc -l
grep -E "(muster1|muster2)" datei

# Rechte und Benutzer
chmod 754 datei; chmod u+x skript; chown user:gruppe datei
find / -perm -4000 2>/dev/null          # SUID-Dateien finden
sudo -l; su - <user>; useradd/usermod/userdel; passwd

# Pakete, Dienste, Prozesse
apt-cache search <name>; apt list --installed; sudo apt install <paket> -y; sudo dpkg -i paket.deb
systemctl status|start|enable <dienst>; systemctl list-units --type=service; journalctl -u <dienst> --no-pager
kill -l; kill <PID>; jobs; bg; fg 1
crontab -e

# Dienste und Übertragung
python3 -m http.server 8000 [--directory <pfad>]
curl -I http://ziel; wget http://ziel/datei
rsync -avz -e ssh quelle/ user@server:/ziel/

# Dateisysteme
sudo fdisk -l; mount; sudo mount /dev/sdb1 /mnt/usb; sudo umount /mnt/usb; cat /etc/fstab

# Netz und Firewall
sudo ip link set eth0 up; sudo ip addr add <IP>/<CIDR> dev eth0
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
ssh -L 5901:127.0.0.1:5901 -N -f -l <user> <server>   # Port-Weiterleitung (z. B. VNC)
ssh -X <user>@<server> <programm>                     # X11-Forwarding
```

Tastenkürzel: `Tab` (Vervollständigen), `Ctrl+A/E` (Zeilenanfang/-ende), `Ctrl+U` (Zeile löschen), `Ctrl+Y` (wieder einfügen), `Ctrl+C` (abbrechen), `Ctrl+D` (EOF/abmelden), `Ctrl+L` (leeren), `Ctrl+Z` (anhalten), `Ctrl+R` (Verlauf durchsuchen).

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

- Übung zum Filtern: alle Benutzer mit echter Login-Shell aus `/etc/passwd` holen und mit Home-Verzeichnis als Tabelle ausgeben.
- Übung zu Rechten: in einem Testordner eine Datei mit `chmod 640` anlegen und vorhersagen, wer lesen/schreiben darf; danach mit einem zweiten Benutzer prüfen.
- Übung zu Cron vs. systemd-Timer: denselben Job einmal als Crontab-Zeile und einmal als Timer-Unit formulieren.

## Bezug zu Studium und Projekten

- Homelab-VPS (Ubuntu 24.04): Docker, Caddy, n8n und Postgres laufen dort; die Befehle aus „Service and Process Management“, „Containerization“ und „System Logs“ sind direkt im Alltag nutzbar (`docker compose`, `journalctl`, Logs unter `/var/log`).
- Homelab: Vault-Sync per Cron alle 5 Minuten und Backup um 04:00 sind genau die Muster aus „Task Scheduling“ und „Backup and Restore“.
- Homelab: Swap (2 GB) und `fstab` gehören zu „File System Management“.

## Offene Fragen

_noch offen_
