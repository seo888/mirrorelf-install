# MirrorElf — 人工 / 新服务器保姆级安装

> 给人看的详细教程。  
> **AI Agent** 请只读 [README-Agent.md](README-Agent.md)。  
> 产品介绍见 [README.md](README.md)。

安装始终使用 **`seo888/mirrorelf:latest`**，请勿特意安装历史版本标签。

---

## 新服务器保姆级教程

适用于**从零部署**的新机：基础工具 →（可选）kejilion / Docker → MirrorElf →（可选）对外反代。  
对外暴露时 **雷池 WAF 与 Nginx 二选一即可**，不装雷池就用 Nginx。  
若服务器**已有 Docker**、只想一条命令装上，见文末 [一键安装（已有 Docker）](#一键安装已有-docker)。

### 1. 安装基础工具

**Debian / Ubuntu**

```bash
apt update -y && apt install -y curl vim jq tar
```

**CentOS / RHEL 系**

```bash
yum update -y && yum install -y curl vim jq tar
```

### 2. 安装 Docker

任选其一：

**官方脚本（推荐）**

```bash
curl -fsSL https://get.docker.com | sh
systemctl enable --now docker
docker compose version
```

**kejilion 面板（交互）**

```bash
curl -sS -O https://kejilion.pro/kejilion.sh && chmod +x kejilion.sh && ./kejilion.sh
```

安装完成后输入 `k` → **6. Docker 管理 ▶** → **1. 安装更新 Docker 环境 ★**

### 3. 安装 1Panel（可选，交互）

`k` → **11. 面板工具 ▶** → **3. 1Panel 新一代管理面板**（一路回车）

### 4. 安装 MirrorElf

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

本机探活（应返回 **200**）：

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:16888/_/admin/
```

### 5. 对外反代（可选）：Nginx 或 雷池，二选一

MirrorElf 本身监听本机 **`16888`**（host 网络）。公网访问时请反代到 **`http://127.0.0.1:16888`**，**不要**在无访问控制时把 `16888` 裸露公网。

站群场景下，反代必须接住**所有域名**：Nginx 用 `server_name _;`（或面板里域名填 `*`），雷池应用域名也**只能填 `*`**，不要写成某一个具体业务域名。

**不想装雷池 → 用 Nginx 即可。** 已有 1Panel / 宝塔 / 系统自带 Nginx 时，配一条「全域名 / `*`」反代就够；不必再装雷池。

#### 方案 A：Nginx（推荐不想装 WAF 时）

**Debian / Ubuntu 安装：**

```bash
apt update -y && apt install -y nginx
```

**CentOS / RHEL 系：**

```bash
yum install -y nginx
systemctl enable --now nginx
```

示例：默认站 / catch-all，把所有 Host 反代到 MirrorElf（证书可按需另配）：

```nginx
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
```

写入后检查并重载：

```bash
nginx -t && systemctl reload nginx
```

用 1Panel / 宝塔时：新建网站 → **域名填 `*`**（全站 / 泛域名）→ 反向代理目标 URL 填 `http://127.0.0.1:16888`。不要只绑单个业务域名。

#### 方案 B：雷池 WAF（可选，交互）

需要 WAF / 攻击防护时再装。`k` → **11. 面板工具 ▶** → **19. 雷池 WAF 防火墙面板**（或官方安装脚本）。

| 事项 | 说明 |
|------|------|
| 安装路径 | 建议 `/www/safeline` |
| 管理地址 | `https://<你的主 IP>:9443`（安装后重置密码） |
| XSS 检测 | **必改**：防护应用 → **攻击防护** → **XSS 检测** → **仅观察**。MirrorElf 后台「设置」等保存请求常含 HTML/脚本片段，默认拦截会 **403**，表现为保存失败 |

**添加防护应用（域名必须为 `*`）：**

| 字段 | 值 |
|------|-----|
| 域名 | **`*`**（只能填这个，反代全部域名） |
| 端口 | 按面板提示（常删默认 443 后自填） |
| 上游服务器 | `http://127.0.0.1:16888` |
| 备注 | MirrorElf |

应用建好后立刻改 XSS 为仅观察，再测：`http://<你的主 IP>/_/admin/` 应能打开；进后台改设置应能保存。

雷池升级：

```bash
bash -c "$(curl -fsSLk https://waf-ce.chaitin.cn/release/latest/manager.sh)"
```

> **不要**同时让 Nginx 与雷池争抢同一公网 80/443 再双层反代到 16888，除非你明确知道链路怎么接。一般二选一。

### 6. 登录后台

- 未配反代：`http://<你的主 IP>:16888/_/admin/`
- 已配 Nginx / 雷池：`http://<你的主 IP>/_/admin/`（或任意解析到本机的域名）

| | |
|---|---|
| 账号 | `admin` |
| 密码 | `admin`（请尽快修改） |

### 7. Docker 数据目录迁移（可选）

将 Docker 数据根迁到 `/www/docker`：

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

## 数据目录说明

安装目录（默认 `/www/mirrorelf`）下目录直接映射到宿主机：

| 目录 | 说明 |
|------|------|
| `config/` | 应用配置（`config.yml`，热重载） |
| `log/` | 运行 / 访问日志 |
| `data/` | 业务数据、备份 staging |
| `doc/` | 词库等 |
| `templates/` | 网站模板 |
| `prompt/` | AI 提示词 |
| `website/` | 静态站文件（**必须挂载**） |
| `pgdata/` | PostgreSQL |
| `_static/` | 用户静态资源 |

管理端提示「部署未对齐」时：在安装目录用相同环境变量**再跑一次** `install.sh`（会备份 compose，不删业务数据）。

---

## 常用运维

```bash
cd /www/mirrorelf

# 状态 / 启动 / 停止
docker compose -f compose.hub.yml --env-file env.hub ps
docker compose -f compose.hub.yml --env-file env.hub up -d
docker compose -f compose.hub.yml --env-file env.hub down

# Watchtower 日志
docker compose -f compose.hub.yml --env-file env.hub --profile watchtower logs -f watchtower
```

### 权限修复

```bash
cd /www/mirrorelf
sudo chown -R 10001:10001 config log data doc templates prompt website _static
sudo chown -R 999:999 pgdata
docker compose -f compose.hub.yml --env-file env.hub up -d
```

### Postgres「out of shared memory」

站点分区很多时列表可能 500：

```bash
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/fix-pg-max-locks.sh | bash
# 或
MIRRORELF_HOME=/www/mirrorelf bash <(curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/fix-pg-max-locks.sh)
```

### 完全卸载

```bash
# 非交互
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_YES=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash

# 交互
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/uninstall.sh | bash
```

---

## 一键安装（已有 Docker）

机器上**已经装好 Docker + Compose**、只想快速装 MirrorElf 时用本节。从零新机请从上面保姆级教程开始。

### 交互安装

```bash
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

提示安装目录与是否装 Watchtower时：**直接回车** → `/www/mirrorelf` + 安装 Watchtower。

### 非交互（推荐）

```bash
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 \
  curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh | bash
```

### 先下载再执行

```bash
curl -fsSL https://raw.githubusercontent.com/seo888/mirrorelf-install/main/install.sh -o install.sh
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 bash install.sh
```

### 从 Git 克隆后安装

```bash
git clone https://github.com/seo888/mirrorelf-install.git
cd mirrorelf-install
MIRRORELF_INSTALL_DIR=/www/mirrorelf MIRRORELF_INSTALL_WATCHTOWER=1 bash install.sh
```

### 安装完成后

| 项目 | 地址 |
|------|------|
| 本机探活 | `http://127.0.0.1:16888/_/admin/`（应 **200**） |
| 直连后台 | `http://<服务器IP>:16888/_/admin/` |
| 默认账号 | `admin` / `admin`（请尽快修改） |

对外暴露请按上文配置 Nginx 或雷池（域名 `*`），不要裸开 `16888`。
