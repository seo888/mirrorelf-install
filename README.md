# mirrorelf-install

**MirrorElf（镜像精灵）** — Docker 一键安装仓库

> 本仓库**仅含**安装脚本与 Compose，**不含**业务源码。  
> 程序以 Docker Hub 镜像 [`seo888/mirrorelf`](https://hub.docker.com/r/seo888/mirrorelf) 分发。

[中文](README.md) · [English](README-en.md)

**目录：** [安装](#安装) · [产品简介](#产品简介) · [四种站点模式](#四种站点模式) · [AI 能力](#ai-能力) · [镜像 · SEO · 运营](#镜像--seo--运营) · [管理后台](#管理后台) · [技术栈](#技术栈) · [仓库文件](#仓库文件)

---

## 安装

镜像固定 **`seo888/mirrorelf:latest`**（Watchtower 自动更新）。请勿安装历史版本标签。

### 选一条路径

| 场景 | 做法 |
|------|------|
| 已有 Docker | 下方 [一键命令](#一键命令) |
| 让 AI 代装 | 复制 [安装提示词](#ai-代装提示词) → Agent 只读 [README-Agent.md](README-Agent.md) |
| 新服务器手搓 | [README-Person.md](README-Person.md) 保姆级教程 |

Agent 会按环境自动处理：缺 Docker 则安装；有 Nginx 用 Nginx；有雷池用雷池；都没有则装雷池。反代域名一律 `*`。走雷池时须把 **XSS 检测**改为**仅观察**（否则后台「设置」保存会被拦）。

### 一键命令

需已安装 [Docker](https://docs.docker.com/engine/install/) + **Compose v2**：

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

### AI 代装提示词

把下面整段复制给 Agent，把 `<服务器IP>` 换成真实地址，并**另外告诉 Agent 怎么登录这台机器**（任选其一即可）：

- SSH 账号密码（如 `root` / 你的密码）
- 本机已配好的 SSH 别名（如 `ssh mymirror`，密钥留在 `ssh-agent`，不必贴私钥文件）
- 已用 Cursor / VS Code **Remote-SSH** 连上：直接说「当前已在远端，就地执行」
- 云厂商免密会话（如 AWS SSM），提供实例 ID

**不要**把私钥 / `.pem` 文件内容贴进对话。服务器若用了账密登录，装完后按需轮换系统密码；MirrorElf 后台默认 `admin` / `admin`，**装好后立刻改密**。

```text
请严格按 https://github.com/seo888/mirrorelf-install/blob/main/README-Agent.md
在服务器 <服务器IP> 上安装 MirrorElf，并完成探活（本机 /_/admin/ 返回 200）。
```

探活标准：`curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:16888/_/admin/` → **200**。

### 装好以后

| | |
|--|--|
| 本机探活 | `http://127.0.0.1:16888/_/admin/` |
| 直连（未配反代） | `http://<服务器IP>:16888/_/admin/` |
| 反代后 | `http://<服务器IP>/_/admin/`（域名 `*` → `127.0.0.1:16888`） |
| 账号 | `admin` / `admin`（**立刻改密**） |

勿把 `16888` 裸露公网。数据目录 / 权限 / 卸载 / 反代细节 → [README-Person.md](README-Person.md)

<details>
<summary><strong>运维速查</strong></summary>

| 环境变量 | 说明 |
|----------|------|
| `MIRRORELF_INSTALL_WATCHTOWER=1` | 装 Watchtower |
| `MIRRORELF_INSTALL_WATCHTOWER=0` | 不装 |
| `MIRRORELF_SKIP_WATCHTOWER=1` | 兼容：不装 |

```bash
cd /www/mirrorelf
docker compose -f compose.hub.yml --env-file env.hub ps
docker compose -f compose.hub.yml --env-file env.hub --profile watchtower logs -f watchtower
```

旧 compose 自愈：相同环境变量再跑一次 `install.sh`。

```bash
# 非交互卸载
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_YES=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash
```

</details>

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
