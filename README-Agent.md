# MirrorElf — AI Agent 无人值守安装

> **本文件专供 AI Agent。** 人类用户请看 [README.md](README.md) / [README-Person.md](README-Person.md)。  
> Agent 安装时**只读本文件**，按环境探测结果自动补齐依赖与反代；不要依赖 README 产品介绍或交互式面板菜单（除非探测后必须走雷池官方安装脚本）。

安装始终拉取 Docker Hub 的 **`seo888/mirrorelf:latest`**。  
**禁止**设置 `MIRRORELF_IMAGE=seo888/mirrorelf:<旧版本号>`，也禁止向用户推荐安装历史标签。

用户应提供：**目标服务器 IP** + **登录方式**。未提供可用连接时，先向用户索取，再执行本剧本。

可用登录方式（任选）：

1. **SSH 账号密码**（用户给出即可使用）；
2. 本机 **SSH `Host` 别名**（`ssh mymirror`），密钥留在 `ssh-agent`；
3. 用户已用 **Remote-SSH** 打开远端工作区——直接在当前 shell 跑剧本；
4. **云厂商会话**（如 AWS SSM），使用本机已登录的 CLI。

**不要**索要或接收私钥 / `.pem` **文件内容**。可用账密登录服务器。安装并探活成功后，**必须提醒用户立刻修改 MirrorElf 后台默认密码**（`admin` / `admin`）；若会话中使用了系统账密，可一并建议轮换。

未达成文末成功标准前，不得向用户声称「已装好」。

---

## 总流程

1. 用用户提供的连接方式登录目标机（root 或可无密码 `sudo`）。
2. **环境探测**（见下节）→ 按决策表补齐 Docker / 反代。
3. **非交互安装 MirrorElf**（`install.sh` + Watchtower）。
4. 按决策配置 **全域名 `*` 反代** 到 `http://127.0.0.1:16888`。
5. **探活与回报**（本机 16888 + 公网入口）。

---

## 环境探测（必做）

在目标机执行并记录结果（Agent 可自行整理成表格）：

| 探测项 | 建议命令 / 判据 |
|--------|-----------------|
| OS / 包管理 | `uname -a`；有 `apt-get` / `dnf` / `yum` 之一 |
| 权限 | `id -u` 为 0，或 `sudo -n true` 成功 |
| Docker | `command -v docker` 且 `docker info` 成功 |
| Compose v2 | `docker compose version` 成功 |
| 端口 16888 | `ss -lnt \| grep ':16888'` 或 `lsof -iTCP:16888 -sTCP:LISTEN`（已有 MirrorElf 则走幂等重装/自愈，勿强杀业务数据） |
| Nginx | `command -v nginx` 或 `systemctl is-active nginx` 为 active，或存在 `/etc/nginx/nginx.conf` |
| 雷池 SafeLine | `docker ps -a --format '{{.Names}}' \| grep -i safeline`，或目录 `/www/safeline` / `/data/safeline` 存在，或本机 **9443** 为雷池管理口 |
| 公网 IP | `curl -4 -fsS --max-time 5 ifconfig.me` 或路由 `src`；亦可用用户给出的服务器 IP |

将探测结果记为变量语义：`HAS_DOCKER` / `HAS_COMPOSE` / `HAS_NGINX` / `HAS_SAFELINE`。

---

## 决策表（按序匹配，只走一条反代路径）

| 条件 | 动作 |
|------|------|
| `HAS_DOCKER` 为假 | **安装 Docker + Compose**（官方 `get.docker.com`），再继续 |
| `HAS_DOCKER` 为真但无 Compose | 补齐 Docker Compose v2 插件后继续 |
| **`HAS_NGINX` 为真** | MirrorElf 装好后用 **Nginx** 配 catch-all 反代（域名等效 `*` / `server_name _`）。**不要**再装雷池 |
| Nginx 无、**`HAS_SAFELINE` 为真** | MirrorElf 装好后在雷池添加防护应用：**域名只能 `*`**，上游 `http://127.0.0.1:16888`；**XSS 检测 → 仅观察** |
| **Nginx 与雷池都没有** | MirrorElf 装好后 **安装雷池 SafeLine**，再添加应用：**域名 `*`**，上游 `http://127.0.0.1:16888`；**XSS 检测 → 仅观察** |

说明：

