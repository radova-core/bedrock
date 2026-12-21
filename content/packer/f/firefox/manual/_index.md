---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Mozilla Firefox manual banner"
  capt: "Manual page for Mozilla Firefox"
meta:
  file: ""
  desc: "Mozilla Firefox CLI and usage manual"
  capt: "Command reference for Mozilla Firefox"
draft: false
title: "Mozilla Firefox Manual"
terms: "Manual"
owner: "Mozilla"
description: "Command-line reference and usage manual for Mozilla Firefox (org.mozilla.firefox) Flatpak package."
---

## NAME

**firefox** — Fast, private, and open-source web browser built by Mozilla.

## SYNOPSIS

```bash
flatpak run org.mozilla.firefox [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.mozilla.firefox` | Install Mozilla Firefox from Flathub |
| `flatpak run org.mozilla.firefox` | Launch Mozilla Firefox |
| `flatpak update org.mozilla.firefox` | Update Mozilla Firefox to the latest version |
| `flatpak info org.mozilla.firefox` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.mozilla.firefox` | Remove Mozilla Firefox from the system |

## FILES

- `~/.var/app/org.mozilla.firefox/config/` — User configuration files
- `~/.var/app/org.mozilla.firefox/data/` — Persistent application data
- `~/.var/app/org.mozilla.firefox/cache/` — Temporary cache files

## BUGS

Report issues at [bugzilla.mozilla.org/](https://bugzilla.mozilla.org/).
