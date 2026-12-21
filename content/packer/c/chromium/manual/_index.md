---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Chromium manual banner"
  capt: "Manual page for Chromium"
meta:
  file: ""
  desc: "Chromium CLI and usage manual"
  capt: "Command reference for Chromium"
draft: false
title: "Chromium Manual"
terms: "Manual"
owner: "The Chromium Authors"
description: "Command-line reference and usage manual for Chromium (org.chromium.Chromium) Flatpak package."
---

## NAME

**chromium** — Open-source web browser project that provides a fast, safe, and stable browsing experience.

## SYNOPSIS

```bash
flatpak run org.chromium.Chromium [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.chromium.Chromium` | Install Chromium from Flathub |
| `flatpak run org.chromium.Chromium` | Launch Chromium |
| `flatpak update org.chromium.Chromium` | Update Chromium to the latest version |
| `flatpak info org.chromium.Chromium` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.chromium.Chromium` | Remove Chromium from the system |

## FILES

- `~/.var/app/org.chromium.Chromium/config/` — User configuration files
- `~/.var/app/org.chromium.Chromium/data/` — Persistent application data
- `~/.var/app/org.chromium.Chromium/cache/` — Temporary cache files

## BUGS

Report issues at [issues.chromium.org/](https://issues.chromium.org/).
