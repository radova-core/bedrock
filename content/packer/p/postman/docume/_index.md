---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Postman documentation banner"
  capt: "Documentation for Postman"
meta:
  file: ""
  desc: "Postman Flatpak documentation"
  capt: "Getting started with Postman"
draft: false
title: "Postman Documentation"
terms: "Documentation"
owner: "Postman Inc."
description: "Getting started guide and configuration documentation for Postman (com.getpostman.Postman) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Postman** (`com.getpostman.Postman`).

### First Launch

After installing via Flathub, launch **Postman** from your desktop application menu or via terminal:

```bash
flatpak run com.getpostman.Postman
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/com.getpostman.Postman/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions com.getpostman.Postman
```

For official documentation, visit [www.postman.com/](https://www.postman.com/).
