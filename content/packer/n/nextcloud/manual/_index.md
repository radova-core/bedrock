---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Nextcloud Desktop manual banner"
  capt: "Manual page for Nextcloud Desktop"
meta:
  file: ""
  desc: "Nextcloud Desktop CLI and usage manual"
  capt: "Command reference for Nextcloud Desktop"
draft: false
title: "Nextcloud Desktop Manual"
terms: "Manual"
owner: "Nextcloud"
description: "Command-line reference and usage manual for Nextcloud Desktop (com.nextcloud.desktopclient.nextcloud) Flatpak package."
---

## NAME

**nextcloud** — Desktop synchronization client for connecting your files to a Nextcloud server.

## SYNOPSIS

```bash
flatpak run com.nextcloud.desktopclient.nextcloud [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub com.nextcloud.desktopclient.nextcloud` | Install Nextcloud Desktop from Flathub |
| `flatpak run com.nextcloud.desktopclient.nextcloud` | Launch Nextcloud Desktop |
| `flatpak update com.nextcloud.desktopclient.nextcloud` | Update Nextcloud Desktop to the latest version |
| `flatpak info com.nextcloud.desktopclient.nextcloud` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall com.nextcloud.desktopclient.nextcloud` | Remove Nextcloud Desktop from the system |

## FILES

- `~/.var/app/com.nextcloud.desktopclient.nextcloud/config/` — User configuration files
- `~/.var/app/com.nextcloud.desktopclient.nextcloud/data/` — Persistent application data
- `~/.var/app/com.nextcloud.desktopclient.nextcloud/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/nextcloud/desktop/issues](https://github.com/nextcloud/desktop/issues).
