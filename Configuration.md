# 改设置，看这一页

[首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home) · [安装](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation) · [怎么用](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Usage) · [遇到问题](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting) · [升级与备份](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance)

第一次开服，大部分设置在网页里点几下就够了。先让小队进得来，再研究豪华配置。

## 先改常用的

1. 用 **owner** 账号登录，打开「面板设置」。在「朋友连接地址」填游戏服务器的公网地址，例如 `play.example.com:27015`，不要加 `https://`。这里不是网页地址。
2. 打开「游戏设置 → 基础设置」，填服务器名称、地区和进服密码，点击「保存并应用」。
3. 想玩超过四人的合作，先装「多人合作」插件包，再调合作人数。**改人数后到「服务器」页完整重启游戏**，回来点「检查运行值」。重启网页面板不算。

**保存只是把设置记下来，不等于游戏现在已经用了。** 看操作后的结果；提示需要重启就重启，应用失败就先查原因。

## 密码别搞混

- **网页密码**：服主登录面板用，在「账号」页修改。
- **进服密码**：朋友加入游戏用，在「基础设置」修改，单独告诉朋友。
- **RCON 密码**：面板控制游戏用，朋友不需要知道。

普通玩家不用注册面板账号。有些入口需要更新面板或加载对应插件，以实际页面为准。

## 找朋友帮忙管服

owner 打开「账号」，新建一个 **admin** 账号给可信的朋友。admin 可以开关服、切图、踢人、管理插件；owner 还可以管理所有账号和面板设置。

别把 admin 当观众席，它也能把整车人送回标题画面。

「账号」页也能修改自己的密码、绑定 Steam。绑定后的游戏管理员权限取决于账号设置，并需要游戏装好 SourceMod。

## 已经有游戏服务器了？

在「面板设置」核对游戏连接：

- 游戏目录填到 `left4dead2` 这一层，里面应有 `cfg` 和 `addons`。
- RCON 地址填游戏所在的网卡 IP，端口与游戏配置一致。RCON 密码留空时，面板读取游戏的 `cfg/server.cfg`。
- LinuxGSM 服填写实例脚本的完整路径。通过面板安装的 Docker 服会自动配置连接，不用手改。

端口、证书等高级设置按页面提示保存并重启；改网页端口后要用新地址访问。手动编辑前先备份，完整字段看仓库的 [配置示例](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/panel/panel.example.json) 和 [开发文档](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/development.md)。
