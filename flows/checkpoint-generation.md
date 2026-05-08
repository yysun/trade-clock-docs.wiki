---
title: "检查点生成流程"
type: "flow"
status: "active"
source_paths:
  - ".docs/plans/2026/05/08/plan-tradeclock-mvp.md"
  - ".agents/skills/tradeclock/scripts/generate-checkpoint.js"
  - ".agents/skills/tradeclock/scripts/lib/models.js"
  - ".agents/skills/tradeclock/scripts/lib/paths.js"
  - ".agents/skills/tradeclock/scripts/lib/render.js"
updated_at: "2026-05-08"
---

# 检查点生成流程

## 流程概览

1. 读取 symbol 与 snapshot 输入。
2. 根据 symbol 和时间查找前一个 checkpoint。
3. 规范化 snapshot。
4. 计算 `changesSincePrevious`。
5. 推导 `tensions`、`suggestedMove`、`confidence`。
6. 构造 checkpoint JSON。
7. 校验 JSON 结构。
8. 渲染配对 Markdown。
9. 写入 `data/symbols/{SYMBOL}/{YYYY}/{MM}/{DD}/`。

## 事实

当前脚本 `generate-checkpoint.js` 支持三种入口来源：

- 单个 symbol + 单个 snapshot 文件
- 小型 watchlist + snapshot 目录
- 由 `brief-symbol.js` 先自动抓取盘中 snapshot，再把结果交给 `generate-checkpoint.js`

写入顺序是先 JSON 后 Markdown，符合 `AGENTS.md` 中“先校验 JSON 再写 Markdown”的约束。

## 解释

这个流程把不稳定的“市场解读”控制在中间几步，把输入规范化、路径选择和文件写入尽量做成确定性逻辑。这样即使以后更换推理方式，工件结构和数据路径仍然稳定。

## 相关页面

- [[checkpoint-record]]
- [[data-layout]]
- [[live-symbol-briefing]]
- [[script-cli]]
- [[reasoning-chain]]
