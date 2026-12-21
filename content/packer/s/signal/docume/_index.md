---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Signal Desktop documentation banner"
  capt: "Documentation for Signal Desktop"
meta:
  file: ""
  desc: "Signal Desktop Flatpak documentation"
  capt: "Getting started with Signal Desktop"
draft: false
title: "Signal Desktop Documentation"
terms: "Documentation"
owner: "Signal Messenger"
description: "Getting started guide and configuration documentation for Signal Desktop (org.signal.Signal) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Signal Desktop** (`org.signal.Signal`).

### First Launch

After installing via Flathub, launch **Signal Desktop** from your desktop application menu or via terminal:

```bash
flatpak run org.signal.Signal
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.signal.Signal/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.signal.Signal
```

For official documentation, visit [signal.org/](https://signal.org/).
