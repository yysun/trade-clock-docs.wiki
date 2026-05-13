---
title: "SPY 与 UVXY 联动读法"
type: "concept"
status: "active"
source_paths:
  - ".docs/spy-uvxy-linkage.md"
  - ".agents/skills/tradeclock/SKILL.md"
updated_at: "2026-05-13"
---

# SPY 与 UVXY 联动读法

## 事实

TradeClock 把 SPY 和 UVXY 当成短线风险偏好读数，而不是机械配对交易。SPY 反映指数价格方向，UVXY 反映短端波动与保护需求。两者通常负相关，但并不要求时时完全反向。

核心规则是：

- SPY 强、UVXY 弱：更干净的 risk-on。
- SPY 强、UVXY 也强：上行不够干净，常见于追高风险、后段挤压或防守需求未退。
- SPY 弱、UVXY 强：更干净的 risk-off。
- SPY 弱、UVXY 也弱：下跌紧迫性不足，容易变成弱跟随或假跌破。

## 解释

这个联动读法的价值不在于预测，而在于过滤错误的“单看价格”结论。举例说，SPY 在日高附近并不自动等于可以继续追；如果 UVXY 也在高位，TradeClock 会更倾向把它读成不稳定上涨，默认 `wait` 或 `trim_candidate`，而不是直接把趋势延续当成高质量机会。

## 使用原则

- 先对照 SPY 与 UVXY 各自的 VWAP 位置。
- 再看谁在逼近日高或日低。
- 再看量能是否扩张。
- 如果这组三者给出混合信号，优先降级到等待或减仓，而不是强行放大方向结论。

## 相关页面

- [[playbooks-and-entry-patterns]]
- [[safety-and-confidence]]
- [[tradeclock-overview]]