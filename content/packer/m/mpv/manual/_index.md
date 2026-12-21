---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "mpv manual banner"
  capt: "Manual page for mpv"
meta:
  file: ""
  desc: "mpv CLI and usage manual"
  capt: "Command reference for mpv"
draft: false
title: "mpv Manual"
terms: "Manual"
owner: "mpv Project"
description: "Command-line reference and usage manual for mpv (io.mpv.Mpv) Flatpak package."
---

## NAME

**mpv** — Minimalist, scriptable, open-source media player based on MPlayer and mplayer2.

## SYNOPSIS

```bash
flatpak run io.mpv.Mpv [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub io.mpv.Mpv` | Install mpv from Flathub |
| `flatpak run io.mpv.Mpv` | Launch mpv |
| `flatpak update io.mpv.Mpv` | Update mpv to the latest version |
| `flatpak info io.mpv.Mpv` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall io.mpv.Mpv` | Remove mpv from the system |

## FILES

- `~/.var/app/io.mpv.Mpv/config/` — User configuration files
- `~/.var/app/io.mpv.Mpv/data/` — Persistent application data
- `~/.var/app/io.mpv.Mpv/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/mpv-player/mpv/issues](https://github.com/mpv-player/mpv/issues).
