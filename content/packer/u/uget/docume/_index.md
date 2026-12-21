---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "uGet documentation banner"
  capt: "Documentation for uGet"
meta:
  file: ""
  desc: "uGet Flatpak documentation"
  capt: "Getting started with uGet"
draft: false
title: "uGet Documentation"
terms: "Documentation"
owner: "uGet Project"
description: "Getting started guide and configuration documentation for uGet (com.ugetdm.uGet) on Flathub."
---

## Getting Started

This page provides dummy documentation for **uGet** (`com.ugetdm.uGet`).

### First Launch

After installing via Flathub, launch **uGet** from your desktop application menu or via terminal:

```bash
flatpak run com.ugetdm.uGet
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/com.ugetdm.uGet/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions com.ugetdm.uGet
```

For official documentation, visit [ugetdm.com/](https://ugetdm.com/).
