# MirrorElf — AI Agent 无人值守安装

> **本文件专供 AI Agent。** 人类用户请看 [README.md](README.md) / [README-Person.md](README-Person.md)。  
> Agent 安装时**只读本文件**，不要依赖 README 里的产品介绍或交互式面板教程。

安装始终拉取 Docker Hub 的 **`seo888/mirrorelf:latest`**。  
**禁止**设置 `MIRRORELF_IMAGE=seo888/mirrorelf:<旧版本号>`，也禁止向用户推荐安装历史标签。

---

## 约束与假设

| 项 | 要求 |
|----|------|
| 系统 | Linux（Debian / Ubuntu / CentOS / RHEL 系均可）；`amd64`/`x86_64` 优先 |
| 权限 | root，或当前用户可无密码 `sudo` |
| 网络 | 能访问 Docker Hub（`seo888/mirrorelf`）与 `raw.githubusercontent.com` |
| 端口 | 宿主机 **16888** 空闲；Postgres 默认映到本机 `127.0.0.1:5432`（占用则脚本改 `15432`） |
| 范围 | **仅安装 MirrorElf + Postgres（+ Watchtower）**；kejilion / 1Panel / 雷池等**默认跳过** |
| 交互 | **禁止**等待目录询问、Watchtower Y/n、面板菜单；一律用环境变量 |

未达成文末成功标准前，不得向用户声称「已装好」。

---

## 非交互契约（必设）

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

## 一键剧本（复制整段执行）

在目标机 **root / sudo** shell 中按顺序执行。任一步非零退出码 → 停止并据日志排查，不要跳过校验。

```bash
set -euo pipefail

export MIRRORELF_INSTALL_DIR="${MIRRORELF_INSTALL_DIR:-/www/mirrorelf}"
export MIRRORELF_INSTALL_WATCHTOWER="${MIRRORELF_INSTALL_WATCHTOWER:-1}"
# 故意不设置 MIRRORELF_IMAGE，使用 :latest

run() { if [ "$(id -u)" -eq 0 ]; then "$@"; else sudo "$@"; fi; }

# --- 基础工具 ---
if command -v apt-get >/dev/null 2>&1; then
  run apt-get update -y
  run apt-get install -y curl ca-certificates
elif command -v dnf >/dev/null 2>&1; then
  run dnf install -y curl ca-certificates
elif command -v yum >/dev/null 2>&1; then
  run yum install -y curl ca-certificates
fi

# --- Docker + Compose（已装则跳过）---
if ! command -v docker >/dev/null 2>&1; then
  curl -fsSL https://get.docker.com | run sh
fi
run systemctl enable --now docker 2>/dev/null || true
if ! docker compose version >/dev/null 2>&1; then
  echo "ERROR: docker compose 插件不可用，请安装 Docker Compose v2 后重试" >&2
  exit 1
fi

# --- 安装目录 ---
run mkdir -p "$MIRRORELF_INSTALL_DIR"
run chown "$(id -u):$(id -g)" "$MIRRORELF_INSTALL_DIR" 2>/dev/null || true

# --- 非交互安装（幂等：再跑可自愈 compose / 拉起服务）---
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash

# --- 等待就绪 ---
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

---

## 成功标准（全部满足才算完成）

在 `$MIRRORELF_INSTALL_DIR`（默认 `/www/mirrorelf`）下：

1. `docker compose -f compose.hub.yml --env-file env.hub ps` 中 **`app` / `postgres` 为 running（或 healthy）**；若装了 Watchtower，对应容器亦应运行。
2. `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:16888/_/admin/` → **`200`**。
3. 存在 `compose.hub.yml`、`env.hub`，以及 `config/` `data/` `website/` `pgdata/` 等；`data/.mirrorelf_install_schema` 已写入。
4. 向用户回报：安装目录、访问 URL（公网 IP 可用 `curl -4 -s ifconfig.me` 或 `ip -4 route get 1.1.1.1` 取 `src`）、默认账号，并**提醒立即改密**。

---

## 失败自愈

| 现象 | 动作 |
|------|------|
| `未找到 docker` / `docker compose` | 重跑剧本中的 Docker 安装段；确认 `systemctl is-active docker` |
| `Permission denied` 写 `config/config.yml` | `cd "$MIRRORELF_INSTALL_DIR" && run chown -R 10001:10001 config log data doc templates prompt website _static && run chown -R 999:999 pgdata`，再 `docker compose -f compose.hub.yml --env-file env.hub up -d` |
| 管理端「部署未对齐」 | 相同环境变量**再跑一遍** `install.sh`（备份 compose，不删业务数据） |
| 16888 无响应 | `docker compose … logs --tail=100 app postgres`；确认无其它进程占用 `16888` |
| 拉镜像失败 | 检查出站/代理；稍后 `… pull && … up -d`（仍用 `:latest`） |
| 宿主机 5432 冲突 | 确认 `env.hub` 含 `MIRRORELF_PG_HOST_PORT=15432`（脚本通常会自动写），再 `up -d` |

uid 非 10001 时：

```bash
uid=$(docker run --rm --entrypoint id seo888/mirrorelf:latest mirrorelf | sed -n 's/uid=\([0-9]*\).*/\1/p')
run chown -R "${uid}:${uid}" "$MIRRORELF_INSTALL_DIR"/{config,log,data,doc,templates,prompt,website,_static}
```

---

## 明确不要做

- **不要**设置或建议 `MIRRORELF_IMAGE=seo888/mirrorelf:x.y.z` 去装旧版。
- **不要**为「装 MirrorElf」去跑 kejilion / 1Panel / 雷池交互菜单（除非用户单独要求）。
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
