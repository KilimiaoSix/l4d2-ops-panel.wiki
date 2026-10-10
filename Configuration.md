# 配置指南

[首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home) · [安装指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation) · [使用指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Usage) · [故障排查](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting) · [维护与升级](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance)

面板装好后，优先在网页中修改设置。只有接入已有服务器、配置反向代理等情况，才需要直接编辑 `panel.json`。

本文按仓库当前功能编写。正式发布包的功能以对应 Release 说明为准；页面、可编辑项和插件管理方式可能随版本变化，不代表 v2.1.0 安装后一定包含仓库后续新增的全部功能。

## 先分清三种设置

| 要修改什么 | 到哪里修改 | 生效方式 |
|---|---|---|
| 面板名称、连接地址、RCON、监听端口 | 网页「面板设置」或 `panel.json` | 页面会标明立即生效或重启面板 |
| 服务器名称、进服密码、地区、合作人数 | 网页「游戏设置 → 基础设置」 | 保存与游戏当前生效分开显示；人数需完整重启游戏 |
| 插件参数 | 网页「插件 → 配置 / 管理」 | 可选择保存、临时应用或保存并应用 |

**重启面板**是重启网页管理程序；**重启游戏**会断开玩家并重新加载游戏。人数调整要重启的是游戏。

## 网页「面板设置」

使用 owner 账号打开「面板设置」。

以下四项保存后立即生效：

- **面板名称**：网页显示的标题。
- **朋友连接地址**：游戏服务器的公网域名或 IP，可带游戏端口，例如 `play.example.com:27015`。不填写 `http://`、`https://` 或网页路径。
- **上传上限**：地图 VPK / ZIP 的上传大小限制，单位 MB。
- **Steam API Key**：用于显示「搜索创意工坊」。留空仍可按工坊 ID / 链接安装。

其他可编辑项在「高级设置」中。修改后点击「检查并重启」，核对恢复后的网页地址，再点击「确认保存并重启」。当前版本通过 `l4d2panel` systemd 服务运行时才能在网页执行这类重启；直接从命令行启动的面板需要由管理员处理重启。

密码和 API Key 不会回显。未修改时保留原值；需要移除时点击对应的「清除」。修改监听端口或 HTTPS 时，还要让云安全组、防火墙和反向代理与新设置一致。

已有游戏或安装数据时，网页会锁定游戏目录和 Docker 管理目录。Docker 游戏的 RCON 连接也由安装信息管理。迁移目录请先阅读[维护与升级](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance)，不要绕过锁定直接改路径。

## `panel.json` 常用配置

默认文件在面板目录中；若启动时指定了其他配置文件，以「面板设置」显示的实际路径为准。`db`、`cert`、`key`、`game_dir`、`install_dir` 的相对路径按面板目录解析；LinuxGSM 脚本和日志等路径建议填写完整绝对路径。手动修改后需要重启面板，建议先备份文件。

### 游戏连接与目录

| 配置项 | 怎么填 |
|---|---|
| `game_dir` | 游戏的 `left4dead2` 目录，里面应有 `cfg/`、`addons/` 等。已有 LinuxGSM 服通常在 `serverfiles/left4dead2`；不要填到 `serverfiles` 上一级。面板用户需要有读写权限。 |
| `rcon_host` | 游戏监听的地址。已有原生服 / LinuxGSM 服填服务器实际网卡 IP；L4D2 对直接发往 `127.0.0.1` 的查询可能不回应。由面板安装的 Docker 服交给安装器自动配置。 |
| `rcon_port` | 游戏的 RCON 端口，通常与游戏端口相同，例如 `27015`。这是游戏端口，不是面板网页端口。 |
| `rcon_password` | 与游戏 `cfg/server.cfg` 中的 `rcon_password` 一致；留空则面板读取该文件。它与朋友进服密码是两回事。 |
| `display_host` | 朋友实际使用的游戏地址，可带外部端口。只控制加入说明中的地址，不会配置 DNS 或端口转发。 |

### LinuxGSM 与 Docker

