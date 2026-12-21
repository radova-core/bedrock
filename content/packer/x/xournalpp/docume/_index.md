---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Xournal++ documentation banner"
  capt: "Documentation for Xournal++"
meta:
  file: ""
  desc: "Xournal++ Flatpak documentation"
  capt: "Getting started with Xournal++"
draft: false
title: "Xournal++ Documentation"
terms: "Documentation"
owner: "Xournal++ Team"
description: "Getting started guide and configuration documentation for Xournal++ (com.github.xournalpp.xournalpp) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Xournal++** (`com.github.xournalpp.xournalpp`).

### First Launch

After installing via Flathub, launch **Xournal++** from your desktop application menu or via terminal:

```bash
flatpak run com.github.xournalpp.xournalpp
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/com.github.xournalpp.xournalpp/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions com.github.xournalpp.xournalpp
```

For official documentation, visit [xournalpp.github.io/](https://xournalpp.github.io/).
