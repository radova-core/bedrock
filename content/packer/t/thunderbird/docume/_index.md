---
date: 2026-12-21T13:29:58Z
feat:
  file: ""
  desc: "Mozilla Thunderbird documentation banner"
  capt: "Documentation for Mozilla Thunderbird"
meta:
  file: ""
  desc: "Mozilla Thunderbird Flatpak documentation"
  capt: "Getting started with Mozilla Thunderbird"
draft: false
title: "Mozilla Thunderbird Documentation"
terms: "Documentation"
owner: "Mozilla"
description: "Getting started guide and configuration documentation for Mozilla Thunderbird (org.mozilla.Thunderbird) on Flathub."
---

## Getting Started

This page provides dummy documentation for **Mozilla Thunderbird** (`org.mozilla.Thunderbird`).

### First Launch

After installing via Flathub, launch **Mozilla Thunderbird** from your desktop application menu or via terminal:

```bash
flatpak run org.mozilla.Thunderbird
```

### Configuration & Data

Flatpak stores application data and user configuration inside the sandbox directory:

```text
~/.var/app/org.mozilla.Thunderbird/
```

### Permissions

Inspect granted permissions using:

```bash
flatpak info --show-permissions org.mozilla.Thunderbird
```

For official documentation, visit [www.thunderbird.net/](https://www.thunderbird.net/).
