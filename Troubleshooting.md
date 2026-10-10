# 常见问题

[首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home) · [安装指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation) · [使用指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Usage) · [配置说明](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Configuration) · [维护与升级](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance)

遇到问题先看报错，别一上来就删目录重装。服务器没那么怕 Tank，倒是挺怕自己的存档被删。

## 面板打不开

先用安装完成后输出的地址，默认是 `https://你的服务器地址:8443/`。再登录服务器查看：

```bash
sudo systemctl status l4d2panel --no-pager
sudo journalctl -u l4d2panel -n 100 --no-pager
```

按日志里的报错修复后，可重启面板：

```bash
sudo systemctl restart l4d2panel
```

服务正常却连不上，去云服务器安全组放行面板端口，默认 `8443/TCP`。提示证书警告时，先核对安装输出的证书指纹。刚改设置后打不开，见 [配置恢复](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance#面板配置改坏后的恢复)。

## 下载失败

- **面板安装包**：网络恢复后重跑原命令；GitHub 连不上时，按 [安装指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation) 下载完整发布包后传到服务器。依赖和游戏镜像仍可能需要联网。
- **游戏安装**：查看「服务器」页报错，确认所选镜像源能访问，再点重试。
- **工坊地图**：再点下载可以续传；也可上传自己下载好的 VPK 或 ZIP。校验失败时重新下载，不跳过检查。

## 游戏显示离线

去「服务器」页确认游戏已启动，再看「日志 / 性能」。刚启动时等地图加载完成，再刷新。巡检不会自动启动已停止的游戏。

已有游戏服接入面板时，按 [配置说明](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Configuration) 核对游戏地址、端口和管理密码；用本面板安装的游戏会自动设置连接。

## 朋友进不来

1. 复制「游戏设置 → 加入说明」里的连接命令，别拿网页端口进游戏。
2. 云安全组和本机防火墙放行游戏端口，默认 **`27015/UDP`**；家用服务器还要设置路由器端口转发。
3. 检查白名单和进服密码，让朋友重新按加入说明连接。

面板能打开，也得让朋友实际进一次。报 `Server is enforcing consistency for this file` 时，先检查提示文件对应的客户端模组。

## 密码不对

忘了面板密码，请仍能登录的 owner 在「账号」页修改；全部管理员都进不去时，先备份再联系维护者，别删账号数据库。连续输错被锁定时等一分钟再试。

进服密码输入后卡住，更新面板和最小插件包，再重启游戏，按 [使用指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Usage) 的加入说明操作。面板登录密码和游戏进服密码是分开的。

## 插件没出现、人数没生效

到「插件」页点「检查实际加载状态」，缺包就安装对应插件包，再启动游戏。功能还没出现时，等两分钟刷新，并查看插件报错日志。

调整人数后要**完整重启游戏**，再回基础设置检查运行值。文件装好了，不代表插件已经跑起来。

## 还是没解决

提问时带上面板版本、安装方式、操作步骤和报错日志。发送前遮住密码、账号凭据和私钥，大家就能少猜几轮。
