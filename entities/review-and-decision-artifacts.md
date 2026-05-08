---
title: "Review 与 Decision 工件"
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

# Review 与 Decision 工件

## 事实

TradeClock 把“系统建议”和“用户实际动作”分开保存：

- Review：复盘某个 checkpoint 在之后的市场表现与判断质量。
- Decision：记录用户实际做了什么，例如 `waited`、`entered`、`watched_only`。

Review 工件至少包含 checkpoint 引用、后续 snapshot、outcomeStatus、assessment、confidenceReflection、riskReflection、lessons。Decision 工件至少包含 symbol、decisionTime、actualAction，以及可选的 checkpointReference 和 notes。

这两类工件和 checkpoint 一样，都是 append-only 时间戳文件；如果同一 symbol、时间戳和类型已存在，脚本应拒绝覆盖。

## 解释

这两个工件拆开保存是 TradeClock 的关键设计：系统建议不等于执行结果，用户行为也不应被写回 checkpoint 覆盖。这样做能让复盘真正关注“决策质量”，而不是只看价格涨跌。

## 设计价值

- 可以回答“系统当时建议什么？”
- 也可以回答“用户最后实际上做了什么？”
- 还能进一步判断：建议是否合理、用户是否偏离纪律、偏离后结果如何。

## 相关页面

- [[checkpoint-record]]
- [[review-and-decision-flow]]
- [[safety-and-confidence]]
