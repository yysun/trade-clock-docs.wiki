---
title: "Checkpoint 工件"
type: "entity"
status: "active"
source_paths:
  - ".docs/tradeclock-requirement.md"
  - ".docs/reqs/2026/05/08/req-tradeclock-mvp.md"
  - ".docs/plans/2026/05/08/plan-tradeclock-mvp.md"
  - ".agents/skills/tradeclock/scripts/lib/models.js"
  - ".agents/skills/tradeclock/references/workflow-contract.md"
updated_at: "2026-05-08"
---

# Checkpoint 工件

## 事实

Checkpoint 是 TradeClock 的核心实体，表示某个 symbol 在特定时间点的一次市场读取。需求、脚本模型和 workflow contract 都要求它至少包含：

- symbol
- checkpointTime
- timeframe
- session
- snapshot
- marketMemory
- changesSincePrevious
- tensions
- tacticalInsight
- suggestedMove
- confidence
- reviewNotes
- disclaimer

其中 `suggestedMove` 不只是动作类别，还应带上 reason、confirmation、invalidation、risk、avoid、nextReview 等可复核字段。脚本实现中，`buildCheckpointRecord` 会根据输入 snapshot 和前一个 checkpoint 计算变化、张力、建议动作与置信度。

## 解释

Checkpoint 不是单纯的市场快照。它是“观察 + 比较 + 解读 + 下一步建议”的组合工件。也正因为如此，TradeClock 的质量不只取决于 snapshot 数据完整性，还取决于是否能把上一次 checkpoint 的变化解释清楚。

## 结构意义

- `snapshot` 是证据层。
- `marketMemory` 与 `tensions` 是中间解释层。
- `suggestedMove` 是行动建议层。
- `reviewNotes` 为后续 [[review-and-decision-artifacts]] 留下明确复盘锚点。

## 相关页面

- [[reasoning-chain]]
- [[checkpoint-generation]]
- [[safety-and-confidence]]
