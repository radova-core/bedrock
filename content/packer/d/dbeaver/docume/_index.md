---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "DBeaver Community documentation banner"
  capt: "Documentation for DBeaver Community"
meta:
  file: ""
  desc: "DBeaver Community Flatpak documentation"
  capt: "Getting started with DBeaver Community"
draft: false
title: "DBeaver Community Documentation"
terms: "Documentation"
owner: "DBeaver Corp"
description: "Getting started guide and configuration documentation for DBeaver Community (io.dbeaver.DBeaverCommunity) on Flathub."
---

## Getting Started

This page provides dummy documentation for **DBeaver Community** (`io.dbeaver.DBeaverCommunity`).

### First Launch

After installing via Flathub, launch **DBeaver Community** from your desktop application menu or via terminal:

```bash
flatpak run io.dbeaver.DBeaverCommunity
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/io.dbeaver.DBeaverCommunity/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions io.dbeaver.DBeaverCommunity
```

For official documentation, visit [dbeaver.io/](https://dbeaver.io/).