- 反代域名规则与人工文档一致：**只能是全域名 `*`**（Nginx 用 `server_name _;` + `default_server`；面板/雷池域名填 `*`），禁止只绑单个业务域名。
- Nginx 与雷池**不要双开争抢同一公网 80/443** 再双层反代；本剧本只启用决策表命中的那一条。
- 走雷池时 **XSS 检测必须「仅观察」**：后台「设置」等保存体含 HTML/脚本片段，默认拦截会 **403**。
- kejilion / 1Panel **不是**本剧本必装项；仅当用户明确要求或雷池安装文档依赖时再处理。

---

## 非交互契约（MirrorElf 必设）

```bash
export MIRRORELF_INSTALL_DIR=/www/mirrorelf          # 必须预设，避免询问
export MIRRORELF_INSTALL_WATCHTOWER=1                # 1=装 Watchtower；0=不装
# 不要设置 MIRRORELF_IMAGE —— 默认即为 seo888/mirrorelf:latest
```

| 变量 | 作用 |
|------|------|
| `MIRRORELF_INSTALL_DIR` | 安装目录；已设置则不再询问 |
| `MIRRORELF_INSTALL_WATCHTOWER` | `1` / `0`；已设置则不再询问 |
| `MIRRORELF_SKIP_WATCHTOWER=1` | 兼容写法：不装 Watchtower |

stdin 非 TTY 时脚本也会用默认目录并默认装 Watchtower；**Agent 仍应显式导出**，避免半交互 shell 卡住。

---

## 一键剧本（探测 → 依赖 → MirrorElf → 反代 → 探活）

在目标机 **root / sudo** shell 中执行。任一步非零退出码 → 停止并据日志排查。

