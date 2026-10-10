# L4D2 Ops Panel Wiki

L4D2 Ops Panel 是《求生之路 2》专用服务器的中文 Web 运维面板。安装后，用浏览器完成开服、地图和插件管理、游戏设置及日常维护。

**第一次使用，先读 [快速开始](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Quick-Start)。** 已经有 LinuxGSM 服务器，则从 [安装指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation#接入已有-linuxgsm-服务器) 开始。

## 文档目录

| 文档 | 适合什么时候看 |
| --- | --- |
| [快速开始](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Quick-Start) | 想从零装好面板并进入游戏 |
| [安装指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation) | 接入已有服务器，或需要处理下载和部署方式 |
| [配置说明](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Configuration) | 需要修改路径、端口、RCON 或其他面板设置 |
| [使用指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Usage) | 已装好，想学地图、插件、玩家及游戏管理 |
| [维护与升级](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Maintenance) | 需要更新、备份或恢复 |
| [故障排查](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting) | 面板打不开、游戏离线或朋友进不来 |
| [开发与贡献](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Development) | 想改代码、跑测试或维护这些文档 |

## 先分清三个东西

- **面板**：在浏览器里打开的管理网页，默认使用 TCP 8443。
- **游戏服**：玩家实际连接的 L4D2 服务，默认使用 UDP 27015。
- **插件**：给游戏服添加白名单、多人、积分等能力；相关功能只有安装并正确加载后才可使用。

面板安装成功后，还要在“开服向导”中安装游戏。能打开网页，也不代表公网游戏端口已经通了。

## 版本说明

快速安装文档使用固定的 [v2.1.0 正式发布包](https://github.com/KilimiaoSix/l4d2-ops-panel/releases/tag/v2.1.0)。配置与使用文档覆盖当前仓库的功能，具体页面以实际安装版本和加载的插件为准；新功能需要更新到包含它们的版本。

4–12 人合作容量可配置，服务端参数检查已完成；第五名真人玩家及 8 / 12 人满员游玩验收仍待补充。已有验收记录保存在仓库文档中，不能用容量显示替代真人进服验证。

## 项目链接

- [源码仓库与 README](https://github.com/KilimiaoSix/l4d2-ops-panel)
- [正式版本下载](https://github.com/KilimiaoSix/l4d2-ops-panel/releases/latest)
- [反馈问题](https://github.com/KilimiaoSix/l4d2-ops-panel/issues)
- [详细开发文档](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/development.md)
- [发布签名说明](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/release-signing.md)
