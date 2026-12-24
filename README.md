```
       _                        _      _     _
   ___| |_ ___  _ __   ___     | |    (_)___| |_ ___ _ __
  / _ \ __/ _ \| '_ \ / _ \    | |    | / __| __/ _ \ '__|
 |  __/ || (_) | |_) |  __/    | |___ | \__ \ ||  __/ |
  \___|\__\___/| .__/ \___|    |_____||_|___/\__\___|_|
               |_|

                                        _____   ____           _  _
   Desktop-Updates                     |___ /  | ___|         | || |
   macOS                                 |_ \  |___ \    _    | || |_
   Windows 64 Bit                       ___) |_ ___) |  (_)   |__   _|
   Windows 32 Bit                      |____/(_)____/            |_|
```

# etope Lister – Update-Dateien

Dieses Repository enthält **keinen Quellcode**. Es stellt die Installations- und Update-Dateien
der Desktop-Anwendungen **etope Lister 3.5** und **etope Lister 4 (Beta)** für macOS und Windows als
[GitHub Releases](https://github.com/freshworx/etopelister4update/releases) bereit.
Die eingebaute Update-Funktion lädt neue Versionen automatisch von hier.

> **Neu installieren?** Bitte immer über die offizielle Download-Seite:
> **https://etope-lister.com/download**
>
> **Schon installiert?** Updates kommen von selbst. In 3.5 auch über das Menü „Nach Updates suchen …“,
> etope Lister 4 zeigt nach dem Laden, was neu ist.

| Programm | Release | Stand |
|---|---|---|
| etope Lister 3.5 | `v3.5.x`, als „Latest“ markiert | [neueste Version](https://github.com/freshworx/etopelister4update/releases/latest) |
| etope Lister 4 | `v4.x.y`, als Vorabversion markiert | Beta, siehe [Release-Liste](https://github.com/freshworx/etopelister4update/releases) |

Beide Programme können nebeneinander installiert sein.

---

## etope Lister 4 (Beta)

Die neue Desktop-Anwendung zu [etope-lister.com](https://etope-lister.com). Sie ist noch in der Beta
und kann Fehler enthalten. Fehler und Wünsche bitte über *Hilfe → Problem melden oder Verbesserung
vorschlagen*.

| Plattform | Datei im Release | Voraussetzung |
|---|---|---|
| macOS (Apple Silicon) | `etope-lister-4-<Version>-mac-arm64.dmg` | macOS 13 oder neuer, Mac mit Apple-Chip |
| Windows 64 Bit | `etope-lister-4-<Version>-win-x64.exe` | Windows 10 oder neuer, auch Windows 11 auf ARM |
| macOS-Update | `etope-lister-4-<Version>-mac-arm64.zip` | nur für die automatische Aktualisierung |
| Update-Angaben | `latest-mac.yml`, `latest.yml`, `*.blockmap` | nur für die automatische Aktualisierung |

Intel-Macs und 32-Bit-Windows unterstützt etope Lister 4 nicht.

## etope Lister 3.5

| Plattform | Datei im Release | Voraussetzung |
|---|---|---|
| macOS (Apple Silicon und Intel) | `etopeLister-<Version>-macOS.dmg` | macOS 14.4 oder neuer |
| Windows 64 Bit | `etopeLister-<Version>-windows-x64-setup.exe` | Windows 10 (1809) oder neuer, auch Windows 11 auf ARM |
| Windows 32 Bit | `etopeLister-<Version>-windows-x86-setup.exe` | Windows 7 SP1 oder neuer |
| macOS-Update | `etopeLister-<Version>.zip` | nur für die automatische Aktualisierung |

## Sicherheit

```
  ┌─────────────┬───────────────────────────────────────────────────────────┐
  │ macOS       │ Developer ID signiert und von Apple notarisiert           │
  │ Windows     │ Authenticode-Signatur „Freshworx GmbH & Co.KG“            │
  │ Updates 3.5 │ jede Update-Datei zusätzlich mit EdDSA-Signatur (Sparkle) │
  │ Updates 4   │ SHA-512-Prüfsumme und Signatur des Herausgebers           │
  └─────────────┴───────────────────────────────────────────────────────────┘
```

Die Anwendungen installieren ein Update nur, wenn Signatur und Prüfsumme passen. Eine manipulierte
Datei wird abgelehnt. Veröffentlichte Releases werden zusätzlich automatisch darauf geprüft.

## Gut zu wissen

- Daten aus etope Lister 3 lassen sich in etope Lister 3.5 über *Datei → Migration zu etope Lister 4 …*
  übernehmen.
- Lizenzen der enthaltenen Open-Source-Komponenten: in 3.5 unter *Info → Lizenzen und Open Source*,
  in etope Lister 4 unter *Hilfe → Lizenzen der verwendeten Bibliotheken*.

---

<sub>etope Lister ist eine Software von Freshworx. Alle Rechte vorbehalten.</sub>
