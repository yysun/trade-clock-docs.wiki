---
title: "脚本入口与 CLI"
type: "feature"
status: "active"
source_paths:
  - "README.md"
  - ".agents/skills/tradeclock/scripts/README.md"
  - ".agents/skills/tradeclock/scripts/init-workspace.js"
  - ".agents/skills/tradeclock/scripts/add-symbol.js"
  - ".agents/skills/tradeclock/scripts/generate-checkpoint.js"
  - ".agents/skills/tradeclock/scripts/generate-review.js"
  - ".agents/skills/tradeclock/scripts/log-decision.js"
  - ".agents/skills/tradeclock/scripts/validate-briefing.js"
updated_at: "2026-05-08"
---

# 脚本入口与 CLI

## 事实

TradeClock 的确定性入口都位于 `.agents/skills/tradeclock/scripts/`：

- `init-workspace.js`
- `add-symbol.js`
- `list-symbols.js`
- `generate-checkpoint.js`
- `show-latest.js`
- `generate-review.js`
- `log-decision.js`
- `validate-briefing.js`

README 和脚本 README 都把这些脚本当作主要运行方式，而不是 npm 或其他包装层。脚本还支持用 `TRADECLOCK_ROOT` 指向测试或临时工作区。

## 解释

这套设计把“产品执行层”压缩为少量可直接调用的 Node 脚本。优点是调用路径短、便于 smoke test，也更符合 agent 工作流：知道脚本名、输入文件和输出路径即可复现流程。

## 核心职责划分

- 初始化：创建 `data/`、watchlist、symbol 根目录。
- 生成：从 snapshot 输入构造 checkpoint/review/decision 工件。
- 查询：展示最新工件。
- 校验：确保 JSON 结构与配对 Markdown 同步存在。

这些脚本共同实现 [[checkpoint-generation]] 与 [[review-and-decision-flow]]。

## 相关页面

- [[agent-workspace]]
- [[checkpoint-generation]]
- [[review-and-decision-flow]]
