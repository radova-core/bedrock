---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "QGIS manual banner"
  capt: "Manual page for QGIS"
meta:
  file: ""
  desc: "QGIS CLI and usage manual"
  capt: "Command reference for QGIS"
draft: false
title: "QGIS Manual"
terms: "Manual"
owner: "QGIS Project"
description: "Command-line reference and usage manual for QGIS (org.qgis.qgis) Flatpak package."
---

## NAME

**qgis** — Open-source Geographic Information System for viewing, editing, and analyzing geospatial data.

## SYNOPSIS

```bash
flatpak run org.qgis.qgis [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.qgis.qgis` | Install QGIS from Flathub |
| `flatpak run org.qgis.qgis` | Launch QGIS |
| `flatpak update org.qgis.qgis` | Update QGIS to the latest version |
| `flatpak info org.qgis.qgis` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.qgis.qgis` | Remove QGIS from the system |

## FILES

- `~/.var/app/org.qgis.qgis/config/` — User configuration files
- `~/.var/app/org.qgis.qgis/data/` — Persistent application data
- `~/.var/app/org.qgis.qgis/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/qgis/QGIS/issues](https://github.com/qgis/QGIS/issues).
