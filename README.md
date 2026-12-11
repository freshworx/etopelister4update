```
       _                        _      _     _
   ___| |_ ___  _ __   ___     | |    (_)___| |_ ___ _ __
  / _ \ __/ _ \| '_ \ / _ \    | |    | / __| __/ _ \ '__|
 |  __/ || (_) | |_) |  __/    | |___ | \__ \ ||  __/ |
  \___|\__\___/| .__/ \___|    |_____||_|___/\__\___|_|
               |_|

                                                  _____   ____
   Desktop-Updates                      __   __  |___ /  | ___|
   macOS                                \ \ / /    |_ \  |___ \
   Windows 64 Bit                        \ V /    ___) |_ ___) |
   Windows 32 Bit                         \_/    |____/(_)____/
```

# etope Lister 3.5 – Update-Dateien

Dieses Repository enthält **keinen Quellcode**. Es stellt die Installations- und Update-Dateien
der Desktop-Anwendung **etope Lister 3.5** (macOS und Windows) als
[GitHub Releases](https://github.com/freshworx/etopelister4update/releases) bereit.
Die eingebaute Update-Funktion lädt neue Versionen automatisch von hier.

> **Neu installieren?** Bitte immer über die offizielle Download-Seite:
> **https://etope-lister.com/download**
>
> **Schon installiert?** Updates kommen von selbst (Menü „Nach Updates suchen …“).

---

## Aktuelle Version

| Plattform | Datei im Release | Voraussetzung |
|---|---|---|
| macOS (Apple Silicon und Intel) | `etopeLister-<Version>-macOS.dmg` | macOS 14.4 oder neuer |
| Windows 64 Bit | `etopeLister-<Version>-windows-x64-setup.exe` | Windows 10 (1809) oder neuer, auch Windows 11 auf ARM |
| Windows 32 Bit | `etopeLister-<Version>-windows-x86-setup.exe` | Windows 7 SP1 oder neuer |
| macOS-Update | `etopeLister-<Version>.zip` | nur für die automatische Aktualisierung |

Die jeweils neueste Version steht oben in der
[Release-Liste](https://github.com/freshworx/etopelister4update/releases/latest).

## Sicherheit

```
  ┌─────────┬────────────────────────────────────────────────────────────┐
  │ macOS   │ Developer ID signiert und von Apple notarisiert            │
  │ Windows │ Authenticode-Signatur „Freshworx GmbH & Co.KG“             │
  │ Updates │ jede Datei zusätzlich mit EdDSA-Signatur (Sparkle) geprüft │
  └─────────┴────────────────────────────────────────────────────────────┘
```

Die Anwendung installiert ein Update nur, wenn dessen Signatur zum fest eingebauten
Schlüssel passt. Eine manipulierte Datei wird abgelehnt.

## Update-Kanäle

| Kanal | Appcast |
|---|---|
| macOS | https://etope-lister.com/versions/mac/appcast.xml |
| Windows 64 Bit | https://etope-lister.com/versions/windows-x64/appcast.xml |
| Windows 32 Bit | https://etope-lister.com/versions/windows-x86/appcast.xml |

## Gut zu wissen

- **etope Lister 4** ist die Web-Version mit allen Neuerungen: https://etope-lister.com
- Daten aus etope Lister 3 lassen sich in der Anwendung über *Datei → Migration zu etope Lister 4 …*
  übernehmen.
- Lizenzen der enthaltenen Open-Source-Komponenten: in der Anwendung unter
  *Info → Lizenzen und Open Source*.

---

<sub>etope Lister ist eine Software von Freshworx. Alle Rechte vorbehalten.</sub>