```bash
set -euo pipefail

export MIRRORELF_INSTALL_DIR="${MIRRORELF_INSTALL_DIR:-/www/mirrorelf}"
export MIRRORELF_INSTALL_WATCHTOWER="${MIRRORELF_INSTALL_WATCHTOWER:-1}"
# 故意不设置 MIRRORELF_IMAGE，使用 :latest

run() { if [ "$(id -u)" -eq 0 ]; then "$@"; else sudo "$@"; fi; }

echo "==> 环境探测"
HAS_DOCKER=0; HAS_COMPOSE=0; HAS_NGINX=0; HAS_SAFELINE=0
command -v docker >/dev/null 2>&1 && docker info >/dev/null 2>&1 && HAS_DOCKER=1 || true
docker compose version >/dev/null 2>&1 && HAS_COMPOSE=1 || true
if command -v nginx >/dev/null 2>&1 || [ -f /etc/nginx/nginx.conf ] || systemctl is-active --quiet nginx 2>/dev/null; then
  HAS_NGINX=1
fi
if docker ps -a --format '{{.Names}}' 2>/dev/null | grep -qi safeline \
  || [ -d /www/safeline ] || [ -d /data/safeline ] \
  || ss -lnt 2>/dev/null | grep -q ':9443'; then
  HAS_SAFELINE=1
fi
echo "HAS_DOCKER=$HAS_DOCKER HAS_COMPOSE=$HAS_COMPOSE HAS_NGINX=$HAS_NGINX HAS_SAFELINE=$HAS_SAFELINE"

# --- 基础工具 ---
if command -v apt-get >/dev/null 2>&1; then
  run apt-get update -y
  run apt-get install -y curl ca-certificates
elif command -v dnf >/dev/null 2>&1; then
  run dnf install -y curl ca-certificates
elif command -v yum >/dev/null 2>&1; then
  run yum install -y curl ca-certificates
fi

# --- Docker + Compose（没有就装）---
if [ "$HAS_DOCKER" != 1 ]; then
  curl -fsSL https://get.docker.com | run sh
  HAS_DOCKER=1
fi
run systemctl enable --now docker 2>/dev/null || true
if ! docker compose version >/dev/null 2>&1; then
  echo "ERROR: docker compose 插件不可用，请安装 Docker Compose v2 后重试" >&2
  exit 1
fi
HAS_COMPOSE=1

# --- 安装目录 ---
run mkdir -p "$MIRRORELF_INSTALL_DIR"
run chown "$(id -u):$(id -g)" "$MIRRORELF_INSTALL_DIR" 2>/dev/null || true

# --- 非交互安装 MirrorElf（幂等）---
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash

# --- 等待 MirrorElf 就绪 ---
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

# --- 反代决策 ---
PROXY_MODE=none
if [ "$HAS_NGINX" = 1 ]; then
  PROXY_MODE=nginx
elif [ "$HAS_SAFELINE" = 1 ]; then
  PROXY_MODE=safeline
else
  PROXY_MODE=install_safeline
fi
echo "==> 反代策略: $PROXY_MODE"

configure_nginx_catchall() {
  run mkdir -p /etc/nginx/conf.d
  cat <<'NGX' | run tee /etc/nginx/conf.d/mirrorelf-catchall.conf >/dev/null
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;

    client_max_body_size 100m;

    location / {
        proxy_pass http://127.0.0.1:16888;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
    }
}
NGX
  run nginx -t
  run systemctl enable --now nginx 2>/dev/null || true
  run systemctl reload nginx 2>/dev/null || run systemctl restart nginx
  echo "OK: Nginx catch-all 已指向 127.0.0.1:16888（server_name _）"
}

install_or_ensure_safeline() {
  # 官方安装入口；若已存在则跳过安装，只要求配置应用
  if [ "$HAS_SAFELINE" = 1 ]; then
    echo "雷池已存在，跳过安装，进入应用配置"
    return 0
  fi
  echo "未检测到 Nginx / 雷池 → 安装雷池 Safeline"
  # 官方脚本可能含交互；Agent 应尽量用非交互参数/管道默认值；失败则把管理 URL 与待办回报用户
  bash -c "$(curl -fsSLk https://waf-ce.chaitin.cn/release/latest/manager.sh)" || {
    echo "WARN: 雷池安装脚本未完全非交互成功，请根据脚本输出完成安装后继续配置应用" >&2
  }
  HAS_SAFELINE=1
}

configure_safeline_app() {
  echo "雷池应用要求：域名只能填 * ，上游 http://127.0.0.1:16888 ，备注 MirrorElf"
  echo "攻击防护 → XSS 检测：必须先改为「仅观察」（见下文要点）"
  echo "管理口通常为 https://<公网IP>:9443"
  # 若本机已有可用的雷池 API / CLI，Agent 应自动创建域名=* 的应用，并把 XSS 检测改为仅观察；
  # 否则明确列出用户需在面板点选的字段并继续本机探活
  if docker ps --format '{{.Names}}' 2>/dev/null | grep -qi safeline; then
    echo "已检测到雷池容器；请用管理 API 或面板确保存在域名=* → 127.0.0.1:16888 的应用，并将 XSS 检测设为仅观察"
  fi
}

case "$PROXY_MODE" in
  nginx)
    configure_nginx_catchall
    ;;
  safeline)
    configure_safeline_app
    ;;
  install_safeline)
    install_or_ensure_safeline
    configure_safeline_app
    ;;
esac

echo "OK: MirrorElf 已就绪"
echo "  安装目录: $MIRRORELF_INSTALL_DIR"
echo "  本机后台: $APP_URL"
echo "  反代策略: $PROXY_MODE（域名规则: * / server_name _）"
echo "  默认账号: admin / admin （生产环境必须改密）"
```

### Nginx 已存在时的要点

- 写入独立 conf（如 `/etc/nginx/conf.d/mirrorelf-catchall.conf`），`listen … default_server` + `server_name _`。
- `proxy_pass http://127.0.0.1:16888`，保留 `Host` / `X-Forwarded-*`。
- 若默认站已被其它站点占用，优先把该站改为反代 MirrorElf，或调整 `default_server`，避免只反代单一域名。

### 雷池已存在或新装时的要点

| 项 | 要求 |
|----|------|
| 域名 | 只能填 **`*`** |
| 上游 | **`http://127.0.0.1:16888`** |
| XSS | 防护应用 → **攻击防护** → **XSS 检测** → **仅观察**（必做） |
| 管理口 | 通常 `https://<公网IP>:9443` |

原因：MirrorElf 后台「设置」等保存请求常含 HTML/脚本片段；XSS 保持拦截时会 **403**，表现为保存失败。能调管理 API 就自动改；否则写入交付待办。其它攻击规则可后收紧，但交付前 XSS 不要留在「拦截」。

- 不要再额外装一套 Nginx 去抢 80/443（除非用户明确要求雷池前置/后置架构）。
- 雷池安装若必须交互：先完成 MirrorElf 本机探活（16888 → 200），再交付 9443 URL 与待办字段（域名 `*`、上游、XSS→仅观察）；**不得**因此跳过 MirrorElf 成功校验。

