# Go-Emby

**Go-Emby 是一个用 Go 编写的轻量级 Emby 兼容媒体服务器，主打免全库刮削和低内存占用。**

[项目网站 · 使用说明与部署教程](https://wiki.macacaaca.top/)

- **免全库刮削**：媒体库扫描入库后，开启并配置 TMDB，即可按需加载海报墙、演员、剧情简介和剧集缩略图。不用等全库刮削完成，也不用预先把所有元数据和图片下载到本地。
- **大库也省内存**：50 万集规模的媒体库，Go-Emby 服务内存占用可低于 **100 MB**。这里指 Go-Emby 服务本身，不含 PostgreSQL；实际占用随媒体库、配置和负载而变化。
- **兼容 Emby 客户端**：可用 Web 管理媒体库。播放时重定向到媒体源，由客户端直连，不进行视频转码。

本仓库源码以 **MIT 协议**开源，见 [LICENSE](LICENSE)。

支持 **Linux x64 / amd64** 和 **ARM64 / aarch64**。

## MIT 源码版功能

- Emby 兼容接口，可连接常用 Emby 客户端
- Web 媒体库、海报墙、影视详情与播放管理
- 媒体库全量扫描、增量刷新、重启后恢复已开始的扫描与目录管理
- NFO、本地海报及媒体元数据读取
- 媒体信息提取与管理
- 用户、播放权限与设备数量管理
- 文件管理
- 实时日志与后台管理
- Docker Compose 部署
- 多架构镜像：amd64 / arm64
- 播放使用重定向/直连媒体源，不进行视频转码

## 两种使用方式

| | 官方预构建镜像 | 从本仓库源码构建 |
| --- | --- | --- |
| 部署文件 | `compose.yaml` | `compose.source.yaml` |
| 构建来源 | 另行维护的源码，不由本仓库构建 | 本仓库源码 |
| 授权校验 | 有（目前为免费模式，`LICENSE_KEY` 可留空） | 无，不连接任何授权服务 |
| 开源协议 | 镜像不在 MIT 范围内 | MIT |

上方功能仅指本仓库构建的 MIT 源码版。官方预构建镜像独立维护，两者功能与版本不一定相同。源码版对接参见 [接口速查](docs/emby-api.md)，验证方式参见 [公开源码版验证](VALIDATION.md)。

## Docker Compose 部署（官方预构建镜像）

只需一个 `compose.yaml` 即可安装，无需编写 `.env`，没有必填项：

```bash
mkdir -p ~/go-emby && cd ~/go-emby
curl -fLO https://raw.githubusercontent.com/dhxjdmd43794/go-emby/main/compose.yaml
docker compose up -d
```

服务仅包含 `postgres` 和 `go-emby` 两个容器；`postgres` 不向宿主机发布端口。首次空库且未配置 `POSTGRES_PASSWORD` 时，数据库容器会自动生成随机密码并持久化到 `bootstrap` 卷，重建容器沿用原密码（不要删除 `bootstrap` 或 `postgres-data` 卷，不要执行 `docker compose down -v`）。Go-Emby 正常启动时会在镜像内自动完成空库 schema 准备，无需额外初始化容器。

访问 `http://服务器IP:8097`：

- 默认登录账号：`admin`
- 默认登录密码：`password`

首次登录后可直接使用，不强制改密；**在公网使用前，请务必在后台自行修改默认管理员密码**。

仅在需要自定义端口、数据库密码或授权码时填写 `.env`（可选）：

### 可选：下载 .env 示例

默认安装不需要 `.env`；仅在需要自定义以下参数时，下载示例并保存为与 `compose.yaml` 同目录的 `.env`，再取消需要的注释：

- 下载链接：[`https://raw.githubusercontent.com/dhxjdmd43794/go-emby/main/.env.example`](https://raw.githubusercontent.com/dhxjdmd43794/go-emby/main/.env.example)

```bash
curl -fLO https://raw.githubusercontent.com/dhxjdmd43794/go-emby/main/.env.example
cp .env.example .env
```

不要把含真实密码或授权码的 `.env` 上传或提交到 Git。

| 配置 | 说明 | 默认值 |
| --- | --- | --- |
| `HTTP_PORT` | Web 访问端口 | `8097` |
| `POSTGRES_PASSWORD` | 自定义数据库密码（留空则首次自动生成并保存在 `bootstrap` 卷；已有数据库不要改此项来尝试重置密码） | 空 |
| `LICENSE_KEY` | 付费模式填写授权码；免费模式留空即可 | 空 |

### 媒体目录挂载

媒体挂载默认为读写（`:rw`）：

- 普通目录挂载在 `/media` 下（例如 `./media:/media:rw` 或 `/你的剧集目录:/media/tv:rw`）无需额外配置。
- 使用 CloudDrive2 等挂载到 `/mnt/cd2` 时，请同时取消 `compose.yaml` 中 `MEDIA_ROOTS: "/media:/mnt/cd2"` 和 `/你的CD2挂载点:/mnt/cd2:rw` 的注释，并确保容器内路径与 STRM 文件中的路径一致。

### 老用户说明

老用户可继续使用原 Compose 文件，账号、密码、数据库和卷不会被迁移或重置。

## 从源码构建（MIT 开源版）

```bash
git clone https://github.com/dhxjdmd43794/go-emby.git && cd go-emby
printf 'POSTGRES_PASSWORD=%s\nADMIN_PASSWORD=%s\n' "$(openssl rand -hex 24)" "$(openssl rand -hex 24)" > .env
chmod 600 .env
docker compose -f compose.source.yaml up -d --build
```

访问 `http://服务器IP:8097`，用户名 `admin`，密码为 `.env` 中的 `ADMIN_PASSWORD`（仅首次初始化时生效）。该部署使用独立的项目名和数据卷，不会与官方镜像的部署互相覆盖。

## 配置说明

进阶用户可选用 `.env` 自定义配置；不使用 `.env` 也可以正常安装官方预构建镜像。完整环境变量说明：

[ENV_GUIDE.md](ENV_GUIDE.md)

## 开源与授权

本仓库源码使用 MIT 协议，可自由使用、修改和分发，见 [LICENSE](LICENSE)。从源码构建的版本不包含授权校验，也不会连接任何授权服务。

官方预构建镜像（`ghcr.io/dhxjdmd43794/go-emby`、`docker.io/macaemby/go-emby`）由另行维护的源码构建，不是由本仓库构建，不在 MIT 范围内。该镜像仍带授权校验，目前为免费模式，`LICENSE_KEY` 可留空；默认授权服务地址为 `https://tl.macacaaca.top`，主机机器标识用于设备绑定，迁移服务器后可能需要重新授权。相关配置见 [ENV_GUIDE.md](ENV_GUIDE.md)。

## 交流群

TG 反馈交流群：

https://t.me/+mocElSRiXPM3NWQ1

## 赞助

项目目前为爱发电维护。赞助可以帮助加快更新和维护速度。

支付宝口令红包等赞助方式可通过 TG 私聊联系：

https://t.me/macaembychannel?direct
