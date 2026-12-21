---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "VLC Media Player manual banner"
  capt: "Manual page for VLC Media Player"
meta:
  file: ""
  desc: "VLC Media Player CLI and usage manual"
  capt: "Command reference for VLC Media Player"
draft: false
title: "VLC Media Player Manual"
terms: "Manual"
owner: "VideoLAN"
description: "Command-line reference and usage manual for VLC Media Player (org.videolan.VLC) Flatpak package."
---

## NAME

**vlc** — Cross-platform multimedia player that plays most multimedia files, discs, and network streams.

## SYNOPSIS

```bash
flatpak run org.videolan.VLC [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.videolan.VLC` | Install VLC Media Player from Flathub |
| `flatpak run org.videolan.VLC` | Launch VLC Media Player |
| `flatpak update org.videolan.VLC` | Update VLC Media Player to the latest version |
| `flatpak info org.videolan.VLC` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.videolan.VLC` | Remove VLC Media Player from the system |

## FILES

- `~/.var/app/org.videolan.VLC/config/` — User configuration files
- `~/.var/app/org.videolan.VLC/data/` — Persistent application data
- `~/.var/app/org.videolan.VLC/cache/` — Temporary cache files

## BUGS

Report issues at [code.videolan.org/videolan/vlc/-/issues](https://code.videolan.org/videolan/vlc/-/issues).
