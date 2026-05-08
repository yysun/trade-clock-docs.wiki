---
title: "数据布局"
type: "feature"
status: "active"
source_paths:
  - "README.md"
  - "AGENTS.md"
  - "data/README.md"
  - "data/symbols/README.md"
  - ".docs/reqs/2026/05/08/req-tradeclock-mvp.md"
  - ".docs/plans/2026/05/08/plan-tradeclock-mvp.md"
updated_at: "2026-05-08"
---

# 数据布局

## 事实

持久化数据采用“symbol first, date first”的结构：

```text
data/symbols/{SYMBOL}/
  memory.md
  {YYYY}/{MM}/{DD}/
    {HH-mm}-checkpoint.md
    {HH-mm}-checkpoint.json
    {HH-mm}-review.md
    {HH-mm}-review.json
    {HH-mm}-decision.md
    {HH-mm}-decision.json
```

其中 `memory.md` 是跨日维护文件，日期目录下存放当天各时间点的工件。文件名通过时间戳 + 工件类型区分。

## 解释

这个布局优先优化“按股票和日期检索”，而不是按类别检索。对 TradeClock 来说，最自然的问题通常是：“NVDA 在 2026/05/08 这天发生了什么？”而不是“所有 checkpoint 文件在哪里？”因此把类别编码进文件名，而把日期目录作为主容器更适合盘中复盘。

这与 WealthMap 在工作区层面保持一致，但在历史结构上做了适配：TradeClock 更强调单日、多时间点事件流。

## 检索影响

- 查看某股票某天：只需进入对应日期目录。
- 对照当日 checkpoint、review、decision：同目录即可横向浏览。
- 读取长期状态：回到 symbol 根目录看 `memory.md`。

## 相关页面

- [[checkpoint-record]]
- [[review-and-decision-artifacts]]
- [[checkpoint-generation]]
