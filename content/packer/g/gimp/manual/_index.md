---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "GIMP manual banner"
  capt: "Manual page for GIMP"
meta:
  file: ""
  desc: "GIMP CLI and usage manual"
  capt: "Command reference for GIMP"
draft: false
title: "GIMP Manual"
terms: "Manual"
owner: "GIMP Team"
description: "Command-line reference and usage manual for GIMP (org.gimp.GIMP) Flatpak package."
---

## NAME

**gimp** — GNU Image Manipulation Program for photo retouching, image composition, and authoring.

## SYNOPSIS

```bash
flatpak run org.gimp.GIMP [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.gimp.GIMP` | Install GIMP from Flathub |
| `flatpak run org.gimp.GIMP` | Launch GIMP |
| `flatpak update org.gimp.GIMP` | Update GIMP to the latest version |
| `flatpak info org.gimp.GIMP` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.gimp.GIMP` | Remove GIMP from the system |

## FILES

- `~/.var/app/org.gimp.GIMP/config/` — User configuration files
- `~/.var/app/org.gimp.GIMP/data/` — Persistent application data
- `~/.var/app/org.gimp.GIMP/cache/` — Temporary cache files

## BUGS

Report issues at [gitlab.gnome.org/GNOME/gimp/-/issues](https://gitlab.gnome.org/GNOME/gimp/-/issues).
