---
date: 2026-12-21T13:09:29Z
feat:
  file: ""
  desc: "ICA-AtoM Docker image banner"
  capt: "ICA-AtoM container image for archival description"
meta:
  file: ""
  desc: "ICA-AtoM Docker image documentation"
  capt: "Run ICA-AtoM easily with Docker"
draft: false
title: "ICA-AtoM"
terms: "Archive"
owner: "Artefactual Systems"
description: "AtoM (Access to Memory) is a web-based, open-source application for standards-based archival description and access in a multilingual, multi-repository environment."
image: "radova/ica-atom"
pull_command: "docker pull radova/ica-atom:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "2.8"
  - "2.8-alpine"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "AGPL-3.0"
official: false
verified: false
size: "TBD"
pulls: "0"
stars: 0
source: "https://github.com/artefactual/atom"
docs: "https://www.accesstomemory.org/docs/"
---

## Overview

**ICA-AtoM** (Access to Memory) is a web-based, open-source application for standards-based archival description and access in a multilingual, multi-repository environment. It is commonly used by archives, libraries, museums, and institutional repositories.

## Quick Start

Pull the image:

```bash
docker pull radova/ica-atom:latest
```

Run the container:

```bash
docker run -d \
  --name ica-atom \
  -p 8080:80 \
  -v ica_atom_uploads:/atom/src/uploads \
  radova/ica-atom:latest
```

## Docker Compose

```yaml
services:
  ica-atom:
    image: radova/ica-atom:latest
    container_name: ica-atom
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      - ATOM_MYSQL_HOST=db
      - ATOM_MYSQL_PORT=3306
      - ATOM_MYSQL_NAME=atom
      - ATOM_MYSQL_USER=atom
      - ATOM_MYSQL_PASS=change-me
      - ATOM_ES_HOST=elasticsearch
      - ATOM_ES_PORT=9200
    volumes:
      - ica_atom_uploads:/atom/src/uploads
    depends_on:
      - db
      - elasticsearch

volumes:
  ica_atom_uploads:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `ATOM_MYSQL_HOST` | Database hostname | `db` |
| `ATOM_MYSQL_PORT` | Database port | `3306` |
| `ATOM_MYSQL_NAME` | Database name | `atom` |
| `ATOM_MYSQL_USER` | Database username | `atom` |
| `ATOM_MYSQL_PASS` | Database password | — |
| `ATOM_ES_HOST` | Elasticsearch hostname | `elasticsearch` |
| `ATOM_ES_PORT` | Elasticsearch port | `9200` |

## Volumes & Ports

- **Ports**
  - `80` — HTTP web interface
- **Volumes**
  - `/atom/src/uploads` — Uploaded digital objects and derivatives

## Supported Tags

- `latest` — Latest stable release
- `2.8` — AtoM 2.8 release series
- `2.8-alpine` — Lightweight Alpine-based variant

## License & Source

- **License:** AGPL-3.0
- **Source:** [github.com/artefactual/atom](https://github.com/artefactual/atom)
- **Documentation:** [accesstomemory.org/docs](https://www.accesstomemory.org/docs/)
