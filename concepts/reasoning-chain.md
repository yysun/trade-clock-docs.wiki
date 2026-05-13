---
title: "推理链"
type: "concept"
status: "active"
source_paths:
  - "AGENTS.md"
  - ".agents/skills/tradeclock/SKILL.md"
  - ".agents/skills/tradeclock/references/playbooks.md"
  - ".docs/tradeclock-requirement.md"
updated_at: "2026-05-13"
---

# 推理链

## 事实

TradeClock 的统一推理链是：

```text
Snapshot -> Market Memory -> Tension -> Tactical Insight -> Suggested Next Move -> Review
```

这个顺序同时出现在 `AGENTS.md`、技能文档与需求文档中，是整个系统最重要的概念约束之一。

当前版本没有改动主链本身，但把 `Suggested Next Move` 层展开成了更细的战术结构：playbook、entry pattern、position plan 和 suggested move 共同构成“下一步”。

## 解释

推理链的意义在于强制分层：

- Snapshot：市场事实与证据
- Market Memory：当前状态摘要
- Tension：战术冲突或机会
- Tactical Insight：对下一窗口的解释
- Suggested Next Move：候选动作，以及支撑它的 playbook / entry pattern / position plan
- Review：事后质量判断

如果系统从 snapshot 直接跳到“现在买入”，那么中间层就不可复盘，也违反项目的安全边界。

## 设计后果

- 所有建议都应该能回溯到张力和证据。
- 所有仓位和持有窗口建议都应该能回溯到 playbook 与 pattern，而不是凭空写一个动作类别。
- 所有复盘都应该能回溯到先前建议与真实决策。
- 这个链条是 [[checkpoint-record]] 和 [[review-and-decision-artifacts]] 的共同基础。

## 相关页面

- [[tradeclock-overview]]
- [[checkpoint-record]]
- [[playbooks-and-entry-patterns]]
- [[review-and-decision-artifacts]]
