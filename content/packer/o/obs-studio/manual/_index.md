---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "OBS Studio manual banner"
  capt: "Manual page for OBS Studio"
meta:
  file: ""
  desc: "OBS Studio CLI and usage manual"
  capt: "Command reference for OBS Studio"
draft: false
title: "OBS Studio Manual"
terms: "Manual"
owner: "OBS Project"
description: "Command-line reference and usage manual for OBS Studio (com.obsproject.Studio) Flatpak package."
---

## NAME

**obs-studio** — Free and open-source software for video recording and live streaming.

## SYNOPSIS

```bash
flatpak run com.obsproject.Studio [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub com.obsproject.Studio` | Install OBS Studio from Flathub |
| `flatpak run com.obsproject.Studio` | Launch OBS Studio |
| `flatpak update com.obsproject.Studio` | Update OBS Studio to the latest version |
| `flatpak info com.obsproject.Studio` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall com.obsproject.Studio` | Remove OBS Studio from the system |

## FILES

- `~/.var/app/com.obsproject.Studio/config/` — User configuration files
- `~/.var/app/com.obsproject.Studio/data/` — Persistent application data
- `~/.var/app/com.obsproject.Studio/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/obsproject/obs-studio/issues](https://github.com/obsproject/obs-studio/issues).
