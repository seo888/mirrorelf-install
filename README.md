# mirrorelf-install

**MirrorElf（镜像精灵）** — Docker 一键安装仓库

> 本仓库**仅含**安装脚本与 Compose，**不含**业务源码。  
> 程序以 Docker Hub 镜像 [`seo888/mirrorelf`](https://hub.docker.com/r/seo888/mirrorelf) 分发。

[中文](README.md) · [English](README-en.md)

---

## 安装

安装使用 Docker Hub 上的 **`seo888/mirrorelf:latest`**（Watchtower 跟进更新）。请勿特意安装历史版本标签。

### 选哪份文档？

| 你是谁 | 读什么 |
|--------|--------|
| **AI Agent**（Cursor / Codex / 等无人值守装机） | 只读 **[README-Agent.md](README-Agent.md)**（含环境探测：缺 Docker 会装；有 Nginx 用 Nginx；有雷池用雷池；都没有则装雷池） |
| **人工 / 新服务器从零部署** | 看 **[README-Person.md](README-Person.md)** 保姆级教程 |
| **已有 Docker，只想立刻装上** | 直接用下方一键命令 |

### 发给 AI Agent 的安装提示词（复制即用）

把下面整段发给 Cursor / Codex 等 Agent。**把 `<用户的服务器IP>` 换成真实 IP**。

**不要把私钥、密码、`.pem` 内容贴进对话。** 用下面任一方式让 Agent 操作服务器即可：

| 方式 | 做法 | 密钥是否进对话 |
|------|------|----------------|
| **推荐：SSH 别名 + ssh-agent** | 本机 `~/.ssh/config` 配好 `Host mymirror`（`HostName` / `User` / `IdentityFile`），密钥交给系统 `ssh-agent` / 1Password SSH Agent；提示词里只写「用 `ssh mymirror` 连接」 | 否（Agent 只跑 `ssh`，读不到私钥文件内容） |
| **推荐：先 Remote-SSH 再开 Agent** | 用 Cursor / VS Code Remote-SSH 连上服务器后，在**远端窗口**里让 Agent 装；此时终端已在服务器上 | 否（连接由 IDE 建立） |
| **云厂商免密会话** | AWS SSM Session Manager / 同类产品：提示词写实例 ID，用 `aws ssm start-session` 等，靠本机已登录的云 CLI 身份 | 否（无传统 SSH 私钥） |
| **不推荐** | 把密码、私钥全文、`IdentityFile` 路径+口令写进提示词 | 会暴露 |

```text
请按照 https://github.com/seo888/mirrorelf-install/blob/main/README-Agent.md 安装文档，在服务器 <用户的服务器IP> 上安装 MirrorElf 程序，并测试跑通。

服务器连接方式（勿粘贴密钥/密码，只写别名或已有会话）：
例如：请用本机已配置的 SSH 别名执行：ssh mymirror
（或：当前已是 Remote-SSH 远端会话，直接在本机 shell 执行安装剧本）
```

Agent 会按 [README-Agent.md](README-Agent.md) 探测环境、安装依赖与反代，并以管理后台返回 `200` 为完成标准。

### 一键安装（已有 Docker）

需已安装 [Docker](https://docs.docker.com/engine/install/) 与 **Docker Compose v2**：

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

### 安装完成后

| 项目 | 地址 |
|------|------|
| 站点 | `http://<服务器IP>:16888/` |
| 管理后台 | `http://<服务器IP>:16888/_/admin/` |
| 默认账号 | `admin` / `admin` |

> **生产环境请立即修改默认密码。**

若使用 Nginx / 雷池等对外暴露：回源 **`http://127.0.0.1:16888`**，域名用 **`*`**（catch-all）。不要在无访问控制时把 `16888` 裸露公网。

数据目录、权限修复、卸载等见 [README-Person.md](README-Person.md)。

### 运维速查

| 环境变量 | 说明 |
|----------|------|
| `MIRRORELF_INSTALL_WATCHTOWER=1` | 非交互：安装 Watchtower |
| `MIRRORELF_INSTALL_WATCHTOWER=0` | 非交互：不安装 |
| `MIRRORELF_SKIP_WATCHTOWER=1` | 兼容写法，表示不装 |

```bash
cd /www/mirrorelf
docker compose -f compose.hub.yml --env-file env.hub ps
docker compose -f compose.hub.yml --env-file env.hub --profile watchtower logs -f watchtower
```

已装机若还是旧 compose，用相同环境变量再跑一次 `install.sh` 即可补齐。

非交互卸载：

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_YES=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash
```

---

## 目录

- [安装](#安装)
- [产品简介](#产品简介)
- [四种站点模式](#四种站点模式)
- [AI 能力](#ai-能力)
- [镜像 · SEO · 运营](#镜像--seo--运营)
- [管理后台](#管理后台)
- [技术栈](#技术栈)
- [仓库文件](#仓库文件)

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

## AI 能力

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

## 仓库文件

| 文件 | 说明 |
|------|------|
| `install.sh` | 一键安装脚本（内嵌 compose） |
| `uninstall.sh` | 完全卸载脚本 |
| `compose.hub.yml` | 应用 + Postgres（可选 Watchtower profile） |
| `env.hub.example` | 环境变量示例 |
| `README-Agent.md` | **AI Agent** 无人值守安装剧本 |
| `README-Person.md` | **人工**保姆级安装与运维教程 |
| `releases.manifest.json` | 版本说明（供实例拉取历史） |
| `fix-pg-max-locks.sh` | 提高 Postgres lock 上限 |

- 本仓库不包含 MirrorElf 业务源码  
- 修改 `compose.hub.yml` 端口/卷时，请同步 `install.sh` 内嵌 compose 段落  
