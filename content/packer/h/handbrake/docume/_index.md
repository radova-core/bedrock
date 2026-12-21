---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "HandBrake documentation banner"
  capt: "Documentation for HandBrake"
meta:
  file: ""
  desc: "HandBrake Flatpak documentation"
  capt: "Getting started with HandBrake"
draft: false
title: "HandBrake Documentation"
terms: "Documentation"
owner: "HandBrake Team"
description: "Getting started guide and configuration documentation for HandBrake (fr.handbrake.ghb) on Flathub."
---

## Getting Started

This page provides dummy documentation for **HandBrake** (`fr.handbrake.ghb`).

### First Launch

After installing via Flathub, launch **HandBrake** from your desktop application menu or via terminal:

```bash
flatpak run fr.handbrake.ghb
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/fr.handbrake.ghb/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions fr.handbrake.ghb
```

For official documentation, visit [handbrake.fr/](https://handbrake.fr/).
