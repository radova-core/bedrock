---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "uGet manual banner"
  capt: "Manual page for uGet"
meta:
  file: ""
  desc: "uGet CLI and usage manual"
  capt: "Command reference for uGet"
draft: false
title: "uGet Manual"
terms: "Manual"
owner: "uGet Project"
description: "Command-line reference and usage manual for uGet (com.ugetdm.uGet) Flatpak package."
---

## NAME

**uget** — Lightweight and powerful open-source download manager with multi-connection support.

## SYNOPSIS

```bash
flatpak run com.ugetdm.uGet [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub com.ugetdm.uGet` | Install uGet from Flathub |
| `flatpak run com.ugetdm.uGet` | Launch uGet |
| `flatpak update com.ugetdm.uGet` | Update uGet to the latest version |
| `flatpak info com.ugetdm.uGet` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall com.ugetdm.uGet` | Remove uGet from the system |

## FILES

- `~/.var/app/com.ugetdm.uGet/config/` — User configuration files
- `~/.var/app/com.ugetdm.uGet/data/` — Persistent application data
- `~/.var/app/com.ugetdm.uGet/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/ugetdm/uget2/issues](https://github.com/ugetdm/uget2/issues).
