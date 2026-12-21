---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Remmina manual banner"
  capt: "Manual page for Remmina"
meta:
  file: ""
  desc: "Remmina CLI and usage manual"
  capt: "Command reference for Remmina"
draft: false
title: "Remmina Manual"
terms: "Manual"
owner: "Remmina Project"
description: "Command-line reference and usage manual for Remmina (org.remmina.Remmina) Flatpak package."
---

## NAME

**remmina** — Remote desktop client supporting RDP, VNC, SPICE, SSH, and HTTP protocols.

## SYNOPSIS

```bash
flatpak run org.remmina.Remmina [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.remmina.Remmina` | Install Remmina from Flathub |
| `flatpak run org.remmina.Remmina` | Launch Remmina |
| `flatpak update org.remmina.Remmina` | Update Remmina to the latest version |
| `flatpak info org.remmina.Remmina` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.remmina.Remmina` | Remove Remmina from the system |

## FILES

- `~/.var/app/org.remmina.Remmina/config/` — User configuration files
- `~/.var/app/org.remmina.Remmina/data/` — Persistent application data
- `~/.var/app/org.remmina.Remmina/cache/` — Temporary cache files

## BUGS

Report issues at [gitlab.com/Remmina/Remmina/-/issues](https://gitlab.com/Remmina/Remmina/-/issues).
