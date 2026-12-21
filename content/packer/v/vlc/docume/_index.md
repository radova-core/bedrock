---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "VLC Media Player documentation banner"
  capt: "Documentation for VLC Media Player"
meta:
  file: ""
  desc: "VLC Media Player Flatpak documentation"
  capt: "Getting started with VLC Media Player"
draft: false
title: "VLC Media Player Documentation"
terms: "Documentation"
owner: "VideoLAN"
description: "Getting started guide and configuration documentation for VLC Media Player (org.videolan.VLC) on Flathub."
---

## Getting Started

This page provides dummy documentation for **VLC Media Player** (`org.videolan.VLC`).

### First Launch

After installing via Flathub, launch **VLC Media Player** from your desktop application menu or via terminal:

```bash
flatpak run org.videolan.VLC
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.videolan.VLC/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.videolan.VLC
```

For official documentation, visit [www.videolan.org/vlc/](https://www.videolan.org/vlc/).
