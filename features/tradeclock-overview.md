---
title: "TradeClock 概览"
type: "feature"
status: "active"
source_paths:
  - "README.md"
  - "AGENTS.md"
  - ".docs/tradeclock-requirement.md"
  - ".docs/reqs/2026/05/08/req-tradeclock-mvp.md"
updated_at: "2026-05-08"
---

# TradeClock 概览

## 事实

TradeClock 是一个“文件优先”的战术型市场运行系统，目标不是给出自动交易命令，而是在盘中固定节奏下输出可复盘的操作简报。根文档明确它只做决策支持，不是财务建议，也不会自动执行交易。

需求文档把它的核心链路定义为：`Snapshot -> Market Memory -> Tension -> Tactical Insight -> Suggested Next Move -> Review`。这意味着系统不是直接从原始市场数据跳到“买/卖”，而是要求中间推理层层可见，并保留风险与失效条件。

## 解释

TradeClock 的真正价值不是“预测更准”，而是“在重复观察中保持纪律”。因此它的最重要输出不是高置信度结论，而是：当前发生了什么、和上次相比变了什么、现在该等待还是准备、下一次该检查什么。这个定位与 [[reasoning-chain]] 和 [[safety-and-confidence]] 直接相关。

## 关键边界

- 长期投资判断属于 WealthMap，TradeClock 只处理短周期、盘中或小时级判断。
- 有效建议可以是 `wait`、`watch`、`avoid`、`review_only`，而不是必须产生动作。
- 没有风险、无效化条件、或数据不足说明的建议，都不算完整输出。

## 相关页面

- [[agent-workspace]]
- [[checkpoint-record]]
- [[reasoning-chain]]
- [[safety-and-confidence]]
