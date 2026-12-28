# today-learn-from-materials

```yaml
skill: learn-from-materials
repo: https://github.com/AlibabaDamo888/today-learn-from-materials
for: Today (todayai.cn) local skill
category: learning
what: "把一份长材料拆成可追溯的学习单元（原文定位 → 解释 → 关系 → 自测），再生成带出处标注的学习页。"
use_when:
  - "要把一本书/课件/长文真正学会，不只是摘要"
  - "要可追溯出处的知识笔记与自测题"
  - "要对比和检索已学的方法论"
not_for:
  - "只要一段摘要（用摘要类提示）"
  - "学术论文精读笔记（用 deep-paper-note）"
triggers:
  - "把这份材料讲透"
  - "做个学习页"
  - "从零学会这份 PDF"
  - "可追溯的笔记"
  - "把这本书拆成知识库"
skill_path: ~/.today/skills/user/learn-from-materials/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-learn-from-materials.git ~/.today/skills/user/learn-from-materials
commands:
  - "python3 scripts/verify_coverage.py --help"
  - "python3 scripts/pipeline.py --help"
input: "一份材料（PDF / Markdown / 文本）+ 学习目标"
output: "按覆盖度校验过的学习单元与知识页（Markdown / HTML），每条结论标出处"
runtime: "Python 3.10+（页面校验可选 node / playwright）"
upstream: https://github.com/dmoshehun-prog/learn-from-materials
upstream_stars: "1,713"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [dmoshehun-prog/learn-from-materials](https://github.com/dmoshehun-prog/learn-from-materials)（2026-12-28：1,713 ★ · MIT）。

上游 35 MB，其中 24 MB 是示例、9 MB 是演示图片，本仓库只取核心：`SKILL.md`（→ references）、`references/`、`scripts/`、`templates/`。自检脚本均为本地 Python，不联网。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-learn-from-materials.git ~/.today/skills/user/learn-from-materials
```

装好后说「把这份 PDF 讲透，我想能自己讲出来」，会先出学习单元计划，再逐单元产出带出处的笔记和自测题。

## 实测（2026-12-28，Today Linux 沙箱）

脚本为本地 Python：`python3 scripts/verify_coverage.py --help`、`pipeline.py --help` 可查用法；`references/`、`templates/`、`scripts/` 随仓（examples 与 assets 未搬）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
scripts/
templates/
```

## 致谢

- 上游：[dmoshehun-prog/learn-from-materials](https://github.com/dmoshehun-prog/learn-from-materials)

## 许可证

MIT，见 `LICENSE`。
