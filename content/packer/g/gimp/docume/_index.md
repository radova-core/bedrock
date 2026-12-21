---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "GIMP documentation banner"
  capt: "Documentation for GIMP"
meta:
  file: ""
  desc: "GIMP Flatpak documentation"
  capt: "Getting started with GIMP"
draft: false
title: "GIMP Documentation"
terms: "Documentation"
owner: "GIMP Team"
description: "Getting started guide and configuration documentation for GIMP (org.gimp.GIMP) on Flathub."
---

## Getting Started

This page provides dummy documentation for **GIMP** (`org.gimp.GIMP`).

### First Launch

After installing via Flathub, launch **GIMP** from your desktop application menu or via terminal:

```bash
flatpak run org.gimp.GIMP
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.gimp.GIMP/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.gimp.GIMP
```

For official documentation, visit [www.gimp.org/](https://www.gimp.org/).
