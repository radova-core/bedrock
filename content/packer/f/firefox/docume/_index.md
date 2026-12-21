---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Mozilla Firefox documentation banner"
  capt: "Documentation for Mozilla Firefox"
meta:
  file: ""
  desc: "Mozilla Firefox Flatpak documentation"
  capt: "Getting started with Mozilla Firefox"
draft: false
title: "Mozilla Firefox Documentation"
terms: "Documentation"
owner: "Mozilla"
description: "Getting started guide and configuration documentation for Mozilla Firefox (org.mozilla.firefox) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Mozilla Firefox** (`org.mozilla.firefox`).

### First Launch

After installing via Flathub, launch **Mozilla Firefox** from your desktop application menu or via terminal:

```bash
flatpak run org.mozilla.firefox
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.mozilla.firefox/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.mozilla.firefox
```

For official documentation, visit [www.mozilla.org/firefox/](https://www.mozilla.org/firefox/).
