---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Blender manual banner"
  capt: "Manual page for Blender"
meta:
  file: ""
  desc: "Blender CLI and usage manual"
  capt: "Command reference for Blender"
draft: false
title: "Blender Manual"
terms: "Manual"
owner: "Blender Foundation"
description: "Command-line reference and usage manual for Blender (org.blender.Blender) Flatpak package."
---

## NAME

**blender** — Open-source 3D creation suite supporting modeling, rigging, animation, simulation, and rendering.

## SYNOPSIS

```bash
flatpak run org.blender.Blender [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.blender.Blender` | Install Blender from Flathub |
| `flatpak run org.blender.Blender` | Launch Blender |
| `flatpak update org.blender.Blender` | Update Blender to the latest version |
| `flatpak info org.blender.Blender` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.blender.Blender` | Remove Blender from the system |

## FILES

- `~/.var/app/org.blender.Blender/config/` — User configuration files
- `~/.var/app/org.blender.Blender/data/` — Persistent application data
- `~/.var/app/org.blender.Blender/cache/` — Temporary cache files

## BUGS

Report issues at [projects.blender.org/blender/blender/issues](https://projects.blender.org/blender/blender/issues).
