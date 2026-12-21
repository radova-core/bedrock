---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Audacity manual banner"
  capt: "Manual page for Audacity"
meta:
  file: ""
  desc: "Audacity CLI and usage manual"
  capt: "Command reference for Audacity"
draft: false
title: "Audacity Manual"
terms: "Manual"
owner: "Audacity Team"
description: "Command-line reference and usage manual for Audacity (org.audacityteam.Audacity) Flatpak package."
---

## NAME

**audacity** — Free, open-source, cross-platform audio software for multi-track recording and editing.

## SYNOPSIS

```bash
flatpak run org.audacityteam.Audacity [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.audacityteam.Audacity` | Install Audacity from Flathub |
| `flatpak run org.audacityteam.Audacity` | Launch Audacity |
| `flatpak update org.audacityteam.Audacity` | Update Audacity to the latest version |
| `flatpak info org.audacityteam.Audacity` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.audacityteam.Audacity` | Remove Audacity from the system |

## FILES

- `~/.var/app/org.audacityteam.Audacity/config/` — User configuration files
- `~/.var/app/org.audacityteam.Audacity/data/` — Persistent application data
- `~/.var/app/org.audacityteam.Audacity/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/audacity/audacity/issues](https://github.com/audacity/audacity/issues).
