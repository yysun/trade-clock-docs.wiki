---
title: "脚本入口与 CLI"
type: "feature"
status: "active"
source_paths:
  - "README.md"
  - ".gitignore"
  - ".agents/skills/tradeclock/scripts/README.md"
  - ".agents/skills/tradeclock/SKILL.md"
  - ".agents/skills/tradeclock/references/workflow-contract.md"
  - ".agents/skills/tradeclock/references/validation.md"
  - ".agents/skills/tradeclock/templates/watchlist-snapshot-template.json"
  - "data/README.md"
  - "data/snapshots/watchlist/README.md"
  - ".agents/skills/tradeclock/scripts/fetch-symbol-snapshot.js"
  - ".agents/skills/tradeclock/scripts/ask-symbol.js"
  - ".agents/skills/tradeclock/scripts/generate-checkpoint.js"
  - ".agents/skills/tradeclock/scripts/rank-watchlist.js"
  - ".agents/skills/tradeclock/scripts/generate-report-presentation.js"
  - ".agents/skills/tradeclock/scripts/brief-symbol.js"
  - ".agents/skills/tradeclock/scripts/generate-review.js"
  - ".agents/skills/tradeclock/scripts/log-decision.js"
  - ".agents/skills/tradeclock/scripts/validate-briefing.js"
  - ".agents/skills/tradeclock/scripts/lib/watchlist-ranking.js"
  - ".agents/skills/tradeclock/scripts/lib/report-presentation.js"
updated_at: "2026-05-13"
---

# 脚本入口与 CLI

## 事实

TradeClock 的确定性入口都位于 `.agents/skills/tradeclock/scripts/`：

- `fetch-symbol-snapshot.js`
- `ask-symbol.js`
- `generate-checkpoint.js`
- `rank-watchlist.js`
- `generate-report-presentation.js`
- `brief-symbol.js`
- `generate-review.js`
- `log-decision.js`
- `validate-briefing.js`

这些脚本是 agent host / skill 的内部执行单元，不是最终用户接口。脚本还支持用 `TRADECLOCK_ROOT` 指向测试或临时工作区，便于 smoke test 和本地验证。workspace 初始化、watchlist 维护、symbol memory 创建和 snapshot inbox 写入已明确改为 host 直接做文件操作。

## 解释

这套设计把“产品执行层”压缩为少量结构化脚本。LLM 负责理解自然语言，host 负责把 symbol、snapshot、动作等结构化参数传给脚本；脚本本身不再负责理解“DIS 什么情况”这类输入。

## 核心职责划分

- 实时输入：抓取盘中 snapshot，并在必要时复用短期缓存。
- 输入准备：由 host 直接写 `data/watchlist.md`、`data/snapshots/watchlist/{SYMBOL}.json` 和 symbol 根目录；若需要模板，复制 `watchlist-snapshot-template.json`。
- 生成：从 snapshot 输入构造 checkpoint/review/decision 工件；`generate-checkpoint.js --watchlist` 会批量读取 snapshot inbox、生成 ready checkpoint，并对结果做 watchlist 排名。
- 排序：`rank-watchlist.js` 基于每个 symbol 最新 checkpoint 的成熟度、R 质量和 ETF/指数优先级输出排序摘要。
- 报告：`generate-report-presentation.js` 读取最新或指定时间之前的 checkpoint，写出 watchlist 或单 symbol 的 Marp deck，供 host 再导出 PDF。
- 快捷回答：一条命令抓取 snapshot 并直接打印 briefing。
- 问答入口：接收 host 已解析好的 `symbol` 或 `symbols` 参数并输出简版答案。
- 校验：确保 JSON 结构与配对 Markdown 同步存在。

这里有两个新的仓库约束：`data/snapshots/watchlist/` 是脚本消费的 runtime input surface，不是 durable git history；`presentations/` 是派生报告输出目录，依赖 checkpoint 历史生成，但不替代 `data/symbols/` 作为正式运行记录。

## 当前契约

- LLM/host 负责理解自然语言，例如“DIS 什么情况”。
- 脚本负责结构化执行，例如接收 `symbol`、`symbols`、snapshot 文件路径、时间戳等。
- checkpoint、review、decision 是 append-only 工件；同一 symbol、时间戳和类型发生冲突时，脚本应该失败而不是覆盖历史。
- 报告请求应先生成 deck，再由 host 执行 PDF 导出；带 `--checkpointTime` 时属于 replay，而不是总取最新。
- `node ...js` 仍可用于 smoke test 和本地验证，但不再是推荐的产品入口。

这些脚本共同实现 [[checkpoint-generation]]、[[review-and-decision-flow]] 与 [[live-symbol-briefing]]。

## 相关页面

- [[agent-workspace]]
- [[checkpoint-generation]]
- [[reporting-and-watchlist-ranking]]
- [[report-deck-generation]]
- [[review-and-decision-flow]]
