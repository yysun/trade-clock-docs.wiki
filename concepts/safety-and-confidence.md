---
title: "安全边界与置信度"
type: "concept"
status: "active"
source_paths:
  - "AGENTS.md"
  - ".agents/skills/tradeclock/rules/safety.md"
  - ".agents/skills/tradeclock/rules/output-format.md"
  - ".agents/skills/tradeclock/references/playbooks.md"
  - ".docs/tradeclock-requirement.md"
  - ".docs/reqs/2026/05/08/req-tradeclock-mvp.md"
updated_at: "2026-05-13"
---

# 安全边界与置信度

## 事实

TradeClock 明确规定：

- 只做决策支持，不做自动执行。
- 不把建议写成命令或保证结果。
- 数据缺失、过期、矛盾、噪声大时必须降低置信度。
- 默认是短线盘中逻辑，除非额外 review，不应自然滑向隔夜持仓。
- `wait`、`watch`、`avoid`、`review_only` 都是合法结果。

置信度枚举为 `low`、`medium`、`high`，其中高置信度应当罕见。

## 解释

TradeClock 的安全性并不是靠简单免责声明堆出来的，而是体现在结构中：建议必须包含 confirmation、invalidation、risk、avoid；当前短线输出还要求 holding window、trade management 与 re-entry condition。换句话说，安全边界嵌入了输出格式本身。

## 对脚本层的影响

- `models.js` 会在关键信息不足时产生更保守的动作类别。
- `models.js` 会把仓位表达压成 `1R` 语言，避免把建议写成具体账户指令。
- playbook 会强制“应该多快证明、多快失败”，减少模糊持仓叙事。
- `validate-briefing.js` 会校验结构完整性与 Markdown 配对存在性。
- 规则文件 `rules/safety.md` 明确禁止保证式表达。

## 相关页面

- [[tradeclock-overview]]
- [[reasoning-chain]]
- [[checkpoint-record]]
- [[playbooks-and-entry-patterns]]
