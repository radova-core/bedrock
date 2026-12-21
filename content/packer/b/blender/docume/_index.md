---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Blender documentation banner"
  capt: "Documentation for Blender"
meta:
  file: ""
  desc: "Blender Flatpak documentation"
  capt: "Getting started with Blender"
draft: false
title: "Blender Documentation"
terms: "Documentation"
owner: "Blender Foundation"
description: "Getting started guide and configuration documentation for Blender (org.blender.Blender) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Blender** (`org.blender.Blender`).

### First Launch

After installing via Flathub, launch **Blender** from your desktop application menu or via terminal:

```bash
flatpak run org.blender.Blender
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.blender.Blender/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.blender.Blender
```

For official documentation, visit [www.blender.org/](https://www.blender.org/).
