---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Audacity documentation banner"
  capt: "Documentation for Audacity"
meta:
  file: ""
  desc: "Audacity Flatpak documentation"
  capt: "Getting started with Audacity"
draft: false
title: "Audacity Documentation"
terms: "Documentation"
owner: "Audacity Team"
description: "Getting started guide and configuration documentation for Audacity (org.audacityteam.Audacity) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Audacity** (`org.audacityteam.Audacity`).

### First Launch

After installing via Flathub, launch **Audacity** from your desktop application menu or via terminal:

```bash
flatpak run org.audacityteam.Audacity
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.audacityteam.Audacity/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.audacityteam.Audacity
```

For official documentation, visit [www.audacityteam.org/](https://www.audacityteam.org/).
