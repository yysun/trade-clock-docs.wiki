---
title: "报告 Deck 生成流程"
type: "flow"
status: "active"
source_paths:
  - "README.md"
  - ".agents/skills/tradeclock/SKILL.md"
  - ".agents/skills/tradeclock/scripts/README.md"
  - ".agents/skills/tradeclock/scripts/generate-report-presentation.js"
  - ".agents/skills/tradeclock/scripts/lib/report-presentation.js"
  - ".agents/skills/tradeclock/scripts/lib/watchlist-ranking.js"
updated_at: "2026-05-13"
---

# 报告 Deck 生成流程

## 流程概览

1. 确定是 watchlist 报告还是单个 symbol 报告。
2. 如果带 `--checkpointTime`，为每个对象选择该时间点或之前最近的 checkpoint；否则取最新。
3. watchlist 模式下读取 watchlist symbol，并对最新 checkpoint 做排序。
4. 从 checkpoint 提取 thesis、focus names、建议类别、playbook、entry pattern 与风险提示。
5. 生成 Marp frontmatter 与多页 Markdown 内容。
6. 写入 `presentations/` 下按时间命名的 deck。
7. 由 host 继续把 Markdown deck 导出为 PDF。

## 事实

`generate-report-presentation.js` 只是一个轻入口，真正的工作集中在 `lib/report-presentation.js`。这个库负责：

- 决定输出文件名；
- 选最新或 replay checkpoint；
- 组装 watchlist 与单 symbol 两种 deck 模板；
- 保证输出是可 brief 的叙事层，而不只是原始数据转储。

## 解释

这条流程把“汇报”从 agent 临时拼接回答，提升成了确定性工件生成。这样做的好处是：用户可以复核 deck 的来源，host 之间也能共享同一套报告结构，而不是每次都靠 prompt 临场组织。

## 相关页面

- [[reporting-and-watchlist-ranking]]
- [[checkpoint-generation]]
- [[data-layout]]