---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Inkscape documentation banner"
  capt: "Documentation for Inkscape"
meta:
  file: ""
  desc: "Inkscape Flatpak documentation"
  capt: "Getting started with Inkscape"
draft: false
title: "Inkscape Documentation"
terms: "Documentation"
owner: "Inkscape Project"
description: "Getting started guide and configuration documentation for Inkscape (org.inkscape.Inkscape) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Inkscape** (`org.inkscape.Inkscape`).

### First Launch

After installing via Flathub, launch **Inkscape** from your desktop application menu or via terminal:

```bash
flatpak run org.inkscape.Inkscape
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.inkscape.Inkscape/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.inkscape.Inkscape
```

For official documentation, visit [inkscape.org/](https://inkscape.org/).
