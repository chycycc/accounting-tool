# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

本地单机 Flask 记账工具，面向过磅称重场景：按「吨数 × 单价」计算金额。无构建步骤、无测试、无 lint，数据存于 `data.json`，前端资源全部本地离线（不引用任何 CDN）。界面与文档均为中文。

## 常用命令

```bash
pip install -r requirements.txt   # flask + openpyxl
python app.py                     # 启动，默认 debug（FLASK_DEBUG=1），监听 0.0.0.0:5000
FLASK_DEBUG=0 python app.py       # PowerShell: $env:FLASK_DEBUG='0'; python app.py
```

- 访问 http://localhost:5000 。没有自动化测试套件，改动后需手动启动服务验证接口/页面。
- 每次保存数据会自动在 `backups/` 生成 `data_<时间戳>.json` 备份，保留最近 20 份（`BACKUP_KEEP`）。调试写操作可先用 `git checkout data.json` 恢复。

## 架构

- **后端**：[app.py](app.py) 单文件，全部 API 与 Excel 导出都在这里。无数据库、无 ORM；每个请求调用 `load_data()` 读整个 JSON，修改后 `save_data(data)` 整体写回（写前自动备份）。`save_data` 是唯一的持久化入口。
- **前端**：[templates/index.html](templates/index.html) 单文件，HTML 结构 + 内联 `<script>`（原生 JS，无框架），通过 `fetch` 调用 `/api/*`。分三个 Tab：记录(`records`) / 报表(`report`) / 设置(`settings`)，用 `switchTab()` 切换，当前 Tab 存 `localStorage.activeTab`。
- **样式**：[static/style.css](static/style.css)。在 index.html 中以 `style.css?v=N` 引用，**修改 CSS 后需递增 `?v=` 版本号**以绕过浏览器缓存。
- **设计规范**：[design-system/accounting-tool/MASTER.md](design-system/accounting-tool/MASTER.md) 记录了实际落地的设计系统，修改 UI 前先阅读。关键约束：
  - 图标统一内联 SVG（Heroicons 线性风格），禁止 emoji 图标。
  - 主题色由 JS 中的 `ACCENT_PRESETS`（8 套预设，每套含浅色/深色两套色值 `a/h/on/dim/ring/pie`）通过 `applyAccent(id)` 内联覆盖 CSS 变量 `--accent*`；选择存 `localStorage.accent`，明暗主题存 `localStorage.theme`（默认 dark）。
  - **颜色/阴影/边框属性禁止参与 CSS transition**（CSS 变量切换会导致过渡卡死），只允许 `transform` 过渡。
  - 颜色/图表重绘：切换主题色或明暗主题时若已有图表实例，调用 `loadReport()` 重绘。图表色板取当前预设的 `pie` 数组；涨跌语义色固定不随 accent 变。

## 数据模型（data.json）

```json
{
  "prices": [150, 180, 300],              // 主业单价档位
  "records": { "2026-07": [ {id, date, raw, kg, price} ] },       // 主业记录，按 "YYYY-MM" 分月
  "extras_prices": [120],                 // 额外账本单价档位
  "extras_records": { "2026-10": [ {id, date, raw, kg, price} ] } // 额外账本记录
}
```

- `date` 是 `"M.D"` 简写（如 `"7.1"`、`"10.5"`），排序用 `date_sort_key`（按数值解析，不能字符串排）。`month` 键是 `"YYYY-MM"`，仅在主/额外各自的字典里。
- 金额不落库，始终由 `kg / 1000 * price` 实时计算。`kg` 是解析 `raw` 得到的汇总值，落库。
- 额外账本与主业**完全隔离**：独立单价、独立记录、独立月份；仅在报表汇总（`/api/report`、`/api/export_report` 的 `grand_amount`/当月合计列）和月度 Excel 导出右侧并排区域中合并展示。

## 原始数据解析（核心，双端重复实现）

`raw` 是过磅原始录入，如 `"750*5+422"`、`"670 800 670 670"`、`"183包"`。规则：`×/x` 视为 `*`；`N*M` 展开为 M 个 N；`N包`/`Nb` 按 40 包 = 1 吨换算为 `round(N/40*1000)` kg；`+` 分隔段，段内按空格/逗号分隔数字。

**同一套解析逻辑存在两份**：后端 `parse_raw_input`（[app.py:44](app.py#L44)，落库的权威值）和前端 `parseRaw`（[templates/index.html:1260](templates/index.html#L1260)，仅用于录入时的实时预览 kg）。修改解析规则时两处必须同步。

## API 约定

完整接口表见 [README.md](README.md)。要点：

- 记录更新接口（`PUT /api/records/<id>`、`PUT /api/extras/records/<id>`）接受 `raw`、`price`，以及可选的 `date`（号期）和 `month`（目标月份 `YYYY-MM`）；服务端重算 `kg`，`kg <= 0` 返回 400。**数据不变量：`date` 前缀必须等于所属月份的月数字**（如 `2026-11` 下只能是 `11.D`），改 `month` 时服务端同步改写号期前缀（日不变），日不能超过目标月天数；校验逻辑在 `normalize_date_for_month` / `update_record_in`（[app.py](app.py)）。
- 编辑/删除的撤销不设专门接口：前端用原有 `POST` / `/batch` 按原 `month/date/raw/price` 重新写入（记录 id 会变）。
- 批量添加（`POST /api/records/batch`、`POST /api/extras/records/batch`）会跳过无效行并返回 `skipped`/`skipped_items`，前端据此提示。
- 记录 `id` 是 `uuid4()[:8]`；所有按 id 的增删改都会**遍历所有月份**查找（id 全局唯一，不按月份限定）。
- Excel 导出（`/api/export` 月份、`/api/export_report` 年度）写的是**公式**（如 `=C2/1000`、`=SUM(...)`）而非计算结果，用 openpyxl 在内存生成。列偏移是手工硬编码的（如额外账本区从 H 列 `ex0=8` 开始，公式引用 `J/K/L/M` 列），改列布局时必须同步所有公式引用。
- 导入备份（`POST /api/import_data`）为整库覆盖，要求对象含 `records` 与 `prices`，并对旧备份补齐 `extras_prices`/`extras_records`。

## 前端要点

- 全局状态：`currentMonth`（主/额外页面共用）、`selectedPrice`、`extrasPrices` 等，均为模块级 `let` 变量。
- 批量录入弹窗支持同一天追加多档位行（行有 `rowKey`），工具条可「应用到全部 / 仅应用到空行」设置单价；额外账本的批量弹窗日期自由填写。
- 弹窗统一走 `showModal({title, body, confirmText, danger, onConfirm})` / `closeModal()` / `modalConfirmFn()`；`getActiveOverlay()` 用于 Esc 关闭最上层弹窗。
- 报表模块（总览、月度表、图表、单价饼图、TOP10、环比）可独立启停，配置存 `localStorage.reportConfig`。
- 数字动画 `animateNumber` 带 `setTimeout` 兜底；`prefers-reduced-motion` 已适配。
- 响应式断点 768 / 600 / 375px；移动端触控目标 ≥44px。

## 提交约定

- 提交信息使用中文，`feat:` / `fix:` 前缀（见 `git log`）。
- `data.json` 随仓库跟踪（含真实账目数据），对数据的改动会进入 diff；`backups/` 与 `__pycache__/` 已忽略。