| 配置项 | 说明 |
|---|---|
| `server_backend` | 默认 `lgsm`。通过网页安装 Docker 游戏成功后会自动切换，不需要手改。 |
| `lgsm_script` | LinuxGSM 实例脚本的完整路径。留空或脚本不可用时，不显示 LinuxGSM 开关服功能。 |
| `console_log` / `perf_csv` | LinuxGSM 控制台日志和性能采样文件。文件不存在时，对应功能隐藏。 |
| `docker_project` | Docker Compose 项目名，默认 `l4d2-panel`。同名项目不能拿来管理不同的安装目录。 |
| `install_dir` | Docker 管理文件目录，默认面板目录下的 `docker/`。保留其中的安装信息和 Compose 文件。 |

Docker 模式使用容器日志和 RCON 性能采样，不要求 LinuxGSM 的日志文件。安装成功后，面板根据安装信息恢复连接；不要用旧版 Compose 文件覆盖新安装器生成的文件。

### 网页监听与账号初始化

| 配置项 | 说明 |
|---|---|
| `port` / `bind` | 网页监听端口和 IP。`0.0.0.0` 监听所有 IPv4 网卡；`127.0.0.1` 只能本机访问，远程访问需反向代理或 SSH 隧道。 |
| `tls` / `cert` / `key` | 是否由面板提供 HTTPS，以及证书和私钥路径。启用 TLS 时，证书和私钥必须存在且匹配。 |
| `db` | SQLite 数据库文件，保存账号、会话和审计记录，默认 `panel.db`。 |
| `bootstrap_user` / `password` | 创建第一个 owner 的用户名和初始密码。`password` 留空时在首次访问页面设置。这两项只用于初始化，不用于修改已有账号密码。 |
| `session_days` | 登录会话有效天数，默认 7 天。 |

安装脚本会生成适合所选部署方式的监听配置。新手签名安装的默认网页端口是 `8443`；不要根据源码默认值猜测访问地址，使用安装结束时输出的地址。

使用 nginx 反向代理时，可参考仓库的 [nginx 示例](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/panel/nginx.example.conf)。代理需要传递 `X-Real-IP`；公网访问使用 HTTPS。

### 工坊、上传与保护项

| 配置项 | 说明 |
|---|---|
| `steam_api_key` | 服务器端调用 Steam Web API 的密钥。设置后可在网页搜索工坊；不会显示给玩家。 |
| `workshop_connections` / `workshop_retries` | 工坊下载连接数和分块重试次数，默认均为 8。下载失败时先检查网络，再考虑调整。 |
| `steam_api_base` / `steam_community_base` | Steam API 和社区查询地址。普通安装保持默认即可。 |
| `depotdownloader` | DepotDownloader 可执行文件路径。工坊没有直链时用于回退，可留空。 |
| `max_upload_mb` | VPK / ZIP 上传上限，默认 `3072` MB；插件 `.smx` 上传另有 20 MB 上限。 |
| `protected_addons` | 不允许从网页删除的 VPK 文件名。 |
| `protected_plugins` | 不允许从网页禁用或删除的插件名，不带 `.smx` 后缀。 |

网页只提供部分配置项。其他字段需要编辑文件时，可对照 [配置示例](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/panel/panel.example.json) 与 [配置定义](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/panel/l4d2panel/settings.py)。

## 账号与权限

所有人都在「账号」页修改自己的密码、绑定或解绑 Steam。修改自己的密码后，其他设备上的登录会失效。

| 角色 | 权限 |
|---|---|
| `owner` | 日常游戏管理；修改面板配置和开服向导；创建、删除、修改全部面板账号。 |
| `admin` | 日常游戏管理；修改自己的密码和 Steam 绑定。 |

**admin 也能执行 RCON、切图、踢人、管理插件和开关服，并非只读账号。** 普通玩家加入游戏不需要面板账号。

绑定 Steam 后，面板会把账号的 SteamID 和 SourceMod 权限写入 `admins_simple.ini` 的面板托管部分，并尝试热重载管理员。游戏或 SourceMod 尚未安装时，会提示账号已保存、暂不能同步。绑定只影响游戏管理员身份，不会把面板 owner / admin 角色变成 Steam 登录。

owner 创建账号时还可设置 SourceMod 权限；默认 `99:z` 具有游戏管理员权限。只给负责管理服务器的人创建账号，并按需要分配游戏权限。

遇到「配置已被修改」时，先记录待改内容，重新读取最新配置后再保存。启动失败、访问地址变更或权限问题见[故障排查](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting)；配置备份与恢复见[维护与升级](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance)。
