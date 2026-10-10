# 新手开服

跟着这页走：装面板 → 网页里装游戏 → 叫朋友来玩。

已经有游戏服？先看 [接入说明](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation#接入已有-linuxgsm-服务器)。

## 1. 准备一台服务器

用 **Ubuntu 22.04 / 24.04、Intel 或 AMD 的 64 位服务器**，能远程登录并执行 `sudo`。安装期间需要联网。

在云控制台的“安全组 / 防火墙”放行：

- **TCP 8443**：打开管理网页。
- **UDP 27015**：让朋友进入游戏。

## 2. 复制命令，装面板

下面的命令在**服务器终端**执行。如果提示找不到 `curl`，先运行：

```bash
sudo apt update
sudo apt install -y curl ca-certificates
```

下载安装脚本：

```bash
curl -fL --retry 3 -o get.sh https://github.com/KilimiaoSix/l4d2-ops-panel/releases/download/v2.1.0/get.sh
```

<details>
<summary>继续之前，点这里检查文件</summary>

照抄执行，看到 `get.sh: OK` 就能继续。没看到 OK，重新下载。

```bash
printf '%s  get.sh\n' '3b9db34d6cdc4af6b5be7acc9d1d33660a98b7247b0b6ce17baf3435f287622b' | sha256sum -c -
```

</details>

**把示例 IP 换成自己的公网 IP**，再执行：

```bash
sudo bash get.sh --host 203.0.113.10
```

也可以填已经指向服务器的域名，不加 `https://` 或端口。

等安装完成，保存输出的网页地址、账号、密码和证书指纹。下载慢的时候可以喝口水，别急着重装宇宙。

## 3. 打开网页，装游戏

1. 打开输出的地址，例如 `https://203.0.113.10:8443/`。第一次遇到证书提醒，核对指纹与安装输出一致。
2. 用输出的账号密码登录，在“账号”页换成自己的密码。
3. 打开“开服向导”，安装游戏，先保留默认设置。
4. 安装“最小插件包”，填服名和进服密码。人数等设置提示要重启时，完整重启游戏。
5. 等面板显示游戏在线，再打开“邀请朋友”。

**脚本装的是面板，游戏在网页里继续装。**

## 4. 队友集合！

在 L4D2 的“选项 → 键盘 / 鼠标”里开启开发者控制台，按 `~` 打开，把面板的加入命令逐行执行。无密码时是这样的：

```text
password ""
setinfo l4d2_password ""
connect 203.0.113.10:27015
```

地址换成自己的。有进服密码，就把第二行改成 `setinfo l4d2_password "你的进服密码"`。这个密码由服主单独告诉朋友，和网页登录密码不同。

连不上？看 [常见问题](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting)。装好了？去 [日常使用](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Usage) 挑一张地图。

[返回首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home)
