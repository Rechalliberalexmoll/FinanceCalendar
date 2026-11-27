# 📒 记账日历

本地记账日历系统：月历式记账 + 还款提醒 + 自动备份，数据全在本机，不联网、不上传。后端 FastAPI + SQLite，前端是**原生 HTML 单文件**，可用浏览器打开，也能打包成免安装的单文件 exe。

![界面截图](docs/screenshot.png)

> 截图使用示例数据。

## 功能

| 功能 | 说明 |
|------|------|
| 📅 月历视图 | 按日展示收支，130px 大格子，周末标红，今天高亮 |
| ➕ 记账 | 支出/收入切换，支持分类、项目、备注，支持复制粘贴带逗号的金额 |
| 🗣️ 自然语言记账 | 输入「昨天打车 23 块」交给本地 Ollama 解析成结构化记录；Ollama 不可用时退回正则解析 |
| 📊 统计 | 按月汇总（收入/支出/结余），右上角实时显示 |
| 🔔 还款提醒 | 设置每月固定还款，支持起止月份、金额、总欠款、颜色标记 |
| 🏦 本月待还款 | 日历下方卡片展示当月所有待还，可逐条勾选完成 |
| 💰 总待还统计 | 右上角显示所有未完成还款的累计金额（有总欠款按总欠款算，无则按月供×剩余月数） |
| 💾 备份恢复 | 启动时自动备份（仅数据有变化时，最多保留 30 份），支持手动备份和一键恢复 |
| 🌙 深色模式 | 一键切换深色/浅色主题，偏好记忆在 localStorage |
| 📱 响应式 | 700px 以下自动适配移动端布局 |
| 🔑 键盘快捷键 | Esc 关闭弹窗/面板，← → 切换月份 |

## 快速开始

需要 Python 3.12。

```bash
pip install -r requirements.txt
python -m uvicorn main:app --reload --port 8000
```

浏览器访问 http://localhost:8000 ，接口文档在 http://localhost:8000/docs 。

> ⚠️ **端口必须是 8000**：前端 `index.html` 里的 `const API = 'http://127.0.0.1:8000'` 是写死的，换端口跑会一直「加载中」并报 `ERR_CONNECTION_REFUSED`。要换端口得同时改这一行（或改成本地反代）。
> 若 8000 起不来并报 `WinError 10013`，说明该端口被系统保留/占用（Hyper-V 排除段等），`netsh int ipv4 show excludedportrange protocol=tcp` 可查看，改用别的端口并同步改前端常量即可。

## 桌面版（免安装）

```bat
run_desktop_dev.bat    :: 建 .venv + 装依赖 + 用 pywebview 打开原生窗口
build_onefile.bat      :: 打包成 dist\FinanceCalendar.exe
```

打包产物复制到任意 Windows 电脑即可运行。详见 [README_ONECLICK.md](README_ONECLICK.md)，目标机器需要 Microsoft Edge WebView2 Runtime（Win10/Win11 通常已预装）。

## 数据与备份

```
%APPDATA%\FinanceCalendar\
├── finance.db      # SQLite 数据库（WAL 模式）
└── backups\        # 自动/手动备份，最多 30 份
```

