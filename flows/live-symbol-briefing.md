---
title: "单个 Symbol 自动简报流程"
type: "flow"
status: "active"
source_paths:
  - "README.md"
  - ".agents/skills/tradeclock/scripts/README.md"
  - ".agents/skills/tradeclock/SKILL.md"
  - ".agents/skills/tradeclock/scripts/fetch-symbol-snapshot.js"
  - ".agents/skills/tradeclock/scripts/brief-symbol.js"
  - ".agents/skills/tradeclock/scripts/ask-symbol.js"
  - ".agents/skills/tradeclock/scripts/lib/live-snapshot.js"
  - "data/README.md"
updated_at: "2026-05-08"
---

# 单个 Symbol 自动简报流程

## 目标

这条流程描述的是 host/skill 如何把一个自然语言问题拆成结构化步骤：先由 LLM 解析 symbol，再抓市场 snapshot，生成 checkpoint，最后输出 briefing 或简版回答。

## 事实

当前新增了三层执行入口：

- `fetch-symbol-snapshot.js`：抓取单个 symbol 的实时盘中 snapshot，并写入 `data/snapshots/watchlist/{SYMBOL}.json`
- `brief-symbol.js`：抓 snapshot、生成 checkpoint、打印 briefing，一条命令完成
- `ask-symbol.js`：接收 host 已解析好的一个或多个 symbol，并输出更短的三段式回答卡片

如果 host 不需要实时抓取，也可以直接把结构化 snapshot JSON 写入 inbox；推荐直接复制 `watchlist-snapshot-template.json` 并替换所有 `REQUIRED_*` 字段后再进入 checkpoint 流程。

市场数据来源是 Yahoo Finance 的盘中 chart 接口。脚本会把原始图表数据压缩成 TradeClock 需要的字段，例如：

- `price`
- `dayHigh`
- `dayLow`
- `volumeCondition`
- `vwapState`
- `marketContext`
- `trendState`
- `rangeState`

抓取层现在还会：

- 对瞬时失败做重试
- 把最近一次 snapshot 缓存在 `data/cache/live-snapshots/`
- 在网络失败时回退到缓存，而不是直接中断

写入层现在会把数据分到两个不同区域：

- `data/snapshots/watchlist/`：给 checkpoint 生成流程读取的结构化 snapshot inbox
- `data/cache/live-snapshots/`：给实时抓取复用的短期缓存

## Host 调用模型

推荐顺序：

1. LLM 从用户问题中解析出一个或多个 symbol。
2. host 调用 `fetch-symbol-snapshot.js` 或 `brief-symbol.js` 获取实时 snapshot。
3. 如果需要简版回答，host 调用 `ask-symbol.js` 并传入结构化 `symbol` 或 `symbols`。
4. 如果需要完整工件，host 调用 `generate-checkpoint.js` 或直接使用 `brief-symbol.js` 输出的 briefing。

这个模型适用于桌面端和 CLI 形态的 agent host，不要求用户自己去运行 JS 文件。

对于多 symbol 批量场景，host 也可以先把多个 ready snapshot 写入 `data/snapshots/watchlist/`，再调用 `generate-checkpoint.js --watchlist`，而不是逐只单独触发。

## 解释

这条流程解决的不是“预测市场”，而是“把缺失的数据采集层补上”。此前 TradeClock 已经能从 snapshot 生成 briefing，但需要人工准备 snapshot JSON。现在脚本可以先抓取盘中事实，再喂给现有的 [[checkpoint-generation]] 流程；自然语言理解仍然放在 LLM 层，不下沉到 JS。

`ask-symbol.js` 的输出被压缩成更贴近实盘使用的三段式：

- 现在做什么
- 等什么确认
- 哪里失效

## 限制

- 它依赖外部行情接口可访问。
- 它生成的是 decision-support snapshot，不是完整交易数据终端。
- 如果外部数据缺失或异常，它会先尝试重试，再尝试短期缓存；只有缓存也不可用时才报错。
- `ask-symbol.js` 与 `brief-symbol.js` 接收的是结构化 symbol 输入，不负责自然语言解析。

## 相关页面

- [[script-cli]]
- [[checkpoint-generation]]
- [[reasoning-chain]]