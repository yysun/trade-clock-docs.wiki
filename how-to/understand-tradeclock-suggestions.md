---
title: "理解 TradeClock 建议类型"
type: "how-to"
status: "active"
source_paths:
  - "AGENTS.md"
  - ".agents/skills/tradeclock/SKILL.md"
  - ".agents/skills/tradeclock/templates/suggested-next-move.md"
  - ".agents/skills/tradeclock/references/workflow-contract.md"
  - ".agents/skills/tradeclock/rules/output-format.md"
  - ".agents/skills/tradeclock/rules/safety.md"
  - ".agents/skills/tradeclock/scripts/lib/models.js"
  - ".agents/skills/tradeclock/references/playbooks.md"
updated_at: "2026-05-13"
---

# 理解 TradeClock 建议类型

## 先看结论

TradeClock 的建议不是执行命令，而是 `suggested next move`。它的作用是告诉你：当前更有纪律的下一步是什么、还缺什么确认、哪里会失效、以及何时复查。

## 系统支持哪些建议

当前数据契约支持 9 类建议：

- `wait`：先等，不因为价格在动就急着动作。
- `watch`：继续观察，setup 在形成但还不够成熟。
- `prepare`：开始准备，先把确认条件和失效条件定义好。
- `enter_candidate`：若后续确认出现，可考虑进入。
- `add_candidate`：若已有仓位且条件继续改善，可考虑加仓。
- `trim_candidate`：若已有仓位且风险回报恶化，可考虑减仓。
- `exit_candidate`：若已有仓位且 setup 被破坏，可考虑退出。
- `avoid`：当前环境不值得参与，规避是更好的纪律。
- `review_only`：数据不足或质量不够，只做记录和复查。

## 当前自动模型实际会怎么落地

按当前启发式逻辑，自动生成的 checkpoint 和简版回答已经会根据盘面结构落到更宽的范围，包括 `enter_candidate`、`trim_candidate`、`exit_candidate` 与 `avoid`。也就是说，系统不再只是“先别乱动”的过滤器；它会在 playbook、entry pattern 和 position plan 都能自圆其说时，给出更明确的候选动作。

## 怎么读一条完整建议

一条完整建议不只看类别，还要一起看下面这些字段：

- `reason`：当前为什么偏向这一步。
- `confirmation`：什么出现以后，置信度才会上升。
- `invalidation`：什么出现以后，这个判断就不成立。
- `risk`：如果你过早行动，主要代价是什么。
- `avoid`：什么做法属于不够纪律。
- `next review`：下次该在什么时间点或条件下复查。

如果只看到一个 `wait` 或 `watch`，但没有这些配套字段，那就还不是 TradeClock 想要的完整输出。

在当前版本里，最好把建议和下面三层一起读：

- `playbook`：这是哪一种盘中结构。
- `entryPattern`：结构是否只是 developing、已经 ready_on_confirmation，还是只剩 reduce_only。
- `positionPlan`：仓位语言用 `1R` 表达，不直接映射到账户金额。

## 最常见的理解方式

- `review_only`：先承认信息不够，不强行得出动作结论。
- `wait`：先等确认，不抢跑。
- `watch`：继续跟踪，但现在仍偏观察而不是准备执行。
- `prepare`：可以开始画条件，但还不能把准备当成执行。
- `enter_candidate`：确认出现后才考虑进入，不等于现在立刻出手。
- `trim_candidate`：更强调保护已有延伸利润，常见于高位量能转弱或剧本进入去风险阶段。
- `exit_candidate`：结构或必须守住的参考位被破坏，优先退出而不是解释。

## 系统不会怎么说

TradeClock 不应该：

- 直接把建议写成买入或卖出命令。
- 暗示结果有保证。
- 省略风险、失效条件或复查点。
- 在数据不完整时还给出高把握度动作。

这和 [[safety-and-confidence]] 里的安全边界是一致的。

## 相关页面

- [[query-one-or-more-stocks]]
- [[use-in-agent-host]]
- [[safety-and-confidence]]
- [[reasoning-chain]]
- [[playbooks-and-entry-patterns]]