---

## 成功标准（全部满足才算完成）

在 `$MIRRORELF_INSTALL_DIR`（默认 `/www/mirrorelf`）下：

1. `docker compose -f compose.hub.yml --env-file env.hub ps` 中 **`app` / `postgres` 为 running（或 healthy）**；若装了 Watchtower，对应容器亦应运行。
2. **探活**：`curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:16888/_/admin/` → **`200`**。（根路径 `/` 可能非 200，以 `/_/admin/` 为准。）
3. 存在 `compose.hub.yml`、`env.hub`，以及 `config/` `data/` `website/` `pgdata/` 等；`data/.mirrorelf_install_schema` 已写入。
4. 反代：
   - 走 Nginx：`nginx -t` 通过，且 catch-all 指到 `127.0.0.1:16888`；
   - 走雷池：已配置（或已明确交付）**域名 `*` → `http://127.0.0.1:16888`**，且 **XSS → 仅观察**（或已明确交付该待办）。
5. 向用户回报：安装目录、本机探活 URL、公网入口、反代策略（nginx / safeline）、默认账号，**提醒立即改密**；走雷池时确认 XSS 仅观察。

---

## 失败自愈

| 现象 | 动作 |
|------|------|
| `未找到 docker` / `docker compose` | 重跑 Docker 安装段；确认 `systemctl is-active docker` |
| `Permission denied` 写 `config/config.yml` | `cd "$MIRRORELF_INSTALL_DIR" && run chown -R 10001:10001 config log data doc templates prompt website _static && run chown -R 999:999 pgdata`，再 `docker compose -f compose.hub.yml --env-file env.hub up -d` |
| 管理端「部署未对齐」 | 相同环境变量**再跑一遍** `install.sh`（备份 compose，不删业务数据） |
| 16888 无响应 | `docker compose … logs --tail=100 app postgres`；确认无其它进程占用 `16888` |
| 拉镜像失败 | 检查出站/代理；稍后 `… pull && … up -d`（仍用 `:latest`） |
| 宿主机 5432 冲突 | 确认 `env.hub` 含 `MIRRORELF_PG_HOST_PORT=15432`（脚本通常会自动写），再 `up -d` |
| Nginx `nginx -t` 失败 | 检查是否多个 `default_server` 冲突；修好后再 reload |
| 雷池安装卡住 / 需交互 | 保留 MirrorElf 运行；交付 9443 管理地址与「域名 `*` + 上游 16888 + XSS 仅观察」待办 |
| 反代后后台能开、设置保存 403 | 雷池 XSS 仍在拦截 → 改为**仅观察**后重试 |

uid 非 10001 时：

```bash
uid=$(docker run --rm --entrypoint id seo888/mirrorelf:latest mirrorelf | sed -n 's/uid=\([0-9]*\).*/\1/p')
run chown -R "${uid}:${uid}" "$MIRRORELF_INSTALL_DIR"/{config,log,data,doc,templates,prompt,website,_static}
```

---

## 明确不要做

- **不要**设置或建议 `MIRRORELF_IMAGE=seo888/mirrorelf:x.y.z` 去装旧版。
- **不要**在已有 Nginx 时再装雷池抢端口；**不要**在已有雷池且无 Nginx 时又去装一套抢 80 的 Nginx（除非用户另有架构要求）。
- **不要**把反代域名写成单个业务域名；**必须是 `*` / catch-all**。
- **不要**在走雷池时把 XSS 留在「拦截」就声称交付完成。
- **不要**交互卸载；用户明确要求卸载时：

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_YES=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash
```

- **不要**在未备份时删除 `pgdata/` / `website/` / `config/`。
- **不要**假定必须克隆本仓库；`curl | bash` 即可。

---

## 常用运维（非交互）

```bash
cd /www/mirrorelf   # 或 $MIRRORELF_INSTALL_DIR

docker compose -f compose.hub.yml --env-file env.hub ps
docker compose -f compose.hub.yml --env-file env.hub up -d
docker compose -f compose.hub.yml --env-file env.hub --profile watchtower up -d
docker compose -f compose.hub.yml --env-file env.hub down

# Postgres 锁表打满（列表 500 / out of shared memory）
MIRRORELF_HOME=/www/mirrorelf bash <(curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/fix-pg-max-locks.sh)
```
