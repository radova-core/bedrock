---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Mozilla Thunderbird manual banner"
  capt: "Manual page for Mozilla Thunderbird"
meta:
  file: ""
  desc: "Mozilla Thunderbird CLI and usage manual"
  capt: "Command reference for Mozilla Thunderbird"
draft: false
title: "Mozilla Thunderbird Manual"
terms: "Manual"
owner: "Mozilla"
description: "Command-line reference and usage manual for Mozilla Thunderbird (org.mozilla.Thunderbird) Flatpak package."
---

## NAME

**thunderbird** — Free, open-source email, news, and calendar client developed by Mozilla.

## SYNOPSIS

```bash
flatpak run org.mozilla.Thunderbird [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.mozilla.Thunderbird` | Install Mozilla Thunderbird from Flathub |
| `flatpak run org.mozilla.Thunderbird` | Launch Mozilla Thunderbird |
| `flatpak update org.mozilla.Thunderbird` | Update Mozilla Thunderbird to the latest version |
| `flatpak info org.mozilla.Thunderbird` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.mozilla.Thunderbird` | Remove Mozilla Thunderbird from the system |

## FILES

- `~/.var/app/org.mozilla.Thunderbird/config/` — User configuration files
- `~/.var/app/org.mozilla.Thunderbird/data/` — Persistent application data
- `~/.var/app/org.mozilla.Thunderbird/cache/` — Temporary cache files

## BUGS

Report issues at [bugzilla.mozilla.org/](https://bugzilla.mozilla.org/).
