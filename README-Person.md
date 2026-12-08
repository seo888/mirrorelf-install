# MirrorElf — 人工 / 新服务器保姆级安装

> 给人看的详细教程。  
> **AI Agent** 请只读 [README-Agent.md](README-Agent.md)。  
> 产品介绍见 [README.md](README.md)。

安装始终使用 **`seo888/mirrorelf:latest`**，请勿特意安装历史版本标签。

---

## 一键安装（已有 Docker）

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
| 站点 | `http://<服务器IP>:16888/` |
| 管理后台 | `http://<服务器IP>:16888/_/admin/` |
| 默认账号 | `admin` / `admin`（请尽快修改） |

---

## 新服务器保姆级教程

适用于**从零部署**的新机：基础工具 →（可选）kejilion / Docker → MirrorElf →（可选）雷池 WAF。  
若服务器**已有 Docker**，跳到上方 [一键安装](#一键安装已有-docker) 即可。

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

### 5. 配置雷池 WAF（可选，交互）

`k` → **11. 面板工具 ▶** → **19. 雷池 WAF 防火墙面板**

| 事项 | 说明 |
|------|------|
| 安装路径 | 建议 `/www/safeline` |
| XSS 检测 | 攻击防护中可先改为**仅观察** |
| 管理地址 | `https://<你的主 IP>:9443`（安装后重置密码） |

**添加防护应用示例：**

| 字段 | 值 |
|------|-----|
| 域名 | `*` 或业务域名 |
| 端口 | 按面板提示（常删默认 443 后自填） |
| 上游服务器 | `http://127.0.0.1:16888` |
| 备注 | MirrorElf |

雷池升级：

```bash
bash -c "$(curl -fsSLk https://waf-ce.chaitin.cn/release/latest/manager.sh)"
```

### 6. 登录后台

访问 `http://<你的主 IP>:16888/_/admin/`（若经雷池反代，则用你配置的公网域名）。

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
