---
title: "Project Wiki"
type: "index"
status: "active"
last_commit: "c166164422826e381398f8a22dd1bdee1e76c1de"
updated_at: "2026-05-13"
---

# TradeClock 项目 Wiki

本 Wiki 以当前仓库 `HEAD` 提交内容为准，使用中文整理 TradeClock 的产品边界、短线盘中模型、工件结构、脚本入口与报告流程。

## 项目导航

### 功能页

- [[tradeclock-overview]]: 项目定位、产品边界与核心承诺。
- [[agent-workspace]]: AI 工作区结构、技能目录、文档目录与数据目录。
- [[script-cli]]: 确定性脚本入口、调用方式与主要职责。
- [[data-layout]]: `data/` 下的日期优先存储结构与检索优先级。
- [[reporting-and-watchlist-ranking]]: watchlist 排名、Marp 简报生成与 `presentations/` 输出。

### 实体页

- [[checkpoint-record]]: Checkpoint 结构、字段与生成目标。
- [[review-and-decision-artifacts]]: Review 与 Decision 工件的职责与差异。

### 流程页

- [[checkpoint-generation]]: 生成检查点简报的主流程。
- [[report-deck-generation]]: 从 checkpoint 到 Marp 报告 deck 的生成流程。
- [[review-and-decision-flow]]: 实际决策记录与后续复盘流程。
- [[live-symbol-briefing]]: 单个 symbol 从自动抓取 snapshot 到直接输出 briefing 的最短路径。

### How-To

- [[use-in-agent-host]]: 如何在 Copilot、Codex、Gemini 等 agent host 中使用 TradeClock。
- [[query-one-or-more-stocks]]: 如何查询一只或多只股票，并让 host 触发对应的结构化流程。
- [[understand-tradeclock-suggestions]]: 如何理解系统会给出的建议类别，以及当前自动模型实际会输出什么。

### 概念页

- [[reasoning-chain]]: Snapshot -> Market Memory -> Tension -> Tactical Insight -> Suggested Next Move -> Review 推理链。
- [[safety-and-confidence]]: 安全边界、风险优先与置信度约束。
- [[playbooks-and-entry-patterns]]: 三套内置盘中剧本、入场形态与 1R 仓位语言。
- [[spy-uvxy-linkage]]: SPY 与 UVXY 的联动读法，以及何时代表风险偏好确认或不稳定上涨。

## 本次 ingest 覆盖

- 已纳入根文档：`AGENTS.md`、`README.md`
- 已纳入需求与计划文档：`.docs/tradeclock-requirement.md`、`.docs/reqs/2026/05/08/req-tradeclock-mvp.md`、`.docs/plans/2026/05/08/plan-tradeclock-mvp.md`、`.docs/spy-uvxy-linkage.md`
- 已纳入技能与脚本文档：`.agents/skills/tradeclock/SKILL.md`、`.agents/skills/tradeclock/scripts/README.md`、`.agents/skills/tradeclock/references/workflow-contract.md`、`.agents/skills/tradeclock/references/validation.md`、`.agents/skills/tradeclock/references/playbooks.md`
- 已纳入模板文档：`.agents/skills/tradeclock/templates/suggested-next-move.md`、`.agents/skills/tradeclock/templates/watchlist-snapshot-template.json`
- 已纳入数据说明：`data/README.md`、`data/symbols/README.md`、`data/snapshots/watchlist/README.md`
- 已纳入新脚本与库：`rank-watchlist.js`、`generate-report-presentation.js`、`lib/watchlist-ranking.js`、`lib/report-presentation.js`
- 已纳入近期数据与输出：2026-05-13 的新增 checkpoint 工件、watchlist 排名输入，以及 `presentations/` 下的报告 deck。

## 当前重点变化

- 默认运行模式已经明确为 `short_term_intraday`：5-15 分钟或事件驱动检查、同日多次尝试必须等待新确认、默认收盘前平仓，除非另有 carry review。
- Checkpoint 结构扩展出 `operatingMode`、`playbook`、`entryPattern`、`positionPlan`，建议层不再只是动作类别，而是带有持有窗口、R 仓位、trade management 和 re-entry 条件的战术卡片。
- 脚本入口新增 watchlist 排名与报告生成能力：可以先按 setup 成熟度和 R 质量排序，再把最新 checkpoint 组合成 Marp deck 供 host 导出 PDF。
- SPY/UVXY 联动被单独整理为盘中风险偏好读法：SPY 强而 UVXY 也强，不再被读成干净风险偏好，而是偏向不稳定上涨或追高风险。
- `presentations/` 现在是派生输出目录，用于保存 watchlist 或单标的简报 deck；它依赖 checkpoint 历史，不替代 `data/symbols/` 作为正式记录。

## 说明

- Wiki 内容是对源码与文档的摘要，不替代原始文件。
- 当脚本、需求或数据结构演化后，应重新 ingest 并更新相关页面。
