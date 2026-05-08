---
title: "查询一只或多只股票"
type: "how-to"
status: "active"
source_paths:
  - "README.md"
  - ".agents/skills/tradeclock/SKILL.md"
  - ".agents/skills/tradeclock/scripts/README.md"
  - ".agents/skills/tradeclock/scripts/ask-symbol.js"
  - ".agents/skills/tradeclock/scripts/brief-symbol.js"
  - ".agents/skills/tradeclock/scripts/generate-checkpoint.js"
updated_at: "2026-05-08"
---

# 查询一只或多只股票

## 目标

这页说明的是：当你想问一只或多只股票“现在怎么看”时，应该怎样通过 agent host 发起请求，以及 host 背后通常会调用哪一类结构化流程。

## 一只股票怎么问

你可以直接在 host 里问：

- `DIS 什么情况`
- `AAPL 现在应该看什么`
- `帮我看一下 MSFT`

这里的关键不是句式，而是 host 最终要把你的问题解析成一个明确的 symbol。

常见落地结果是：

- 如果你要简版回答，host 调用 `ask-symbol.js` 并传入一个结构化 `symbol`
- 如果你要完整 briefing，host 调用 `brief-symbol.js`
- 如果你已经有 snapshot 文件，host 也可以调用 `generate-checkpoint.js`

## 多只股票怎么问

你也可以在 host 里一次问多只：

- `AAPL 和 MSFT 什么情况`
- `看一下 DIS, TSLA, NVDA`
- `帮我比较 TD.TO、RY.TO、ENB.TO`

host 的职责是把这些自然语言表达统一整理成结构化 `symbols` 列表。

常见落地结果是：

- 如果要快速扫一遍，host 调用 `ask-symbol.js` 并传入结构化 `symbols`
- 如果需要每只都生成完整 briefing，host 会逐个调用 `brief-symbol.js`，或者先把 ready snapshot 写入 watchlist inbox，再调用 `generate-checkpoint.js --watchlist`

## host 实际在做什么

无论你问一只还是多只，推荐流程都一样：

1. 识别 symbol。
2. 判断你要的是简版回答还是完整简报。
3. 把自然语言转换成结构化参数。
4. 调用确定性脚本。
5. 把结果重新组织成人能读的回答。

这意味着“查询股票”本质上是 host 编排流程，不是 JS 在做自然语言解析。

如果 host 选择自己准备 snapshot 文件，应直接写 `data/snapshots/watchlist/{SYMBOL}.json`。推荐从 `watchlist-snapshot-template.json` 复制，再把所有 `REQUIRED_*` 字段替换为真实值。

## 查询结果通常会长什么样

对于简版回答，当前系统更偏向输出一张操作卡片，核心会包含：

- 现在做什么
- 等什么确认
- 哪里失效
- 风险
- 避免什么
- 下次什么时候复查

对于完整 briefing，则会带上更完整的 checkpoint 结构，包括：

- snapshot summary
- market memory
- tension / setup
- tactical insight
- suggested next move
- confidence
- review notes

## 什么时候适合一只，什么时候适合多只

- 如果你在盯一个标的并准备做判断，优先单只查询。
- 如果你在 watchlist 中先筛选机会，优先多只查询。
- 如果多只里有一只值得继续深挖，再让 host 对单只触发完整 briefing。

## 限制

- symbol 识别依赖 host 的自然语言理解。
- 输出质量依赖实时 snapshot 是否可获取、缓存是否可用、以及市场上下文是否足够。
- 多只查询更适合先做筛选，不一定适合一次展开很长的完整报告。

## 相关页面

- [[use-in-agent-host]]
- [[live-symbol-briefing]]
- [[script-cli]]