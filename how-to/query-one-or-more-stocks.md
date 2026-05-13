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
  - ".agents/skills/tradeclock/scripts/rank-watchlist.js"
  - ".agents/skills/tradeclock/scripts/generate-report-presentation.js"
  - ".agents/skills/tradeclock/scripts/lib/models.js"
  - ".agents/skills/tradeclock/templates/suggested-next-move.md"
  - ".agents/skills/tradeclock/references/workflow-contract.md"
  - ".agents/skills/tradeclock/rules/safety.md"
updated_at: "2026-05-13"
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
- 如果你要一页或多页汇报稿，host 应基于最新 checkpoint 调用 `generate-report-presentation.js --symbol SYMBOL`

## 多只股票怎么问

你也可以在 host 里一次问多只：

- `AAPL 和 MSFT 什么情况`
- `看一下 DIS, TSLA, NVDA`
- `帮我比较 TD.TO、RY.TO、ENB.TO`

host 的职责是把这些自然语言表达统一整理成结构化 `symbols` 列表。

常见落地结果是：

- 如果要快速扫一遍，host 调用 `ask-symbol.js` 并传入结构化 `symbols`
- 如果需要每只都生成完整 briefing，host 会逐个调用 `brief-symbol.js`，或者先把 ready snapshot 写入 watchlist inbox，再调用 `generate-checkpoint.js --watchlist`
- 如果要先排序再看重点，host 可以在批量 checkpoint 之后调用 `rank-watchlist.js`
- 如果要做 watchlist 汇报，host 应调用 `generate-report-presentation.js --watchlist`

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
- 当前 playbook / entry pattern / position plan（如果该 symbol 已经有足够结构）

对于完整 briefing，则会带上更完整的 checkpoint 结构，包括：

- snapshot summary
- market memory
- tension / setup
- tactical insight
- suggested next move
- confidence
- review notes

## 这个系统会给出哪些建议

先区分两个层面：

- 一层是“输出契约支持哪些建议类别”。
- 另一层是“当前自动生成逻辑实际上会吐出哪些类别”。

### 输出契约支持的建议类别

TradeClock 的 `suggested next move` 当前支持 9 类：

- `wait`：先不动，等待更清晰的结构或确认。
- `watch`：继续观察，说明 setup 在形成，但还不值得立刻动作。
- `prepare`：开始准备，但仍然要把确认放在动作前面。
- `enter_candidate`：满足条件后可考虑进入的候选，不是立即执行命令。
- `add_candidate`：已有仓位前提下，可考虑加仓的候选。
- `trim_candidate`：已有仓位前提下，可考虑减仓的候选。
- `exit_candidate`：已有仓位前提下，可考虑退出的候选。
- `avoid`：当前环境不适合参与，规避比尝试更有纪律。
- `review_only`：信息不足或质量不够，只做记录和复查，不升级为动作判断。

无论是哪一类，只要它是一个完整建议，都应该同时带上：

- `reason`
- `confirmation`
- `invalidation`
- `risk`
- `avoid`
- `next review`

这也是为什么 TradeClock 的建议更像“战术提示卡”，而不是一句 `买入` 或 `卖出`。

### 当前自动生成逻辑实际会给出的建议

按现在代码里的短线启发式，自动生成 checkpoint / 简版回答时，已经会根据 tape 结构产出更宽的类别范围，包括：

- `wait`、`watch`、`prepare`
- `enter_candidate`
- `trim_candidate`
- `exit_candidate`
- `avoid`
- `review_only`

这说明系统已经不只是“先别乱动”的过滤器，也开始能在结构成熟时给出更具体的候选动作。但这些仍然是候选，不是执行命令。

### 这些建议怎么理解

- `review_only`：连“观察 setup”都还不够稳，先承认信息不足。
- `wait`：看到了一些东西，但更好的纪律是等确认，而不是抢跑。
- `watch`：setup 在发育，可以继续跟踪，但还没到准备动作的程度。
- `prepare`：结构开始变得可用，可以提前定义确认条件、失效条件和复查点。
- `enter_candidate`：确认出现后可考虑参与，通常会配套 playbook、size tier 和持有窗口。
- `trim_candidate` / `exit_candidate`：更适用于已有仓位的风险管理，而不是新开仓。

### 系统不会怎么表达

TradeClock 不应该把建议写成下面这种样子：

- 直接命令你买入或卖出
- 暗示结果有保证
- 省略风险或失效条件
- 在数据缺失时还给出高把握度动作

如果证据弱，系统应优先退回到 `wait`、`watch`、`avoid` 或 `review_only` 这类保守结果。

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
- [[understand-tradeclock-suggestions]]
- [[live-symbol-briefing]]
- [[reporting-and-watchlist-ranking]]
- [[script-cli]]