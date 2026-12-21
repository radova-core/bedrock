---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "LibreOffice documentation banner"
  capt: "Documentation for LibreOffice"
meta:
  file: ""
  desc: "LibreOffice Flatpak documentation"
  capt: "Getting started with LibreOffice"
draft: false
title: "LibreOffice Documentation"
terms: "Documentation"
owner: "The Document Foundation"
description: "Getting started guide and configuration documentation for LibreOffice (org.libreoffice.LibreOffice) on Flathub."
---

## Getting Started

This page provides dummy documentation for **LibreOffice** (`org.libreoffice.LibreOffice`).

### First Launch

After installing via Flathub, launch **LibreOffice** from your desktop application menu or via terminal:

```bash
flatpak run org.libreoffice.LibreOffice
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.libreoffice.LibreOffice/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.libreoffice.LibreOffice
```

For official documentation, visit [www.libreoffice.org/](https://www.libreoffice.org/).
