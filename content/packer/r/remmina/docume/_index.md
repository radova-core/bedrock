---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Remmina documentation banner"
  capt: "Documentation for Remmina"
meta:
  file: ""
  desc: "Remmina Flatpak documentation"
  capt: "Getting started with Remmina"
draft: false
title: "Remmina Documentation"
terms: "Documentation"
owner: "Remmina Project"
description: "Getting started guide and configuration documentation for Remmina (org.remmina.Remmina) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Remmina** (`org.remmina.Remmina`).

### First Launch

After installing via Flathub, launch **Remmina** from your desktop application menu or via terminal:

```bash
flatpak run org.remmina.Remmina
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.remmina.Remmina/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.remmina.Remmina
```

For official documentation, visit [remmina.org/](https://remmina.org/).
