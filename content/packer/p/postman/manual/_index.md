---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Postman manual banner"
  capt: "Manual page for Postman"
meta:
  file: ""
  desc: "Postman CLI and usage manual"
  capt: "Command reference for Postman"
draft: false
title: "Postman Manual"
terms: "Manual"
owner: "Postman Inc."
description: "Command-line reference and usage manual for Postman (com.getpostman.Postman) Flatpak package."
---

## NAME

**postman** — API platform for building, testing, documenting, and debugging REST and GraphQL APIs.

## SYNOPSIS

```bash
flatpak run com.getpostman.Postman [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub com.getpostman.Postman` | Install Postman from Flathub |
| `flatpak run com.getpostman.Postman` | Launch Postman |
| `flatpak update com.getpostman.Postman` | Update Postman to the latest version |
| `flatpak info com.getpostman.Postman` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall com.getpostman.Postman` | Remove Postman from the system |

## FILES

- `~/.var/app/com.getpostman.Postman/config/` — User configuration files
- `~/.var/app/com.getpostman.Postman/data/` — Persistent application data
- `~/.var/app/com.getpostman.Postman/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/postmanlabs/postman-app-support/issues](https://github.com/postmanlabs/postman-app-support/issues).
