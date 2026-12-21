---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Zotero documentation banner"
  capt: "Documentation for Zotero"
meta:
  file: ""
  desc: "Zotero Flatpak documentation"
  capt: "Getting started with Zotero"
draft: false
title: "Zotero Documentation"
terms: "Documentation"
owner: "Corporation for Digital Scholarship"
description: "Getting started guide and configuration documentation for Zotero (org.zotero.Zotero) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Zotero** (`org.zotero.Zotero`).

### First Launch

After installing via Flathub, launch **Zotero** from your desktop application menu or via terminal:

```bash
flatpak run org.zotero.Zotero
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.zotero.Zotero/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.zotero.Zotero
```

For official documentation, visit [www.zotero.org/](https://www.zotero.org/).
