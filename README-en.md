# mirrorelf-install

**MirrorElf** — Docker one-click install repository

> This repo contains **install scripts and Compose only** — **not** application source.  
> Images are published on Docker Hub as [`seo888/mirrorelf`](https://hub.docker.com/r/seo888/mirrorelf).

[中文](README.md) · [English](README-en.md) · [AI Agent install](README-Agent.md)

> **AI agents:** read **[README-Agent.md](README-Agent.md) only** for unattended install. Do not use this human-oriented README as the install playbook.

---

## Contents

- [Introduction](#introduction)
- [Four site modes](#four-site-modes)
- [AI capabilities (core)](#ai-capabilities-core)
- [Mirror · SEO · Ops](#mirror--seo--ops)
- [Admin console](#admin-console)
- [Tech stack](#tech-stack)
- [Quick install](#quick-install)
- [After install](#after-install)
- [Operations](#operations)
- [Files in this repo](#files-in-this-repo)

---

## Introduction

**MirrorElf** is a **Rust-based, AI-driven site-fleet engine and SEO ops platform**. One Docker instance (default `:16888`) hosts **mirror / single-page SPA / multi-page static / CMS** sites together—with dual-layer cache, templated SEO, spider policies, plus **Agent provisioning, Prompt DIY, MCP, AI task queues, link wheel, and SEO intel**. Ships a **Svelte 5 bilingual admin UI**; **no compile on the server**.

One line: **many domains × four site modes × AI build & rewrite, ready out of the box.**

## Four site modes

Website admin is mode-aware (dashboard filters Mirror / Single / Static / CMS):

| Mode | Role | How AI helps |
|------|------|--------------|
| **Mirror** | Full-site reverse mirror + dual cache, TDK, replace rules, friend links | AI replace rules, AI TDK, DNS auto-provision, Agent batch mirror create |
| **Single (SPA)** | Keyword-driven landing pages | Batch SPA create, **AI generate SPA** jobs |
| **Static** | Multi-page static sites (sections / articles / sitemap / canonical) | **Agent full-site generate**, reference clones, scheduled posts, audit & fix |
| **CMS** | Article-driven content sites | AI body & TDK, publish into site cache |

Main vs wildcard sites can be split; DNS pointing at the host can auto-create sites and assign targets.

## AI capabilities (core)

### Models & gateway

- **OpenAI-compatible**: multi-model, text/image split, outbound IP pin; auto-resume on gateway interrupt
- **Prompt DIY**: official + custom pools, enable pool, custom Agent Skills; official presets embedded in the image
- **MCP (`/mcp`)**: Streamable HTTP + dedicated `mcp_token` for Cursor / Codex / Grok—full Agent tool surface (incl. DNS / Cloudflare)

### Agent provision & rewrite

- **Provision tickets / live follow-ups**: DNS → Cloudflare → create → QA; retry & resume with compacted history
- **Static-site Agent**: queue `website-static-generate` / append with live board; Design Read, audit checklist, anti-template tone
- **SPA AI generate**: keyword → background job
- **Ops assistant**: policy-driven auto create / scheduled posts / repair jobs

### Queues & chat

- **AI task board**: post-cache replace + TDK queues, concurrency, transcripts
- **Row / batch AI**: replace rules, TDK / title-desc, friend-link placement, bulk static / SPA
- **AI CHAT**: multi-session, attachments, image gen
- **Page Agent**: natural-language control of the admin UI

### Link wheel · intel · word banks

- **AI link wheel**: friend-link graph (incl. 3D), natural placement, ++/-- batch, Agent optimize (no accidental site create)
- **SEO intel**: webmaster tools, rank / related / backlinks, registrable domains
- **Word-bank analysis / compare**: core terms, multi-node compare editor

## Mirror · SEO · Ops

### Mirror & cache

- Dual-layer `website_cache` + `target_cache` (FastCDC + LZ4)
- Preview `/-/`, link mapping, path norms, static streaming, translate & preload

### SEO & content

- TDK templates, head/footer, friend-link styles (natural placement)
- Sitemap / Robots / JSON-LD / SEO 404; static canonical / OG / no trailing-slash paths
- **Article CMS**, **template center** (AI HTML/CSS/JS/images)

### Ops & analytics

- Dashboard by mode, spider QPS, **site logs hub**, site query, keyword → domains
- **Backup / restore** (`.mefbackup` + table xlsx; filter by site type), recycle bin
- Multi-node, Telegram, UA/IP ban, forced bind, ads, global inject

### Domain DNS

- **Cloudflare / Gname / Dynadot**; one-click transfer to CF
- Show-all domains with cache; visible-row Whois / preview / site refs
- Header filters (status / group / contact template), batch A, WHOIS expiry

## Admin console

Open `http://<host>:16888/_/admin/` (hash routing; zh/en, light/dark)

| Module | Description |
|--------|-------------|
| Dashboard | Mirror / SPA / static / CMS scale, cache & spider metrics |
| Websites | Four-mode CRUD, batch create/settings/AI, DNS/WHOIS, preview |
| Site cache | Browse/edit, Meta, AI replace, soft delete |
| Articles / CMS | Editor, AI body & TDK, publish pipeline |
| Targets | Upstream targets + target cache |
| AI tasks | Agent / cache queues, live follow-ups |
| AI CHAT | Multi-session chat, attachments, images |
| AI link wheel | Friend-link graph, natural placement, batch optimize |
| SEO intel | Webmaster tools, rank / related / backlinks / registrable |
| Word tools | Analysis & multi-node compare |
| Prompt DIY | Prompt & Agent Skill pools |
| Templates | Template AI generation |
| Domain DNS | CF / Gname / Dynadot |
| Backup / recycle | `.mefbackup`, table import, soft restore |
| Site logs / query | Access·runtime·daily; batch checks & WHOIS |
| Files / tag docs | `doc/` `prompt/` `log/`; TDK tag help |
| Settings | YAML, AI/MCP/nodes, auto-provision policies |

## Tech stack

| Layer | Technology |
|-------|------------|
| Runtime | Rust (Tokio), single binary |
| Web | Axum 0.8, Tower (Brotli/Zstd/Gzip, sessions) |
| Database | PostgreSQL 16 (SQLx async) |
| Cache | FastCDC + BLAKE3 + LZ4 block dedup |
| HTTP client | wreq + browser persona pool; multi-IP / proxy |
| HTML | scraper, lol_html, markup_fmt; jieba-rs |
| Admin UI | Svelte 5 + Vite + TypeScript; Chart.js, CodeMirror 6, AntV G6 |
| AI | OpenAI-compatible; Agent jobs; MCP Streamable HTTP; Prompt DIY / Skills |
| Auth | axum-login, Argon2, tower-sessions |
| Metrics | Prometheus (`/metrics`, login required) |
| Deploy | Docker / Compose; [`seo888/mirrorelf`](https://hub.docker.com/r/seo888/mirrorelf); optional Watchtower |

---

## Quick install

Installs **`seo888/mirrorelf:latest`** from Docker Hub (Watchtower keeps it current). Do not deliberately install historical tags.

### Requirements

[Docker Engine](https://docs.docker.com/engine/install/) and the **Docker Compose v2** plugin.

### One command

```bash
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

Interactive prompts: install dir and Watchtower — **Enter** → `/www/mirrorelf` + Watchtower on.

### Non-interactive

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

### Data directories

All paths are **bind-mounted on the host** under the install directory:

| Directory | Purpose |
|-----------|---------|
| `config/` | App config (`config.yml`, hot-reload) |
| `log/` | Runtime & access logs (JSONL by day) |
| `data/` | App data (spider counters, backup staging, etc.) |
| `doc/` | Word lists & `target.txt` — editable on host |
| `templates/` | Site HTML templates (`templates/web/`) |
| `prompt/` | AI prompt templates (page-replace, tdk-rules, etc.) |
| `website/` | Static site files (`website/{root}/{full}/`); **must be mounted** or Watchtower image updates wipe them |
| `pgdata/` | PostgreSQL data files |
| `_static/` | User static assets (`js/`, `images/`, etc.) |

> If the admin UI shows a “deploy out of date” banner, re-run `install.sh` once in the install directory (backs up compose; does not wipe data). The script stamps `data/.mirrorelf_install_schema`.

> The admin UI at `/_/admin` is synced from the image entrypoint on startup and is **not overwritten**.  
> App directories are owned by **uid 10001** (`install.sh` runs `chown` automatically).

<details>
<summary><strong>Troubleshooting</strong></summary>

**Permission denied** — if you see `cp: cannot create regular file 'config/config.yml': Permission denied`:

```bash
cd /www/mirrorelf
sudo chown -R 10001:10001 config log data doc templates prompt website _static
sudo chown -R 999:999 pgdata
docker compose -f compose.hub.yml --env-file env.hub up -d
```

**Port conflict** — if host port **5432** is in use, set `MIRRORELF_PG_HOST_PORT=15432` in `env.hub` (the installer may auto-detect and write this).

</details>

## After install

| Item | URL |
|------|-----|
| Site | `http://<host>:16888/` |
| Admin | `http://<host>:16888/_/admin/` |
| Default login | `admin` / `admin` |

> **Change the default password in production.**

---

## Operations

### Watchtower (auto-update)

The installer asks whether to enable Watchtower; **Enter** or `Y` installs it (~10 min Hub poll).

| Variable | Effect |
|----------|--------|
| `MIRRORELF_INSTALL_WATCHTOWER=1` | Non-interactive: install Watchtower |
| `MIRRORELF_INSTALL_WATCHTOWER=0` | Non-interactive: skip |
| `MIRRORELF_SKIP_WATCHTOWER=1` | Legacy alias to skip |

View logs:

```bash
cd /www/mirrorelf
docker compose -f compose.hub.yml --env-file env.hub --profile watchtower logs -f watchtower
```

### Manual install

```bash
git clone https://github.com/seo888/mirrorelf-install.git
cd mirrorelf-install
cp env.hub.example env.hub
bash install.sh
```

### Full uninstall

Stops containers, **removes volumes** (database included), and optionally deletes the install directory and images.

```bash
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash
```

- `curl | bash` prompts via `/dev/tty`; a single detected install dir is auto-selected
- Wrong `MIRRORELF_INSTALL_DIR` in your shell is ignored with a warning
- If you used a custom path, enter it when asked (do not blindly accept `/www/mirrorelf`)

Non-interactive uninstall:

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_YES=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash
```

> Remove any Nginx / WAF upstream pointing at port **16888** on this host manually.

---

## Files in this repo

| File | Purpose |
|------|---------|
| `install.sh` | One-line / local install script |
| `uninstall.sh` | Full uninstall script |
| `compose.hub.yml` | App + Postgres (+ optional Watchtower) |
| `env.hub.example` | Sample env file |
| `README-Agent.md` | **AI Agent** unattended install playbook |

- Application source code is **not** included; it is maintained privately
- If you fork and change ports/volumes in `compose.hub.yml`, keep the embedded compose in `install.sh` in sync
