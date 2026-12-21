---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Wireshark manual banner"
  capt: "Manual page for Wireshark"
meta:
  file: ""
  desc: "Wireshark CLI and usage manual"
  capt: "Command reference for Wireshark"
draft: false
title: "Wireshark Manual"
terms: "Manual"
owner: "Wireshark Foundation"
description: "Command-line reference and usage manual for Wireshark (org.wireshark.Wireshark) Flatpak package."
---

## NAME

**wireshark** — Network protocol analyzer for capturing and interactively inspecting network traffic.

## SYNOPSIS

```bash
flatpak run org.wireshark.Wireshark [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.wireshark.Wireshark` | Install Wireshark from Flathub |
| `flatpak run org.wireshark.Wireshark` | Launch Wireshark |
| `flatpak update org.wireshark.Wireshark` | Update Wireshark to the latest version |
| `flatpak info org.wireshark.Wireshark` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.wireshark.Wireshark` | Remove Wireshark from the system |

## FILES

- `~/.var/app/org.wireshark.Wireshark/config/` — User configuration files
- `~/.var/app/org.wireshark.Wireshark/data/` — Persistent application data
- `~/.var/app/org.wireshark.Wireshark/cache/` — Temporary cache files

## BUGS

Report issues at [gitlab.com/wireshark/wireshark/-/issues](https://gitlab.com/wireshark/wireshark/-/issues).
