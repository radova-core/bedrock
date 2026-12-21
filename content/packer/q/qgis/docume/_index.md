---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "QGIS documentation banner"
  capt: "Documentation for QGIS"
meta:
  file: ""
  desc: "QGIS Flatpak documentation"
  capt: "Getting started with QGIS"
draft: false
title: "QGIS Documentation"
terms: "Documentation"
owner: "QGIS Project"
description: "Getting started guide and configuration documentation for QGIS (org.qgis.qgis) on Flathub."
---

## Getting Started

This page provides dummy documentation for **QGIS** (`org.qgis.qgis`).

### First Launch

After installing via Flathub, launch **QGIS** from your desktop application menu or via terminal:

```bash
flatpak run org.qgis.qgis
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.qgis.qgis/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.qgis.qgis
```

For official documentation, visit [qgis.org/](https://qgis.org/).
