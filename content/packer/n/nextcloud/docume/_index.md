---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Nextcloud Desktop documentation banner"
  capt: "Documentation for Nextcloud Desktop"
meta:
  file: ""
  desc: "Nextcloud Desktop Flatpak documentation"
  capt: "Getting started with Nextcloud Desktop"
draft: false
title: "Nextcloud Desktop Documentation"
terms: "Documentation"
owner: "Nextcloud"
description: "Getting started guide and configuration documentation for Nextcloud Desktop (com.nextcloud.desktopclient.nextcloud) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Nextcloud Desktop** (`com.nextcloud.desktopclient.nextcloud`).

### First Launch

After installing via Flathub, launch **Nextcloud Desktop** from your desktop application menu or via terminal:

```bash
flatpak run com.nextcloud.desktopclient.nextcloud
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/com.nextcloud.desktopclient.nextcloud/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions com.nextcloud.desktopclient.nextcloud
```

For official documentation, visit [nextcloud.com/](https://nextcloud.com/).
