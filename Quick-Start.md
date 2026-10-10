# 快速开始

目标：准备一台新服务器，装好面板，在网页里装好游戏，然后进入自己的 L4D2 服务器。

如果服务器已经有 LinuxGSM 游戏服，请使用 [已有服务器安装方式](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation#接入已有-linuxgsm-服务器)。

## 1. 准备服务器和端口

- 系统：Ubuntu 22.04 或 24.04，x86_64（Intel / AMD），完整 systemd 系统。
- 权限：可以用 SSH 登录并执行 `sudo`。
- 网络：安装需要访问 GitHub、软件源和游戏镜像源。
- 在云控制台的安全组中放行 **TCP 8443**（面板）和 **UDP 27015**（游戏）。

服务器不用预装 Node.js，不用提前创建游戏目录。游戏文件、地图和镜像会占用磁盘；安装器的 1 GiB 面板空间检查并不是整套游戏的空间要求。

## 2. 安装面板

以下命令都在 **SSH 登录后的服务器终端**执行。

如果没有 `curl`，先安装：

```bash
sudo apt update
sudo apt install -y curl ca-certificates
```

下载正式版脚本并校验：

```bash
curl --proto '=https' --proto-redir '=https' -fL --retry 3 -o get.sh https://github.com/KilimiaoSix/l4d2-ops-panel/releases/download/v2.1.0/get.sh
printf '%s  get.sh\n' '3b9db34d6cdc4af6b5be7acc9d1d33660a98b7247b0b6ce17baf3435f287622b' | sha256sum -c -
```

校验结果应为 `get.sh: OK`。失败时重新下载，先不要运行脚本。

将 `203.0.113.10` 换成你的公网 IP 或已经解析好的域名，然后安装：

```bash
sudo bash get.sh --host 203.0.113.10
```

`--host` 只填 IP 或域名，不加协议和端口。安装器会准备 Docker、Compose、面板运行环境、服务用户和 HTTPS 服务。

安装完成后，保存终端输出的面板地址、初始账号、随机密码和证书指纹。

## 3. 登录，完成开服向导

1. 打开安装输出的面板地址，例如 `https://203.0.113.10:8443/`。
2. 默认是自签名证书，首次访问时核对证书指纹与终端输出一致。
3. 用输出的初始账号和密码登录，在“账号”页改成自己的密码。
4. 打开“开服向导”，先安装游戏。第一次使用保留默认端口和 30 Tick 即可。
5. 安装“最小插件包”，再按需要添加多人、特感预设或积分包。
6. 在“基础设置”中填写服名、地区、人数和进服密码；需要重启的项按页面提示完整重启游戏。
7. 等概览显示游戏在线，再打开“邀请朋友 / 加入说明”。

下载游戏时需要等待镜像和游戏文件准备完成，页面中的任务日志会显示进度。脚本完成并不等于游戏已经安装。

## 4. 进入自己的服务器

在 L4D2 的“选项 → 键盘 / 鼠标”中开启开发者控制台，再按 `~` 打开。将面板里的加入命令逐行执行。

无进服密码时，示例为：

```text
password ""
setinfo l4d2_password ""
connect 203.0.113.10:27015
```

有进服密码时，示例为：

```text
password ""
setinfo l4d2_password "服主单独告知的进服密码"
connect 203.0.113.10:27015
```

这里也要替换地址。面板登录密码、进服密码和 RCON 管理密码用途不同，不要混用。

## 接下来

- 想安装地图、配置插件或管理玩家：读 [使用指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Usage)。
- 下载不了或朋友连不上：读 [故障排查](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting)。
- 想备份或升级：读 [维护与升级](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance)。

[返回 Wiki 首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home)
