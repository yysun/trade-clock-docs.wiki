---
title: "在 Agent Host 中使用 TradeClock"
type: "how-to"
status: "active"
source_paths:
  - "README.md"
  - "AGENTS.md"
  - ".agents/skills/tradeclock/SKILL.md"
  - ".agents/skills/tradeclock/scripts/README.md"
updated_at: "2026-05-08"
---

# 在 Agent Host 中使用 TradeClock

## 结论

TradeClock 从设计开始就是给 agent host 用的，不是让终端用户把 `.agents/skills/tradeclock/scripts/*.js` 当成主界面直接操作。

适用的 host 形态包括：

- Copilot
- Codex
- Gemini
- 其他能调用 skill / tool / script 的桌面端 agent
- 其他能调用 skill / tool / script 的 CLI agent

## 你应该怎么用

推荐的使用方式很简单：

1. 在 agent host 中直接用自然语言提问。
2. 让 LLM 先理解你的意图、symbol 数量、是否需要简版回答还是完整 briefing。
3. 由 host 或 skill 把请求转成结构化参数，例如 `symbol`、`symbols`、snapshot 文件路径、时间戳。
4. 再由脚本层执行确定性步骤，例如抓取 snapshot、生成 checkpoint、输出回答卡片。

换句话说，用户面对的是 host；脚本面对的是 host 传来的结构化输入。

## Desktop App 和 CLI 都可以

TradeClock 不要求固定在某一种交互壳里。

- 如果你在桌面 app 中使用 Copilot、Codex、Gemini，一般直接在聊天窗口提问即可。
- 如果你在 CLI agent 中使用它，做法也一样，区别只是你在命令行会话里提问，而不是在桌面聊天界面里提问。

共同点只有一个：自然语言入口在 host，不在 JS 脚本。

## 这和脚本层的边界是什么关系

脚本层的职责是“确定性执行”，不是“理解自然语言”。

例如：

- host 可以理解“DIS 什么情况”
- 但脚本真正接收的是 `symbol=DIS`

例如：

- host 可以理解“看一下 AAPL 和 MSFT”
- 但脚本真正接收的是 `symbols=[AAPL, MSFT]`

这条边界的好处是：

- 不同 host 可以共用同一套脚本执行层。
- 自然语言差异不会污染 JS 层。
- 测试可以稳定地围绕结构化输入编写。

同样因此，host 现在也应直接负责：

- 创建或维护 `data/watchlist.md`
- 创建 symbol 根目录与 `memory.md`
- 在 `data/snapshots/watchlist/` 写入 ready snapshot JSON
- 需要模板时复制 `watchlist-snapshot-template.json`

## 什么时候才直接运行脚本

直接运行 `node ...js` 主要用于：

- smoke test
- 本地验证
- 调试脚本行为
- 在 host 尚未接好之前做最小流程验证

这不是 TradeClock 的推荐产品入口。

## 最短理解模型

可以把整个系统理解成两层：

- 上层：agent host 负责理解你说的话。
- 下层：TradeClock 脚本负责把结构化输入变成 snapshot、checkpoint、review、decision 或简版回答。

## 相关页面

- [[script-cli]]
- [[live-symbol-briefing]]
- [[query-one-or-more-stocks]]