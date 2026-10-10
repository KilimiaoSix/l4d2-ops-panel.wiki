# 开发与贡献

想修 bug、加功能，欢迎。安全屋的维修工永远不嫌多。

后端是 Python / FastAPI，前端是 Vue 3。完整的环境、测试和发布说明都在 [开发文档](https://github.com/KilimiaoSix/l4d2-ops-panel/blob/main/docs/development.md)，这里只留常用入口。

## 本地跑起来

下面是 Linux / WSL 示例，需要 Python 3.10+ 和 Node.js 22.22.0。

在仓库的 `panel/` 目录启动开发用的假游戏：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m tests.fakes.devenv
```

另开终端，进入同一目录并激活同一个环境，启动后端：

```bash
python panel.py --config devenv/panel.json
```

再开一个终端，在 `frontend/` 目录运行：

```bash
npm ci
npm run dev
```

打开 `http://localhost:5173`，开发账号是 `admin / admin`，只用于本地调试。Ubuntu 缺少 venv 时先安装 `python3-venv`；Windows 可在 WSL 中参考上述步骤。

## 改完检查一下

后端在 `panel/` 中执行 `python -m pytest -q`；前端在 `frontend/` 中执行 `npm run build`。

提交问题请带上版本、复现步骤和报错。密码、密钥别贴。修复或新功能欢迎提交 Pull Request，顺手更新相关教程。

## 改文档

Wiki 源文件在 `docs/wiki/`，页面之间用相对 `.md` 链接。发布时同步到独立的 Wiki 仓库，并将链接改成线上页面地址；侧栏是 `_Sidebar.md`，页脚是 `_Footer.md`。

[返回首页](https://github.com/KilimiaoSix/l4d2-ops-panel/wiki/Home) · [反馈问题](https://github.com/KilimiaoSix/l4d2-ops-panel/issues)