- 数据放在用户目录，替换 exe 或升级代码都不会覆盖
- 换电脑迁移：拷整个 `%APPDATA%\FinanceCalendar\` 目录即可
- 目录位置由环境变量 `APPDATA` 推导，所以想跑一份隔离的实例（测试/演示）时，临时改 `APPDATA` 指向别处就行，不会碰到真实账本

## 自然语言记账（可选）

`parser.py` 走本机 [Ollama](https://ollama.com/) 的 `/api/generate`，默认模型 `qwen2.5:7b`：

```bash
ollama pull qwen2.5:7b
```

装了别的模型就改 `parser.py` 里的 `DEFAULT_MODEL`。Ollama 没跑或返回不可解析时自动退回正则规则解析（金额、日期、分类关键词），功能不会中断。

## 项目结构

```
├── main.py              # FastAPI 主应用（路由 + 前端托管）
├── database.py          # SQLite 初始化、迁移、启动自动备份
├── schemas.py           # Pydantic 请求/响应模型
├── parser.py            # 自然语言解析（Ollama + 正则 fallback）
├── index.html           # 前端（月历 + 深色模式，单文件）
├── launcher.py          # 桌面版启动入口（起 FastAPI + pywebview 窗口）
├── run_desktop_dev.bat  # 桌面版开发启动
├── build_onefile.bat    # PyInstaller 单文件打包
├── requirements.txt     # Python 依赖
└── README_ONECLICK.md   # 桌面版打包说明
```

## API 接口

### 交易记录

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/transactions` | 查询（支持 `start_date` `end_date` `type` `category_id` `project_id`） |
| POST | `/transactions` | 新增（`date` 必填，`YYYY-MM-DD`） |
| GET | `/transactions/{id}` | 查看单笔 |
| PUT | `/transactions/{id}` | 编辑 |
| DELETE | `/transactions/{id}` | 删除 |

### 自然语言解析

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/parse` | 句子 → 结构化记录（不入库） |
| POST | `/parse/confirm` | 确认后写入 |

### 还款提醒

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/reminders` | 列出所有提醒 |
| POST | `/reminders` | 新增（`amount` 最低还款、`total_debt` 总欠款、`day_of_month` 1–28） |
| PUT | `/reminders/{id}` | 编辑 |
| DELETE | `/reminders/{id}` | 删除 |
| POST | `/reminders/{id}/done` | 标记某月已还 |
| DELETE | `/reminders/{id}/done?year_month=` | 取消标记 |
| GET | `/reminders/status?year_month=` | 获取指定月份还款状态 |
| GET | `/reminders/future-total` | 所有未还月份的累计待还总额 |

### 分类 & 项目

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | `/categories` | 列出 / 新增 |
| PUT/DELETE | `/categories/{id}` | 编辑 / 删除 |
| GET/POST | `/projects` | 列出 / 新增 |
| PUT/DELETE | `/projects/{id}` | 编辑 / 删除 |

### 统计

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/stats/monthly` | 按月汇总（`year` 参数） |
| GET | `/stats/category` | 按分类统计 |
| GET | `/stats/project` | 按项目统计 |

### 备份

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/backups` | 列出所有备份 |
| POST | `/backups` | 手动创建备份 |
| POST | `/backups/restore?filename=` | 从备份恢复 |

### 系统

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/` | 前端页面 |
| GET | `/health` | 健康检查（含数据库路径与数据目录） |
| GET | `/open-data-dir` | 打开数据目录（桌面版用） |

## 默认分类

**支出：** 餐饮、交通、购物、娱乐、居住、医疗、教育、通讯、其他支出

**还款：** 信用卡还款、花呗还款、贷款还款、其他还款

**收入：** 工资、奖金、投资、兼职、其他收入

## 常见问题

**页面一直「加载中」？** 多半是端口不对：前端写死连 `127.0.0.1:8000`，用 `--port 8765` 跑就连不上，控制台会看到 `ERR_CONNECTION_REFUSED`。

**exe 打开白屏？** 缺 WebView2 Runtime，从[微软官网](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)装一下。

**自然语言记账没反应？** 看 Ollama 是否在 `localhost:11434` 运行；没装也不影响，会自动退回正则解析。

**误删了记录？** 去 `%APPDATA%\FinanceCalendar\backups\`，页面右上角「备份」里可直接恢复。

## 技术栈

- **后端：** Python + FastAPI + SQLite（WAL）+ Uvicorn
- **前端：** 原生 HTML/CSS/JS 单文件，Apple 风格设计，无构建步骤
- **桌面壳：** pywebview（不用 Electron）
- **打包：** PyInstaller `--onefile --windowed`

## 许可

[MIT](LICENSE)
