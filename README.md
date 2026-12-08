# mirrorelf-install

**MirrorElf（镜像精灵）** — Docker 一键安装仓库

> 本仓库**仅含**安装脚本与 Compose，**不含**业务源码。  
> 程序以 Docker Hub 镜像 [`seo888/mirrorelf`](https://hub.docker.com/r/seo888/mirrorelf) 分发。

[中文](README.md) · [English](README-en.md)

---

## 目录

- [给 AI Agent：无人值守安装（优先阅读）](#给-ai-agent无人值守安装优先阅读)
- [产品简介](#产品简介)
- [核心功能](#核心功能)
- [管理后台](#管理后台)
- [技术栈](#技术栈)
- [快速安装（人类）](#快速安装人类)
- [安装完成后](#安装完成后)
- [运维](#运维)
- [仓库文件](#仓库文件)
- [可选：面板 / WAF（需人工或专用工具）](#可选面板--waf需人工或专用工具)
- [版本清单同步（开发者）](#版本清单同步开发者)

---

## 给 AI Agent：无人值守安装（优先阅读）

本节是**可执行剧本**。Agent 拿到本文后应**只走非交互路径**：预先导出全部环境变量，禁止 `read`/`less`/面板菜单等人机步骤。成功标准见文末；未达成前不得向用户声称「已装好」。

### 0. 约束与假设

| 项 | 要求 |
|----|------|
| 系统 | Linux（Debian / Ubuntu / CentOS / RHEL 系均可）；`amd64`/`x86_64` 优先 |
| 权限 | root，或当前用户可无密码 `sudo` |
| 网络 | 能访问 Docker Hub（`seo888/mirrorelf`）与 `raw.githubusercontent.com` |
| 端口 | 宿主机 **16888** 空闲；Postgres 默认映到本机 `127.0.0.1:5432`（占用则脚本改 `15432`） |
| 范围 | **仅安装 MirrorElf + Postgres（+ 可选 Watchtower）**；kejilion / 1Panel / 雷池等**默认跳过**（见文末可选节） |
| 交互 | **禁止**等待 `安装目录 [...]`、`是否安装 Watchtower` 等提示；一律用环境变量 |

### 1. 非交互契约（必设环境变量）

```bash
export MIRRORELF_INSTALL_DIR=/www/mirrorelf          # 安装根目录；必须预设，避免询问
export MIRRORELF_INSTALL_WATCHTOWER=1                # 1=装 Watchtower；0=不装
# export MIRRORELF_IMAGE=seo888/mirrorelf:0.12.55    # 可选：钉死版本；默认 :latest
# export MIRRORELF_SKIP_WATCHTOWER=1                 # 兼容写法，等价于不装 Watchtower
```

| 变量 | 作用 |
|------|------|
| `MIRRORELF_INSTALL_DIR` | 安装目录；**已设置则不再询问** |
| `MIRRORELF_INSTALL_WATCHTOWER` | `1` / `0`；**已设置则不再询问** |
| `MIRRORELF_SKIP_WATCHTOWER=1` | 不装 Watchtower（兼容旧写法） |
| `MIRRORELF_IMAGE` | 应用镜像，默认 `seo888/mirrorelf:latest` |

stdin 不是 TTY 时（`curl \| bash`），即使漏设上述变量，脚本也会用默认目录 `/www/mirrorelf` 并默认安装 Watchtower；**Agent 仍应显式导出**，避免半交互 shell 卡住。

### 2. 一键剧本（复制整段执行）

在目标机 **root / sudo** shell 中按顺序执行。任一步非零退出码 → 停止并据日志排查，不要跳过校验。

```bash
set -euo pipefail

# --- 配置（按需改目录/镜像；其余勿省略）---
export MIRRORELF_INSTALL_DIR="${MIRRORELF_INSTALL_DIR:-/www/mirrorelf}"
export MIRRORELF_INSTALL_WATCHTOWER="${MIRRORELF_INSTALL_WATCHTOWER:-1}"
# export MIRRORELF_IMAGE=seo888/mirrorelf:latest

need_sudo() { [ "$(id -u)" -eq 0 ] || command -v sudo >/dev/null; }
run() { if [ "$(id -u)" -eq 0 ]; then "$@"; else sudo "$@"; fi; }

# --- 2.1 基础工具 ---
if command -v apt-get >/dev/null 2>&1; then
  run apt-get update -y
  run apt-get install -y curl ca-certificates
elif command -v dnf >/dev/null 2>&1; then
  run dnf install -y curl ca-certificates
elif command -v yum >/dev/null 2>&1; then
  run yum install -y curl ca-certificates
fi

# --- 2.2 Docker + Compose 插件（已装则跳过）---
if ! command -v docker >/dev/null 2>&1; then
  curl -fsSL https://get.docker.com | run sh
fi
run systemctl enable --now docker 2>/dev/null || true
if ! docker compose version >/dev/null 2>&1; then
  echo "ERROR: docker compose 插件不可用，请安装 Docker Compose v2 后重试" >&2
  exit 1
fi

# --- 2.3 安装目录可写 ---
run mkdir -p "$MIRRORELF_INSTALL_DIR"
run chown "$(id -u):$(id -g)" "$MIRRORELF_INSTALL_DIR" 2>/dev/null || true

# --- 2.4 非交互安装（幂等：已装机再跑会自愈 compose / 拉起服务）---
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash

# --- 2.5 等待就绪并校验 ---
APP_URL="http://127.0.0.1:16888/_/admin/"
ok=0
for i in $(seq 1 60); do
  code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 3 "$APP_URL" || true)
  if [ "$code" = "200" ]; then ok=1; break; fi
  sleep 2
done
if [ "$ok" != 1 ]; then
  echo "ERROR: 管理后台未在约 120s 内返回 200：$APP_URL" >&2
  (cd "$MIRRORELF_INSTALL_DIR" && docker compose -f compose.hub.yml --env-file env.hub ps -a) || true
  (cd "$MIRRORELF_INSTALL_DIR" && docker compose -f compose.hub.yml --env-file env.hub logs --tail=80 app) || true
  exit 1
fi

echo "OK: MirrorElf 已就绪"
echo "  安装目录: $MIRRORELF_INSTALL_DIR"
echo "  本机后台: $APP_URL"
echo "  默认账号: admin / admin （生产环境必须改密）"
```

### 3. 成功标准（全部满足才算完成）

在安装目录 `$MIRRORELF_INSTALL_DIR`（默认 `/www/mirrorelf`）下：

1. `docker compose -f compose.hub.yml --env-file env.hub ps` 中 **`app` / `postgres` 为 running（或 healthy）**；若装了 Watchtower，profile 容器亦应运行。
2. `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:16888/_/admin/` → **`200`**。
3. 存在 `compose.hub.yml`、`env.hub`，以及 `config/` `data/` `website/` `pgdata/` 等数据目录；`data/.mirrorelf_install_schema` 已写入。
4. 向用户回报：安装目录、本机/公网访问 URL（公网 IP 用 `curl -4 -s ifconfig.me` 或 `ip -4 route get 1.1.1.1` 取 `src`）、默认账号，并**明确提醒立即改密**。

### 4. 失败自愈（Agent 可自动尝试）

| 现象 | 动作 |
|------|------|
| `未找到 docker` / `docker compose` | 重跑 §2.2；确认 `systemctl is-active docker` |
| `Permission denied` 写 `config/config.yml` | `cd "$MIRRORELF_INSTALL_DIR" && run chown -R 10001:10001 config log data doc templates prompt website _static && run chown -R 999:999 pgdata`，再 `docker compose -f compose.hub.yml --env-file env.hub up -d` |
| 管理端「部署未对齐」 | 在同目录用相同环境变量**再跑一遍** `install.sh`（会备份 compose，不删业务数据） |
| 16888 无响应 | `docker compose … logs --tail=100 app postgres`；确认无其它进程占用 `16888` |
| 拉镜像失败 | 检查出站/代理；稍后重试 `… pull && … up -d` |
| 宿主机 5432 冲突 | 确认 `env.hub` 中有 `MIRRORELF_PG_HOST_PORT=15432`（安装脚本通常会自动写入），再 `up -d` |

权限修复若 uid 非 10001（极旧镜像）：

```bash
uid=$(docker run --rm --entrypoint id seo888/mirrorelf:latest mirrorelf | sed -n 's/uid=\([0-9]*\).*/\1/p')
run chown -R "${uid}:${uid}" "$MIRRORELF_INSTALL_DIR"/{config,log,data,doc,templates,prompt,website,_static}
```

### 5. 明确不要做的事

- 不要为完成「装 MirrorElf」去跑 kejilion / 1Panel / 雷池的交互菜单（除非用户**单独**要求）。
- 不要用交互卸载；非交互卸载仅在用户明确要求时：

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_YES=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash
```

- 不要在未备份时删除 `pgdata/` / `website/` / `config/`。
- 不要假设必须克隆本仓库；**`curl | bash` 安装脚本即可**（脚本内嵌 compose）。

### 6. 常用运维命令（非交互）

```bash
cd /www/mirrorelf   # 或 $MIRRORELF_INSTALL_DIR

# 状态
docker compose -f compose.hub.yml --env-file env.hub ps

# 后台启动
docker compose -f compose.hub.yml --env-file env.hub up -d

# 若启用了 Watchtower
docker compose -f compose.hub.yml --env-file env.hub --profile watchtower up -d
docker compose -f compose.hub.yml --env-file env.hub --profile watchtower logs --tail=50 watchtower

# 停机（不删数据）
docker compose -f compose.hub.yml --env-file env.hub down

# Postgres 锁表打满时（列表 500 / out of shared memory）
MIRRORELF_HOME=/www/mirrorelf bash <(curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/fix-pg-max-locks.sh)
```

---

## 产品简介

**MirrorElf（镜像精灵）** 是基于 Rust 的**站群镜像引擎与 SEO 运营平台**：在单一服务（默认 `:16888`）中托管海量域名，完成实时镜像、PostgreSQL 双层缓存、模板化 SEO 加工、蜘蛛分析与 AI 自动化。配套 **Svelte 5 中英管理后台**，支持 Docker 一键部署，服务器**无需编译**。

## 核心功能

### 镜像与缓存

- **双层缓存**：加工页 `website_cache` + 上游原文 `target_cache`（FastCDC + LZ4 块级去重）
- 全站镜像、预览流 `/-/`、链接映射、路径规范化、静态资源流式回源
- 主站/泛站分离、DNS 自动建站、随机目标分配与可达性探测
- 多语言检测与 HTML 翻译、页面预加载（访客打开后后台预热内链）

### SEO 与内容

- TDK 模板与标签表达式、页头/页脚注入、友链段与样式模板
- Sitemap / Robots、JSON-LD、SEO 404、外链过滤与随机 div/class
- **文章 CMS**：草稿/发布/归档，Markdown→HTML 写入网站缓存
- **模板中心**：`templates/web/` 在线编辑，支持 AI 生成与从缓存跳转编辑

### AI 自动化

- OpenAI 兼容 API（多模型、文本/图片分离、指定出站 IP）
- **AI 缓存任务**：缓存写入后自动排队替换词 + TDK 生成（PostgreSQL 持久化队列）
- **AI CHAT** 多会话对话、**AI 链轮**友链关系图与批量调整
- 缓存 Meta 替换词/TDK、模板 AI 生成、Markdown 分析
- **Page Agent**：自然语言操作管理后台

### 运维与分析

- 仪表盘：站点规模、缓存概况、系统资源、QPS、7 日/24h 蜘蛛趋势图
- 分引擎蜘蛛策略（百度/搜狗/360/字节/Bing/Google 等）、访问日志 SSE 实时流
- **站点日志 Hub**：访问日志、运行日志、站点日报
- **站点查询**：批量 HTTP 检测、搜索引擎收录、WHOIS
- **关键词匹配域名**：拼音 / 首字母 / 英文生成候选并 WHOIS
- **备份还原**：`.mefbackup` 细粒度导出/导入（SSE 进度）；**回收站**软删除与恢复
- UA/IP 封禁、强制绑域、广告跳转、全局代码注入、Telegram 通知

### 域名解析

- 接入 **Cloudflare / Gname / Dynadot**，Zone 与解析记录 CRUD
- Gname/Dynadot 一键转入 Cloudflare（同步全量解析）
- 批量 A 记录、WHOIS 到期、关联镜像站数量展示

## 管理后台

访问 `http://<服务器IP>:16888/_/admin/`（Hash 路由，中英切换、深浅主题）

| 模块 | 说明 |
|------|------|
| 仪表盘 | 站点与缓存概况、系统监控、蜘蛛 QPS 与趋势图 |
| 网站管理 | 镜像站 CRUD、批量设置、DNS/WHOIS、TDK、预览 |
| 网站缓存 | 缓存浏览/编辑/Meta/AI 替换、软删除与回收 |
| 文章管理 | 文章编辑、AI 生成、发布/撤回/重发 |
| 目标管理 | 上游目标站 + 目标缓存（左目标右缓存） |
| 文件管理 | `doc/`、`prompt/`、`log/` 在线浏览编辑 |
| 模板中心 | HTML/CSS/JS/图片、AI 生成、图片编辑 |
| 标签文档 | 内嵌 TDK/友链等标签语法说明 |
| 站点查询 | 批量状态/收录/WHOIS、TSV 导出 |
| 关键词匹配域名 | 拼音 / 首字母 / 英文生成候选并 WHOIS |
| AI 任务 | 缓存任务队列、并行度、对话详情 |
| AI 链轮 | 友链关系图、++/-- 批量调整、AI 分析 |
| AI CHAT | 多会话对话、附件、图片生成 |
| 站点日志 | 访问日志 / 运行日志 / 站点日报 |
| 域名解析 | Cloudflare/Gname/Dynadot 账户与解析管理 |
| 备份还原 | `.mefbackup` 导出/导入、进度跟踪 |
| 回收站 | 网站/目标/缓存/文件统一恢复 |
| 设置 | 系统 YAML 可视化编辑（6 个 Tab） |

## 技术栈

| 层级 | 技术 |
|------|------|
| 运行时 | Rust（Tokio），单二进制部署 |
| Web 框架 | Axum 0.8、Tower（Brotli/Zstd/Gzip 压缩、会话） |
| 数据库 | PostgreSQL 16（SQLx 异步） |
| 缓存存储 | FastCDC + BLAKE3 + LZ4 块级去重 |
| 出站 HTTP | wreq + 256 浏览器 persona 池；多 IP / 代理 |
| 页面处理 | scraper、lol_html、markup_fmt；jieba-rs 分词 |
| 管理端 | Svelte 5 + Vite 8 + TypeScript；Chart.js、CodeMirror 6、AntV G6 |
| AI 集成 | OpenAI 兼容 API；Page Agent 自然语言操控 |
| 认证 | axum-login、Argon2、tower-sessions |
| 监控 | Prometheus 指标（`/metrics`，需登录） |
| 部署 | Docker / Docker Compose；镜像 [`seo888/mirrorelf`](https://hub.docker.com/r/seo888/mirrorelf) |
| 可选组件 | Watchtower（约每 10 分钟检查 Hub 更新） |

---

## 快速安装（人类）

> Agent 请用上方 [无人值守安装](#给-ai-agent无人值守安装优先阅读)。本节给人看。

### 前置条件

已安装 [Docker](https://docs.docker.com/engine/install/) 与 **Docker Compose v2** 插件。

### 一条命令

```bash
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

交互时会询问安装目录与是否装 Watchtower：**直接回车** → 目录 `/www/mirrorelf`、安装 Watchtower。

### 推荐：非交互（与 Agent 相同）

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

**钉死镜像版本：**

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 \
MIRRORELF_IMAGE=seo888/mirrorelf:0.12.55 \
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
| `env.hub.example` | 镜像名示例 `MIRRORELF_IMAGE` |
| `releases.manifest.json` | 版本说明（供实例拉取历史） |
| `fix-pg-max-locks.sh` | 提高 Postgres lock 上限 |

- 本仓库不包含 MirrorElf 业务源码  
- 修改 `compose.hub.yml` 端口/卷时，请同步 `install.sh` 内嵌 compose 段落  

---

## 可选：面板 / WAF（需人工或专用工具）

> **安装 MirrorElf 本身不需要本节。** Agent 默认跳过。仅当用户明确要求「装面板 / 雷池」时再处理；多数步骤依赖交互式菜单，无法用本文保证无人值守。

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
