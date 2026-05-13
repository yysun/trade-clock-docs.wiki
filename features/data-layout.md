---
title: "数据布局"
type: "feature"
status: "active"
source_paths:
  - "README.md"
  - "AGENTS.md"
  - ".gitignore"
  - "data/README.md"
  - "data/symbols/README.md"
  - "data/snapshots/watchlist/README.md"
  - ".agents/skills/tradeclock/templates/watchlist-snapshot-template.json"
  - ".agents/skills/tradeclock/references/workflow-contract.md"
  - ".agents/skills/tradeclock/scripts/README.md"
  - ".docs/reqs/2026/05/08/req-tradeclock-mvp.md"
  - ".docs/plans/2026/05/08/plan-tradeclock-mvp.md"
updated_at: "2026-05-13"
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

data/snapshots/watchlist/
  {SYMBOL}.json

data/cache/live-snapshots/
  {SYMBOL}.json

presentations/
  tradeclock-*.md
  tradeclock-*.pdf
```

其中 `memory.md` 是跨日维护文件，日期目录下存放当天各时间点的工件。文件名通过时间戳 + 工件类型区分。`data/snapshots/watchlist/` 是 host 写入结构化 snapshot 的收件箱，`data/cache/live-snapshots/` 用于短期缓存实时抓取结果，并按需创建；`presentations/` 则保存从 checkpoint 历史派生出来的汇报 deck。

当前约定进一步把三层边界拉清：

- `data/symbols/` 是 durable history，也是 append-only 系统记录。
- `data/snapshots/watchlist/` 是 runtime inbox，用来承接 host 写入或实时抓取后的待处理 snapshot。
- `data/cache/live-snapshots/` 是短期缓存，不属于正式历史。
- `presentations/` 是派生输出层，适合保存汇报稿和 PDF，不适合替代 review/decision 历史。

因此，snapshot inbox 目录本身和说明文件可以保留在仓库里，但里面的实时 `{SYMBOL}.json` 不应被当作长期历史持续提交。

## 解释

这个布局优先优化“按股票和日期检索”，而不是按类别检索。对 TradeClock 来说，最自然的问题通常是：“NVDA 在 2026/05/08 这天发生了什么？”而不是“所有 checkpoint 文件在哪里？”因此把类别编码进文件名，而把日期目录作为主容器更适合盘中复盘。

这与 WealthMap 在工作区层面保持一致，但在历史结构上做了适配：TradeClock 更强调单日、多时间点事件流。snapshot inbox 和 cache 目录把“运行时输入层”和“持久化历史层”分开，避免把临时抓取数据和正式工件混在一起。对于 host 来说，写入 inbox 的标准形状由 `watchlist-snapshot-template.json` 定义，而不是由初始化脚本生成；对 git 来说，应该重点保留 `data/symbols/` 下的 checkpoint/review/decision 历史，而不是每次刷新的 inbox 快照。

## 检索影响

- 查看某股票某天：只需进入对应日期目录。
- 对照当日 checkpoint、review、decision：同目录即可横向浏览。
- 读取长期状态：回到 symbol 根目录看 `memory.md`。
- 查看 host 准备好的输入：检查 `data/snapshots/watchlist/{SYMBOL}.json`，并对照模板确认是否仍有 `REQUIRED_*` 占位值。
- 查看近期实时抓取缓存：检查 `data/cache/live-snapshots/{SYMBOL}.json`。
- 查看可直接汇报的 deck：检查 `presentations/` 下按时间命名的 Marp Markdown 和导出 PDF。
- 当同一 symbol、时间戳和工件类型已存在时，应生成新的时间戳，而不是覆写已有历史。
- 如果要提交数据变更，优先提交 `data/symbols/` 下新增的时间戳工件和 `data/watchlist.md`，而不是提交 runtime inbox 的刷新结果。

## 相关页面

- [[checkpoint-record]]
- [[review-and-decision-artifacts]]
- [[checkpoint-generation]]
- [[live-symbol-briefing]]
