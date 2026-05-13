---
title: "检查点生成流程"
type: "flow"
status: "active"
source_paths:
  - ".docs/plans/2026/05/08/plan-tradeclock-mvp.md"
  - ".agents/skills/tradeclock/scripts/README.md"
  - ".agents/skills/tradeclock/scripts/generate-checkpoint.js"
  - ".agents/skills/tradeclock/scripts/lib/checkpoint-generation.js"
  - ".agents/skills/tradeclock/scripts/lib/models.js"
  - ".agents/skills/tradeclock/scripts/lib/paths.js"
  - ".agents/skills/tradeclock/scripts/lib/render.js"
  - ".agents/skills/tradeclock/references/playbooks.md"
  - ".agents/skills/tradeclock/references/workflow-contract.md"
  - ".agents/skills/tradeclock/templates/suggested-next-move.md"
updated_at: "2026-05-13"
---

# 检查点生成流程

## 流程概览

1. 读取 symbol 与 snapshot 输入。
2. 在 watchlist 模式下，先扫描 `data/watchlist.md` 与 snapshot inbox，并报告缺失文件或仍是模板的 symbol。
3. 根据 symbol 和时间查找前一个 checkpoint。
4. 规范化 snapshot。
5. 计算 `changesSincePrevious`。
6. 推导 `tensions`、`suggestedMove`、`playbook`、`entryPattern`、`positionPlan` 与 `confidence`。
7. 构造 checkpoint JSON。
8. 校验 JSON 结构。
9. 渲染配对 Markdown。
10. 以 append-only 方式写入 `data/symbols/{SYMBOL}/{YYYY}/{MM}/{DD}/`；若目标文件已存在则失败。

## 事实

当前脚本 `generate-checkpoint.js` 支持三种入口来源：

- 单个 symbol + 单个 snapshot 文件
- 小型 watchlist + snapshot 目录
- 由 `brief-symbol.js` 先自动抓取盘中 snapshot，再把结果交给 `generate-checkpoint.js`

核心生成逻辑已经收敛到共享库 `scripts/lib/checkpoint-generation.js`，因此单 symbol、watchlist 和 live brief 会复用同一套 checkpoint 构造规则。写入顺序是先 JSON 后 Markdown，符合 `AGENTS.md` 中“先校验 JSON 再写 Markdown”的约束。watchlist 模式下，生成结束后还会对 ready checkpoint 按成熟度和 R 质量做排序，供后续 [[report-deck-generation]] 和汇报流程复用。

## 解释

这个流程把不稳定的“市场解读”控制在中间几步，把输入规范化、路径选择和文件写入尽量做成确定性逻辑。这样即使以后更换推理方式，工件结构和数据路径仍然稳定。新增的 playbook 参考文档、workflow contract 和 suggested-next-move 模板，则把 checkpoint 输出字段、剧本语义和建议段落的最低结构要求显式固定下来。

## 相关页面

- [[checkpoint-record]]
- [[data-layout]]
- [[live-symbol-briefing]]
- [[reporting-and-watchlist-ranking]]
- [[script-cli]]
- [[reasoning-chain]]
