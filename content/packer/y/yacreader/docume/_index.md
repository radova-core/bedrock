---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "YACReader documentation banner"
  capt: "Documentation for YACReader"
meta:
  file: ""
  desc: "YACReader Flatpak documentation"
  capt: "Getting started with YACReader"
draft: false
title: "YACReader Documentation"
terms: "Documentation"
owner: "YACReader"
description: "Getting started guide and configuration documentation for YACReader (com.yacreader.YACReader) on Flathub."
---

## Getting Started

This page provides dummy documentation for **YACReader** (`com.yacreader.YACReader`).

### First Launch

After installing via Flathub, launch **YACReader** from your desktop application menu or via terminal:

```bash
flatpak run com.yacreader.YACReader
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/com.yacreader.YACReader/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions com.yacreader.YACReader
```

For official documentation, visit [www.yacreader.com/](https://www.yacreader.com/).
