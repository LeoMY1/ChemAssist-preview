# ChemAssist Preview

**Live Site / 线上预览**：[https://leomy1.github.io/ChemAssist-preview/](https://leomy1.github.io/ChemAssist-preview/) · [Interactive Demo 目录](https://leomy1.github.io/ChemAssist-preview/#/demo)

Public read-only GitHub Pages preview for **ChemAssist** — featuring a bilingual (`EN | 中`) landing page, full four-module interactive chemical patent workbench, accelerated extraction replay, and on-demand PDF.js evidence bounding-box highlighting.

ChemAssist 化学专利提取结果的公开只读静态预览站点，托管于 GitHub Pages（支持中英文切换首页、四模块交互工作台、提取过程回放与原件 PDF 框选定位）。

## Included Patents / 包含案例

- **CN110981803B**（snapshot `3209114-37-completed-2701d3efcdb8`）：251 structure images / 张结构图、42 replay frames / 帧历史回放、source public patent PDF & sanitized exports（results.json / activities.csv）
- **US10461258B2**（snapshot `3209114-32-completed-220f1ad505e0`）：242 structure images / 张结构图、36 replay frames / 帧历史回放、source public patent PDF & sanitized exports（results.json / activities.csv）
- **CN114008037B**（snapshot `3d18216-88-completed-f688d33685ee`）：1509 structure images / 张结构图、95 replay frames / 帧历史回放、source public patent PDF & sanitized exports（results.json / activities.csv）

## Scope & Boundaries / 说明与边界

- This repository stores only static frontend build outputs and sanitized frozen snapshots of publicly granted patents—no application source code, credentials, model configs, or local runtime directories.
- 本仓库仅包含前端静态构建产物与脱敏后的公开专利冻结快照，不包含应用源码、凭据、模型配置或本机运行目录。
- Browsing, filtering, replay, and PDF inspection all run locally in your browser with zero file uploads and zero LLM or [UniParser](https://uniparser.dp.tech/) API calls.
- Displayed record counts reflect stored record IDs; scientific conclusions should always be verified against the original patent PDF.
