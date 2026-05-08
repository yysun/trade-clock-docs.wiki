---
title: "Project Wiki"
type: "index"
status: "active"
last_commit: "97281df77722222bda1037ee626802211a0ee6e4"
updated_at: "2026-05-08"
---

# TradeClock 项目 Wiki

本 Wiki 以当前仓库 `HEAD` 提交内容为准，使用中文整理 TradeClock 的产品目标、工作区结构、数据模型、脚本入口与主要运行流程。

## 项目导航

### 功能页

- [[tradeclock-overview]]: 项目定位、产品边界与核心承诺。
- [[agent-workspace]]: AI 工作区结构、技能目录、文档目录与数据目录。
- [[script-cli]]: 确定性脚本入口、调用方式与主要职责。
- [[data-layout]]: `data/` 下的日期优先存储结构与检索优先级。

### 实体页

- [[checkpoint-record]]: Checkpoint 结构、字段与生成目标。
- [[review-and-decision-artifacts]]: Review 与 Decision 工件的职责与差异。

### 流程页

- [[checkpoint-generation]]: 生成检查点简报的主流程。
- [[review-and-decision-flow]]: 实际决策记录与后续复盘流程。
- [[live-symbol-briefing]]: 单个 symbol 从自动抓取 snapshot 到直接输出 briefing 的最短路径。

### How-To

- [[use-in-agent-host]]: 如何在 Copilot、Codex、Gemini 等 agent host 中使用 TradeClock。
- [[query-one-or-more-stocks]]: 如何查询一只或多只股票，并让 host 触发对应的结构化流程。
- [[understand-tradeclock-suggestions]]: 如何理解系统会给出的建议类别，以及当前自动模型实际会输出什么。

### 概念页

- [[reasoning-chain]]: Snapshot -> Market Memory -> Tension -> Tactical Insight -> Suggested Next Move -> Review 推理链。
- [[safety-and-confidence]]: 安全边界、风险优先与置信度约束。

## 本次收录范围

- 已纳入根文档：`AGENTS.md`、`README.md`
- 已纳入需求与计划文档：`.docs/tradeclock-requirement.md`、`.docs/reqs/2026/05/08/req-tradeclock-mvp.md`、`.docs/plans/2026/05/08/plan-tradeclock-mvp.md`
- 已纳入技能与脚本文档：`.agents/skills/tradeclock/SKILL.md`、`.agents/skills/tradeclock/scripts/README.md`、`.agents/skills/tradeclock/references/workflow-contract.md`、`.agents/skills/tradeclock/references/validation.md`
- 已纳入模板文档：`.agents/skills/tradeclock/templates/suggested-next-move.md`、`.agents/skills/tradeclock/templates/watchlist-snapshot-template.json`
- 已纳入数据说明：`data/README.md`、`data/symbols/README.md`、`data/snapshots/watchlist/README.md`
- 已纳入仓库策略：`.gitignore`

## 当前重点变化

- 运行模型从设计起就是 host-first：用户通过 Copilot、Codex、Gemini 等 agent host 提问，脚本只接收结构化参数；最近更新的是这条边界在 README、Skill 和 Wiki 中的写法。
- 工作区初始化、watchlist 维护和 snapshot inbox 写入现在完全交给 host 文件 I/O；若需要模板，统一以 `watchlist-snapshot-template.json` 为准，不再依赖初始化或更新 wrapper 脚本。
- 确定性脚本层收敛为实时抓取、checkpoint/review/decision 生成、symbol 简答与校验；新增 workflow contract 与 validation 参考文档来固定输出契约和本地验证范围。
- 实时 snapshot 仍支持重试和缓存回退，但 `data/cache/live-snapshots/` 现在只作为按需创建的运行时缓存存在；持久化说明集中保留在 `data/README.md` 和脚本文档中。
- `data/snapshots/watchlist/` 被进一步明确为 runtime inbox：目录说明保留在仓库里，但 live `{SYMBOL}.json` 不再被视为 durable history；真正应持续进入 git 的是 `data/symbols/` 下按时间追加的工件。
- 最近一次 watchlist 批量运行为多个 symbol 新增了 15:55 / 16:00 checkpoint 工件，说明 append-only 历史已经覆盖到更完整的收盘前检查点。

## 说明

- Wiki 内容是对源码与文档的摘要，不替代原始文件。
- 当脚本、需求或数据结构演化后，应重新 ingest 并更新相关页面。
