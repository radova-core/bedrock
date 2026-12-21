---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Zotero manual banner"
  capt: "Manual page for Zotero"
meta:
  file: ""
  desc: "Zotero CLI and usage manual"
  capt: "Command reference for Zotero"
draft: false
title: "Zotero Manual"
terms: "Manual"
owner: "Corporation for Digital Scholarship"
description: "Command-line reference and usage manual for Zotero (org.zotero.Zotero) Flatpak package."
---

## NAME

**zotero** — Free, easy-to-use tool to collect, organize, annotate, cite, and share research sources.

## SYNOPSIS

```bash
flatpak run org.zotero.Zotero [OPTIONS]
```

## COMMON COMMANDS

| Command | Description |
| --- | --- |
| `flatpak install flathub org.zotero.Zotero` | Install Zotero from Flathub |
| `flatpak run org.zotero.Zotero` | Launch Zotero |
| `flatpak update org.zotero.Zotero` | Update Zotero to the latest version |
| `flatpak info org.zotero.Zotero` | Display installed version, runtime, and commit metadata |
| `flatpak uninstall org.zotero.Zotero` | Remove Zotero from the system |

## FILES

- `~/.var/app/org.zotero.Zotero/config/` — User configuration files
- `~/.var/app/org.zotero.Zotero/data/` — Persistent application data
- `~/.var/app/org.zotero.Zotero/cache/` — Temporary cache files

## BUGS

Report issues at [github.com/zotero/zotero/issues](https://github.com/zotero/zotero/issues).
