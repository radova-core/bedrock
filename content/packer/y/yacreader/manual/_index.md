---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "YACReader manual banner"
  capt: "Manual page for YACReader"
meta:
  file: ""
  desc: "YACReader CLI and usage manual"
  capt: "Command reference for YACReader"
draft: false
title: "YACReader Manual"
terms: "Manual"
owner: "YACReader"
description: "Command-line reference and usage manual for YACReader (com.yacreader.YACReader) Flatpak package."
---

## NAME

**yacreader** — Cross-platform comic reader with support for multiple archive formats and library management.

## SYNOPSIS

```bash
flatpak run com.yacreader.YACReader [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub com.yacreader.YACReader` | Install YACReader from Flathub |
| `flatpak run com.yacreader.YACReader` | Launch YACReader |
| `flatpak update com.yacreader.YACReader` | Update YACReader to the latest version |
| `flatpak info com.yacreader.YACReader` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall com.yacreader.YACReader` | Remove YACReader from the system |

## FILES

- `~/.var/app/com.yacreader.YACReader/config/` — User configuration files
- `~/.var/app/com.yacreader.YACReader/data/` — Persistent application data
- `~/.var/app/com.yacreader.YACReader/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/YACReader/yacreader/issues](https://github.com/YACReader/yacreader/issues).
