# 快速开始

[← 返回首页](README.md)

FYMS 需要三样东西：**FYMS 本体**、**PostgreSQL 16+**、**Redis 7+**。最简单的方式是 Docker Compose 一键拉起全部。

---

## 方式一：Docker Compose（推荐）

新建 `docker-compose.yml`，填入下方内容后启动：

```bash
docker-compose up -d   # 启动（包含 PostgreSQL + Redis）
# 访问 http://localhost:8961
```

`docker-compose.yml`：

```yaml
services:
  fyms:
    image: eianz/fyms:latest
    ports:
      - "8961:8961"          # 左边端口可改，如 "9000:8961"
    volumes:
      - ./data:/app/data     # 应用数据（缓存、元数据、日志、备份）
      - /mnt:/mnt:ro         # 媒体文件目录，按实际路径修改，建议只读
    environment:
      - DB_HOST=db           # 用内置 db 容器填 db；用外部库填 IP
      - REDIS_HOST=redis
      - REDIS_PASSWORD=fyms_redis_secret   # 建议修改

  db:
    image: postgres:16-alpine

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass fyms_redis_secret
```

> 提示
> - 新版镜像不再固定以 `uid=1000` 运行，宿主机 `./data` 一般不需要 `chmod 777`，保持 `755`/`775` 即可。
> - 媒体目录建议挂成只读（`:ro`），FYMS 默认只读取不写入（除非在后台开启「写入媒体目录」的元数据保存模式）。

---

## 方式二：裸机部署

从发布渠道获取对应平台的二进制压缩包，自行准备 PostgreSQL 与 Redis：

```bash
export PORT=8961
export DB_HOST=localhost DB_PORT=5432 DB_NAME=media_server
export DB_USER=postgres DB_PASSWORD=postgres
export REDIS_HOST=127.0.0.1 REDIS_PORT=6379

./fyms
```

首次启动会自动完成数据库初始化，无需手工建表。

---

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `PORT` | `8961` | HTTP 监听端口 |
| `SERVER_NAME` | `FYMS` | 服务器名称（客户端显示） |
| `DB_HOST` | `localhost` | PostgreSQL 地址 |
| `DB_PORT` | `5432` | PostgreSQL 端口 |
| `DB_NAME` | `media_server` | 数据库名 |
| `DB_USER` | `postgres` | 数据库用户 |
| `DB_PASSWORD` | `postgres` | 数据库密码 |
| `DB_POOL_MAX` | `400` | 数据库连接池上限 |
| `REDIS_HOST` | `127.0.0.1` | Redis 地址 |
| `REDIS_PORT` | `6379` | Redis 端口 |
| `REDIS_PASSWORD` | （空） | Redis 密码（可选） |
| `FYMS_UPDATE_IMAGE_REPO` | `eianz/fyms` | 应用内更新使用的镜像仓库 |
| `FYMS_UPDATE_GITHUB_REPO` | （空） | 可选，配置后后台显示对应 GitHub Releases 链接 |
| `FYMS_UPDATE_DOCKER_SOCKET` | `/var/run/docker.sock` | 应用内更新访问 Docker Engine 的 Socket |

---

## 数据目录结构

挂载到容器的 `/app/data`（或裸机的 `data/`）：

```
data/
├── cache/      # 缩放后的图片缓存
├── metadata/   # 下载的元数据图片
├── logs/       # 运行日志（保留 7 天）
└── backups/    # 数据库备份
```

---

## 客户端连接

| 客户端 | 服务器地址 |
|--------|-----------|
| Infuse | `http://IP:8961` |
| Emby 客户端 | `http://IP:8961` |
| Emby Gateway | upstream 指向 `http://IP:8961` |

更多见 [客户端连接](Clients.md)。

---

## 下一步

- 进入后台 `管理 → 媒体库` 添加媒体库并扫描
- 配置 `管理 → 元数据` 的 TMDB 刮削与代理
- 云盘直链场景在后台 `管理 → 网关` 配置（见 [功能说明](Features.md)）
