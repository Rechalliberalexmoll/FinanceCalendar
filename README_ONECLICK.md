# 📒 记账日历 — 桌面版打包说明

## 开发调试

```bat
run_desktop_dev.bat    :: 建 .venv + 装依赖 + 启动 pywebview 桌面窗口
```

需要 Python 3.12 x64，脚本用 `py -3.12` 启动解释器。

## 一键打包

`build_onefile.bat` 复用 `run_desktop_dev.bat` 建好的 `.venv`，所以**先跑一次开发调试脚本、再打包**：

```bat
build_onefile.bat
```

打包产物：`dist\FinanceCalendar.exe`（单文件、无控制台窗口）。需要分发时的 `FinanceCalendar.spec` 由 PyInstaller 自动生成，已加入 `.gitignore`。

复制到任意 Windows 电脑即可运行，无需安装。

## 数据保存位置

数据库和备份存放在用户目录，不会被 exe 更新覆盖：

```
%APPDATA%\FinanceCalendar\
├── finance.db          # 数据库
└── backups\            # 自动备份（最多 30 份）
```

## 技术方案

- 后端：Python + FastAPI + SQLite → PyInstaller 打包为 exe
- 前端：原生 HTML 单文件，内嵌在 exe 中（`--add-data "index.html;."`）
- 桌面壳：pywebview（EdgeChromium），无需 Electron
- 启动流程：`launcher.py` → 起 FastAPI（自动找空闲端口）→ 打开 WebView 加载 `127.0.0.1:<port>`

## 注意事项

- 目标电脑需要 Microsoft Edge WebView2 Runtime（Win10/Win11 大多已预装）
- 如未安装，可从[微软官网](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)下载
- 数据库使用 WAL 模式，支持备份恢复
- 关闭窗口即退出进程；后端端口被占用时 `launcher.py` 会自动往后找 8000–8099 的空闲端口
