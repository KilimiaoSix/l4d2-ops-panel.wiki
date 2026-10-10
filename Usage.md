# 开服后，叫朋友来打僵尸

[首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home) · [安装](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation) · [改设置](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Configuration) · [遇到问题](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting) · [升级与备份](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance)

下面按网页操作。旧版本或没装对应插件时，按钮可能不同，以实际页面和发布说明为准。

## 先把四人小队开起来

1. 用安装时给出的 **owner** 账号登录，进入「开服向导」。
2. 没有游戏就点「安装游戏」，先用默认端口和 30 Tick；已经有服的先看[配置指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Configuration)。
3. 在「选择插件」安装最小包。游戏正在运行时，按提示允许停止；装好后到「服务器」页启动，再检查插件是否实际加载。
4. 在「基础设置」填服名、地区和进服密码，点击「保存并应用」。**保存不等于当前生效**，看下方结果；改合作人数后必须完整重启游戏，再检查运行值。

先开稳四人车，十二人动漫社团团建可以稍后安排。

## 喊队友上线

打开「游戏设置 → 加入说明」，复制给朋友。进服密码单独发，**不是登录网页的密码**；朋友不需要面板账号。

使用更新后的最小插件包时，朋友启用游戏开发者控制台，按 `~`，逐行输入：

```text
password ""
setinfo l4d2_password "your-password"
connect play.example.com:27015
```

密码换成服主给的，最后一行换成面板里的连接命令。没设进服密码时用 `setinfo l4d2_password ""`。

网页能打开，游戏也可能进不去。检查云安全组和主机防火墙是否放行**游戏端口 UDP**，家庭服务器还要做端口转发；不要拿网页端口连接游戏。

## 开起来后，常用这些

- **换地图**：「地图 / 战役」选择地图后点「切换」。装新地图时粘贴工坊链接，或上传 VPK / ZIP；朋友客户端也要安装对应内容。切图会清空当前进度，先跟队友打声招呼。
- **调玩法**：「游戏设置」选择模式、难度或特感预设。切模式会重载地图，先看目标再确认；特感按钮需要对应插件。
- **改插件**：「插件 → 配置 / 管理」找到参数。先试效果用「仅临时应用」，想留住用「保存并应用」，然后核对结果。只保存或恢复文件备份，都不会自动改变当前运行值。
- **只让朋友进**：「玩家 → 管理白名单」先添加朋友，再开启。**名单为空时仍对所有人开放**；名单非空且开启后，只放行名单成员和游戏管理员。
- **发积分**：装好积分插件后，在玩家列表点「发分」，选在线玩家，正数加分、负数扣分。看服务器回执，没确认先去游戏核对，别连点两次发双份红包。

需要停服或重启就去「服务器」页，在线玩家会断开。遇到问题先看[故障排查](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting)。
