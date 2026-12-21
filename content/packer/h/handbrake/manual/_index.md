---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "HandBrake manual banner"
  capt: "Manual page for HandBrake"
meta:
  file: ""
  desc: "HandBrake CLI and usage manual"
  capt: "Command reference for HandBrake"
draft: false
title: "HandBrake Manual"
terms: "Manual"
owner: "HandBrake Team"
description: "Command-line reference and usage manual for HandBrake (fr.handbrake.ghb) Flatpak package."
---

## NAME

**handbrake** — Open-source video transcoder for converting video from nearly any format to modern codecs.

## SYNOPSIS

```bash
flatpak run fr.handbrake.ghb [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub fr.handbrake.ghb` | Install HandBrake from Flathub |
| `flatpak run fr.handbrake.ghb` | Launch HandBrake |
| `flatpak update fr.handbrake.ghb` | Update HandBrake to the latest version |
| `flatpak info fr.handbrake.ghb` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall fr.handbrake.ghb` | Remove HandBrake from the system |

## FILES

- `~/.var/app/fr.handbrake.ghb/config/` — User configuration files
- `~/.var/app/fr.handbrake.ghb/data/` — Persistent application data
- `~/.var/app/fr.handbrake.ghb/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/HandBrake/HandBrake/issues](https://github.com/HandBrake/HandBrake/issues).
