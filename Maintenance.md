# 升级、备份与恢复

[首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home) · [安装指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation) · [配置说明](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Configuration) · [故障排查](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting)

## 先确认自己的安装方式

- **使用 Release 的 `get.sh` 安装**：按本页“新手安装器升级”操作。
- **已有 LinuxGSM / 原生游戏服，使用 `panel/install.sh` 接入**：按“已有服务器升级”操作。不要再用 `get.sh` 接管这台旧安装。

新手安装器的默认路径如下。已有服务器的路径可能不同，先以实际配置为准。

| 内容 | 默认位置 |
| --- | --- |
| 面板配置和数据 | `/home/l4d2panel/panel/` |
| 各版本面板代码和 Python 环境 | `/opt/l4d2panel/` |
| 游戏文件 | `/home/l4d2panel/game/` |
| 安装归属记录 | `/var/lib/l4d2panel-bootstrap/` |

查看面板服务实际使用的用户、目录和启动命令：

```bash
sudo systemctl cat l4d2panel
```

## 日常查看和重启

```bash
# 查看面板是否运行
sudo systemctl status l4d2panel --no-pager

# 查看最近 100 行面板日志
sudo journalctl -u l4d2panel -n 100 --no-pager

# 重启面板
sudo systemctl restart l4d2panel
```

重启这个服务只重启面板。要重启游戏，在网页“服务器”页操作；正在对局时先通知玩家。

## 新手安装器升级

1. 先备份下面列出的数据，并记下当前面板版本。
2. 打开项目 [Releases](https://github.com/KilimiaoSix/l4d2-ops-panel/releases)，选定目标版本。按 [安装指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation) 下载并核对该版本 `get.sh` 的 SHA256。
3. 在服务器上执行已经核对过的脚本：

   ```bash
   sudo bash get.sh
   ```

   脚本默认安装它内置的版本。需要显式指定时，版本号不带前面的 `v`，例如：

   ```bash
   sudo bash get.sh --version 2.1.0
   ```

4. 等待安装完成，再打开面板，核对版本、登录、游戏状态和主要页面。

重复安装或更新会保留账号、数据库、证书、面板配置、下载目录和游戏目录。安装器只停止面板，现有 Docker 游戏继续运行；面板升级也不会替你更新插件包或游戏文件。

新版本必须通过 90 秒内的启动检查。检查失败时，安装器会恢复之前的代码入口和服务配置；当前数据库、游戏数据仍保留。首次安装失败则保留已生成的数据，修复报错原因后可重跑原命令。

如果 GitHub 下载失败，可使用同版本的完整五个 Release 资产：

```bash
sudo bash get.sh --offline-dir /你的发布包目录
```

`--offline-dir` 只让面板发布包从本地读取。系统依赖、Python 依赖和后续游戏镜像仍可能需要联网。文件名单和校验步骤见 [安装指南](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Installation)。

安装器没有一键整服回退功能。指定旧版本属于重新安装该版本，执行前仍需核对数据库与配置兼容性；不要把“启动失败自动恢复入口”理解成“任何旧版都能安全降级”。

## 已有服务器升级

保留原服务用户和目录，先把新面板代码准备到临时目录，再备份并替换代码与前端构建产物。服务器无需安装 Node.js；从源码更新时在开发机完成前端构建。

同步时保留 `panel.json`、数据库及其 WAL/SHM 文件、证书、`downloads/`、`workshop_tmp/`、`config_backups/`、`pack_state/`、`basic_state/`、`docker/`，以及自定义的外置数据路径。依赖发生变化时，以原服务用户更新原 Python 环境，最后重启面板。

完整命令见 [开发文档：手动部署到现有服务器](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/development.md#手动部署到现有服务器)。实际旧服升级的保留范围见 [既有服务器升级记录](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/07-operations/existing-server-upgrade.md)。

回退时先停面板，恢复匹配的面板代码和依赖，核对配置及数据库结构兼容性后再启动。仅回退面板代码时，不覆盖游戏配置、插件或上线后新增的账号数据。

## 数据备份

至少保留这些内容，并把备份另存一份到服务器之外：

| 要备份的内容 | 用途 |
| --- | --- |
| `panel.json` 和实际 SQLite 数据库 | 面板设置、账号、会话、审计记录；数据库路径由 `db` 配置决定 |
| TLS 证书和私钥 | 恢复原 HTTPS 入口 |
| `config_backups/`、`pack_state/`、`basic_state/` | 配置历史和安装状态 |
| `docker/` 或自定义 `install_dir` | Docker 安装配置与安装标记 |
| `downloads/`、`workshop_tmp/` | 已下载文件与下载断点 |
| 游戏目录中的 cfg、addons 和插件相关 data | 服名、密码、地图、插件、白名单及游戏数据 |
| 当前版本安装包、代码及服务配置 | 恢复同一版本和启动方式 |

**运行中的 SQLite 文件不能直接当成一致备份。** 最简单的方法是停止面板后复制数据库；使用 SQLite 在线备份接口也是一种选择。插件自己的数据库可能仍由游戏进程写入，需要另外安排停服备份或使用对应数据库的备份方法。

下面只示范新手安装器的默认面板备份，不包含外置游戏目录。`/srv/l4d2panel-backups` 是示例存放位置，可自行更换：

```bash
sudo install -d -m 700 /srv/l4d2panel-backups
sudo systemctl stop l4d2panel
backup_file="/srv/l4d2panel-backups/panel-$(date +%Y%m%d-%H%M%S).tar.gz"
sudo tar -czf "$backup_file" -C / home/l4d2panel/panel opt/l4d2panel var/lib/l4d2panel-bootstrap etc/systemd/system/l4d2panel.service
sudo systemctl start l4d2panel
sudo tar -tzf "$backup_file" >/dev/null
sudo sha256sum "$backup_file"
```

确认归档命令成功、内容能列出，再保存摘要并转存。自定义数据库、证书或其他外置路径需要另加到备份中。备份包含密码、账号和私钥，存放目录只给管理员访问。

需要备份游戏文件时，先在“服务器”页停止游戏，再备份实际 `game_dir` 及外置插件数据，完成后启动游戏。自动生成的单个 CFG 备份只保护该文件，不能代替整套数据备份。

## 面板配置改坏后的恢复

如果刚在“面板设置”保存了需要重启的配置，随后面板无法启动，先查看服务日志。

由新手安装器管理的主机可执行：

```bash
sudo l4d2panel-recover
sudo systemctl status l4d2panel --no-pager
```

它只恢复存在恢复记录的面板配置，并请求启动。它不能重设账号密码、回退面板版本或恢复游戏数据；提示“没有待恢复的面板配置”时，继续按 [故障排查](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Troubleshooting) 检查原因。

已有服务器不一定有这个命令。以原服务用户执行实际面板入口的 `--config <实际配置路径> --restore-config`，再由管理员启动面板；路径和 Python 环境以 `systemctl cat l4d2panel` 为准。恢复数据库或游戏数据时，先保留当前数据，再选择同一时间的代码、配置和一致性数据库备份，不能把整套归档直接覆盖到正在运行的服务上。

## 验证范围

正式 2.1.0 已有安装、面板和单名真人正确/错误密码入服记录。第五名真人、8/12 人满员、多人换图与重连、清空密码后的真人登录及全部插件组合的完整游玩仍待验收。容量显示正常也应安排朋友实际加入核对。详见 [实施验收记录](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/10-reports/2026-09-27/beginner-delivery-status.md)。
