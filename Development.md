# 开发与贡献

架构、接口、测试与发布的完整说明见 [docs/development.md](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/development.md)。本页提供入口和常用命令。

## 项目结构

| 目录 | 内容 |
| --- | --- |
| `frontend/` | Vue 3、TypeScript、Vite 前端 |
| `panel/` | FastAPI 后端、安装脚本及 Python 测试 |
| `sourcemod/` | SourceMod 插件源码和配套配置 |
| `tools/bootstrap/` | 新手安装、网络规则与配置恢复 |
| `tools/release/` | 发布包构建、签名及验证 |
| `docs/wiki/` | 面向服主的 Wiki 源文件 |
| `docs/` | 开发、运维、专题文档和历史验收记录 |

## 本地运行

使用 Python 3.10+。前端可使用 CI 相同的 Node.js 22.22.0。

在仓库根目录下进入后端目录：

```bash
cd panel
```

创建并激活虚拟环境：

```bash
# Linux / WSL
python3 -m venv .venv
source .venv/bin/activate
```

```powershell
# Windows PowerShell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Ubuntu 若提示缺少 venv / ensurepip，先执行 `sudo apt install python3-venv`。

安装依赖并启动假游戏与假 Steam：

```bash
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m tests.fakes.devenv
```

另开终端，进入 `panel/` 并激活同一个虚拟环境，再启动后端：

```bash
python panel.py --config devenv/panel.json
```

本地后端地址为 `http://127.0.0.1:8080`，开发夹具账号为 `admin / admin`，只用于本地调试。

第三个终端进入 `frontend/`：

```bash
npm ci
npm run dev
```

访问 `http://localhost:5173`。开发服务器会把 `/api` 请求代理到本地后端。

## 测试与构建

在 `panel/` 已激活的虚拟环境中：

```bash
python -m pytest -q
```

在 `frontend/` 中：

```bash
npm run build
```

构建包含 TypeScript 类型检查，静态文件输出到 `panel/l4d2panel/static/`。后端接口文档在 `/api/docs`。

真实游戏、Docker、发布签名与插件包验证各有额外环境要求，使用详细开发文档中的对应流程。假游戏测试通过不能代替真人游玩验收。

## 提交问题或改动

在 [Issues](https://github.com/KilimiaoSix/l4d2-ops-panel/issues) 中说明版本、系统、复现步骤、预期结果和实际报错。提交日志或截图前隐藏账号凭据、进服密码和 RCON 密码。

代码改动请附相关验证结果；修改安装、配置或页面行为时，同时更新 README 和对应 Wiki 页面。

## 维护 Wiki

`docs/wiki/` 保存 Wiki 的 Markdown 源文件。页面之间使用相对 `.md` 链接，方便直接在仓库中阅读；发布到 GitHub Wiki 时，把页面链接转换为 Wiki 页面地址。`_Sidebar.md` 和 `_Footer.md` 分别用于导航和页脚。

GitHub Wiki 使用独立仓库：`https://github.com/KilimiaoSix/l4d2-ops-panel.wiki.git`。首次需在 GitHub Wiki 页面创建首页，之后可 clone、更新 Markdown、提交并推送默认分支。只同步这个目录的公开文档；配置、数据库、凭据和生产备份不属于 Wiki 内容。

[返回 Wiki 首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home)
