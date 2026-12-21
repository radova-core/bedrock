---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Joplin documentation banner"
  capt: "Documentation for Joplin"
meta:
  file: ""
  desc: "Joplin Flatpak documentation"
  capt: "Getting started with Joplin"
draft: false
title: "Joplin Documentation"
terms: "Documentation"
owner: "Joplin"
description: "Getting started guide and configuration documentation for Joplin (net.cozic.joplin_desktop) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Joplin** (`net.cozic.joplin_desktop`).

### First Launch

After installing via Flathub, launch **Joplin** from your desktop application menu or via terminal:

```bash
flatpak run net.cozic.joplin_desktop
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/net.cozic.joplin_desktop/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions net.cozic.joplin_desktop
```

For official documentation, visit [joplinapp.org/](https://joplinapp.org/).
