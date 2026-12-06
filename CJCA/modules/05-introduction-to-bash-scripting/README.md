# 05 – Introduction to Bash Scripting

| Feld | Wert |
|---|---|
| Zertifikat / Position | CJCA, Modul 5 von 20 |
| Schwierigkeit / Typ | Easy / Allgemein |
| Abschnitte | 10 |
| Cubes-Belohnung | +10 |
| Link | [Academy-Seite](https://academy.hackthebox.com/course/preview/introduction-to-bash-scripting) |
| Status | ⬜ offen |
| Zuletzt bearbeitet | 2026-12-05 (Notizen vorbereitet) |

Kurzbeschreibung und Prüfungsbezug: [MODULES.md](../../MODULES.md) · Fortschritt: [STATUS.md](../../STATUS.md)

## Lern-Checkliste

- [ ] 01 Bourne Again Shell
- [ ] 02 Conditional Execution
- [ ] 03 Arguments, Variables, and Arrays
- [ ] 04 Comparison Operators
- [ ] 05 Arithmetic
- [ ] 06 Input and Output Control
- [ ] 07 Flow Control - Loops
- [ ] 08 Flow Control - Branches
- [ ] 09 Functions
- [ ] 10 Debugging

## Kernaussagen (eigene Worte)

> Vorbereitet am 2026-12-05: Einführungsabschnitt vollständig gelesen, die übrigen Abschnitte über Gliederung, Tabellen und gezeigte Befehle ausgewertet; Erklärungen in eigenen Worten, Beispiele selbst geschrieben. Die Übungsskripte des Moduls („Exercise Script“) sind bewusst nicht gelöst.

- Bash-Skripte werden nicht kompiliert, sondern vom Interpreter Zeile für Zeile ausgeführt. Aufruf über `bash skript.sh`, `sh skript.sh` oder – mit Ausführungsrecht und Shebang – `./skript.sh`.
- Das Modul baut alles an einem roten Faden auf: einem Recon-Skript, das zu einer Domain die IP-Adressen auflöst, per whois den Netzbereich ermittelt und Hosts anpingt. Jeder Abschnitt erklärt einen Baustein dieses Skripts.
- **Bausteine:**
  - *Shebang* (`#!/bin/bash`) legt den Interpreter fest.
  - *Argumente* `$1…$9`, Anzahl `$#`, alle `$@`, Skriptname `$0`, eigene PID `$$`, Exit-Code des letzten Befehls `$?`.
  - *Variablen*: Zuweisung ohne Leerzeichen um `=`; mit Leerzeichen interpretiert Bash den Namen als Befehl. Befehlsausgabe in Variable: `var=$(befehl)`.
  - *Arrays*: `arr=(a b c)`, Zugriff `${arr[0]}`, alle `${arr[@]}`; Leerzeichen trennen Elemente, Anführungszeichen halten sie zusammen.
  - *Bedingungen*: `if … then … elif … else … fi`; Vergleiche in `[ ]` bzw. `[[ ]]`.
  - *Vergleichsoperatoren*: Strings (`==`, `!=`, `<`, `>`, `-z` leer, `-n` nicht leer), Zahlen (`-eq -ne -lt -le -gt -ge`), Dateien (`-e` existiert, `-f` Datei, `-d` Ordner, `-L` Link, `-s` nicht leer, `-r/-w/-x` Rechte, `-O/-G` Besitz), Logik (`!`, `&&`, `||`).
  - *Arithmetik*: `$(( ))` mit `+ - * / %`, Inkrement `((i++))`; Länge einer Variable `${#var}`.
  - *Ein-/Ausgabe*: `read -p "Frage: " var` für Eingaben, `echo -e` für Ausgaben mit Escape-Zeichen, `tee -a` schreibt gleichzeitig auf den Bildschirm und in eine Datei.
  - *Schleifen*: `for x in liste; do …; done`, `while [ bedingung ]; do …; done` (mit `break`/`continue`), `until` (läuft, bis die Bedingung wahr wird).
  - *Verzweigung*: `case $var in muster) … ;; *) … ;; esac` als übersichtliche Menüauswahl.
  - *Funktionen*: `name() { … }` oder `function name { … }`; vor dem Aufruf definieren; Parameter innerhalb wieder `$1…`; `return` liefert nur einen Status (0–255), Daten gibt man per `echo` aus und fängt sie mit `$(…)`.
  - *Exit-Codes*: 0 Erfolg, 1 allgemeiner Fehler, 2 Fehlgebrauch, 126 nicht ausführbar, 127 Befehl nicht gefunden, 128+n Abbruch durch Signal n (z. B. 130 = Ctrl+C).
  - *Debugging*: `bash -x skript.sh` zeigt jeden ausgeführten Befehl mit eingesetzten Werten, `-v` zusätzlich die gelesenen Zeilen.

![Jeder Befehl liefert einen Exit-Code – darauf bauen if, && und || auf.](img/exitcodes.svg)
*Abb.: Jeder Befehl liefert einen Exit-Code – darauf bauen if, && und || auf.*

## Begriffe

| Begriff | Bedeutung (eigene Worte) |
|---|---|
| Shebang | Erste Zeile `#!…`, wählt den Interpreter |
| Positional Parameters | `$1`, `$2`, … – übergebene Argumente |
| Command Substitution | `$(befehl)` setzt die Ausgabe eines Befehls ein |
| Exit-Code | Rückgabewert eines Befehls, in `$?` |
| Here-String / Heredoc | Text direkt als Eingabe übergeben (`<<<`, `<<EOF`) |
| `[ ]` vs. `[[ ]]` | POSIX-Test vs. Bash-Erweiterung (u. a. Muster, `&&`/`||` innerhalb) |

## Befehle und Tools (Merkzettel)

```bash
chmod +x skript.sh && ./skript.sh arg1 arg2
bash -x skript.sh            # Ablauf nachverfolgen
bash -x -v skript.sh         # zusätzlich Quellzeilen anzeigen
man ascii                    # Zeichentabelle (für String-Vergleiche mit < >)

# Recon-Helfer, die das Beispielskript nutzt
host <domain>                # DNS-Auflösung
whois <ip>                   # Netzbereich / Inhaber
prips <cidr>                 # alle IPs eines CIDR-Bereichs ausgeben
ping -c 2 <ip> > /dev/null 2>&1 && echo "up"
```

## Eigene Beispiele und Übungsnotizen (ohne Lösungen)

Eigenes Gerüst, das die Bausteine kombiniert (nur in eigenen Lab-Netzen verwenden):

```bash
#!/bin/bash
# Prüft, welche Hosts eines /24-Netzes antworten.
if [ $# -ne 1 ]; then
  echo "Aufruf: $0 <netz, z. B. 10.0.0>"
  exit 1
fi
netz=$1
up=0
for i in $(seq 1 254); do
  if ping -c 1 -W 1 "$netz.$i" > /dev/null 2>&1; then
    echo "$netz.$i antwortet"
    ((up++))
  fi
done
echo "$up Hosts erreichbar"
```

- Erweiterungsideen zum Üben: Ergebnis zusätzlich mit `tee` in eine Datei schreiben; Menü mit `case`; Ping als Funktion auslagern.

## Bezug zu Studium und Projekten

- Homelab: `vault-sync.sh` auf dem Server ist ein echtes Beispiel für die Muster aus dem Modul (Exit-Codes prüfen, bei Fehler Meldung auslösen statt still weiterzulaufen).

## Offene Fragen

_noch offen_
