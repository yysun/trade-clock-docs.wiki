---
title: "Playbook 与 Entry Pattern"
type: "concept"
status: "active"
source_paths:
  - ".agents/skills/tradeclock/references/playbooks.md"
  - ".agents/skills/tradeclock/scripts/lib/models.js"
  - ".agents/skills/tradeclock/rules/output-format.md"
updated_at: "2026-05-13"
---

# Playbook 与 Entry Pattern

## 事实

TradeClock 目前内置三套盘中剧本：

- `Opening Drive Breakout`
- `Midday VWAP Reclaim`
- `Power Hour Resolution`

Checkpoint 不再只给动作类别，还会同时给：

- `playbook`：当前采用哪套盘中框架；
- `entryPattern`：结构是 developing、ready_on_confirmation、reduce_only 还是 flat_only；
- `positionPlan`：用 `1R` 语言表达仓位大小、加减规则、持有窗口和 attempt limit。

## 解释

剧本的作用不是替代判断，而是把“什么证据最重要、多久该证明、多久该失败”固定下来。这样同一个 `trim_candidate`，在开盘驱动和午间 VWAP 重夺场景里就不会被误读成同一回事。

Entry pattern 则进一步把结构压成盘中可以执行的读法，例如“首个拉回守住”或“失守后只剩 reduce only”。这让输出不只像结论，更像一张战术卡片。

## 对实盘读法的影响

- 看建议时，先看 playbook，再看 suggested move。
- 仓位语言统一成 `1R`，避免把系统输出误读成账户级指令。
- 同一天允许多次尝试，但前提是 pattern 先失效、再出现新的确认。

## 相关页面

- [[checkpoint-record]]
- [[reasoning-chain]]
- [[safety-and-confidence]]