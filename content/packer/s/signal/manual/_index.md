---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Signal Desktop manual banner"
  capt: "Manual page for Signal Desktop"
meta:
  file: ""
  desc: "Signal Desktop CLI and usage manual"
  capt: "Command reference for Signal Desktop"
draft: false
title: "Signal Desktop Manual"
terms: "Manual"
owner: "Signal Messenger"
description: "Command-line reference and usage manual for Signal Desktop (org.signal.Signal) Flatpak package."
---

## NAME

**signal** — Private, end-to-end encrypted messaging desktop application.

## SYNOPSIS

```bash
flatpak run org.signal.Signal [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.signal.Signal` | Install Signal Desktop from Flathub |
| `flatpak run org.signal.Signal` | Launch Signal Desktop |
| `flatpak update org.signal.Signal` | Update Signal Desktop to the latest version |
| `flatpak info org.signal.Signal` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.signal.Signal` | Remove Signal Desktop from the system |

## FILES

- `~/.var/app/org.signal.Signal/config/` — User configuration files
- `~/.var/app/org.signal.Signal/data/` — Persistent application data
- `~/.var/app/org.signal.Signal/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/signalapp/Signal-Desktop/issues](https://github.com/signalapp/Signal-Desktop/issues).
