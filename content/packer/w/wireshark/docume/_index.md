---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Wireshark documentation banner"
  capt: "Documentation for Wireshark"
meta:
  file: ""
  desc: "Wireshark Flatpak documentation"
  capt: "Getting started with Wireshark"
draft: false
title: "Wireshark Documentation"
terms: "Documentation"
owner: "Wireshark Foundation"
description: "Getting started guide and configuration documentation for Wireshark (org.wireshark.Wireshark) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Wireshark** (`org.wireshark.Wireshark`).

### First Launch

After installing via Flathub, launch **Wireshark** from your desktop application menu or via terminal:

```bash
flatpak run org.wireshark.Wireshark
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.wireshark.Wireshark/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.wireshark.Wireshark
```

For official documentation, visit [www.wireshark.org/](https://www.wireshark.org/).
