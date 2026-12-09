# mirrorelf-install

**MirrorElf** — Docker one-click install repository

> This repo contains **install scripts and Compose only** — **not** application source.  
> Images are published on Docker Hub as [`seo888/mirrorelf`](https://hub.docker.com/r/seo888/mirrorelf).

[中文](README.md) · [English](README-en.md)

**Contents:** [Install](#install) · [Introduction](#introduction) · [Four site modes](#four-site-modes) · [AI capabilities](#ai-capabilities) · [Mirror · SEO · Ops](#mirror--seo--ops) · [Admin console](#admin-console) · [Tech stack](#tech-stack) · [Files](#files-in-this-repo)

---

## Install

Image: **`seo888/mirrorelf:latest`** (Watchtower updates). Do not pin historical tags.

### Pick a path

| Situation | Do this |
|-----------|---------|
| Docker already installed | [One-liner](#one-liner) below |
| Let an AI install it | Copy the [agent prompt](#ai-agent-prompt) · Agent reads only [README-Agent.md](README-Agent.md) |
| New server, step by step | [README-Person.md](README-Person.md) (Chinese) |

The Agent playbook auto-provisions: install Docker if missing; use Nginx if present; else SafeLine if present; else install SafeLine. Proxy domain is always `*`. With SafeLine, set **XSS detection** to **Observe only** (otherwise admin Settings saves get blocked).

### One-liner

Requires [Docker](https://docs.docker.com/engine/install/) + **Compose v2**:

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

### AI agent prompt

Copy the block below to your agent. Replace `<SERVER_IP>`, and **separately** tell the agent how to log in (any one is fine):

- SSH username / password (e.g. `root` + your password)
- A local SSH Host alias (e.g. `ssh mymirror`; keep the key in `ssh-agent` — don’t paste key files)
- Already on the host via Cursor / VS Code **Remote-SSH**: say “run on this remote shell”
- Cloud managed session (e.g. AWS SSM) with an instance ID

**Do not** paste private key / `.pem` file contents into chat. If you used a server password, rotate it when convenient. MirrorElf defaults to `admin` / `admin` — **change it immediately after install**.

```text
Follow https://github.com/seo888/mirrorelf-install/blob/main/README-Agent.md strictly:
install MirrorElf on server <SERVER_IP> and pass the health check
(local /_/admin/ returns 200).
```

Health check: `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:16888/_/admin/` → **200**.

### After install

| | |
|--|--|
| Local probe | `http://127.0.0.1:16888/_/admin/` |
| Direct (no proxy) | `http://<host>:16888/_/admin/` |
| Behind proxy | `http://<host>/_/admin/` (domain `*` → `127.0.0.1:16888`) |
| Login | `admin` / `admin` (**change immediately**) |

Do not expose `16888` publicly. Data / permissions / uninstall / reverse proxy → [README-Person.md](README-Person.md) (Chinese)

<details>
<summary><strong>Ops cheatsheet</strong></summary>

| Variable | Effect |
|----------|--------|
| `MIRRORELF_INSTALL_WATCHTOWER=1` | Install Watchtower |
| `MIRRORELF_INSTALL_WATCHTOWER=0` | Skip |
| `MIRRORELF_SKIP_WATCHTOWER=1` | Legacy skip |

```bash
cd /www/mirrorelf
docker compose -f compose.hub.yml --env-file env.hub ps
docker compose -f compose.hub.yml --env-file env.hub --profile watchtower logs -f watchtower
```

Heal an old compose: re-run `install.sh` with the same env vars.

```bash
# Non-interactive uninstall
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_YES=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash
```

</details>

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

## AI capabilities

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

## Files in this repo

| File | Purpose |
|------|---------|
| `install.sh` | One-line / local install script |
| `uninstall.sh` | Full uninstall script |
| `compose.hub.yml` | App + Postgres (+ optional Watchtower) |
| `env.hub.example` | Sample env file |
| `README-Agent.md` | **AI Agent** unattended install playbook |
| `README-Person.md` | **Human** step-by-step install & ops (Chinese) |
| `releases.manifest.json` | Version history for deployed instances |
| `fix-pg-max-locks.sh` | Raise Postgres lock limits |

- Application source code is **not** included; it is maintained privately
- If you fork and change ports/volumes in `compose.hub.yml`, keep the embedded compose in `install.sh` in sync
