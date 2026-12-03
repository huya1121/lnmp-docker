# LNMP Docker 一键部署脚本

> **L**inux + **N**ginx + **M**ySQL/MariaDB + **P**HP + **R**edis，基于 Docker 的生产级自动化部署脚本。
>
> 版本 **v2.13.0** · 单文件 `deploy.sh` · 交互式向导 + 41 个运维子命令

一条命令把一台干净的 Linux 服务器变成带 **自动 HTTPS、WAF 防护、fail2ban 封禁、定时备份、监控告警** 的 LNMP 环境。所有服务跑在 Docker 容器里，互不污染宿主机。

---

## 📑 目录

- [核心特性](#-核心特性)
- [系统架构](#-系统架构)
- [技术栈默认值](#-技术栈默认值)
- [快速开始](#-快速开始)
- [项目目录结构](#-项目目录结构)
- [命令总览](#-命令总览)
- [命令详解](#-命令详解)
  - [安装与证书](#安装与证书)
  - [服务管理](#服务管理)
  - [备份与迁移](#备份与迁移)
  - [监控告警](#监控告警)
  - [域名与站点](#域名与站点)
  - [数据库管理](#数据库管理)
  - [镜像与配置维护](#镜像与配置维护)
  - [安全防护（WAF + fail2ban）](#安全防护waf--fail2ban)
  - [Redis 运维](#redis-运维)
  - [卸载与升级](#卸载与升级)
- [数据库操作速查](#-数据库操作速查)
- [备份到云盘（rclone）](#-备份到云盘rclone-via-docker)
- [监控告警详解](#-监控告警详解)
- [整站迁移详解](#-整站迁移详解)
- [安全模型（解封面板）](#-安全模型解封面板)
- [默认封禁的爬虫 / UA](#-默认封禁的爬虫--ua)
- [定时任务一览](#-定时任务一览)
- [常见问题](#-常见问题)
- [更新日志](#-更新日志)

---

## ✨ 核心特性

- **一键安装向导** — 交互式选择 PHP / 数据库 / Nginx 版本、域名、证书类型，全程自动。
- **自动 HTTPS + HTTP/3** — 集成 certbot，支持单域名证书与 DNS 通配符证书（Cloudflare / 阿里云 / DNSPod），并自动续期；所有 HTTPS 站点默认开启 HTTP/3（QUIC）。
- **三种 Nginx 方案**
  - `official` — 官方 nginx:alpine + 自动编译 GeoIP2 动态模块（跟随最新稳定版）
  - `linuxserver` — linuxserver/nginx，预装 GeoIP2，开箱即用
  - `standard` — 官方 nginx:alpine 标准版，无 GeoIP2，构建最快
- **安全防护（WAF + fail2ban）**
  - 恶意 UA / 扫描路径直接 `444` 断连，省带宽
  - 请求限速 / 并发限制可配置，超限返回 `429`
  - fail2ban 捕获 429 累计自动封禁 IP（iptables + nginx 双层，套 Cloudflare 也能封真实访客）
  - 自带**网页解封面板**（Basic Auth 保护，PHP 只写队列、root 桥接脚本执行，权限隔离）
- **定时备份** — 自动备份数据库与网站，按天数滚动保留（默认 3 天）；可选用 rclone 推送到云盘（OneDrive / Google Drive / S3 等）。
- **监控告警** — 每 5 分钟巡检容器 / 证书 / 磁盘 / 内存 / fail2ban / 定时任务，状态变化时 Telegram 推送。
- **整站迁移** — `--export` / `--import` 一键打包业务库 + 网站文件 + 证书 + 配置；新机 `--import` 可**裸机全自动重建**（无需先手动安装），换机无缝恢复。
- **站点级数据库管理** — 建库 + 独立用户 + 随机密码一步到位，单库备份 / 恢复。
- **多站点** — 随时添加 / 删除子域名，临时禁用 / 启用站点，一键反向代理到宿主机服务。
- **安全运维** — 重建镜像、重置数据库密码、重新生成配置、更新基础镜像均**不动数据卷**。
- **断点续装** — 安装过程记录进度，中断后重跑自动从上次阶段继续。

---

## 🏗 系统架构

### 容器拓扑

所有服务跑在一个 Docker Compose 项目里，共用一个 bridge 网络 `lnmp_net`，容器间用服务名互访（如 PHP 连数据库用主机名 `mysql`）。

```
                          宿主机 (Linux)
┌─────────────────────────────────────────────────────────────┐
│  TCP 80/443 + UDP 443 (HTTP/3)                                │
│        │                                                       │
│        ▼                                                       │
│  ┌──────────┐   fastcgi    ┌──────────┐                       │
│  │  nginx   │ ───────────▶ │   php    │ ──┐                   │
│  │ (WAF+TLS)│   :9000      │ fpm-alpine│   │                  │
│  └────┬─────┘              └──────────┘   │ mysql:3306        │
│       │ 8080 (可选)                        │ redis:6379        │
│       │                    ┌──────────┐   │                   │
│       └──────────────────▶ │phpmyadmin│   ▼                   │
│                            └──────────┘ ┌──────┐  ┌────────┐  │
│                                         │mysql │  │ redis  │  │
│  ┌──────────┐  (一次性/常驻)            │mariadb│ │ alpine │  │
│  │ certbot  │  证书签发/续期            └──┬───┘  └───┬────┘  │
│  └──────────┘                             │          │        │
│                                           ▼          ▼         │
│   数据卷 (bind mount, 落在 ./lnmp/volumes 与 ./lnmp/certbot)   │
│   volumes/mysql/data  volumes/redis  volumes/php/www  certbot │
└───────────────────────────────────────────────────────────────┘

宿主机 cron: 备份 / 证书续期 / 日志轮转 / 监控巡检 / GeoIP 更新 / fail2ban 桥接
宿主机 fail2ban: 读 nginx 日志 → ipset → DOCKER-USER 链 DROP
```

| 服务 | 镜像 | 作用 | 数据卷 |
|------|------|------|--------|
| **nginx** | 自建 `lnmp-nginx-geoip2`（official）/ `linuxserver/nginx` / `nginx:alpine` | 反向代理、TLS 终止、WAF、限流、HTTP/3 | 配置 + 日志 bind mount |
| **php** | 自建 `lnmp-php:<版本>`（基于 `php:*-fpm-alpine`） | PHP-FPM，预装常用扩展 | `volumes/php/www` 网站根 |
| **mysql** | `mariadb:*` 或 `mysql:8.0` | 数据库 | `volumes/mysql/data` 持久化 |
| **redis** | `redis:alpine` | 缓存 / 会话，带密码 + 内存上限 | `volumes/redis` |
| **phpmyadmin**（可选） | `phpmyadmin/phpmyadmin` | 数据库 Web 管理，映射 `8080` | 无 |
| **certbot** | `certbot/certbot` 或 `certbot/dns-cloudflare` | Let's Encrypt 证书签发与续期 | `certbot/conf` |

> **为什么 fail2ban 跑在宿主机而非容器**：封禁动作要写 iptables/ipset 的 `DOCKER-USER` 链，只有宿主机能操作。容器走 Cloudflare 时真实访客 IP 要靠 nginx 层的 `f2b-banned.conf` 兜住（见[安全防护](#安全防护waf--fail2ban)）。

### 配置生成模型

`docker-compose.yml`、`nginx.conf`、PHP/MySQL 配置等**都不是手写文件**，而是 `deploy.sh` 根据你的选择和服务器档位（内存/CPU）在运行时生成的。要改配置，改向导选项或 `.env` 后运行 `./deploy.sh --reconfig` 重新生成，**不要直接编辑生成的文件**（会被下次 reconfig 覆盖）。

- `.env` — 核心变量（版本、密码、域名、Nginx 类型、限流参数等），被 bash `source` 和 docker compose 同时解析。
- `.rclone-backup.env` — 云备份 + 监控告警的独立配置（含 Telegram token），600 权限，**不进 `.env`**，`--reconfig` 不会冲掉。
- `.credentials` — 所有凭据明文汇总（root 密码、Redis 密码、面板密码、各站点库账号），600 权限，妥善保管。

---

## 🧩 技术栈默认值

| 组件 | 默认 | 可选 |
|------|------|------|
| PHP | 8.2 | 7.4 / 8.0 / 8.1 / 8.3 / 8.4 / 自定义 |
| 数据库 | MariaDB 10.11 | MariaDB 10.6/11.x / `mysql:8.0` / 自定义 |
| Nginx | official（GeoIP2） | linuxserver / standard |
| Redis | redis:alpine（带密码 + 内存上限 + LRU 淘汰） | — |
| HTTP 协议 | HTTP/1.1 + HTTP/2 + HTTP/3（QUIC，默认开启） | — |
| 请求限流 | 20 r/s，突发 50，单 IP 并发 30 | `--set-rate-limit` 可调 |
| PHP 扩展 | mysqli, pdo_mysql, curl, zip, mbstring, xml, gd, intl, opcache, bcmath, exif, redis | — |
| 备份保留 | 本地 3 天 | `.env` 的 `BACKUP_RETENTION_DAYS` / 云端独立 |

> **HTTP/3 需放行 UDP 443**：QUIC 走 UDP，宿主机防火墙 / 云安全组要放行 **UDP 443**（除已有的 TCP 80/443 外），否则浏览器会静默回退到 HTTP/2，看起来"没生效"。
>
> **套 Cloudflare 橙云的域名**：浏览器到 CF 之间的 HTTP/3 由 Cloudflare 负责，而 **CF 回源不走 HTTP/3**（只用 HTTP/1.1/2）。所以源站开 HTTP/3 对经 CF 代理的访客基本无感；真正用到源站 HTTP/3 的是直连 / 灰云 / 不过 CF 的域名。

---

## 🚀 快速开始

> 要求：一台可联网的 Linux 服务器（脚本会自动安装 Docker 与 compose 插件），域名已解析到本机 IP，具备 root 权限。

```bash
# 1. 下载脚本
curl -fsSL -o deploy.sh https://raw.githubusercontent.com/huya1121/lnmp-docker/main/deploy.sh
chmod +x deploy.sh

# 2. 运行完整安装向导（无参数即进入主菜单）
sudo ./deploy.sh
```

无参数运行进入**交互式主菜单**：

| 选项 | 作用 | 等价命令 |
|------|------|----------|
| `1) 安装 LNMP` | 装 Nginx + MySQL + PHP + Redis + SSL（不含 fail2ban） | — |
| `2) 安装 fail2ban` | 为现有部署启用 fail2ban + 网页解封面板 | `--setup-waf` |
| `3) 配置云端备份` | 把每日备份用 rclone 推送到云盘 | `--setup-cloud-backup` |

安装向导会依次引导你选择 PHP / 数据库 / Nginx 版本、填写域名、选择证书类型（单域名或 DNS 通配符）、设置数据库密码等。完成后所有服务自动构建并启动。

安装完成后，项目文件位于脚本同目录下的 `lnmp/`，凭据保存在 `lnmp/.credentials`。之后在任意目录放 `deploy.sh` 都可，脚本会自动定位项目目录。

---

## 📁 项目目录结构

安装完成后生成于 `./lnmp/`：

```
lnmp/
├── docker-compose.yml       # 运行时自动生成（勿手改，用 --reconfig 重生成）
├── .env                     # 版本/密码/域名/限流等核心变量
├── .rclone-backup.env       # 云备份 + 监控告警配置（含 TG token，600）
├── .credentials             # 各服务凭据明文汇总（600，妥善保管）
├── .monitor-state           # 监控巡检的上轮状态（内部用）
├── .install_progress        # 断点续装进度
├── deploy.sh                # 脚本自身的副本（装机时复制一份）
├── docker/                  # PHP / Nginx 的 Dockerfile 与构建上下文
├── volumes/
│   ├── nginx/               # Nginx 主配置、WAF 守卫片段、站点配置、日志、封禁名单
│   │   ├── nginx.conf              #   official/standard 主配置
│   │   ├── waf-guard.conf          #   WAF 守卫片段（被各站点 include）
│   │   ├── conf.d/                 #   official/standard 站点配置
│   │   ├── f2b-banned.conf         #   nginx 层封禁名单（桥接脚本同步）
│   │   └── config/nginx/           #   linuxserver 的另一套目录（site-confs 等）
│   ├── php/www/             # 网站根目录（按域名分子目录）
│   ├── mysql/{data,conf.d}/ # 数据库数据与配置
│   ├── redis/               # Redis 数据（AOF 持久化）
│   └── geoip/               # 本地 GeoIP 库（面板显示国家/地区用）
├── fail2ban-panel/          # 网页解封面板（PHP）
├── certbot/conf/            # SSL 证书
├── backups/                 # 定时备份输出（db_*.sql / www_*.tar.gz / sitedb_* / lnmp-export_*）
├── deleted-sites/           # --del-subdomain 删除的站点归档（可找回）
├── backup_task.sh           # 每日备份脚本（cron）
├── renew-cert.sh            # 证书续期脚本（cron）
├── log_rotate.sh            # 日志轮转脚本（cron）
├── monitor.sh               # 监控巡检脚本（cron）
├── geoip_update.sh          # GeoIP 库更新脚本（cron）
└── f2b_bridge.sh            # fail2ban 桥接脚本（cron，仅装了 fail2ban 时）
```

---

## ⌨️ 命令总览

```bash
# ---- 安装 / 证书 ----
./deploy.sh                      # 完整安装向导（主菜单）
./deploy.sh --cert               # 单独申请 / 重新申请 SSL 证书
./deploy.sh --renew              # 续期已有证书

# ---- 服务管理 ----
./deploy.sh --status             # 查看容器状态
./deploy.sh --restart            # 重启所有服务
./deploy.sh --stop               # 停止并移除容器（数据卷保留）
./deploy.sh --logs [服务]        # 跟踪日志（nginx/php/mysql/redis）
./deploy.sh --health             # 健康检查（容器/端口/证书/磁盘）
./deploy.sh --check-cron         # 检查定时任务是否都在 crontab
./deploy.sh --info               # 显示当前配置信息

# ---- 备份与迁移 ----
./deploy.sh --backup             # 立即备份
./deploy.sh --setup-cloud-backup # 配置备份到云盘（rclone）
./deploy.sh --export             # 导出整站迁移归档
./deploy.sh --import <归档>      # 在新机恢复迁移归档

# ---- 监控告警 ----
./deploy.sh --setup-monitor      # 配置监控告警（5 分钟巡检 + Telegram）

# ---- 域名 / 站点 ----
./deploy.sh --add-subdomain      # 添加子域名
./deploy.sh --del-subdomain api  # 删除子域名（可带名称）
./deploy.sh --add-proxy          # 添加反向代理到宿主机服务
./deploy.sh --disable-site [名]  # 临时禁用站点（配置保留）
./deploy.sh --enable-site [名]   # 重新启用被禁用的站点

# ---- 数据库 ----
./deploy.sh --add-site-db [名]   # 建站点库 + 独立用户 + 随机密码
./deploy.sh --list-db            # 列出业务库及占用大小
./deploy.sh --backup-db [名]     # 备份单个业务库
./deploy.sh --restore-db [名] [文件]  # 从 .sql/.sql.gz 恢复单库
./deploy.sh --reset-mysql-password    # 重置 root 密码（不影响数据）

# ---- 镜像 / 配置维护（不动数据） ----
./deploy.sh --rebuild-nginx      # 重建 Nginx 镜像（可切换类型）
./deploy.sh --rebuild-php        # 重建 PHP 镜像（可选版本）
./deploy.sh --rebuild-mysql      # 重建数据库（可选版本）
./deploy.sh --update-images      # 更新所有服务到最新基础镜像并重建
./deploy.sh --set-rate-limit     # 调整请求限流（速率/突发/并发）
./deploy.sh --reconfig           # 从 .env 重新生成配置并重建
./deploy.sh --cleanup            # 清理未使用的 Docker 资源

# ---- 安全防护 ----
./deploy.sh --setup-waf          # 为现有部署启用 WAF + fail2ban + 解封面板
./deploy.sh --reset-f2b-password # 重置解封面板登录密码（用户名固定 admin）
./deploy.sh --update-f2b-panel   # 升级面板页面与 fail2ban 规则（保留密码与封禁）
./deploy.sh --f2b-status         # 查看被封禁的 IP
./deploy.sh --f2b-unban <IP>     # 解封指定 IP
./deploy.sh --f2b-ban <IP>       # 手动封禁指定 IP（白名单内会二次确认）

# ---- Redis ----
./deploy.sh --redis-cli          # 进入 Redis 交互终端
./deploy.sh --redis-cli info     # Redis 内存 / 键数量统计
./deploy.sh --redis-cli flush    # 清空 Redis（需确认）

# ---- 其他 ----
./deploy.sh --upgrade            # 升级脚本自身
./deploy.sh --uninstall          # 卸载并清理所有数据
./deploy.sh --help               # 完整帮助
./deploy.sh --version            # 版本号
```

---

## 📖 命令详解

### 安装与证书

**`./deploy.sh`（无参数）** — 进入主菜单。首次运行选 `1` 完整安装。已部署时再选 `1` 会警告并要求输入 `yes` 确认（避免覆盖数据库密码和站点）。

**`--cert`** — 单独申请 / 重新申请 SSL 证书。初装失败或换证书类型时用。单域名走 HTTP-01（webroot），通配符走 DNS 验证。

**`--renew`** — 手动续期证书。Cloudflare 通配符和单域名证书用 `certbot/dns-cloudflare` 镜像非交互续期；阿里云 / DNSPod 的手动 DNS 通配符证书会进入**交互式续期**（按提示添加 TXT 记录）。日常续期由 cron 自动完成，一般无需手动跑。

### 服务管理

| 命令 | 说明 |
|------|------|
| `--status` | `docker compose ps`，看各容器状态 |
| `--restart` | 重启所有容器（`docker compose restart`） |
| `--stop` | `docker compose down`，停止并移除容器。**数据卷保留**，`--restart` 或任意命令会重新拉起 |
| `--logs [服务]` | 跟踪日志，默认全部末 50 行；带服务名（`nginx`/`php`/`mysql`/`redis`）看单个末 100 行。`Ctrl-C` 退出 |
| `--health` | 检查容器运行状态、端口 80/443 监听、SSL 证书剩余天数、磁盘使用率 |
| `--check-cron` | 检查本项目的定时任务（备份/续期/轮转/监控/GeoIP/桥接）是否都在 crontab；盘上有脚本却无 cron 时标红并给补回方法 |
| `--info` | 显示域名、PHP 版本、数据库名、phpMyAdmin 地址、凭据文件位置 |

### 备份与迁移

**`--backup`** — 立即执行一次备份（数据库 `--all-databases` + 网站文件），输出到 `backups/`，按 `BACKUP_RETENTION_DAYS`（默认 3 天）滚动保留。配了云备份则成功后推送云盘。

**`--setup-cloud-backup`** — 配置 rclone 云备份向导，详见[备份到云盘](#-备份到云盘rclone-via-docker)。

**`--export`** — 打包整站迁移归档到 `backups/lnmp-export_<时间戳>.tar.gz`，含业务库（跳过 mysql 系统库）、网站文件、证书、站点配置、`.env`、`.credentials`。详见[整站迁移](#-整站迁移详解)。

**`--import <归档>`** — 在新机恢复迁移归档。本机**未装 LNMP 时自动从归档裸机重建整个环境**（无需先手动安装）；已装则恢复到现有环境、不覆盖 root 密码。详见[整站迁移](#-整站迁移详解)。

### 监控告警

**`--setup-monitor`** — 配置监控告警。复用云备份的 Telegram 配置（没有则引导填写），可自定义四个阈值，装一条每 5 分钟的 cron。详见[监控告警详解](#-监控告警详解)。

### 域名与站点

**`--add-subdomain`** — 交互添加子域名：建站点目录、生成带 WAF/HTTP3 的 nginx 配置、校验并重载。

**`--del-subdomain [名称]`** — 删除子域名。移除其 nginx 配置、站点文件**归档**到 `deleted-sites/`（不硬删，可找回）。DNS 记录需自行在域名商删除。

**`--add-proxy`** — 添加反向代理：把某子域名的请求转发到宿主机上跑的服务（容器通过 `host.docker.internal` 访问宿主机）。生成的配置含完整 WAF 守卫（限流 / bad bot / fail2ban 封禁均生效）。

**`--disable-site [名称]` / `--enable-site [名称]`** — 临时禁用 / 启用站点。禁用把站点 `.conf` 改名为 `.conf.disabled`（nginx 只 include `*.conf`），**配置原样保留、可逆、不删任何文件**。nginx 校验失败会自动回滚。适合站点临时下线维护。不带名称则交互选择。

### 数据库管理

**`--add-site-db [名称]`** — 为一个网站建专属数据库：建库（utf8mb4）+ 建独立用户 `<库名>_user` + 随机 20 位密码 + 只授权该库 + 账号追加写入 `.credentials`。打印应用连接信息（主机 `mysql`、端口 `3306`）。库名只允许字母数字下划线。

**`--list-db`** — 列出业务数据库及占用大小（MB），自动跳过 `mysql`/`sys`/`information_schema`/`performance_schema` 系统库。

**`--backup-db [名称]`** — 备份单个业务库到 `backups/sitedb_<名>_<时间戳>.sql`（`--single-transaction` 不锁表）。

**`--restore-db [名称] [文件]`** — 从 `.sql` 或 `.sql.gz` 恢复单库。覆盖性操作，执行前确认；目标库不存在会自动建。

**`--reset-mysql-password`** — 重置 MySQL/MariaDB root 密码（skip-grant-tables 模式，**不影响数据**）。会先检测当前记录的密码是否其实可用（可能只是应用端配错），同步新密码到 `.env` 和 `.credentials`。

### 镜像与配置维护

> 以下命令都**不动数据卷**（数据库数据、证书、网站文件安全）。

**`--rebuild-nginx`** — 重建 Nginx 镜像，可切换类型（official ↔ standard；不支持与 linuxserver 互切，目录结构不同）。

**`--rebuild-php` / `--rebuild-mysql`** — 重建 PHP / 数据库，可选择新版本。PHP 可选普通构建或无缓存完全重建；MySQL 升版本安全、降版本或 MariaDB↔MySQL 互切会提示数据兼容性。

**`--update-images`** — 把所有服务拉到最新基础镜像并重建（安全补丁用）。自建镜像（PHP、official nginx）用 `build --pull` 拉新基础层后重建，直拉镜像（mysql/redis/certbot/phpmyadmin/非官方 nginx）用 `compose pull`，最后清理悬空旧镜像。

**`--set-rate-limit`** — 调整 nginx 请求限流：平均速率（r/s）、突发（burst）、单 IP 并发。写入 `.env`（`RATE_LIMIT_RPS`/`BURST`/`CONN`）后重生成配置并重载，校验失败自动回滚。

**`--reconfig`** — 从现有 `.env` 重新生成所有配置并重建容器。应用时区 / 内存档位 / 证书续期 / 备份 / HTTP3 等逻辑到已有部署。改配置前整体备份 nginx 配置，`nginx -t` 不通过时自动还原。**保留数据库数据 / 证书 / 站点配置 / 网站文件**。

**`--cleanup`** — 清理未使用的 Docker 镜像和构建缓存（`docker image prune` + `builder prune`），显示清理后磁盘占用。

### 安全防护（WAF + fail2ban）

LNMP 的安全防护分两层：

1. **WAF（纯 nginx，始终启用）** — 恶意 UA / 扫描路径直接 `444` 断连；请求限流 + 并发限制超限返回 `429`。规则在主 `nginx.conf` 的 `map` 和 `waf-guard.conf` 片段里，每个站点 server 块 include 一次。
2. **fail2ban（可选）** — 扫 nginx 访问日志，1 小时内 5 次 `429`/`444` 封禁该 IP 24 小时；另有 `sshd` jail 防 SSH 爆破。封禁同时写 **iptables（ipset + DOCKER-USER 链）** 和 **nginx 层 `f2b-banned.conf`**——后者保证走 Cloudflare 时也能按真实访客 IP 封禁（iptables 此时只看到 CF 节点 IP）。

**`--setup-waf`** — 为现有部署一键启用 WAF + fail2ban + 网页解封面板（幂等）。保留数据库 / 证书 / 站点文件。

**`--update-f2b-panel`** — 只升级面板页面、桥接脚本与 fail2ban 规则，**保留现有登录密码与封禁数据**（`--setup-waf` 会重新生成密码）。

**`--reset-f2b-password`** — 重置网页解封面板登录密码（用户名固定 `admin`），回车留空自动生成 20 位强密码，无需重启容器。

**`--f2b-status`** — 查看 `lnmp-nginx` 和 `sshd` 两个 jail 当前封禁的 IP。

**`--f2b-unban <IP>`** — 解封指定 IP（两个 jail 都尝试）。

**`--f2b-ban <IP>`** — 手动封禁指定 IP。若 IP 在白名单（Cloudflare 网段 / Docker 网桥 / 内网）内会**二次确认**，避免误封切断大量正常流量或自己的 SSH。

> 解封面板地址 `https://你的域名/f2b/`，账号密码见 `.credentials`。详见[安全模型](#-安全模型解封面板)。

### Redis 运维

**`--redis-cli`** — 进入 Redis 交互终端（密码自动带入）。
**`--redis-cli info`** — 显示内存用量、峰值、上限、淘汰策略、碎片率 + 各 DB 键数量。
**`--redis-cli flush`** — 清空所有数据（`FLUSHALL`，需输入 `yes` 确认）。
**`--redis-cli <任意命令>`** — 透传给 `redis-cli`，如 `--redis-cli KEYS '*'`、`--redis-cli DBSIZE`。

> 密码通过 `REDISCLI_AUTH` 环境变量传入，不出现在宿主机进程列表（`ps`）里。

### 卸载与升级

**`--upgrade`** — 检查并升级 `deploy.sh` 脚本自身到最新版（仅更新脚本，不动部署）。

**`--uninstall`** — 卸载并清理所有数据。会先校验目标确实是本脚本部署的目录（拒绝删系统目录 / 用户主目录），显示将删除的路径并要求确认；清理本项目的 cron 任务、fail2ban 配置与 ipset。**凭据和数据库备份会移到项目目录上一级保留**，云盘备份不动。

---

## 🗄️ 数据库操作速查

> root 密码见 `lnmp/.credentials`。MySQL 8.0 镜像请把 `mariadb` / `mariadb-dump` 换成 `mysql` / `mysqldump`。
>
> **推荐优先用封装命令**：建库用 `--add-site-db`、单库备份/恢复用 `--backup-db` / `--restore-db`，比手敲 SQL 更安全（自动建独立用户、跳过系统库、防注入）。下面是底层等价操作，供需要时参考。

```bash
cd lnmp

# 进入命令行
docker compose exec mysql mariadb -uroot -p

# 查看所有数据库
docker compose exec mysql mariadb -uroot -p -e "SHOW DATABASES;"

# 查看各库占用大小 (MB)
docker compose exec mysql mariadb -uroot -p -e \
  "SELECT table_schema '库', ROUND(SUM(data_length+index_length)/1024/1024,2) 'MB' FROM information_schema.tables GROUP BY table_schema;"

# 忘记 / 重置 root 密码 (不影响数据)
./deploy.sh --reset-mysql-password
```

### 创建独立数据库 + 独立用户（每个网站一个）

```bash
# 推荐: 一条命令搞定建库 + 独立用户 + 随机密码 + 写入 .credentials
./deploy.sh --add-site-db myblog

# 或手动:
docker compose exec mysql mariadb -uroot -p -e \
  "CREATE DATABASE IF NOT EXISTS dbname CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
docker compose exec mysql mariadb -uroot -p -e \
  "CREATE USER IF NOT EXISTS 'user'@'%' IDENTIFIED BY 'password'; GRANT ALL ON dbname.* TO 'user'@'%'; FLUSH PRIVILEGES;"
```

网站程序里的数据库连接填写：主机 `mysql`（容器名，不是 127.0.0.1），端口 `3306`，库名、用户名、密码填上面创建的。

### 导入 / 导出单个数据库

```bash
# 推荐: 封装命令 (自动跳过系统库、--single-transaction 不锁表)
./deploy.sh --backup-db dbname               # 导出到 backups/sitedb_dbname_时间戳.sql
./deploy.sh --restore-db dbname 文件.sql     # 从 .sql 或 .sql.gz 恢复

# 或手动 (带 -T，否则重定向的 SQL 文件进不了容器):
docker compose exec -T mysql sh -c 'exec mariadb-dump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --routines --events dbname' > dbname.sql
docker compose exec -T mysql sh -c 'exec mariadb -uroot -p"$MYSQL_ROOT_PASSWORD" dbname' < dbname.sql
gunzip < dbname.sql.gz | docker compose exec -T mysql sh -c 'exec mariadb -uroot -p"$MYSQL_ROOT_PASSWORD" dbname'
```

### 迁移到新环境

整站迁移推荐直接用 **`--export` / `--import`**（见[整站迁移详解](#-整站迁移详解)），它自动处理"只导业务库、重建用户、不覆盖 root 密码"这些坑。

---

## ☁️ 备份到云盘（rclone via Docker）

本地备份存在 `backups/`，服务器整体丢失时也会一起没。可选把每日备份额外推送到云盘（OneDrive / Google Drive / S3 等任何 [rclone 支持的存储](https://rclone.org/overview/)）。

推送通过**一次性 Docker 容器**跑 rclone 完成——复用你已有的 `rclone.conf`，无需在宿主机单独装 rclone，也不碰你现有的 rclone 容器。

```bash
# 前提: 已有一个配好 remote 的 rclone.conf。若还没有，临时跑官方镜像配一个:
#   docker run --rm -it -v /你的/rclone-config:/config rclone/rclone --config /config/rclone.conf config

sudo ./deploy.sh --setup-cloud-backup     # 或主菜单选「3) 配置云端备份」
# 向导会问:
#   - rclone 镜像 (回车用官方 rclone/rclone，或填你自己的镜像)
#   - rclone 配置目录 (宿主机上含 rclone.conf 的目录，手动输入绝对路径)
#   - 备份目标 (格式 remote名:路径，例如 myremote:lnmp-backup)
#   - 云端保留天数 (N 天 / 0 只留最新)
#   - Telegram Bot Token + Chat ID (选填；填了每次备份推送结果)
# 向导会用该镜像读配置、列出可用 remote、做连通性测试，通过后保存并可立即试跑一次。
```

配置完成后，每天凌晨 2 点的自动备份**成功后**会推送到云盘。要点：

- **用 `rclone copy`（Docker 一次性容器）**：先在本地生成完整备份，成功后起一个 `docker run --rm` 的 rclone 容器 copy 上去。`rclone copy` 阻塞到上传完成并校验，真正确认到了云端。
- **先传新再删旧**：先上传带时间戳的新备份，确认成功后才清理云端旧备份。任意时刻云端至少有一份完整备份；某次备份损坏或网络中断都不会覆盖掉上一份好备份。
- **云端保留天数独立可调**：`.rclone-backup.env` 的 `CLOUD_RETENTION_DAYS` 控制，**与本地 `BACKUP_RETENTION_DAYS` 独立**。向导设 `N`=保留最近 N 天、`0`=只留最新；手动编辑取 `N`/`0`/`-1`；**留空或缺失按 `-1`（不删）处理，绝不误删异地备份**。
- **Telegram 推送结果（可选）**：配 `TG_BOT_TOKEN` + `TG_CHAT_ID`（两者都填才启用）后，每次备份把云端上传结果推送到 Telegram。token 通过 `curl -K -` 从标准输入传入，不出现在 `ps` 里。先找 `@BotFather` 建 bot 拿 token、`@userinfobot` 拿 chat id。国内服务器直连 Telegram 被墙时可设 `TG_API_BASE` 为反代镜像站。
- **配置独立、不进 `.env`**：所有参数写在 `.rclone-backup.env`（600，可手动编辑），`--reconfig` 只刷新备份脚本逻辑、不冲掉你这份配置。删除该文件即关闭云盘推送。
- **卸载不删云端**：`--uninstall` 不会动你的云盘备份。

---

## 🔔 监控告警详解

`--setup-monitor` 配置一个每 5 分钟运行的巡检脚本（`monitor.sh`），**仅在状态发生变化时**通过 Telegram 推送告警，避免刷屏。复用云备份的同一份 Telegram 配置（`.rclone-backup.env` 的 `TG_BOT_TOKEN`/`TG_CHAT_ID`/`TG_API_BASE`），没配过会引导你填。

**监控项与默认阈值**（向导可调，存在 `.rclone-backup.env`）：

| 监控项 | 判定 | 变量 | 默认 | 类型 |
|--------|------|------|------|------|
| 容器 | nginx/php/mysql/redis 停止或 unhealthy | — | — | 状态型 |
| 证书 | 剩余天数 ≤ N | `MONITOR_CERT_DAYS` | 14 | 状态型 |
| 磁盘 | 使用率 ≥ N% | `MONITOR_DISK_PCT` | 85 | 状态型 |
| 内存 | 使用率 ≥ N% | `MONITOR_MEM_PCT` | 90 | 状态型 |
| fail2ban | 封禁量较上轮暴增 ≥ N | `MONITOR_F2B_SPIKE` | 50 | 事件型 |
| 定时任务 | 盘上有脚本却不在 crontab | — | — | 状态型 |

- **状态型**：故障时推一次 `❌/⚠️`，恢复时推一次 `✅`，持续同一状态期间静默。
- **事件型**（fail2ban 封禁暴增）：只在跨过阈值时推一次，提示可能正遭扫描/攻击。
- 多项同时变化会**合并成一条** Telegram 消息。
- 容器"启动中"（health=starting）不误报，沿用上轮状态。
- 配置时可选发一条测试消息验证通道（也可随时 `bash lnmp/monitor.sh --test`）。

### 自动修复（自愈）

检测到异常时自动修复，形成"检测→修复→通知"闭环。**默认开启**，带护栏。

| 自愈项 | 动作 | 护栏 |
|--------|------|------|
| 容器宕机/unhealthy | `docker compose up -d <服务>` 重启 | 连续失败达上限后停手 |
| 证书快到期 | 跑一次 `renew-cert.sh` 续期 | 手动 DNS 证书（阿里云/DNSPod）跳过，只告警 |

| 变量 | 默认 | 说明 |
|------|------|------|
| `MONITOR_AUTOHEAL` | 1（开） | 设 `0` 关闭自愈，退回纯告警 |
| `MONITOR_AUTOHEAL_MAX` | 3 | 单项连续自愈失败达 N 次后**停手**，只告警"需人工"，不再反复重启（防崩溃循环刷屏） |

- 通知：开始修复推 `🔧 正在…`，成功推 `✅ 已自愈`，达上限放弃推 `🚨 自愈失败 N 次，需人工`。
- 恢复正常后重试计数自动清零。
- 磁盘、内存、fail2ban、cron 缺失**不自动修复**（只告警）——磁盘/内存自动处置风险高，fail2ban 暴增本就是攻击信号不该"修复"。

> 这把上一版"泛域名证书无法自动续期只写日志"的提醒补成了**主动告警 + 自动续期**：非手动 DNS 的证书快到期会直接自动续、推 Telegram，不用去翻日志或手动跑命令。

---

## 📦 整站迁移详解

把一整套部署从旧机搬到新机，`--export` 打包、`--import` 恢复。新机**无需手动安装**——
`--import` 检测到本机还没装时，会从归档全自动重建整个环境。

```bash
# 旧机: 导出
sudo ./deploy.sh --export
#   生成 backups/lnmp-export_<时间戳>.tar.gz
#   含: 业务库 dump + 网站文件 + 证书 + 站点配置 + .env + .credentials
#   刻意不含 mysql 系统库 (账号表)

# 新机 (干净机器，装不装过 LNMP 都行): 把归档拷过来，一条命令搞定
sudo ./deploy.sh --import /path/to/lnmp-export_时间戳.tar.gz
```

**`--import` 会自动判断两种场景**：

- **本机还没装 LNMP → 裸机全自动重建**：从归档的 `env.bak` 恢复全部配置（域名/Nginx 类型/
  PHP·DB 版本/各密码/子域名/限流），自动装 Docker → 生成配置 → 构建镜像 → 起栈 →
  恢复网站/证书/站点配置 → 导入业务库 → 重建站点用户 → 装定时任务。**全程无需手动**。
  证书直接用归档里的（同域名搬机仍有效），不重新申请。
- **本机已装 LNMP → 恢复到现有环境**：恢复网站/证书/站点配置 + 导入业务库 + 重建站点用户，
  **不改本机 root 密码**。

**裸机重建自动恢复的东西**：核心栈（Nginx/PHP/MySQL/Redis）、业务库、网站文件、证书、
站点配置、WAF（纯 nginx 部分）、每日本地备份 + 证书续期 + 日志轮转 cron。
**若旧机配过云备份/监控**（归档含 `.rclone-backup.env`），这两项也会**随迁移自动接上**——
云备份配置恢复后每日备份自动推云盘，监控告警/自愈装回 cron。**唯独 fail2ban + 解封面板不自动装**
（改 iptables/起桥接较重，留给你显式决定）。

**裸机重建完成后还需你做**（脚本结尾会提示）：
1. 把域名 **DNS 指向新机 IP**（否则证书虽有效，但访客解析不过来）；
2. 放行防火墙/安全组 **TCP 80/443 + UDP 443**（HTTP/3）；
3. 如需 fail2ban + 解封面板：`--setup-waf`（这项不随迁移自动装）。

**为什么不整库导入**：自动备份的全库 dump 含 `mysql` 系统库（账号权限表），整库导入会**覆盖 root 密码**，
导致与 `.credentials` 不一致、登录失败。`--export` 只导业务库，站点用户在导入时按凭据重建，
root 密码始终用新机自己的。

> 裸机重建会装 Docker、构建镜像、起整个栈，比纯恢复重；official Nginx 要现场编译 GeoIP2，首次几分钟。
> 开始前脚本会告知并要求确认。

---

## 🛡️ 安全模型（解封面板）

网页解封面板遵循权限隔离设计：

- PHP 面板**从不**直接调用 `fail2ban-client`，只向 `/var/f2b` 下的队列文件写入请求；
- 真正的封禁 / 解封操作由一个以 root 运行的桥接脚本每分钟执行；
- 面板入口受 Basic Auth 保护。

这样即使 PHP 侧被攻破，攻击者也拿不到 root 执行能力。

面板功能：封禁列表（含国家/地区、来源 网站/SSH、分页、点击复制 IP）、Top 攻击源图表、按 IP/网段搜索、解封/封禁/加白操作。国家信息用本地 GeoIP 库离线查询（[DB-IP IP to Country Lite](https://db-ip.com/db/download/ip-to-country-lite)，CC BY 4.0），**不把 IP 发给任何外部服务**，库文件每月自动更新。

---

## 🤖 默认封禁的爬虫 / UA

主 `nginx.conf` 的 `http{}` 里用 `map $http_user_agent $bad_bot` 维护一份黑名单，命中的请求在 `waf-guard.conf` 里直接返回 `444`（断连、不回包、省带宽）。匹配大小写不敏感。

**国外 SEO / AI 采集类**
`SemrushBot` `AhrefsBot` `MJ12bot` `DotBot` `PetalBot` `Bytespider` `GPTBot` `ClaudeBot` `CCBot` `DataForSeoBot` `BLEXBot` `serpstatbot` `ZoominfoBot`

**中国采集 / SEO / 已停运搜索类**
`YisouSpider`（神马搜索，注意见下）`EasouSpider` `EasouBot` `JikeSpider` `EtaoSpider` `YoudaoBot` `YYSpider` `MauiBot` `LinkpadBot` `Ezooms`

**扫描器**
`masscan` `nmap` `nikto` `sqlmap` `zgrab`

> `curl`、`wget`、`python-requests`、`Go-http-client` 等通用 HTTP 客户端**不封**：监控、接口调用、运维脚本都会用到，封禁会误伤。**空 User-Agent 也不再封**（uptime 监控 / webhook 常不带 UA，封了会误伤并被 fail2ban 连带封 IP）。

> **保留收录**：百度 `Baiduspider`、搜狗 `Sogou`、360 `360Spider` 等正规搜索引擎**未封**。
>
> **神马 `YisouSpider` 例外**：它本质是搜索引擎，封禁后神马搜索不会收录本站。按部署者要求显式加入；如需放开收录，从黑名单移除即可。

**增删方法**：编辑 `deploy.sh` 中 `map $http_user_agent $bad_bot` 的正则（official 与 linuxserver 共用 `_nginx_http_common_body` 一处），用 `|` 分隔追加，然后 `./deploy.sh --reconfig` 重新生成并重载。

验证：

```bash
curl -A "EasouSpider" -I https://你的域名/   # 被封：连接直接关闭
curl -A "Baiduspider" -I https://你的域名/   # 未封：正常 200
```

---

## ⏰ 定时任务一览

安装时按需写入宿主机 crontab，`--check-cron` 可随时核查是否完整：

| 脚本 | 频率 | 作用 |
|------|------|------|
| `backup_task.sh` | 每天 02:00 | 数据库 + 网站备份，可选推云盘 |
| `renew-cert.sh` | 每天 03:00 | 证书续期检查 |
| `log_rotate.sh` | 每 5 分钟 | nginx 日志超 10M 轮转 |
| `monitor.sh` | 每 5 分钟 | 巡检告警（装了 `--setup-monitor` 才有） |
| `geoip_update.sh` | 每月 3 号 04:00 | 更新本地 GeoIP 库（装了 fail2ban 面板才有） |
| `f2b_bridge.sh` | 每分钟 | fail2ban 封禁名单同步到 nginx 层（装了 fail2ban 才有） |

---

## ❓ 常见问题

**Q: HTTP/3 好像没生效？**
A: 放行宿主机防火墙 / 云安全组的 **UDP 443**。套 Cloudflare 橙云的域名，源站 HTTP/3 对经 CF 的访客无感（CF 回源不走 H3）。

**Q: 网站套了 Cloudflare，fail2ban 还能封到真实访客吗？**
A: 能。真实 IP 还原始终开启（只信任 CF 官方网段发来的 `CF-Connecting-IP`），且有 nginx 层 `f2b-banned.conf` 按真实 IP 返回 444——iptables 此时只看到 CF 节点 IP，这一层才真正生效。

**Q: 改了配置想生效，但不想动数据？**
A: 用 `--reconfig`，它重生成所有配置并重建容器，保留数据库数据 / 证书 / 站点文件。

**Q: 怎么查看凭据（数据库密码、面板密码）？**
A: `cat lnmp/.credentials`（600 权限，只有 root 可读）。

**Q: `--stop` 会删数据吗？**
A: 不会。`--stop` 只停止并移除容器，数据卷（`volumes/`、`certbot/`）都在，任意命令会重新拉起。真正删数据的只有 `--uninstall`。

**Q: 想临时下线一个站点维护？**
A: `--disable-site <名称>`（配置保留），维护完 `--enable-site <名称>`。

---

## 📝 更新日志

### v2.13.1

**新增**
- **监控告警** `--setup-monitor`：每 5 分钟巡检容器 / 证书 / 磁盘 / 内存 / fail2ban 封禁量 / 定时任务，**仅在状态变化时** Telegram 推送（故障推一次、恢复推一次）。复用云备份的 Telegram 配置，阈值可调。把"泛域名证书无法自动续期"的提醒从日志升级为主动告警。
- **站点级数据库管理**：`--add-site-db`（建库 + 独立用户 + 随机密码 + 写凭据）、`--list-db`（列业务库及大小）、`--backup-db` / `--restore-db`（单库备份恢复）。库名白名单校验防注入，自动跳过系统库。
- **整站迁移** `--export` / `--import`：打包业务库（跳过 mysql 系统库）+ 网站文件 + 证书 + 站点配置 + 配置。新机 `--import` **检测到未安装时自动裸机重建整个环境**（从归档 env.bak 恢复配置→装 Docker→起栈→恢复数据，无需手动安装）；已装则恢复到现有环境、不覆盖 root 密码；按凭据自动重建站点库用户。
- **基础镜像更新** `--update-images`：拉所有服务最新基础镜像并重建（自建镜像 `build --pull`，直拉镜像 `compose pull`），清理悬空镜像，不动数据。
- **站点开关** `--disable-site` / `--enable-site`：临时禁用 / 启用站点（`.conf` ↔ `.conf.disabled`），配置保留、可逆、nginx 校验失败自动回滚。
- **请求限流可配置** `--set-rate-limit`：调整速率 / 突发 / 并发（`.env` 的 `RATE_LIMIT_RPS`/`BURST`/`CONN`），重生成配置并重载，失败回滚。
- **Redis 运维** `--redis-cli`：交互终端 / 内存统计 / 清空 / 任意命令透传，密码经 `REDISCLI_AUTH` 不进 `ps`。
- **定时任务自检** `--check-cron`：核查备份/续期/轮转/监控/GeoIP/桥接是否都在 crontab；也并入监控巡检，缺失时告警。
- **监控自愈**：监控检测到容器宕机/unhealthy 时自动 `up -d` 重启、证书快到期时自动续期（手动 DNS 证书除外），默认开启（`MONITOR_AUTOHEAL=0` 关闭）。带重试上限（`MONITOR_AUTOHEAL_MAX`，默认 3），连续失败后停手只告警，防崩溃循环无限重启。开始/成功/放弃都推 Telegram。

**修复 / 加固**
- Redis 健康检查带上密码（`--requirepass` 下原 `redis-cli ping` 认证失败，可能导致 php 永不启动）。
- 阿里云 / DNSPod 手动 DNS 通配符证书无法自动续期：改为到期前提醒 + `--renew` 走交互式续期（不再配一个注定每晚失败的 cron）。
- 空 User-Agent 不再当爬虫封禁（误伤 uptime 监控 / webhook）。
- `--add-proxy` 反向代理块补上 WAF 守卫 include（限流 / bad bot / fail2ban 封禁对代理子域名生效）。
- 手动输入 MySQL root 密码改为静默输入（`read -rs`），不再回显到终端。
- `--f2b-ban` 封禁白名单内 IP（CF 网段 / Docker 网桥 / 内网）时二次确认。
- 重构：nginx `http{}` 共享配置、PHP/MariaDB 版本菜单抽取为单一真相，消除重复。

### v2.12.0 （2026-11-10）

**新增**
- **备份到云盘（rclone via Docker）** `--setup-cloud-backup`：把每日备份推送到任意 rclone 支持的云存储。一次性 Docker 容器跑 `rclone copy`，先传新再删旧，云端保留天数独立于本地。
- **Telegram 推送备份结果**（可选）：`TG_BOT_TOKEN` + `TG_CHAT_ID`，token 经 `curl -K -` 不进 `ps`。
- 无参数主菜单新增「3) 配置云端备份」入口。

### v2.11.0 （2026-11-09）

**新增**
- **默认启用 HTTP/3（QUIC）**：所有 HTTPS 站点 `listen 443 quic` + `Alt-Svc` 通告，三种 Nginx 方案都加 `443:443/udp`。`reuseport` 只给主域名，`--reconfig` 按 `server_name` 识别主域名迁移已有站点。需放行 UDP 443；套 CF 的域名源站 H3 对 CF 访客无感。

### v2.10.0 （2026-10-29）

**新增**
- 无参数运行改为**交互式主菜单**（安装 LNMP / 安装 fail2ban / 配置云端备份）。
- `--reset-f2b-password`、安装完成界面列出访问地址、爬虫黑名单扩充。
- **解封面板增强**：国家/地区列、来源列、分页、搜索、Top 攻击源图表，本地 GeoIP 离线查询。
- **套 Cloudflare 也能正确封禁**：真实 IP 还原始终开启 + nginx 层封禁；CF 回源网段加入白名单。
- **iptables 封禁改用 ipset**；**SSH 爆破封禁**（`sshd` jail）。

（更早版本及完整修复列表见 git 历史）

---

## 📄 License

按仓库 LICENSE 文件约定。
