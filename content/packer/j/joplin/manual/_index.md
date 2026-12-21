---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Joplin manual banner"
  capt: "Manual page for Joplin"
meta:
  file: ""
  desc: "Joplin CLI and usage manual"
  capt: "Command reference for Joplin"
draft: false
title: "Joplin Manual"
terms: "Manual"
owner: "Joplin"
description: "Command-line reference and usage manual for Joplin (net.cozic.joplin_desktop) Flatpak package."
---

## NAME

**joplin** — Open-source note-taking and to-do application with synchronization and end-to-end encryption.

## SYNOPSIS

```bash
flatpak run net.cozic.joplin_desktop [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub net.cozic.joplin_desktop` | Install Joplin from Flathub |
| `flatpak run net.cozic.joplin_desktop` | Launch Joplin |
| `flatpak update net.cozic.joplin_desktop` | Update Joplin to the latest version |
| `flatpak info net.cozic.joplin_desktop` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall net.cozic.joplin_desktop` | Remove Joplin from the system |

## FILES

- `~/.var/app/net.cozic.joplin_desktop/config/` — User configuration files
- `~/.var/app/net.cozic.joplin_desktop/data/` — Persistent application data
- `~/.var/app/net.cozic.joplin_desktop/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/laurent22/joplin/issues](https://github.com/laurent22/joplin/issues).
