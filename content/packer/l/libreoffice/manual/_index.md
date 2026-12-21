---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "LibreOffice manual banner"
  capt: "Manual page for LibreOffice"
meta:
  file: ""
  desc: "LibreOffice CLI and usage manual"
  capt: "Command reference for LibreOffice"
draft: false
title: "LibreOffice Manual"
terms: "Manual"
owner: "The Document Foundation"
description: "Command-line reference and usage manual for LibreOffice (org.libreoffice.LibreOffice) Flatpak package."
---

## NAME

**libreoffice** — Comprehensive, open-source office suite including Writer, Calc, Impress, Draw, and Base.

## SYNOPSIS

```bash
flatpak run org.libreoffice.LibreOffice [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.libreoffice.LibreOffice` | Install LibreOffice from Flathub |
| `flatpak run org.libreoffice.LibreOffice` | Launch LibreOffice |
| `flatpak update org.libreoffice.LibreOffice` | Update LibreOffice to the latest version |
| `flatpak info org.libreoffice.LibreOffice` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.libreoffice.LibreOffice` | Remove LibreOffice from the system |

## FILES

- `~/.var/app/org.libreoffice.LibreOffice/config/` — User configuration files
- `~/.var/app/org.libreoffice.LibreOffice/data/` — Persistent application data
- `~/.var/app/org.libreoffice.LibreOffice/cache/` — Temporary cache files

## BUGS

Report issues at [bugs.documentfoundation.org/](https://bugs.documentfoundation.org/).
