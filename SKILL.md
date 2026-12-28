---
name: learn-from-materials
description: "从材料学：把书、PDF、课件、网页变成可追溯的知识库 + 交互学习页 + 同源 Markdown，区分「材料说的 / 我推的 / 外部核验的」。用户说「把这份材料讲透 / 做个学习页 / 帮我学会这份文档」时用。不用于只做摘要。"
metadata:
  version: "today.1"
  today:
    category: learning
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write, Bash"
---

# learn-from-materials（从材料学 · Today 改造版）

完整方法论读 `references/upstream-skill.md` 与 `references/` 下的流程文档（`quick-workflow.md`、`systematic-workflow.md`、`coverage-audit-schema.md` 等）。

## 何时用 / 何时不用

- **用**：要把一份书/课件/长文档真正学进去，产出可追溯出处的笔记、关系图和自测。
- **不用**：只要一段摘要；论文精读笔记（用 deep-paper-note）。

## 流程

1. **选深度模式**：`quick`（提纲 + 要点）/ `systematic`（单元切分 + 覆盖校验）。
2. **切单元**：按材料的自然结构（章/节）切，每个单元一个可验证的问题。
3. **写单元**：每单元固定三栏——材料原话（带定位）/ 自己的解释 / 推断或待核验（明确标注）。
4. **关系与自测**：列关系（因果、对比、前提）+ 3–5 道自测题（含答案定位）。
5. **覆盖校验**：`python3 scripts/verify_coverage.py` 检查覆盖率，缺的单元补上。
6. **交付**：Markdown 知识库为主；需要 HTML 学习页时按 `templates/` 出。

## 规则

- 材料说的、我推的、外部核验的，三色分明，不混写。
- 每个断言能回溯到原文位置。
- 宁少勿糊：覆盖校验没过的单元不标完成。
