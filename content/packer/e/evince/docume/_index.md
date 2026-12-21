---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Evince documentation banner"
  capt: "Documentation for Evince"
meta:
  file: ""
  desc: "Evince Flatpak documentation"
  capt: "Getting started with Evince"
draft: false
title: "Evince Documentation"
terms: "Documentation"
owner: "GNOME Project"
description: "Getting started guide and configuration documentation for Evince (org.gnome.Evince) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Evince** (`org.gnome.Evince`).

### First Launch

After installing via Flathub, launch **Evince** from your desktop application menu or via terminal:

```bash
flatpak run org.gnome.Evince
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.gnome.Evince/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.gnome.Evince
```

For official documentation, visit [apps.gnome.org/Evince/](https://apps.gnome.org/Evince/).
