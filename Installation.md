# 安装补充

从零开服看 [新手开服](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Quick-Start)。这页留给两种情况：下载不动，或者你已经有游戏服了。

## GitHub 下载不通时

在能打开 GitHub 的电脑进入 [v2.1.0 下载页](https://github.com/KilimiaoSix/l4d2-ops-panel/releases/tag/v2.1.0)，下载 Assets 里的五个文件：

```text
get.sh
l4d2-panel-linux-x86_64.tar.gz
VERSION
SHA256SUMS
SHA256SUMS.sig
```

把它们放在同一个文件夹，传到服务器，例如 `/tmp/l4d2-release-v2.1.0/`。别选 Source code，那是给改代码的人准备的。

在服务器终端检查文件，看到 `get.sh: OK` 再继续：

```bash
cd /tmp/l4d2-release-v2.1.0
printf '%s  get.sh\n' '3b9db34d6cdc4af6b5be7acc9d1d33660a98b7247b0b6ce17baf3435f287622b' | sha256sum -c -
```

把示例 IP 换成自己的，再安装：

```bash
sudo bash get.sh --offline-dir /tmp/l4d2-release-v2.1.0 --host 203.0.113.10
```

这只解决面板包的下载问题。装依赖、下载游戏仍需要联网，“本地包”还没学会凭空变出游戏。

## 接入已有 LinuxGSM 服务器

已有服别再走全新安装。下面安装的是当前仓库源码，与 v2.1.0 发布包可能不同。

<details>
<summary>已有服主的安装步骤</summary>

先在自己的开发电脑安装 Node.js 22.22.0，下载项目并构建网页：

```bash
git clone https://github.com/KilimiaoSix/l4d2-ops-panel.git
cd l4d2-ops-panel/frontend
npm ci
npm run build
```

把构建后的整个 `panel/` 目录上传到服务器，例如 `/home/l4d2server/panel/`。已有面板更新前先 [备份](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance)，保留原来的配置、数据库、证书和数据目录。

服务器需要 Python 3.10 或更新版本。缺少 venv 时，由管理员执行：

```bash
sudo apt install -y python3-venv
```

用**运行游戏的普通用户**登录服务器，进入实际面板目录：

```bash
cd /home/l4d2server/panel
bash install.sh
```

按提示填写。游戏目录用完整路径，例如 `/home/l4d2server/serverfiles/left4dead2`；管理密码与游戏 `server.cfg` 中的 RCON 密码一致，连接地址填服务器网卡 IP。

如果脚本给出手动启动命令，先执行它并保持终端运行，再打开网页。长期运行的服务配置和已有面板更新，按 [开发文档](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/development.md#手动部署到现有服务器) 处理。

网页地址按安装输出访问，默认 HTTPS 是 `https://服务器IP:8443/`。用安装时填写的账号密码登录；密码留空的话，第一次在网页设置。

</details>

## 装之前再确认一下

新手脚本支持正常安装、使用 systemd 的 Ubuntu 22.04 / 24.04；Windows、ARM 机器或普通容器不能直接照用。空间要留给游戏和地图，面板检查的 1 GiB 不代表整服只占这么点。

改域名、证书或接入已有服的设置，去看 [改设置](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Configuration)。

[返回首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home)
