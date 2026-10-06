# Certs

Mein Lern- und Nachweis-Repo für Zertifizierungen: Fortschritt, Modul-Notizen und Prüfungsvorbereitung an einem Ort. Jedes Zertifikat bekommt einen eigenen Ordner mit eigener README, eigenem Status und je einem Unterordner pro Modul.

> **Inoffiziell.** Dieses Repo gehört nicht zu Hack The Box und wird nicht von HTB betrieben. „Hack The Box“, „HTB Academy“ und die Zertifikatsnamen sind Marken ihrer Inhaber. Die Lerninhalte der Academy gehören HTB; hier stehen nur eigene Notizen (siehe Regeln).

## Zertifikate

| Kürzel | Zertifikat | Anbieter | Status | Ordner |
|---|---|---|---|---|
| CJCA | Certified Junior Cybersecurity Associate | Hack The Box | 🟨 in Arbeit (Module) | [CJCA/](CJCA/) |
| CPTS | Certified Penetration Testing Specialist | Hack The Box | 📅 geplant (nach CJCA) | – |

Gesamtüberblick und nächste Schritte: [STATUS.md](STATUS.md)

## Aufbau

```text
Certs/
├── README.md                 dieses Dokument
├── STATUS.md                 Gesamtstatus über alle Zertifikate
├── _templates/               Vorlagen für neue Zertifikate und Module
└── <KÜRZEL>/                 ein Ordner pro Zertifikat, z. B. CJCA
    ├── README.md             Überblick, Prüfung, Zugang, Modulübersicht
    ├── STATUS.md             Fortschritt je Modul, offene Punkte
    ├── MODULES.md            Module und Inhalte (Kurzbeschreibung, Prüfungsbezug)
    └── modules/
        └── NN-<modul>/       ein Ordner pro Modul
            └── README.md     Lern-Checkliste und eigene Notizen
```

## Arbeitsweise

1. Modul in der Academy durcharbeiten.
2. Eigene Notizen in `<KÜRZEL>/modules/NN-<modul>/README.md` festhalten (Checkliste abhaken, Kernaussagen, Befehle, Fragen).
3. Fortschritt in `<KÜRZEL>/STATUS.md` nachziehen, bei Bedarf auch im Gesamt-[STATUS.md](STATUS.md).
4. Committen, eine logische Änderung pro Commit, z. B. `cjca(04): Linux Fundamentals abgeschlossen`.

Ein neues Zertifikat anlegen: [_templates/CERT-README.md](_templates/CERT-README.md) und [_templates/MODUL-README.md](_templates/MODUL-README.md) kopieren, Ordner `<KÜRZEL>/` anlegen, in der Tabelle oben eintragen.

## Regeln

- **Eigene Worte.** Keine Modultexte, Grafiken oder Aufgabentexte der Academy kopieren. Erlaubt sind Gliederungen (Abschnittstitel), Stichworte, eigene Zusammenfassungen und eigene Beispiele.
- **Keine Lösungen und keine Prüfungsinhalte.** Keine Antworten auf Modulfragen, keine Flags, keine Lösungen zu Skills Assessments oder Prüfung, keine Details zur Prüfungsumgebung.
- **Keine Zugangsdaten.** Keine Passwörter, Tokens, API-Keys, `.ovpn`-Dateien oder VPN-/Pwnbox-Zugänge, auch nicht in Beispielen. Das `.gitignore` fängt typische Dateien ab, ersetzt aber nicht das Mitdenken.
- **Nur erlaubte Ziele.** Befehle und Techniken ausschließlich in den dafür vorgesehenen Lab-Umgebungen anwenden.
- **Vor der Veröffentlichung** die Nutzungsbedingungen des Anbieters prüfen; bis dahin bleibt das Repo privat.
