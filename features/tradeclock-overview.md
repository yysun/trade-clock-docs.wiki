---
title: "TradeClock 概览"
type: "feature"
status: "active"
source_paths:
  - "README.md"
  - "AGENTS.md"
  - ".agents/skills/tradeclock/SKILL.md"
  - ".agents/skills/tradeclock/references/playbooks.md"
  - ".docs/tradeclock-requirement.md"
  - ".docs/reqs/2026/05/08/req-tradeclock-mvp.md"
updated_at: "2026-05-13"
---

# TradeClock 概览

## 事实

TradeClock 是一个“文件优先”的战术型市场运行系统，目标不是给出自动交易命令，而是在盘中固定节奏下输出可复盘的 checkpoint、决策记录、事后 review，以及可汇报的 Marp deck。根文档明确它只做决策支持，不是财务建议，也不会自动执行交易。

需求文档把它的核心链路定义为：`Snapshot -> Market Memory -> Tension -> Tactical Insight -> Suggested Next Move -> Review`。这意味着系统不是直接从原始市场数据跳到“买/卖”，而是要求中间推理层层可见，并保留风险与失效条件。

当前 README 和 Skill 约定进一步明确：TradeClock 的推荐使用方式是在 Copilot、Codex、Gemini 这类 agent host 中运行，由 LLM 先理解自然语言，再把结构化参数交给脚本执行层。默认运行姿态是 `short_term_intraday`，意味着 5-15 分钟或事件驱动的观察周期、快速失效、以及默认不留隔夜仓。

## 解释

TradeClock 的真正价值不是“预测更准”，而是“在重复观察中保持纪律”。因此它的最重要输出不是高置信度结论，而是：当前发生了什么、和上次相比变了什么、现在该等待、准备、减仓还是退出、下一次该检查什么。这个定位与 [[reasoning-chain]]、[[safety-and-confidence]] 和 [[playbooks-and-entry-patterns]] 直接相关。

这也解释了为什么脚本层不再承担自然语言理解职责。TradeClock 把语言理解放在 host/LLM 层，把 snapshot fetch、checkpoint、review、decision、watchlist 排名和报告生成压缩成确定性脚本，以便在不同 host 中复用。

## 关键边界

- 长期投资判断属于 WealthMap，TradeClock 只处理短周期、盘中或小时级判断。
- 有效建议可以是 `wait`、`watch`、`avoid`、`review_only`，而不是必须产生动作。
- 当结构成熟时，也可以出现 `enter_candidate`、`trim_candidate`、`exit_candidate` 这类更明确但仍非执行命令的结果。
- 没有风险、无效化条件、或数据不足说明的建议，都不算完整输出。
- JS 脚本是 host 的内部执行单元，不是给终端用户直接操作的产品界面。

## 相关页面

- [[agent-workspace]]
- [[checkpoint-record]]
- [[script-cli]]
- [[reporting-and-watchlist-ranking]]
- [[live-symbol-briefing]]
- [[reasoning-chain]]
- [[safety-and-confidence]]
