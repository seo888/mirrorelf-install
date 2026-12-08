# mirrorelf-install

**MirrorElf（镜像精灵）** — Docker 一键安装仓库

> 本仓库**仅含**安装脚本与 Compose，**不含**业务源码。  
> 程序以 Docker Hub 镜像 [`seo888/mirrorelf`](https://hub.docker.com/r/seo888/mirrorelf) 分发。

[中文](README.md) · [English](README-en.md) · [AI Agent 安装](README-Agent.md)

> **AI Agent**：请只读 [README-Agent.md](README-Agent.md)，不要用本文做无人值守安装。

---

## 目录

- [产品简介](#产品简介)
- [四种站点模式](#四种站点模式)
- [AI 能力（核心卖点）](#ai-能力核心卖点)
- [镜像 · SEO · 运营](#镜像--seo--运营)
- [管理后台](#管理后台)
- [技术栈](#技术栈)
- [快速安装](#快速安装)
- [安装完成后](#安装完成后)
- [运维](#运维)
- [仓库文件](#仓库文件)
- [可选：面板 / WAF（需人工或专用工具）](#可选面板--waf需人工或专用工具)
- [版本清单同步（开发者）](#版本清单同步开发者)

---

## 产品简介

**MirrorElf（镜像精灵）** 是基于 Rust 的 **AI 驱动站群引擎与 SEO 运营平台**：一台 Docker 实例（默认 `:16888`）同时托管 **镜像 / 单页 SPA / 多页静态站 / CMS** 四类站点，内置双层缓存、模板化 SEO、蜘蛛策略，以及 **Agent 建站、Prompt DIY、MCP、AI 任务队列、链轮与 SEO 情报** 等完整 AI 工作流。配套 **Svelte 5 中英管理后台**，服务器**无需编译**。

一句话：**海量域名 + 四种站点模式 + AI 自动建站与改站，开箱即用。**

## 四种站点模式

后台网站管理按模式合页运营（仪表盘可筛「镜像 / 单页 / 静态 / CMS」）：

| 模式 | 做什么 | AI 怎么帮你 |
|------|--------|-------------|
| **镜像** | 回源上游整站，双层缓存 + TDK/替换词/友链/链接映射 | AI 获取替换词、AI 生成 TDK、DNS 自动建站、Agent 批量建镜像站 |
| **单页（SPA）** | 单页落地，关键词驱动 | 批量新建单页、**AI 生成 SPA** 入队后台任务 |
| **静态** | 多页静态文件站（栏目 / 文章 / sitemap / canonical） | **Agent 生成整站**（website-static-generate）、参考仿站、定时发文、静态审计与修复 |
| **CMS** | 文章库驱动的内容站 | 文章 AI 写正文 / TDK，发布写入站点缓存 |

主站与泛站可分离配置；DNS 解析到本机后可按策略自动建站并分配目标。

## AI 能力（核心卖点）

### 模型与网关

- **OpenAI 兼容**：多模型、文本/图片分离、指定出站 IP；中断可自动续跑
- **Prompt DIY**：官方 + 自定义提示词池、启用池、可自建 Agent Skills；官方模板随镜像版本 `include_str` 打进预设
- **MCP（`/mcp`）**：Streamable HTTP + 独立 `mcp_token`，对接 Cursor / Codex / Grok 等，暴露后台 Agent **全量工具**（含域名 DNS / Cloudflare 等）

### Agent 建站与改站

- **建站工单 / 直播跟帖**：Agent 跑 DNS → Cloudflare → 建站 → 质检全流程；失败可重试、跟帖续跑（压缩超长上下文）
- **静态站 Agent 化**：入队 `website-static-generate` / append，看板看实时过程；Design Read、审计对照表、反模板味
- **单页 SPA AI 生成**：按关键词入队生成落地页
- **运营助手**：策略驱动的自动建站 / 定时发文 / 修复类任务

### AI 任务队列与对话

- **AI 任务看板**：缓存后自动排队「替换词 + TDK」、并行度、对话详情
- **行内 / 批量 AI**：AI 获取替换词（覆盖或追加）、AI 生成 TDK / 仅标题描述、AI 友链位置、批量静态站 / SPA
- **AI CHAT**：多会话、附件、图片生成
- **Page Agent**：自然语言直接操作管理后台

### 链轮 · 情报 · 词库

- **AI 链轮**：友链关系图（含 3D）、自然植入、++/-- 批量、优化入队 Agent（禁止误建站）
- **SEO 情报**：站长工具、排名 / 相关词 / 外链、可注册域名与批量注册入口
- **词库分析 / 比对**：核心词、多节点词库比对编辑（CodeMirror）、未满 N 站筛选

## 镜像 · SEO · 运营

### 镜像与缓存

- **双层缓存**：加工页 `website_cache` + 上游原文 `target_cache`（FastCDC + LZ4 块级去重）
- 全站镜像、预览流 `/-/`、链接映射、路径规范化、静态资源流式回源
- 随机目标分配与可达性探测、多语言检测与 HTML 翻译、内链预热

### SEO 与内容

- TDK 模板与标签表达式、页头/页脚注入、友链段与样式模板（自然植入可默认开启）
- Sitemap / Robots、JSON-LD、SEO 404、外链过滤；静态站 canonical / OG / 无末尾斜杠路径规范
- **文章 CMS**、**模板中心**（AI 生成 HTML/CSS/JS/图）

### 运维与分析

- 仪表盘：四模式规模、缓存概况、系统资源、QPS、蜘蛛趋势
- 分引擎蜘蛛策略、访问日志 SSE、**站点日志 Hub**
- **站点查询**、**关键词 → 可注册域名**（WHOIS）
- **备份还原**（`.mefbackup` + 表格 xlsx 导入；可按站点类型筛选）、**回收站**
- UA/IP 封禁、强制绑域、广告跳转、全局注入、Telegram、多节点切换

### 域名解析

- **Cloudflare / Gname / Dynadot**：Zone 与记录 CRUD、一键转入 CF
- 展示全部域名（本地缓存）、可见行懒加载 Whois / 解析预览 / 站点引用
- 表头筛选（状态 / 分组 / 过户模板）、批量 A、WHOIS 到期

## 管理后台

访问 `http://<服务器IP>:16888/_/admin/`（Hash 路由，中英切换、深浅主题）

| 模块 | 说明 |
|------|------|
| 仪表盘 | 镜像/单页/静态/CMS 规模、缓存与蜘蛛监控 |
| 网站管理 | 四模式合页 CRUD、批量建站/设置/AI 操作、DNS/WHOIS、预览 |
| 网站缓存 | 浏览/编辑/Meta/AI 替换、软删除与回收 |
| 文章 / CMS | 文章编辑、AI 正文与 TDK、发布流水线 |
| 目标管理 | 上游目标 + 目标缓存 |
| AI 任务 | Agent / 缓存任务队列、并行度、直播跟帖 |
| AI CHAT | 多会话对话、附件、图片 |
| AI 链轮 | 友链图谱、自然植入、批量优化 |
| SEO 情报 | 站长工具、排名/相关词/外链/可注册域 |
| 词库工具 | 词库分析、多节点比对 |
| Prompt DIY | 提示词与 Agent Skills 启用池 |
| 模板中心 | 模板与 AI 生成 |
| 域名解析 | CF / Gname / Dynadot |
| 备份还原 / 回收站 | `.mefbackup`、表格导入、软删除恢复 |
| 站点日志 / 查询 | 访问·运行·日报；批量检测与 WHOIS |
| 文件管理 / 标签文档 | `doc/` `prompt/` `log/`；TDK 标签说明 |
| 设置 | 系统 YAML、AI/MCP/节点、自动建站策略等 |

## 技术栈

| 层级 | 技术 |
|------|------|
| 运行时 | Rust（Tokio），单二进制部署 |
| Web 框架 | Axum 0.8、Tower（Brotli/Zstd/Gzip 压缩、会话） |
| 数据库 | PostgreSQL 16（SQLx 异步） |
| 缓存存储 | FastCDC + BLAKE3 + LZ4 块级去重 |
| 出站 HTTP | wreq + 浏览器 persona 池；多 IP / 代理 |
| 页面处理 | scraper、lol_html、markup_fmt；jieba-rs 分词 |
| 管理端 | Svelte 5 + Vite + TypeScript；Chart.js、CodeMirror 6、AntV G6 |
| AI | OpenAI 兼容；Agent 任务；MCP Streamable HTTP；Prompt DIY / Skills |
| 认证 | axum-login、Argon2、tower-sessions |
| 监控 | Prometheus（`/metrics`，需登录） |
| 部署 | Docker / Compose；[`seo888/mirrorelf`](https://hub.docker.com/r/seo888/mirrorelf)；可选 Watchtower |

---

## 快速安装

安装使用 Docker Hub 上的 **`seo888/mirrorelf:latest`**（由 Watchtower 跟进更新）。请勿特意安装历史版本标签。

### 前置条件

已安装 [Docker](https://docs.docker.com/engine/install/) 与 **Docker Compose v2** 插件。

### 一条命令

```bash
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

交互时会询问安装目录与是否装 Watchtower：**直接回车** → 目录 `/www/mirrorelf`、安装 Watchtower。

### 非交互

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

**先下载再执行：**

```bash
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh -o install.sh
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 bash install.sh
```

### 数据目录

安装目录下各子目录**直接映射到宿主机**，Watchtower 换镜像后数据仍保留：

| 目录 | 说明 |
|------|------|
| `config/` | 应用配置（`config.yml`，支持热重载） |
| `log/` | 运行日志与访问日志（JSONL 按日） |
| `data/` | 业务数据（蜘蛛计数、备份 staging 等） |
| `doc/` | 词库与 `target.txt` 等，可直接编辑 |
| `templates/` | 网站 HTML 模板（`templates/web/`） |
| `prompt/` | AI 提示词模板 |
| `website/` | 静态站点文件；**必须挂载**，否则 Watchtower 换镜像会清空 |
| `pgdata/` | PostgreSQL 数据库文件 |
| `_static/` | 用户自写静态资源（`js/`、`images/` 等） |

> 管理后台若提示「部署未对齐」，在安装目录用相同环境变量**重跑一次** `install.sh` 即可自愈（会备份 compose，不删业务数据）；脚本会写入 `data/.mirrorelf_install_schema`。  
> 管理后台 `/_/admin` 由镜像 entrypoint 同步，**不会被覆盖**。  
> 应用目录属主为 **uid 10001**（`install.sh` 会自动 `chown`）。

<details>
<summary><strong>故障排除</strong></summary>

**权限错误** — 若启动报 `cp: cannot create regular file 'config/config.yml': Permission denied`：

```bash
cd /www/mirrorelf   # 你的安装目录
sudo chown -R 10001:10001 config log data doc templates prompt website _static
sudo chown -R 999:999 pgdata
docker compose -f compose.hub.yml --env-file env.hub up -d
```

仍失败时，用当前镜像里的 uid 修正（旧镜像 uid 可能不是 10001）：

```bash
uid=$(docker run --rm --entrypoint id seo888/mirrorelf:latest mirrorelf | sed -n 's/uid=\([0-9]*\).*/\1/p')
sudo chown -R "${uid}:${uid}" config log data doc templates prompt website _static
```

**端口冲突** — 若宿主机 **5432** 已被占用（如 1Panel 的 PostgreSQL），在 `env.hub` 中设置 `MIRRORELF_PG_HOST_PORT=15432`（安装脚本检测到占用时会自动写入）。容器启动时会自动把卷内 `config.yml` 的数据库地址改为 `127.0.0.1:该端口`，密码与 compose 中 Postgres 一致（`mirrorelf`）。

</details>

## 安装完成后

| 项目 | 地址 |
|------|------|
| 站点 | `http://<服务器IP>:16888/` |
| 管理后台 | `http://<服务器IP>:16888/_/admin/` |
| 默认账号 | `admin` / `admin` |

> **生产环境请立即修改默认密码。**

若使用 Nginx / 雷池等对外暴露：回源 **`http://127.0.0.1:16888`**（app 为 host 网络）。不要在无访问控制时把 `16888` 裸露公网。

---

## 运维

### Watchtower 自动更新

| 环境变量 | 说明 |
|----------|------|
| `MIRRORELF_INSTALL_WATCHTOWER=1` | 非交互：安装 Watchtower |
| `MIRRORELF_INSTALL_WATCHTOWER=0` | 非交互：不安装 |
| `MIRRORELF_SKIP_WATCHTOWER=1` | 兼容写法，表示不装 |

`compose.hub.yml` 已配置：

- `app` / `postgres`：`restart: unless-stopped`
- Watchtower：`INCLUDE_STOPPED` + `REVIVE_STOPPED`（启动即 panic 成 `Exited` 时，Hub 有新镜像仍会重建拉起）

已装机若还是旧 compose，用相同环境变量再跑一次 `install.sh` 即可补齐。

```bash
cd /www/mirrorelf
docker compose -f compose.hub.yml --env-file env.hub --profile watchtower logs -f watchtower
```

### 从 Git 安装

```bash
git clone https://github.com/seo888/mirrorelf-install.git
cd mirrorelf-install
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 bash install.sh
```

### 完全卸载

```bash
# 非交互（须能唯一确定目录）
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_YES=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash
```

交互卸载：

```bash
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash
```

> 卸载后请自行删除 Nginx / WAF 上指向本机 `16888` 的回源。

---

## 仓库文件

| 文件 | 说明 |
|------|------|
| `install.sh` | 一键安装脚本（内嵌 compose） |
| `uninstall.sh` | 完全卸载脚本 |
| `compose.hub.yml` | 应用 + Postgres（可选 Watchtower profile） |
| `env.hub.example` | 环境变量示例 |
| `README-Agent.md` | **AI Agent 专用**无人值守安装剧本 |
| `releases.manifest.json` | 版本说明（供实例拉取历史） |
| `fix-pg-max-locks.sh` | 提高 Postgres lock 上限 |

- 本仓库不包含 MirrorElf 业务源码  
- 修改 `compose.hub.yml` 端口/卷时，请同步 `install.sh` 内嵌 compose 段落  

---

## 可选：面板 / WAF（需人工或专用工具）

> **安装 MirrorElf 本身不需要本节。** AI Agent 见 [README-Agent.md](README-Agent.md)，默认跳过面板。仅当用户明确要求「装面板 / 雷池」时再处理。

### 基础工具

```bash
# Debian / Ubuntu
apt update -y && apt install -y curl vim jq tar

# CentOS / RHEL 系
yum update -y && yum install -y curl vim jq tar
```

### kejilion / 1Panel / 雷池

- kejilion：`curl -sS -O https://kejilion.pro/kejilion.sh && chmod +x kejilion.sh && ./kejilion.sh`，之后在交互面板装 Docker / 1Panel / 雷池  
- 雷池回源示例：上游 `http://127.0.0.1:16888`，域名按业务配置；XSS 等策略按运维要求调整  
- 雷池升级：`bash -c "$(curl -fsSLk https://waf-ce.chaitin.cn/release/latest/manager.sh)"`  

### Docker 数据目录迁到 `/www/docker`（可选）

```bash
mkdir -p /www/docker
systemctl stop docker
printf '%s\n' '{"data-root": "/www/docker"}' > /etc/docker/daemon.json
command -v apt >/dev/null && apt install -y rsync || yum install -y rsync
rsync -aP /var/lib/docker/ /www/docker/
systemctl start docker
cd /www/mirrorelf && docker compose -f compose.hub.yml --env-file env.hub up -d
```

---

## 版本清单同步（开发者）

> 供 MirrorElf 源码仓维护者使用。

发版时将 `releases.manifest.json` 推送到 [seo888/mirrorelf-install](https://github.com/seo888/mirrorelf-install) 仓库根目录，供已部署实例通过 `remote_manifest_url` 拉取完整版本历史。

### 一键同步（推荐）

在 MirrorElf 根目录（需已克隆 `mirrorelf-install` 到同级目录，默认 `../mirrorelf-install`）：

```powershell
.\scripts\sync-install-manifest.ps1
```

| 参数 | 说明 |
|------|------|
| `-InstallRepo D:\code\mirrorelf-install` | 自定义 install 仓路径 |
| `-DryRun` | 预览，不提交 |

脚本流程：`config/releases.manifest.json` → `scripts/mirrorelf-install/` → install 仓根目录 → `git commit` → `git push`。

### 手动步骤

```bash
# MirrorElf 根目录
cp config/releases.manifest.json scripts/mirrorelf-install/releases.manifest.json

# mirrorelf-install 克隆目录
cp /path/to/MirrorElf/scripts/mirrorelf-install/releases.manifest.json ./releases.manifest.json
git add releases.manifest.json && git commit -m "chore: sync releases manifest 0.12.55" && git push
```

远程 URL：`https://raw.githubusercontent.com/seo888/mirrorelf-install/main/releases.manifest.json`

## 修复 Postgres「out of shared memory / max_locks_per_transaction」

站点按域名 LIST 分区较多时，扫 `website` 父表可能锁爆共享内存，管理端列表接口返回 500。在**每台生产机**执行：

```bash
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/fix-pg-max-locks.sh | bash
```

默认安装目录 `/www/mirrorelf`；其它路径：

```bash
MIRRORELF_HOME=/path/to/mirrorelf bash <(curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/fix-pg-max-locks.sh)
```

脚本会备份并改写 `compose.hub.yml`、重建 Postgres、重启 app。Docker Hub / Watchtower **不会**自动改 compose。
