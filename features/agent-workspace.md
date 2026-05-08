---
title: "Agent 工作区结构"
type: "feature"
status: "active"
source_paths:
  - "AGENTS.md"
  - "README.md"
  - ".agents/skills/tradeclock/SKILL.md"
  - ".docs/plans/2026/05/08/plan-tradeclock-mvp.md"
updated_at: "2026-05-08"
---

# Agent 工作区结构

## 事实

当前仓库采用典型的 agent-first 工作区结构：

- `AGENTS.md`：全局工作规则。
- `.agents/skills/tradeclock/`：TradeClock 技能定义、规则、提示与脚本。
- `.docs/`：需求、计划、完成记录等工作流文档。
- `data/`：持久化运行工件。

`AGENTS.md` 进一步规定：脚本优先保持确定性；JSON 工件应先校验再写出 Markdown；持久数据按 `data/symbols/{SYMBOL}/{YYYY}/{MM}/{DD}/` 组织。

## 解释

这个结构的重点不是传统应用分层，而是“把 agent 需要理解的约束显式放在文件里”。TradeClock 的核心行为不是通过隐藏 prompt 驱动，而是通过技能、规则、脚本和文档共同定义。这使得新 agent 读完几个关键文件后，就可以理解项目边界与数据写入路径。

## 运行影响

- 根目录配置很轻，真正的执行入口在 [[script-cli]]。
- 产品规则优先来自 `AGENTS.md` 与 `SKILL.md`，而不是零散脚本内部注释。
- `.docs/` 中的 req/plan/done 不是用户手册，而是开发与验证轨迹。

## 相关页面

- [[tradeclock-overview]]
- [[script-cli]]
- [[data-layout]]
