---
title: "Checkpoint 工件"
type: "entity"
status: "active"
source_paths:
  - ".docs/tradeclock-requirement.md"
  - ".docs/reqs/2026/05/08/req-tradeclock-mvp.md"
  - ".docs/plans/2026/05/08/plan-tradeclock-mvp.md"
  - ".agents/skills/tradeclock/scripts/lib/models.js"
  - ".agents/skills/tradeclock/scripts/lib/render.js"
  - ".agents/skills/tradeclock/rules/output-format.md"
  - ".agents/skills/tradeclock/references/workflow-contract.md"
updated_at: "2026-05-13"
---

# Checkpoint 工件

## 事实

Checkpoint 是 TradeClock 的核心实体，表示某个 symbol 在特定时间点的一次市场读取。当前脚本模型和 workflow contract 要求它至少包含：

- symbol
- checkpointTime
- timeframe
- session
- operatingMode
- rawSnapshotReference
- snapshot
- marketMemory
- changesSincePrevious
- tensions
- playbook
- entryPattern
- positionPlan
- tacticalInsight
- suggestedMove
- confidence
- reviewNotes
- disclaimer

其中 `suggestedMove` 不只是动作类别，还应带上 `pace`、`reason`、`confirmation`、`invalidation`、`risk`、`avoid`、`nextReview`，以及当前短线模型里常见的 `timeHorizon`、`tradeManagement`、`reentryCondition`。`playbook`、`entryPattern` 与 `positionPlan` 则把“什么结构、用多大 R、多久该证明或失效”显式写进工件。脚本实现中，`buildCheckpointRecord` 会根据输入 snapshot 和前一个 checkpoint 计算变化、张力、建议动作、剧本、形态、仓位计划与置信度。

## 解释

Checkpoint 不是单纯的市场快照。它是“观察 + 比较 + 解读 + 下一步建议”的组合工件。现在这份组合又更靠近可执行的盘中框架：不是只说“看多/看空”，而是把当前属于哪个 playbook、形态是否成熟、仓位应该停留在 `0.25R` 试单还是只剩 `de_risk_runner` 都写清楚。

## 结构意义

- `snapshot` 是证据层。
- `marketMemory` 与 `tensions` 是中间解释层。
- `playbook`、`entryPattern`、`positionPlan` 是战术层。
- `suggestedMove` 是行动建议层。
- `reviewNotes` 为后续 [[review-and-decision-artifacts]] 留下明确复盘锚点。

## 相关页面

- [[reasoning-chain]]
- [[checkpoint-generation]]
- [[playbooks-and-entry-patterns]]
- [[safety-and-confidence]]
