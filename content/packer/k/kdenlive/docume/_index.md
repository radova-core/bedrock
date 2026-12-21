---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Kdenlive documentation banner"
  capt: "Documentation for Kdenlive"
meta:
  file: ""
  desc: "Kdenlive Flatpak documentation"
  capt: "Getting started with Kdenlive"
draft: false
title: "Kdenlive Documentation"
terms: "Documentation"
owner: "KDE"
description: "Getting started guide and configuration documentation for Kdenlive (org.kde.kdenlive) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Kdenlive** (`org.kde.kdenlive`).

### First Launch

After installing via Flathub, launch **Kdenlive** from your desktop application menu or via terminal:

```bash
flatpak run org.kde.kdenlive
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.kde.kdenlive/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.kde.kdenlive
```

For official documentation, visit [kdenlive.org/](https://kdenlive.org/).
