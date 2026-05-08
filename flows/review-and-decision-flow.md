---
title: "决策记录与复盘流程"
type: "flow"
status: "active"
source_paths:
  - ".docs/tradeclock-requirement.md"
  - ".agents/skills/tradeclock/scripts/log-decision.js"
  - ".agents/skills/tradeclock/scripts/generate-review.js"
  - ".agents/skills/tradeclock/scripts/lib/models.js"
  - ".agents/skills/tradeclock/references/workflow-contract.md"
  - ".agents/skills/tradeclock/references/validation.md"
updated_at: "2026-05-08"
---

# 决策记录与复盘流程

## 流程概览

1. 生成 checkpoint。
2. 如有需要，用户通过 `log-decision.js` 记录实际动作。
3. 在后续时间点提供新的 snapshot。
4. `generate-review.js` 读取目标 checkpoint。
5. 如果存在匹配 decision，则将其附加到 review。
6. 生成 review JSON 与 Markdown；若目标时间戳文件已存在则失败。
7. 使用 `validate-briefing.js` 校验 checkpoint/review/decision 工件。

## 事实

当前 Review 结构会引用原 checkpoint 的建议动作类别，并在可能时附上用户实际动作。Decision 则独立存储，不覆盖原始 checkpoint。validation 参考文档还明确了本地 smoke flow 会覆盖生成 checkpoint、记录 decision、生成 review、验证工件和拒绝重复写入。

## 解释

这条流程体现了 TradeClock 的核心纪律：建议、执行、复盘必须分层。只有这样，系统才能区分“判断是对的但用户没执行”和“判断本身就不够好”这两类问题。

## 相关页面

- [[review-and-decision-artifacts]]
- [[checkpoint-generation]]
- [[safety-and-confidence]]
