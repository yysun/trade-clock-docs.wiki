---
title: "报告生成与 Watchlist 排名"
type: "feature"
status: "active"
source_paths:
  - "README.md"
  - ".agents/skills/tradeclock/scripts/README.md"
  - ".agents/skills/tradeclock/scripts/rank-watchlist.js"
  - ".agents/skills/tradeclock/scripts/generate-report-presentation.js"
  - ".agents/skills/tradeclock/scripts/lib/watchlist-ranking.js"
  - ".agents/skills/tradeclock/scripts/lib/report-presentation.js"
updated_at: "2026-05-13"
---

# 报告生成与 Watchlist 排名

## 事实

TradeClock 现在多了两类“汇报层”能力：

- `rank-watchlist.js`：读取 watchlist 中每个 symbol 的最新 checkpoint，并按 setup 成熟度与 R 质量排序。
- `generate-report-presentation.js`：把最新 checkpoint 或指定 `--checkpointTime` 之前的 checkpoint 组织成 Marp Markdown deck，输出到 `presentations/`。

watchlist 排名并不是简单按涨跌幅。`watchlist-ranking.js` 会同时看：

- `entryPattern.status` 对应的成熟度；
- `suggestedMove.category` 与 `confidence`；
- `positionPlan.maxRisk` 和 `sizeTier`；
- 量能是否干净；
- 标的是不是指数或 ETF，指数/ETF 会在同分时排前。

报告生成也不是只拼表格。`report-presentation.js` 会把 checkpoint 数据组织成叙事化 deck，包括 thesis、top focus、战术表、风险提醒和 presenter notes。

## 解释

这层能力把 TradeClock 从“生成单个工件”推进到“生成可汇报结论”。也就是说，系统不只是能回答某个 symbol 当前怎么看，还能先在 watchlist 中确定谁更值得看，再把这些 checkpoint 直接转成可讲述的 deck，交给 host 导出 PDF。

## 使用影响

- 批量 checkpoint 之后，可以先跑排名，再决定深入哪些 symbol。
- 当用户说“汇报一下当前情况”或“做个 SPY 报告”时，host 不需要自己拼装内容，应该直接走 deck 生成流程。
- `--checkpointTime` 让报告支持 replay，而不只是“当前最新”。

## 相关页面

- [[script-cli]]
- [[report-deck-generation]]
- [[checkpoint-record]]