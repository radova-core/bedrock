---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Evince manual banner"
  capt: "Manual page for Evince"
meta:
  file: ""
  desc: "Evince CLI and usage manual"
  capt: "Command reference for Evince"
draft: false
title: "Evince Manual"
terms: "Manual"
owner: "GNOME Project"
description: "Command-line reference and usage manual for Evince (org.gnome.Evince) Flatpak package."
---

## NAME

**evince** — Lightweight document viewer supporting PDF, PostScript, DjVu, TIFF, and XPS.

## SYNOPSIS

```bash
flatpak run org.gnome.Evince [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.gnome.Evince` | Install Evince from Flathub |
| `flatpak run org.gnome.Evince` | Launch Evince |
| `flatpak update org.gnome.Evince` | Update Evince to the latest version |
| `flatpak info org.gnome.Evince` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.gnome.Evince` | Remove Evince from the system |

## FILES

- `~/.var/app/org.gnome.Evince/config/` — User configuration files
- `~/.var/app/org.gnome.Evince/data/` — Persistent application data
- `~/.var/app/org.gnome.Evince/cache/` — Temporary cache files

## BUGS

Report issues at [gitlab.gnome.org/GNOME/evince/-/issues](https://gitlab.gnome.org/GNOME/evince/-/issues).
