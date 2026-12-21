---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "mpv documentation banner"
  capt: "Documentation for mpv"
meta:
  file: ""
  desc: "mpv Flatpak documentation"
  capt: "Getting started with mpv"
draft: false
title: "mpv Documentation"
terms: "Documentation"
owner: "mpv Project"
description: "Getting started guide and configuration documentation for mpv (io.mpv.Mpv) on Flathub."
---

## Getting Started

This page provides dummy documentation for **mpv** (`io.mpv.Mpv`).

### First Launch

After installing via Flathub, launch **mpv** from your desktop application menu or via terminal:

```bash
flatpak run io.mpv.Mpv
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/io.mpv.Mpv/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions io.mpv.Mpv
```

For official documentation, visit [mpv.io/](https://mpv.io/).
