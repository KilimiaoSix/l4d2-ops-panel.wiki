# 安装指南

| 你的情况 | 安装方式 |
| --- | --- |
| 新服务器，还没有 L4D2 | 使用正式发布的 `get.sh`，再走网页向导 |
| 已有 LinuxGSM 游戏服 | 构建前端，部署 `panel/`，以游戏用户运行 `install.sh` |
| 服务器下载不了 GitHub 发布包 | 在另一台电脑下载完整发布资产，再传到服务器 |

## 新服务器

完整步骤见 [快速开始](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Quick-Start)。新手安装器支持 Ubuntu 22.04 / 24.04、x86_64、systemd；需要 root / sudo 权限准备服务和 Docker，面板本身由独立普通用户运行。

安装完成后，面板与游戏的默认位置为：

| 内容 | 路径 |
| --- | --- |
| 面板代码和虚拟环境版本 | `/opt/l4d2panel/` |
| 面板数据、配置、证书和数据库 | `/home/l4d2panel/panel/` |
| 网页向导安装的游戏目录 | `/home/l4d2panel/game/` |
| 安装器状态 | `/var/lib/l4d2panel-bootstrap/` |
| 面板服务 | `l4d2panel.service` |

安装器不会接管归属不明的同名用户、服务或已有游戏目录。发生冲突时先按报错核对已有安装；已有 LinuxGSM 服使用下面的接入方式。

## GitHub 下载不通时

在能访问 GitHub 的电脑打开 [v2.1.0 Release](https://github.com/KilimiaoSix/l4d2-ops-panel/releases/tag/v2.1.0)，下载 **Assets 下的五个文件**：

```text
get.sh
l4d2-panel-linux-x86_64.tar.gz
VERSION
SHA256SUMS
SHA256SUMS.sig
```

不要下载页面自动生成的 Source code 压缩包。将五个文件原样放进同一个目录，上传到服务器，例如 `/tmp/l4d2-release-v2.1.0/`。

在服务器终端执行，校验显示 `get.sh: OK` 后再运行安装命令：

```bash
cd /tmp/l4d2-release-v2.1.0
printf '%s  get.sh\n' '3b9db34d6cdc4af6b5be7acc9d1d33660a98b7247b0b6ce17baf3435f287622b' | sha256sum -c -
```

把示例公网 IP 换成自己的地址：

```bash
sudo bash get.sh --offline-dir /tmp/l4d2-release-v2.1.0 --host 203.0.113.10
```

`--offline-dir` 只是从本地读取面板发布包。安装系统包、Python 依赖、游戏镜像和部分插件仍需要网络，并不是完全断网安装。

如果维护者提供可信 HTTPS 镜像，也可以给脚本传 `--mirror https://镜像根地址`；镜像必须保持 `v版本/文件名` 结构，仍需通过原发布签名校验。项目未承诺独立公共面板镜像。

## 接入已有 LinuxGSM 服务器

此路径适合已经能正常运行的游戏服。需要 Python 3.10+、venv 模块，以及有读写游戏目录权限的普通用户。安装脚本应由原游戏用户执行。

下面部署当前仓库源码，与快速安装的固定 v2.1.0 发布包不同。

### 1. 在开发机构建前端

需要 Git、Node.js 和 npm。可使用 CI 相同的 Node.js 22.22.0：

```bash
git clone https://github.com/KilimiaoSix/l4d2-ops-panel.git
cd l4d2-ops-panel/frontend
npm ci
npm run build
```

产物会写入 `panel/l4d2panel/static/`。将构建后的整个 `panel/` 目录传到服务器上原游戏用户有权限的位置。

Linux / WSL 上可使用下面的示例。先把 `GAME_USER`、`SERVER_HOST`、`PANEL_DIR` 换成实际值，并确认目标目录归该用户所有：

```bash
GAME_USER='l4d2server'
SERVER_HOST='203.0.113.10'
PANEL_DIR='/home/l4d2server/panel'
rsync -a --exclude venv --exclude .venv --exclude tests --exclude devenv --exclude panel.json --exclude 'panel.db*' --exclude cert.pem --exclude key.pem --exclude config_backups/ --exclude docker/ --exclude downloads/ --exclude workshop_tmp/ ../panel/ "${GAME_USER}@${SERVER_HOST}:${PANEL_DIR}/"
```

以上只用于部署面板文件，游戏目录不在上传范围内。已有面板的升级另见 [维护与升级](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance)。

### 2. 在服务器安装面板

若缺少 venv 模块，由有 sudo 权限的管理员执行：

```bash
sudo apt update
sudo apt install -y python3-venv
```

随后用**运行游戏的普通用户**登录服务器，进入实际面板目录：

```bash
cd /home/l4d2server/panel
bash install.sh
```

按提示填写游戏目录、RCON、LinuxGSM 脚本和 HTTPS 部署方式。回车使用默认值，可选路径输入 `-` 清空；密码隐藏输入。已有 `panel.json`、证书和服务单元会保留。

游戏目录填完整绝对路径，例如 `/home/l4d2server/serverfiles/left4dead2`，不要填它的上级目录。RCON 密码要与游戏的 `cfg/server.cfg` 一致。LinuxGSM / 原生服的 RCON 地址使用服务器网卡 IP，详情见 [配置说明](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Configuration)。

如果脚本输出“手动启动”命令，先由原游戏用户执行该命令，保持该终端运行，再打开网页。脚本只有在当前用户具备所需 sudo 权限时才会自动配置新服务；长期运行请由管理员配置 systemd。已有服务需先核对用户和启动路径，再由管理员重启。详情见 [开发文档](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/development.md#手动部署到现有服务器)。

### 3. 登录

开放安装时选定的面板 TCP 端口。自带 HTTPS 默认使用 8443，按脚本输出的地址访问。

如果首次配置没有预设 owner 密码，网页会要求先给 owner 设置密码；如果预设了密码，则直接用它登录。已有数据库继续使用原账号。

高级安装与新手安装器的初始化方式不同：新手安装器会直接输出随机初始密码。

## 使用 nginx 或正式证书

高级安装可选择 nginx 反向代理，配置参考 [nginx.example.conf](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/panel/nginx.example.conf)。按示例传递 `X-Real-IP` 和 `X-Forwarded-Proto`，并确认代理目标与面板监听地址一致。

新手安装默认使用自签名 HTTPS 证书。首次访问应核对脚本输出的证书指纹；需要正式证书时，使用自己的域名和受信证书，按 [配置说明](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Configuration) 设置证书及私钥路径，重启面板后验证访问。

## 在已有面板中安装 Docker 游戏服

如果已有面板，游戏目录为空，也可以从“服务器”页安装 Docker 游戏服。主机需要 Docker Engine 和 Compose，运行面板的用户应能访问本机 Docker daemon，并能写入游戏目录和安装目录。

首次安装只接受空或不存在的游戏目录；不能用这个入口覆盖已有 LinuxGSM 游戏文件。默认 30 Tick，更高 Tick 需要额外游戏扩展。安装完成后，面板会自动使用该 Docker 游戏服的本机连接和配置。

[返回 Wiki 首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home) · [故障排查](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting)
