# 维护与升级

[首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home) · [安装指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation) · [配置说明](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Configuration) · [故障排查](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting)

## 新手安装器升级

用 `get.sh` 装的面板，升级也用它：

1. 先备份，再到 [Releases](https://github.com/KilimiaoSix/l4d2-ops-panel/releases) 下载目标版本的 `get.sh`。
2. 用目标版本下载页公布的校验值检查文件，别沿用旧版教程里的值。确认 OK 后在服务器运行：

   ```bash
   sudo bash get.sh
   ```

3. 安装完成后重新打开面板，确认能登录、版本正确、游戏状态正常。

账号、设置、地图和游戏数据会保留。新版本启动检查失败时，安装器会恢复之前的面板代码。

**升级面板不会更新游戏，也不会自动更新插件包。** 插件包要在「插件」页重新选择并安装，装完启动游戏、检查加载状态，详见 [使用指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Usage)。

已有服务器通过 `panel/install.sh` 接入的，继续走原来的维护方式。源码更新和回退步骤见 [高级维护文档](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/development.md#手动部署到现有服务器)。不要用新手安装器覆盖旧服。

## 备份什么

如果也要备份游戏，先在网页「服务器」页停止游戏，再通过 SSH 停面板，复制数据。新手安装的面板数据默认在 `/home/l4d2panel/panel/`，自定义放到其他位置的数据也要一起保存。

- **面板数据**：账号数据库、`panel.json`、证书、下载文件和配置备份。
- **游戏数据**：自定义地图、插件、白名单及游戏设置。
- **恢复材料**：当前版本安装包、服务启动配置。备份最好在自己电脑上再留一份。

数据库还在写入时直接复制，备份可能不完整。停好对应服务再备份，完成后启动；备份里有密码和账号信息，别公开上传。

停止面板用 `sudo systemctl stop l4d2panel`，备份完成后用 `sudo systemctl start l4d2panel` 启动。

## 查看和重启面板

通过 SSH 登录服务器后，按需要运行：

```bash
# 看面板状态
sudo systemctl status l4d2panel --no-pager

# 看最近的报错
sudo journalctl -u l4d2panel -n 100 --no-pager

# 重启面板
sudo systemctl restart l4d2panel
```

这些命令操作的是面板。重启游戏请去「服务器」页，提前和队友打个招呼——刚捡到电锯就被踢下线，谁都会有点怨念。

## 面板配置改坏后的恢复

刚改完「面板设置」就打不开？先看日志。由新手安装器管理的服务器，可以尝试：

```bash
sudo l4d2panel-recover
```

它只恢复有恢复记录的**面板配置**，不会重设密码、回退版本或恢复游戏。提示没有待恢复配置时，继续看 [故障排查](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting)。旧服的恢复方法见上面的高级维护文档。
