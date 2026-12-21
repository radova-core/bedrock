---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "OBS Studio documentation banner"
  capt: "Documentation for OBS Studio"
meta:
  file: ""
  desc: "OBS Studio Flatpak documentation"
  capt: "Getting started with OBS Studio"
draft: false
title: "OBS Studio Documentation"
terms: "Documentation"
owner: "OBS Project"
description: "Getting started guide and configuration documentation for OBS Studio (com.obsproject.Studio) on Flathub."
---

## Getting Started

This page provides dummy documentation for **OBS Studio** (`com.obsproject.Studio`).

### First Launch

After installing via Flathub, launch **OBS Studio** from your desktop application menu or via terminal:

```bash
flatpak run com.obsproject.Studio
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/com.obsproject.Studio/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions com.obsproject.Studio
```

For official documentation, visit [obsproject.com/](https://obsproject.com/).
