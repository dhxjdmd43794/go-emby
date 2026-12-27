# Go-Emby 官方扩展插件仓库

本目录收录可供 Go-Emby「插件中心」通过 **远程下载** 或 **本地上传** 一键安装的标准 `.zip` 扩展插件包。

## 插件列表

| 插件名称 | 插件 ID | 版本 | 说明 | 下载直链 |
| :--- | :--- | :--- | :--- | :--- |
| 115 网盘共享资源 | `share_115` | `2.1.0` | 共享广场按需浏览、加入好友共享媒体库、五大排行榜、零 Cookie 秒传互播 | [go-emby-plugin-share115.zip](https://raw.githubusercontent.com/dhxjdmd43794/go-emby/main/plugins/share115/go-emby-plugin-share115.zip) |
| ffprobe 媒体提取 | `ffprobe_probe` | `1.0.0` | 按需下载对应架构静态 ffprobe（`linux/arm64` / `linux/amd64`）并校验 SHA256，支持优先替换或兜底补全原生 Go 媒体提取（杜比视界 / HDR10+ / Atmos / DTS:X / 章节 / 字幕），卸载彻底删二进制，主镜像零占用 | [go-emby-plugin-ffprobe.zip](https://raw.githubusercontent.com/dhxjdmd43794/go-emby/main/plugins/ffprobe/go-emby-plugin-ffprobe.zip) |

## 安装方式

1. 打开 Go-Emby 管理后台 → **插件中心**；
2. 点击右上角 **远程下载**，粘贴以下任意地址并点击「检测 → 确认安装」：
   - **115 网盘共享资源**：
     - 插件包直链：`https://raw.githubusercontent.com/dhxjdmd43794/go-emby/main/plugins/share115/go-emby-plugin-share115.zip`
     - 远程清单：`https://raw.githubusercontent.com/dhxjdmd43794/go-emby/main/plugins/share115/manifest.json`
   - **ffprobe 媒体提取**：
     - 插件包直链：`https://raw.githubusercontent.com/dhxjdmd43794/go-emby/main/plugins/ffprobe/go-emby-plugin-ffprobe.zip`
     - 远程清单：`https://raw.githubusercontent.com/dhxjdmd43794/go-emby/main/plugins/ffprobe/manifest.json`
3. 或手动下载 `.zip` 文件后点击 **本地上传** 安装。

> 安全提示：本仓库插件包均已脱敏打包，不含任何个人 115 Cookie、密钥、私密配置或第三方站点地址。`ffprobe` 插件包仅含清单与前端扩展脚本，静态二进制在安装时由服务端按架构直连下载并校验 SHA256，卸载时自动彻底清除。
