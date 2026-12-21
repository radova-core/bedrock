---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Chromium documentation banner"
  capt: "Documentation for Chromium"
meta:
  file: ""
  desc: "Chromium Flatpak documentation"
  capt: "Getting started with Chromium"
draft: false
title: "Chromium Documentation"
terms: "Documentation"
owner: "The Chromium Authors"
description: "Getting started guide and configuration documentation for Chromium (org.chromium.Chromium) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Chromium** (`org.chromium.Chromium`).

### First Launch

After installing via Flathub, launch **Chromium** from your desktop application menu or via terminal:

```bash
flatpak run org.chromium.Chromium
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.chromium.Chromium/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.chromium.Chromium
```

For official documentation, visit [www.chromium.org/](https://www.chromium.org/).
