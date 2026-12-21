---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Inkscape manual banner"
  capt: "Manual page for Inkscape"
meta:
  file: ""
  desc: "Inkscape CLI and usage manual"
  capt: "Command reference for Inkscape"
draft: false
title: "Inkscape Manual"
terms: "Manual"
owner: "Inkscape Project"
description: "Command-line reference and usage manual for Inkscape (org.inkscape.Inkscape) Flatpak package."
---

## NAME

**inkscape** — Professional open-source vector graphics editor for Linux, Windows, and macOS.

## SYNOPSIS

```bash
flatpak run org.inkscape.Inkscape [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.inkscape.Inkscape` | Install Inkscape from Flathub |
| `flatpak run org.inkscape.Inkscape` | Launch Inkscape |
| `flatpak update org.inkscape.Inkscape` | Update Inkscape to the latest version |
| `flatpak info org.inkscape.Inkscape` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.inkscape.Inkscape` | Remove Inkscape from the system |

## FILES

- `~/.var/app/org.inkscape.Inkscape/config/` — User configuration files
- `~/.var/app/org.inkscape.Inkscape/data/` — Persistent application data
- `~/.var/app/org.inkscape.Inkscape/cache/` — Temporary cache files

## BUGS

Report issues at [gitlab.com/inkscape/inkscape/-/issues](https://gitlab.com/inkscape/inkscape/-/issues).
