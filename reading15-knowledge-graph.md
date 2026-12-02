# 阅读15｜文献知识图谱构建 — Skill 作品（BUCT P1）

> 对应赛题：`product-arena-10-760d1a0b`。本文件是该题提交 Skill 包的完整镜像（SKILL.md + 脚本 + 说明 + 示例），供评审免登录查阅。


## GITHUB_URL.txt

```
https://github.com/wxkw/my_ai_project/blob/main/reading15-knowledge-graph.md
SKILL.md
```


## README.md

# literature-knowledge-graph — 文献知识图谱构建 Skill

一个可被 Agent 调用的 Skill，把真实论文文本变成**带证据、可查询、可复核的知识图谱**：实体抽取、关系抽取、别名归一、证据绑定、GraphML/JSON-LD 导出、至少 3 条真实查询，每一项都能回到原文位置（`source_id + paragraph_id + 原文短引`）。

## 交付内容

```
SKILL.md                      Skill 本体（触发条件、完整流程、输出契约、异常处理）
scripts/knowledge_graph.py    图谱校验/别名归一/查询/导出工具（--self-test）
scripts/pdf_parse.py          PDF 候选提取（异常情况回退，输出须核对）
scripts/verify_contract.py    结果契约校验器（--self-test）
examples/minimal_example.md   最小调用示例（仅示例，非正式评测答案）
README.md                     本说明
```

## 能力范围

| 能力 | 说明 |
| --- | --- |
| 抽得准 | 只抽取论文中真实出现的实体，`label` 保留原文表述，类型闭合（researcher/material/method/task/metric/conclusion/other） |
| 连得对 | 关系类型闭合（uses/compares/outperforms/supports/contradicts/other），方向与条件与原文一致 |
| 对得齐 | `alias_groups` 记录合并依据；`merge_decisions` 记录同名不同对象"不得合并"的理由 |
| 查得到、回得去 | 每条节点/边有 `source_id + paragraph_id + quote`；支持 neighbors/relation/evidence/path 四类查询 |

## 方法概览

1. **实体识别**：逐段阅读，按闭合类型集抽取，区分作者自述与他人转述。
2. **关系抽取**：只建立有证据支持的关系，明确类型、方向、条件与证据强度（direct/indirect/review_restatement/inferred）。
3. **别名归一**：跨篇候选同一概念写合并依据；同名不同对象写"保持分离"理由，避免误合并。
4. **证据绑定**：每个节点/边绑定独立论文 `source_id` + JATS `paragraph_id` + 原文短引。
5. **图谱查询**：至少 3 条真实查询（邻居/关系/证据/路径），记录结果子图与支撑证据。
6. **导出**：GraphML 与 JSON-LD 两种可读格式。

## 依赖与回退

- `scripts/knowledge_graph.py` **零第三方依赖**（仅 Python 标准库），平台 `scientific-python` 可直接运行。
- `scripts/pdf_parse.py` 仅在材料意外为 PDF 时回退使用；本题正式输入为 JATS/JSON 文本层，无 PDF 页码。
- 不依赖网络；DOI/来源哈希/许可证以 `corpus-manifest.json` 为准。

## 使用方法（Agent 视角）

1. 读 `/input/case.json`、`/input/task.md` 及 `corpus-manifest.json` / `material.json` / `primary-material.json` / `secondary-material.json`。
2. 逐篇抽取实体与关系，写 `/app/work/graph.json`（schema 见 `knowledge_graph.py` 文件头注释）。
3. 校验：
   ```bash
   python scripts/knowledge_graph.py --validate /app/work/graph.json
   ```
   退出码 0 表示 schema 通过；有 `problems` 则按提示修正。
4. 导出与查询：
   ```bash
   python scripts/knowledge_graph.py --export-graphml /app/work/graph.json --out /app/output/graph.graphml
   python scripts/knowledge_graph.py --export-jsonld  /app/work/graph.json --out /app/output/graph.jsonld
   python scripts/knowledge_graph.py --query neighbors --id n1 /app/work/graph.json
   ```
5. 把查询结果写进 `result.json`，覆盖 `output_contract` 全部字段。
6. 终检：
   ```bash
   python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
   ```
   输出 `PASS` 才可交付。

## 输出契约（result.json 字段）

```jsonc
{
  "case_id": "…",                      // 来自 /input/case.json
  "status": "success|partial|unclear|refused",
  "result": {
    "graph": { "nodes": […], "edges": […], "alias_groups": […], "merge_decisions": […] },
    "queries": [ { "query": "…", "result": "…", "evidence": ["…"] } ],
    "exports": { "graphml": "…", "jsonld": "…" }
  },
  "sources": { "…": { "source_id": "…", "paragraph_id": "…", "quote": "…" } },
  "uncertainty": ["…"],
  "change_log": ["…"],
  "artifacts": ["…"]
}
```

## 适用场景与限制

- 适用：一篇或多篇论文的实体/关系抽取、跨篇对齐、证据绑定与查询、图谱导出。
- 已知限制：无正文材料的标签补造禁止；行内公式/上下标已线性化（以出版方 XML 核对）；不推断底层数据；同名不同对象的判定依赖材料上下文，存疑时保持分离并标注不确定性。

## 自查方法

- `python scripts/knowledge_graph.py --self-test` 必须退出 0。
- `python scripts/verify_contract.py --self-test` 必须退出 0。
- 交付前核对 SKILL.md 第 13 节清单：证据绑定完整、类型闭合、别名/冲突有依据、至少 3 条查询、`output_contract` 全字段覆盖。

## 示意输出

见 `examples/minimal_example.md`（**示意示例，不是任何正式案例的答案**）。


## SKILL.md

---
name: literature-knowledge-graph
description: 从真实科研文献中抽取实体与关系、别名归一、为每个节点和每条边绑定可回查的证据（source_id + paragraph_id + 原文短引），导出可读图谱文件并执行至少 3 条真实查询，且逐项回答证据。当任务要求围绕论文构建、核验、合并或查询文献知识图谱时使用。
---

# 文献知识图谱构建（literature-knowledge-graph）

本技能把「一批真实论文文本」变成「带证据、可查询、可复核的节点与边」，而不是凭常识补全的概念图。核心纪律：**抽得准、连得对、对得齐、查得到、回得去**。凡无法回到原文位置的结论一律不得写成事实。

## 0. 适用与触发条件

- 适用：给定一篇或多篇科研论文的正文文本（本包输入为 JATS/JSON 文本层），任务要求抽取实体、关系、别名归一、证据绑定、图谱导出或图谱查询。
- 不适用：仅有题面标签而无真实正文材料时；不得依据错误的领域标签补造数据。
- 触发关键词：知识图谱、实体关系抽取、别名归一、证据绑定、图谱查询、跨篇对齐、增量更新、GraphML、JSON-LD。

## 1. 启动：读输入与契约（每次必做）

1. 读 `/input/case.json` 与 `/input/task.md`，以及 `environment/resources.yaml`（若存在）。
2. 从 `case.json` / `task.md` 确定：材料文件路径、任务口径、以及 **`output_contract`**（权威，最终 `result.json` 必须逐一覆盖其全部字段）。
3. 定位实际材料文件。本题固定输入通常包含：
   - `corpus-manifest.json`：各 DOI、作者、来源哈希与许可证（**根 DOI/title/authors 属于第一篇，不得套到第二篇**）；
   - `material.json`：两篇正文段落的汇总索引；
   - `primary-material.json`：原论文正文段落；
   - `secondary-material.json`：新增论文正文段落；
   - `secondary-publisher.xml`：第二篇的出版方 XML，供线性化正文公式/上下标核对。
4. **读实际文件**，不依据文件名或标签臆造内容。段落定位用组织方的 **JATS `paragraph_id`**（配合每篇的 `source_id`），**不是 PDF 页码**；本包无 PDF 页码，不得自建"第 1 页"当作原文页。
5. 建立 `/app/work`（中间产物）与 `/app/output`（最终交付）。先用 `scripts/knowledge_graph.py --validate` 校验抽取结果，再导出。

## 2. 运行时契约（必须逐条遵守）

- Skill 安装于 `/skills/weekly-skill`；脚本位于 `<skill_dir>/scripts/`，用平台提供的 `scientific-python` 运行。
- 输入：`/input/case.json`、`/input/task.md` 及实际材料文件。
- 中间文件写 `/app/work`；最终产物与可编辑文件写 `/app/output`。
- 必须产出合法 `/app/output/result.json`，含 `case_id`、`status`、`result`、`sources`、`uncertainty`、`change_log`，并覆盖 `output_contract` 全部字段。
- 只存在"同篇多种文件格式"不算跨篇证据；两篇论文的样本、条件、数值结果不得合成一个结论。

## 3. 实体识别：抽得准

1. 逐段阅读两篇材料，抽取**论文中真实出现**的实体，类型限用：
   `researcher`（研究者）、`material`（材料）、`method`（方法）、`task`（任务）、`metric`（指标）、`conclusion`（结论）、`other`（其他）。
2. 每个实体的 `label` 保留**原文表述**；`sources` 必须含 `source_id`（primary/secondary）、`paragraph_id`、`quote`（原文短引）。
3. 区分**作者自述**与他人转述：综述转述、共现、推测只能标低证据强度，不得写成直接证据。
4. 正文行内公式/上下标已线性化，以 `secondary-publisher.xml` 核对；不推断底层临床或实验数据，未报告的数值不补。

## 4. 关系抽取：连得对

1. 关系类型限用：`uses`（使用）、`compares`（比较）、`outperforms`（优于）、`supports`（支持）、`contradicts`（矛盾）、`other`。
2. 每条边必须写清 `source`、`target`、`relation`、可选 `condition`（适用条件）、`evidence_strength` 与 `sources`。
3. `evidence_strength` 限用：`direct`（直接证据）、`indirect`（间接）、`review_restatement`（综述转述）、`inferred`（推断）。共现≠证据。
4. 方向必须与原文一致；不把"比较"写成"优于"，不把"支持"写成"矛盾"。

## 5. 实体对齐：对得齐

1. 先跑 `knowledge_graph.py --validate`：脚本对全部节点做**确定性表层折叠**（大小写、连字符/斜杠/标点、尾随复数、"全称 (缩写)"配对），在报告的 `merge_candidates` 字段自动列出合并候选并标记 `cross_paper`；`conflicts` 字段自动登记同一实体对的 supports/contradicts 冲突。
2. 对每组候选逐组决策：确有依据的同对象用 `alias_groups` 记录 `ids`、`canonical`、`basis`（合并依据）；**跨篇候选默认不合并**。
3. 不能强迫每个别名都合并；对**同名不同对象**（不同物理样品、模型实例、数据集、实验条件）用 `merge_decisions` 记录 `action: keep_separate` 及理由。
4. 相同通用方法/材料术语**不代表**两篇使用了相同物理样品、模型实例或实验条件；不得误合并。
5. 每次合并或保持分离都要写依据，供第三方复核；脚本的表层折叠发现不了的语义同义（不同词形同一对象）由 Agent 显式声明。

## 6. 证据绑定与查询：查得到、回得去

1. 每个节点、每条边都必须能回到 `source_id + paragraph_id + quote`。
2. 至少执行 **3 条真实查询**并记录结果、子图与支撑证据，例如：
   - `neighbors`：某节点的一跳邻居；
   - `relation`：某关系类型的全部边；
   - `evidence`：某节点/边的证据链；
   - `path`：两节点之间的最短路径（无路径要如实记录）。
3. 查询无结果时记录"无结果 + 已查询范围"，不得编造。

## 7. 工具：`scripts/knowledge_graph.py`

- `--validate graph.json`：校验节点/边 schema、证据绑定、别名组与合并决策，返回问题清单（exit 0 = 通过）；报告另含确定性 `merge_candidates`（含 cross_paper 标记）、`conflicts`（同对 supports/contradicts 登记），并对 sources 中混入的 `page` 字段发出告警（本包定位是 JATS paragraph_id，**无 PDF 页码，禁止编造页码**）。
- `--export-graphml graph.json --out out.graphml`：导出 GraphML。
- `--export-jsonld graph.json --out out.jsonld`：导出 JSON-LD。
- `--query neighbors|relation|evidence|path … graph.json`：执行查询。
- `--self-test`：内置合成正/反用例自检，exit 0。
- 脚本只做校验/合并判定/查询/序列化，**不生成内容**；内容抽取由本 Skill 按第 3–6 节完成。
- 若材料为 PDF（异常情况），可用 `scripts/pdf_parse.py` 提取候选文本（其输出须核对，不得直接当事实）。

## 8. 输出契约：`/app/output/result.json`

```json
{
  "case_id": "<来自 case.json>",
  "status": "success | partial | unclear | refused",
  "result": {
    "graph": {
      "nodes": [ { "id": "n1", "label": "原文表述", "type": "material",
                   "sources": [ { "source_id": "primary", "paragraph_id": "…", "quote": "…" } ] } ],
      "edges": [ { "id": "e1", "source": "n1", "target": "n2", "relation": "uses",
                   "condition": "…", "evidence_strength": "direct",
                   "sources": [ { "source_id": "primary", "paragraph_id": "…", "quote": "…" } ] } ],
      "alias_groups": [ { "ids": ["n1","n5"], "canonical": "…", "basis": "…" } ],
      "merge_decisions": [ { "ids": ["n1","n5"], "action": "keep_separate", "reason": "…" } ]
    },
    "queries": [
      { "query": "neighbors n1", "result": "…", "evidence": ["…"] }
    ],
    "exports": { "graphml": "/app/output/graph.graphml", "jsonld": "/app/output/graph.jsonld" }
  },
  "sources": { "<结论或节点/边>": { "source_id": "primary", "paragraph_id": "…", "quote": "…" } },
  "uncertainty": [ "未报告/无法判断/冲突项" ],
  "change_log": [ "每次改动记录" ],
  "artifacts": [ "导出文件的相对路径" ]
}
```

- `status`：完整 `success`；缺实体/缺边/缺查询为 `partial`（列出缺项）；无法读取材料为 `refused` 或 `unclear` 并说明原因与可人工接管位置。
- `result.graph` 是主结果；`sources` 让关键结论可复核；`output_contract` 的其余字段必须原样补齐。

## 9. 证据回链纪律

- 关键结论必须指回 `source_id + paragraph_id + quote`；无法判断的写成 `uncertainty`，不写成事实。
- 未报告、无法判断、源内冲突**分别**列明；两篇冲突不强行合并。
- 跨篇证据必须同时标注两篇的 `source_id`，不得用其中一篇冒充另一篇。

## 10. 异常处理

- 材料文件缺失/无法解析：`status: refused`（或 `unclear`），写明缺失文件与原因，不补造。
- 段落 ID 缺失：用能回溯到材料的最小定位（如段落序号/短引）并标注"定位降级"。
- 同名实体冲突：用 `keep_separate` + 理由，不得误合并。
- 关系证据冲突：保留双方证据，标 `contradicts` 或列入 `uncertainty`。
- 查询无结果：如实记录"无结果"，不编造路径。
- 语言混杂：中英文实体/关系术语原文照录，标注原文语言。

## 11. 术语与专业表达纪律（必写）

- **术语表/不可译清单**：研究者姓名、材料名、方法名、指标名、结论表述的原文写法必须先锁定；缩写首次出现保留"全称（缩写）"，后续统一。
- **原文照录**：专有名词、缩写、公式符号、单位、图表编号、文献编号一律照原文，不翻译、不改写、不"规范化"。
- **不改变**：限定强度（may/suggests/indicates 等）、否定范围、因果与让步关系、数字与单位、图表与文献编号。
- 别名归一只合并"确有依据的同对象"，不把相似术语当同义；同名不同对象不得合并。
- 关系方向（A→B 与 B→A）不可互换；证据强度不可上调。

## 12. 预算纪律

- 预算：64 次模型请求 / 900 秒 / 每响应 16384 tokens（含推理）。
- 先落盘 `result.json` 骨架（含 `case_id`、`status`、空 `graph`），再按「实体 → 关系 → 别名 → 查询 → 导出」优先级增量补全。
- 每次抽取结果及时写 `/app/work/graph.json` 并用 `knowledge_graph.py --validate` 校验，避免最后返工。
- 时间/请求接近上限时，确保已落盘结果含 `uncertainty` 与 `change_log`，明确已完成与未完成项。

## 13. 终检（交付前必做）

1. 运行 `python scripts/knowledge_graph.py --validate /app/output/graph.json`，问题清空。
2. 导出 GraphML/JSON-LD 到 `/app/output/` 并在 `result.json.artifacts` 记录路径。
3. 运行 `python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json`，确认输出 **PASS**。
4. 自检清单：
   - [ ] 每个节点/边有 `source_id + paragraph_id + quote`；
   - [ ] 实体与关系类型在闭合集合内；
   - [ ] 别名合并与保持分离都有依据；
   - [ ] 至少 3 条查询已执行且有结果/证据；
   - [ ] `output_contract` 字段全部覆盖，`case_id` 正确。

## 14. 最小调用流程

1. 读 `/input/case.json`、`/input/task.md`、材料清单。
2. 逐篇抽取实体/关系，写 `/app/work/graph.json`。
3. `knowledge_graph.py --validate /app/work/graph.json` 校验并修正。
4. 别名归一与冲突决策写入 graph.json。
5. 执行至少 3 条查询并记录证据。
6. 导出 GraphML/JSON-LD 到 `/app/output/`。
7. 生成 `result.json`，运行 `verify_contract.py` 终检 PASS。


## examples/minimal_example.md

# 最小调用示例（literature-knowledge-graph）

> **仅示例，非正式评测答案。** 以下输入/输出均为说明接口与流程的示意，不是任何正式案例的内容或结果。

## 1. 输入：`/app/work/graph.json`

```json
{
  "meta": { "case_id": "example-case", "topic": "示例主题" },
  "nodes": [
    { "id": "n1", "label": "Pt/C catalyst", "type": "material",
      "sources": [ { "source_id": "primary", "paragraph_id": "p1", "quote": "Pt/C was used." } ] },
    { "id": "n2", "label": "CV measurement", "type": "method",
      "sources": [ { "source_id": "primary", "paragraph_id": "p2", "quote": "CV was performed." } ] }
  ],
  "edges": [
    { "id": "e1", "source": "n1", "target": "n2", "relation": "uses",
      "condition": "表征阶段", "evidence_strength": "direct",
      "sources": [ { "source_id": "primary", "paragraph_id": "p1", "quote": "CV of Pt/C." } ] }
  ],
  "alias_groups": [],
  "merge_decisions": []
}
```

## 2. 调用与校验

```bash
python scripts/knowledge_graph.py --validate /app/work/graph.json
python scripts/knowledge_graph.py --query neighbors --id n1 /app/work/graph.json
python scripts/knowledge_graph.py --query relation --type uses /app/work/graph.json
python scripts/knowledge_graph.py --query evidence --id e1 /app/work/graph.json
python scripts/knowledge_graph.py --export-graphml /app/work/graph.json --out /app/output/graph.graphml
python scripts/knowledge_graph.py --export-jsonld  /app/work/graph.json --out /app/output/graph.jsonld
```

## 3. 示意输出（validate）

```json
{
  "valid": true,
  "problems": [],
  "warnings": [],
  "node_count": 2,
  "edge_count": 1,
  "same_label_groups": []
}
```

## 4. 示意输出（neighbors n1）

```json
{
  "node": { "id": "n1", "label": "Pt/C catalyst", "type": "material",
            "sources": [ { "source_id": "primary", "paragraph_id": "p1", "quote": "Pt/C was used." } ] },
  "edges": [ { "id": "e1", "source": "n1", "target": "n2", "relation": "uses", "evidence_strength": "direct" } ],
  "neighbors": [ { "id": "n2", "label": "CV measurement", "type": "method" } ]
}
```

## 5. 终检

```bash
python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
```

> 输出 `PASS` 即通过。正式案例的图、查询结果与证据以实际材料为准。


## scripts/knowledge_graph.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
knowledge_graph.py -- zero-dependency literature knowledge-graph builder/validator.

This is the *deterministic* half of the 阅读15 (文献知识图谱构建) skill.
The Agent extracts nodes/edges from the actual papers (following SKILL.md);
this script then:

  1. validates the extraction against a closed schema (entity types,
     relation types, evidence strength, mandatory source binding);
  2. normalizes aliases (alias_groups -> canonical label) and emits
     merge/conflict decisions instead of silently collapsing nodes;
     additionally DETECTS merge candidates deterministically (surface
     folding: case/hyphen/punct/plural + "Full Name (ABBR)" pairing,
     cross-paper groups flagged, never auto-merged), registers
     supports/contradicts conflicts on the same node pair, and warns
     on any 'page' field in sources (locations are JATS paragraph_id;
     this package has NO PDF page numbers -- never fabricate them);
  3. runs at least 3 real queries (neighbors / relation / evidence / path);
  4. exports a readable graph file (GraphML and/or JSON-LD).

The script never invents content: it only checks, merges by *stated* evidence,
queries, and serializes what the Agent already extracted.

Input graph schema (graph.json):
{
  "meta": {"case_id": "...", "topic": "...", "note": "..."},
  "nodes": [
    {
      "id": "n1",                       # unique within the graph
      "label": "as it appears",         # surface form from the paper
      "type": "material|method|task|metric|conclusion|researcher|other",
      "sources": [
        {"source_id": "primary", "paragraph_id": "p1.2", "quote": "..."}
      ]
    }
  ],
  "edges": [
    {
      "id": "e1",
      "source": "n1", "target": "n2",
      "relation": "uses|compares|outperforms|supports|contradicts|other",
      "condition": "optional scope/condition from the paper",
      "evidence_strength": "direct|indirect|review_restatement|inferred",
      "sources": [
        {"source_id": "primary", "paragraph_id": "p1.2", "quote": "..."}
      ]
    }
  ],
  "alias_groups": [                      # optional; same concept across papers
    {"ids": ["n1", "n5"], "canonical": "...", "basis": "..."}
  ],
  "merge_decisions": [                   # optional; agent's explicit decisions
    {"ids": ["n1", "n5"], "action": "merge|keep_separate", "reason": "..."}
  ]
}

Exit codes:
  0 ok / self-test pass
  1 validation produced errors (printed to stdout as JSON)
  2 usage error
  3 input file not found
"""
import argparse
import json
import re
import sys
import tempfile
import xml.sax.saxutils as saxutils

ALLOWED_NODE_TYPES = {
    "researcher", "material", "method", "task", "metric", "conclusion", "other",
}
ALLOWED_RELATIONS = {
    "uses", "compares", "outperforms", "supports", "contradicts", "other",
}
ALLOWED_STRENGTH = {
    "direct", "indirect", "review_restatement", "inferred",
}


def load_json(path):
    with open(path, "r", encoding="utf-8-sig") as f:
        return json.load(f)


def emit(obj, out_path):
    txt = json.dumps(obj, ensure_ascii=False, indent=2)
    if out_path:
        with open(out_path, "w", encoding="utf-8") as f:
            f.write(txt)
        print("wrote %s" % out_path, file=sys.stderr)
    else:
        sys.stdout.write(txt + "\n")


def _norm(s):
    return re.sub(r"\s+", " ", str(s or "")).strip()


_ABBR_PAIR = re.compile(r"^(?P<full>.+?)\s*\((?P<abbr>[A-Za-z0-9\-]{2,10})\)\s*$")


def norm_label(label):
    """Deterministic surface folding for alias-candidate detection:
    case fold, hyphen/slash/punct fold, whitespace fold, trailing plural."""
    s = str(label or "").strip().lower()
    s = re.sub(r"[\-_/]", " ", s)
    s = re.sub(r"[^a-z0-9 ]+", "", s)
    s = re.sub(r"\s+", " ", s).strip()
    toks = s.split()
    if toks and len(toks[-1]) > 3 and toks[-1].endswith("s") \
            and not toks[-1].endswith("ss"):
        toks[-1] = toks[-1][:-1]
    return " ".join(toks)


def label_keys(label):
    """Grouping keys for a surface label, including 'Full Name (ABBR)' pairing."""
    keys = {norm_label(label)}
    m = _ABBR_PAIR.match(str(label or "").strip())
    if m:
        keys.add(norm_label(m.group("full")))
        keys.add(norm_label(m.group("abbr")))
    return {k for k in keys if k}


def detect_merge_candidates(graph):
    """Deterministic alias-candidate detection (red-team merge).

    Groups nodes whose folded label keys intersect. Cross-paper groups are
    flagged: they must NOT be merged automatically; the Agent decides
    merge|keep_separate in merge_decisions with a stated reason.
    """
    nodes = graph.get("nodes") or []
    key2ids = {}
    for n in nodes:
        nid = n.get("id")
        if not nid:
            continue
        for k in label_keys(n.get("label")):
            key2ids.setdefault(k, []).append(nid)
    src_of = {}
    for n in nodes:
        srcs = n.get("sources") or []
        src_of[n.get("id")] = {str(s.get("source_id") or "") for s in srcs
                               if isinstance(s, dict)}
    out = []
    for key, ids in sorted(key2ids.items()):
        ids = sorted(set(ids))
        if len(ids) < 2:
            continue
        srcs = set()
        for i in ids:
            srcs |= src_of.get(i, set())
        out.append({
            "norm_key": key,
            "ids": ids,
            "basis": "规范化标签相同（大小写/连字符/标点/复数/缩写折叠后）",
            "cross_paper": len(srcs) > 1,
            "note": "跨篇候选默认不自动合并；需人工 merge|keep_separate 并写理由"
                    if len(srcs) > 1 else "同篇候选，仍需人工确认合并依据",
        })
    return out


def detect_conflicts(graph):
    """Register node pairs carrying both supports and contradicts edges."""
    pair_rels = {}
    for e in graph.get("edges") or []:
        key = (norm_label(e.get("source")), norm_label(e.get("target")))
        pair_rels.setdefault(key, set()).add(e.get("relation"))
    return [{"pair": list(p), "relations": sorted(rs),
             "note": "同一实体对同时出现 supports/contradicts，保留双方证据并列入 uncertainty"}
            for p, rs in sorted(pair_rels.items())
            if "supports" in rs and "contradicts" in rs]


def _valid_source(src):
    if not isinstance(src, dict):
        return False
    if not _norm(src.get("source_id")):
        return False
    if not _norm(src.get("paragraph_id")):
        return False
    if not _norm(src.get("quote")):
        return False
    return True


def validate_graph(graph):
    """Return (problems:list, warnings:list). Empty problems == valid."""
    problems, warnings = [], []
    if not isinstance(graph, dict):
        return ["graph root must be a JSON object"], []

    nodes = graph.get("nodes") or []
    edges = graph.get("edges") or []
    if not nodes and not edges:
        problems.append("graph has no nodes and no edges")

    node_ids = set()
    for n in nodes:
        if not isinstance(n, dict):
            problems.append("node entry is not an object")
            continue
        nid = _norm(n.get("id"))
        if not nid:
            problems.append("node missing id")
            continue
        if nid in node_ids:
            problems.append("duplicate node id: %s" % nid)
        node_ids.add(nid)
        if not _norm(n.get("label")):
            problems.append("node %s missing label" % nid)
        if n.get("type") not in ALLOWED_NODE_TYPES:
            problems.append("node %s has unknown type %r (allowed: %s)"
                            % (nid, n.get("type"), ", ".join(sorted(ALLOWED_NODE_TYPES))))
        srcs = n.get("sources") or []
        if not srcs:
            problems.append("node %s has no evidence sources" % nid)
        elif not all(_valid_source(s) for s in srcs):
            problems.append("node %s has an incomplete source (need source_id, paragraph_id, quote)" % nid)
        for s in srcs:
            if isinstance(s, dict) and s.get("page") is not None:
                warnings.append("node %s source has a 'page' field: 本包定位是 JATS "
                                "paragraph_id，不是 PDF 页码，禁止编造页码" % nid)

    for e in edges:
        if not isinstance(e, dict):
            problems.append("edge entry is not an object")
            continue
        eid = _norm(e.get("id"))
        if not eid:
            problems.append("edge missing id")
        src = _norm(e.get("source"))
        tgt = _norm(e.get("target"))
        if not src or not tgt:
            problems.append("edge %s missing source/target" % eid)
        else:
            if src not in node_ids:
                problems.append("edge %s source %r not a known node" % (eid, src))
            if tgt not in node_ids:
                problems.append("edge %s target %r not a known node" % (eid, tgt))
        if e.get("relation") not in ALLOWED_RELATIONS:
            problems.append("edge %s has unknown relation %r (allowed: %s)"
                            % (eid, e.get("relation"), ", ".join(sorted(ALLOWED_RELATIONS))))
        if e.get("evidence_strength") not in ALLOWED_STRENGTH:
            problems.append("edge %s has unknown evidence_strength %r (allowed: %s)"
                            % (eid, e.get("evidence_strength"), ", ".join(sorted(ALLOWED_STRENGTH))))
        srcs = e.get("sources") or []
        if not srcs:
            problems.append("edge %s has no evidence sources" % eid)
        elif not all(_valid_source(s) for s in srcs):
            problems.append("edge %s has an incomplete source (need source_id, paragraph_id, quote)" % eid)
        for s in srcs:
            if isinstance(s, dict) and s.get("page") is not None:
                warnings.append("edge %s source has a 'page' field: 本包定位是 JATS "
                                "paragraph_id，不是 PDF 页码，禁止编造页码" % eid)

    # alias groups must reference known nodes and carry a basis
    for i, ag in enumerate(graph.get("alias_groups") or []):
        ids = ag.get("ids") or []
        if not ids:
            problems.append("alias_group %d has no ids" % i)
            continue
        for x in ids:
            if x not in node_ids:
                problems.append("alias_group %d references unknown node %r" % (i, x))
        if not _norm(ag.get("canonical")):
            problems.append("alias_group %d missing canonical label" % i)
        if not _norm(ag.get("basis")):
            problems.append("alias_group %d missing merge basis" % i)

    # explicit merge decisions
    for i, md in enumerate(graph.get("merge_decisions") or []):
        ids = md.get("ids") or []
        if len(ids) < 2:
            problems.append("merge_decision %d needs at least two ids" % i)
        for x in ids:
            if x not in node_ids:
                problems.append("merge_decision %d references unknown node %r" % (i, x))
        if md.get("action") not in ("merge", "keep_separate"):
            problems.append("merge_decision %d action must be merge|keep_separate" % i)
        if not _norm(md.get("reason")):
            problems.append("merge_decision %d missing reason" % i)

    return problems, warnings


def build_canonical_index(graph):
    """Map node id -> canonical label considering alias groups."""
    canon = {n.get("id"): _norm(n.get("label")) for n in graph.get("nodes") or []}
    for ag in graph.get("alias_groups") or []:
        c = _norm(ag.get("canonical"))
        if c:
            for x in ag.get("ids") or []:
                canon[x] = c
    return canon


def detect_same_label_groups(graph, canon):
    """Nodes sharing a canonical label after aliasing => potential duplicate."""
    from collections import defaultdict
    groups = defaultdict(list)
    for n in graph.get("nodes") or []:
        nid = n.get("id")
        if nid:
            groups[canon.get(nid, _norm(n.get("label")))].append(nid)
    return [(label, ids) for label, ids in groups.items() if label and len(ids) > 1]


def query_neighbors(graph, node_id):
    nodes = {n.get("id"): n for n in graph.get("nodes") or []}
    if node_id not in nodes:
        return None
    out = {"node": nodes[node_id], "edges": [], "neighbors": []}
    for e in graph.get("edges") or []:
        if e.get("source") == node_id or e.get("target") == node_id:
            out["edges"].append(e)
            other = e.get("target") if e.get("source") == node_id else e.get("source")
            if other in nodes and other not in out["neighbors"]:
                out["neighbors"].append(nodes[other])
    return out


def query_relation(graph, relation):
    return [e for e in graph.get("edges") or [] if e.get("relation") == relation]


def query_evidence(graph, ref_id):
    nodes = {n.get("id"): n for n in graph.get("nodes") or []}
    edges = {e.get("id"): e for e in graph.get("edges") or [] if e.get("id")}
    if ref_id in nodes:
        return {"id": ref_id, "kind": "node", "sources": nodes[ref_id].get("sources") or []}
    if ref_id in edges:
        return {"id": ref_id, "kind": "edge", "sources": edges[ref_id].get("sources") or []}
    return None


def query_path(graph, src, tgt):
    from collections import deque
    adj = {}
    nodes = {n.get("id") for n in graph.get("nodes") or []}
    for e in graph.get("edges") or []:
        a, b = e.get("source"), e.get("target")
        adj.setdefault(a, []).append(b)
        adj.setdefault(b, []).append(a)
    if src not in nodes or tgt not in nodes:
        return None
    if src == tgt:
        return [src]
    prev = {src: None}
    q = deque([src])
    while q:
        u = q.popleft()
        for v in adj.get(u, []):
            if v not in prev:
                prev[v] = u
                q.append(v)
                if v == tgt:
                    path = [tgt]
                    while path[-1] != src:
                        path.append(prev[path[-1]])
                    return list(reversed(path))
    return None


def export_graphml(graph, out_path):
    canon = build_canonical_index(graph)
    lines = ['<?xml version="1.0" encoding="UTF-8"?>']
    lines.append('<graphml xmlns="http://graphml.graphdrawing.org/xmlns">')
    for kid, kfor, kname, ktype in [
        ("d_label", "node", "label", "string"),
        ("d_type", "node", "type", "string"),
        ("d_canonical", "node", "canonical", "string"),
        ("d_relation", "edge", "relation", "string"),
        ("d_strength", "edge", "evidence_strength", "string"),
    ]:
        lines.append('  <key id="%s" for="%s" attr.name="%s" attr.type="%s"/>'
                     % (kid, kfor, kname, ktype))
    lines.append('  <graph id="G" edgedefault="directed">')
    for n in graph.get("nodes") or []:
        nid = n.get("id")
        label = canon.get(nid, _norm(n.get("label")))
        lines.append('    <node id="%s">' % saxutils.escape(str(nid)))
        lines.append('      <data key="d_label">%s</data>' % saxutils.escape(str(label)))
        lines.append('      <data key="d_type">%s</data>' % saxutils.escape(str(n.get("type") or "")))
        lines.append('      <data key="d_canonical">%s</data>' % saxutils.escape(str(label)))
        lines.append('    </node>')
    for e in graph.get("edges") or []:
        lines.append('    <edge id="%s" source="%s" target="%s">'
                     % (saxutils.escape(str(e.get("id") or "")),
                        saxutils.escape(str(e.get("source") or "")),
                        saxutils.escape(str(e.get("target") or ""))))
        lines.append('      <data key="d_relation">%s</data>' % saxutils.escape(str(e.get("relation") or "")))
        lines.append('      <data key="d_strength">%s</data>' % saxutils.escape(str(e.get("evidence_strength") or "")))
        lines.append('    </edge>')
    lines.append('  </graph>')
    lines.append('</graphml>')
    txt = "\n".join(lines) + "\n"
    if out_path:
        with open(out_path, "w", encoding="utf-8") as f:
            f.write(txt)
        print("wrote %s" % out_path, file=sys.stderr)
    else:
        sys.stdout.write(txt)
    return txt


def export_jsonld(graph, out_path):
    canon = build_canonical_index(graph)
    doc = {
        "@context": {
            "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
            "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
            "skg": "https://example.org/scientific-knowledge-graph#",
            "label": "rdfs:label",
            "type": {"@id": "rdf:type", "@type": "@id"},
            "source": "skg:source",
            "target": "skg:target",
            "relation": "skg:relation",
            "evidenceStrength": "skg:evidenceStrength",
            "paragraphId": "skg:paragraphId",
            "quote": "skg:quote",
        },
        "@graph": [],
    }
    for n in graph.get("nodes") or []:
        nid = n.get("id")
        doc["@graph"].append({
            "@id": "skg:node/%s" % nid,
            "@type": "skg:%s" % (n.get("type") or "other"),
            "label": canon.get(nid, _norm(n.get("label"))),
            "skg:surfaceForm": _norm(n.get("label")),
            "skg:evidence": n.get("sources") or [],
        })
    for e in graph.get("edges") or []:
        doc["@graph"].append({
            "@id": "skg:edge/%s" % (e.get("id") or ""),
            "@type": "skg:Relation",
            "source": "skg:node/%s" % e.get("source"),
            "target": "skg:node/%s" % e.get("target"),
            "relation": e.get("relation"),
            "evidenceStrength": e.get("evidence_strength"),
            "skg:condition": _norm(e.get("condition")) or None,
            "skg:evidence": e.get("sources") or [],
        })
    txt = json.dumps(doc, ensure_ascii=False, indent=2) + "\n"
    if out_path:
        with open(out_path, "w", encoding="utf-8") as f:
            f.write(txt)
        print("wrote %s" % out_path, file=sys.stderr)
    else:
        sys.stdout.write(txt)
    return txt


def self_test():
    ok = True
    nodes = [
        {"id": "n1", "label": "Pt/C catalyst", "type": "material",
         "sources": [{"source_id": "primary", "paragraph_id": "p1", "quote": "Pt/C was used."}]},
        {"id": "n2", "label": "CV measurement", "type": "method",
         "sources": [{"source_id": "primary", "paragraph_id": "p2", "quote": "CV was performed."}]},
        {"id": "n3", "label": "Pt on carbon", "type": "material",
         "sources": [{"source_id": "secondary", "paragraph_id": "p7", "quote": "Pt on carbon catalyst."}]},
    ]
    good = {
        "meta": {"case_id": "t1"},
        "nodes": nodes,
        "edges": [
            {"id": "e1", "source": "n1", "target": "n2", "relation": "uses",
             "evidence_strength": "direct",
             "sources": [{"source_id": "primary", "paragraph_id": "p1", "quote": "CV of Pt/C."}]},
            {"id": "e2", "source": "n3", "target": "n1", "relation": "compares",
             "evidence_strength": "indirect",
             "sources": [{"source_id": "secondary", "paragraph_id": "p7", "quote": "Pt on carbon compared with Pt/C."}]},
        ],
        "alias_groups": [
            {"ids": ["n1", "n3"], "canonical": "Pt/C catalyst",
             "basis": "both are platinum-on-carbon catalyst; same material label"},
        ],
        "merge_decisions": [
            {"ids": ["n1", "n3"], "action": "keep_separate",
             "reason": "different physical samples across the two papers; keep separate nodes"},
        ],
    }
    problems, _ = validate_graph(good)
    if problems:
        print("SELF-TEST FAIL: good graph flagged: %s" % problems)
        ok = False

    # queries
    neigh = query_neighbors(good, "n1")
    if neigh is None or len(neigh["neighbors"]) != 2:
        print("SELF-TEST FAIL: neighbors query wrong")
        ok = False
    rel = query_relation(good, "uses")
    if len(rel) != 1:
        print("SELF-TEST FAIL: relation query wrong")
        ok = False
    ev = query_evidence(good, "e1")
    if ev is None or not ev["sources"]:
        print("SELF-TEST FAIL: evidence query wrong")
        ok = False
    path = query_path(good, "n3", "n2")
    if path != ["n3", "n1", "n2"]:
        print("SELF-TEST FAIL: path query wrong: %r" % (path,))
        ok = False

    # bad graph must fail
    bad = {
        "nodes": [{"id": "n1", "label": "x", "type": "bogus", "sources": []}],
        "edges": [{"id": "e1", "source": "n1", "target": "n9", "relation": "uses",
                   "evidence_strength": "direct",
                   "sources": [{"source_id": "primary", "paragraph_id": "p1", "quote": "q"}]}],
    }
    problems, _ = validate_graph(bad)
    if not problems:
        print("SELF-TEST FAIL: bad graph should be flagged")
        ok = False

    # deterministic merge-candidate detection (alias folding + abbr pairing)
    mg = {
        "nodes": [
            {"id": "n1", "label": "cyclic voltammetry (CV)", "type": "method",
             "sources": [{"source_id": "primary", "paragraph_id": "p1",
                          "quote": "cyclic voltammetry (CV) was performed."}]},
            {"id": "n2", "label": "CV", "type": "method",
             "sources": [{"source_id": "primary", "paragraph_id": "p2",
                          "quote": "CV curves show two peaks."}]},
            {"id": "n3", "label": "Pt/C catalyst", "type": "material",
             "sources": [{"source_id": "primary", "paragraph_id": "p3",
                          "quote": "The Pt/C catalyst was prepared."}]},
            {"id": "n4", "label": "Pt/C-catalyst", "type": "material",
             "sources": [{"source_id": "secondary", "paragraph_id": "p4",
                          "quote": "A Pt/C-catalyst was used for comparison."}]},
        ],
        "edges": [
            {"id": "e1", "source": "n1", "target": "n3", "relation": "supports",
             "evidence_strength": "direct",
             "sources": [{"source_id": "primary", "paragraph_id": "p3", "quote": "q1"}]},
            {"id": "e2", "source": "n1", "target": "n3", "relation": "contradicts",
             "evidence_strength": "indirect",
             "sources": [{"source_id": "secondary", "paragraph_id": "p4", "quote": "q2"}]},
        ],
    }
    mcs = detect_merge_candidates(mg)
    keys = {mc["norm_key"] for mc in mcs}
    if "cv" not in keys or "pt c catalyst" not in keys:
        print("SELF-TEST FAIL: merge candidates not detected: %s" % sorted(keys))
        ok = False
    cross = [mc for mc in mcs if mc["norm_key"] == "pt c catalyst"]
    if not cross or not cross[0]["cross_paper"]:
        print("SELF-TEST FAIL: cross-paper candidate not flagged")
        ok = False
    if not detect_conflicts(mg):
        print("SELF-TEST FAIL: supports/contradicts conflict not detected")
        ok = False
    # page field must warn (JATS paragraph_id discipline; no PDF page numbers)
    pg = {"nodes": [{"id": "n1", "label": "x", "type": "material",
                     "sources": [{"source_id": "primary", "paragraph_id": "p1",
                                  "quote": "q", "page": 1}]}]}
    _, w = validate_graph(pg)
    if not any("page" in x for x in w):
        print("SELF-TEST FAIL: page field should trigger a warning")
        ok = False

    # exports must parse
    with tempfile.NamedTemporaryFile("w", suffix=".graphml", delete=False, encoding="utf-8") as f:
        gml = f.name
    with tempfile.NamedTemporaryFile("w", suffix=".jsonld", delete=False, encoding="utf-8") as f:
        jld = f.name
    try:
        export_graphml(good, gml)
        import xml.etree.ElementTree as ET
        ET.parse(gml)
        export_jsonld(good, jld)
        with open(jld, "r", encoding="utf-8") as f:
            parsed = json.load(f)
        if not parsed.get("@graph"):
            print("SELF-TEST FAIL: empty JSON-LD")
            ok = False
    except Exception as e:  # noqa: BLE001
        print("SELF-TEST FAIL: export error %s" % e)
        ok = False
    finally:
        import os
        for p in (gml, jld):
            if os.path.exists(p):
                os.remove(p)

    print("SELF-TEST %s" % ("PASS" if ok else "FAIL"))
    return 0 if ok else 1


def main():
    ap = argparse.ArgumentParser(description="Literature knowledge-graph validator/exporter/query tool")
    ap.add_argument("graph", nargs="?", help="graph.json input file")
    ap.add_argument("--validate", action="store_true", help="validate the graph extraction")
    ap.add_argument("--export-graphml", action="store_true", help="export GraphML to --out or stdout")
    ap.add_argument("--export-jsonld", action="store_true", help="export JSON-LD to --out or stdout")
    ap.add_argument("--query", choices=["neighbors", "relation", "evidence", "path"],
                    help="run a graph query")
    ap.add_argument("--id", help="node/edge id for neighbors/evidence query")
    ap.add_argument("--type", help="relation type for relation query")
    ap.add_argument("--from", dest="src", help="path query start node")
    ap.add_argument("--to", dest="tgt", help="path query end node")
    ap.add_argument("--out", default=None, help="write result here instead of stdout")
    ap.add_argument("--self-test", action="store_true")
    args = ap.parse_args()

    if args.self_test:
        return self_test()

    if not args.graph:
        ap.print_help()
        return 2

    try:
        graph = load_json(args.graph)
    except FileNotFoundError:
        print(json.dumps({"error": "file not found", "path": args.graph}, ensure_ascii=False), file=sys.stderr)
        return 3
    except Exception as e:  # noqa: BLE001
        print(json.dumps({"error": "cannot parse graph json", "detail": str(e)}, ensure_ascii=False), file=sys.stderr)
        return 3

    if args.validate:
        problems, warnings = validate_graph(graph)
        report = {
            "valid": len(problems) == 0,
            "problems": problems,
            "warnings": warnings,
            "node_count": len(graph.get("nodes") or []),
            "edge_count": len(graph.get("edges") or []),
            "same_label_groups": detect_same_label_groups(graph, build_canonical_index(graph)),
            "merge_candidates": detect_merge_candidates(graph),
            "conflicts": detect_conflicts(graph),
        }
        emit(report, args.out)
        return 0 if report["valid"] else 1

    if args.export_graphml:
        export_graphml(graph, args.out or None)
        return 0

    if args.export_jsonld:
        export_jsonld(graph, args.out or None)
        return 0

    if args.query == "neighbors":
        if not args.id:
            print("FAIL: --id required for neighbors query", file=sys.stderr)
            return 2
        res = query_neighbors(graph, args.id)
        if res is None:
            print(json.dumps({"error": "unknown node", "id": args.id}, ensure_ascii=False), file=sys.stderr)
            return 1
        emit(res, args.out)
        return 0
    if args.query == "relation":
        if not args.type:
            print("FAIL: --type required for relation query", file=sys.stderr)
            return 2
        emit({"relation": args.type, "edges": query_relation(graph, args.type)}, args.out)
        return 0
    if args.query == "evidence":
        if not args.id:
            print("FAIL: --id required for evidence query", file=sys.stderr)
            return 2
        res = query_evidence(graph, args.id)
        if res is None:
            print(json.dumps({"error": "unknown node/edge", "id": args.id}, ensure_ascii=False), file=sys.stderr)
            return 1
        emit(res, args.out)
        return 0
    if args.query == "path":
        if not args.src or not args.tgt:
            print("FAIL: --from and --to required for path query", file=sys.stderr)
            return 2
        res = query_path(graph, args.src, args.tgt)
        if res is None:
            print(json.dumps({"error": "no path", "from": args.src, "to": args.tgt}, ensure_ascii=False), file=sys.stderr)
            return 1
        emit({"from": args.src, "to": args.tgt, "path": res}, args.out)
        return 0

    ap.print_help()
    return 2


if __name__ == "__main__":
    sys.exit(main())
```


## scripts/pdf_parse.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
scientific-pdf-parser / pdf_parse.py
====================================================================
Extract a scientific PDF into coordinate-aware, reading-ordered,
structure-annotated JSON. This script is a *candidate generator*:
its output must be verified against rendered page images before it is
treated as fact (see SKILL.md sections 4 and 11).

Output: JSON to stdout (optionally written to --out path).

Dependencies (auto-detected, first available wins):
  1. PyMuPDF (import fitz)      -- fast, gives word bboxes + font flags
  2. pdfplumber                -- slower, very good table geometry
  3. pdftotext -bbox (CLI)     -- word boxes + page dims, no font info
  4. none                      -- prints a clear error, exit code 2

Usage:
  python pdf_parse.py input.pdf [--out result.json] [--pages 1-5]
  python pdf_parse.py input.pdf --only-text      # flat text, no structure

Exit codes:
  0 ok (with best available engine)
  2 no text-extraction library available -> caller should use pdf-text-tool
"""

import argparse
import json
import os
import re
import sys

# ----------------------------------------------------------------------
# Geometry / layout utilities (pure python, no deps)
# ----------------------------------------------------------------------

def _span_key(s):
    """sort key for a span: page, then y, then x"""
    return (s.get("page", 0), round(s.get("y0", 0), 2), round(s.get("x0", 0), 2))


def _mid_x(s):
    return 0.5 * (s.get("x0", 0) + s.get("x1", 0))


def _mid_y(s):
    return 0.5 * (s.get("y0", 0) + s.get("y1", 0))


def _overlap_v(a, b, tol=0.5):
    """vertical overlap fraction of two boxes"""
    return max(0.0, min(a["y1"], b["y1"]) - max(a["y0"], b["y0"])) / max(
        1e-6, min(a["y1"] - a["y0"], b["y1"] - b["y0"]))


def cluster_lines(words, y_tol=None):
    """Group word-like spans into horizontal line fragments.

    Two-step process:
      1. Baseline rows: all words on the same page whose mid-y are close
         are gathered into one row *regardless of x* (left and right
         columns of the same physical line land in the same row).
      2. Column fragments: each row is sorted left-to-right and split at
         large horizontal gaps (column gutter, tab stops, distant margin
         notes). A gap wider than ~2.5x the font size starts a new
         fragment, which keeps the two columns of a two-column page apart
         even when the left column's x-range overlaps the right column's.
    """
    words = sorted(words, key=_span_key)
    rows = []
    for w in words:
        placed = False
        for row in reversed(rows[-16:]):
            if row[-1].get("page") != w.get("page"):
                continue
            yg = y_tol if y_tol is not None else max(
                2.0, 0.6 * max(row[-1]["y1"] - row[-1]["y0"], w["y1"] - w["y0"]))
            if abs(_mid_y(row[-1]) - _mid_y(w)) <= yg:
                row.append(w)
                placed = True
                break
        if not placed:
            rows.append([w])

    out = []
    for row in rows:
        row = sorted(row, key=lambda s: s["x0"])
        size = max((s.get("size", 0) or 0) for s in row)
        max_gap = max(10.0, 2.5 * size)
        fragments = []
        for s in row:
            if not fragments or (s["x0"] - fragments[-1][-1]["x1"]) > max_gap:
                fragments.append([s])
            else:
                fragments[-1].append(s)
        for fr in fragments:
            out.append({
                "text": " ".join(s["text"] for s in fr),
                "page": fr[0].get("page", 0),
                "x0": min(s["x0"] for s in fr),
                "y0": min(s["y0"] for s in fr),
                "x1": max(s["x1"] for s in fr),
                "y1": max(s["y1"] for s in fr),
                "size": max((s.get("size", 0) or 0) for s in fr),
                "flags": _merge_flags(fr),
                "words": fr,
            })
    return out


def _merge_flags(spans):
    f = set()
    for s in spans:
        if s.get("bold"):
            f.add("bold")
        if s.get("italic"):
            f.add("italic")
    return sorted(f)


def cluster_blocks(lines, gap_scale=1.6, same_page_only=True):
    """Group lines into blocks (paragraphs) by vertical gaps and indent."""
    lines = sorted(lines, key=lambda l: (l["page"], l["y0"], l["x0"]))
    blocks = []
    for ln in lines:
        placed = False
        for bl in reversed(blocks[-6:]):
            if same_page_only and bl[-1]["page"] != ln["page"]:
                continue
            last = bl[-1]
            base = max(2.0, 0.7 * max(last["y1"] - last["y0"], ln["y1"] - ln["y0"]))
            gap = ln["y0"] - last["y1"]
            left_diff = abs(ln["x0"] - bl[0]["x0"])
            if gap <= gap_scale * base and left_diff <= 0.35 * (bl[-1]["x1"] - bl[0]["x0"] + 1e-6):
                bl.append(ln)
                placed = True
                break
        if not placed:
            blocks.append([ln])
    out = []
    for bl in blocks:
        out.append({
            "text": " ".join(l["text"] for l in bl),
            "page": bl[0]["page"],
            "x0": min(l["x0"] for l in bl), "y0": min(l["y0"] for l in bl),
            "x1": max(l["x1"] for l in bl), "y1": max(l["y1"] for l in bl),
            "size": max((l.get("size", 0) or 0) for l in bl),
            "flags": _merge_flags(bl),
            "lines": bl,
        })
    return out


def detect_columns(blocks, page_w, min_gutter=8.0):
    """Infer number of columns from block mid-x histogram gaps.

    Full-width blocks (title, abstract, wide tables/figures) are excluded
    from the histogram so they cannot skew the gutter position.
    """
    blocks = [b for b in blocks
              if (b["x1"] - b["x0"]) < 0.72 * page_w
              and (b["x1"] - b["x0"]) > 0.04 * page_w]
    if len(blocks) < 4:
        return [{"x0": 0.0, "x1": page_w}]
    xs = sorted(_mid_x(b) for b in blocks)
    # find the largest gap between adjacent mid-x values
    gaps = [(xs[i + 1] - xs[i], i) for i in range(len(xs) - 1)]
    gaps.sort(reverse=True)
    best_gap, _ = gaps[0] if gaps else (0.0, 0)
    if best_gap < min_gutter:
        return [{"x0": 0.0, "x1": page_w}]
    # split at that gutter
    cut = 0.5 * (xs[gaps[0][1]] + xs[gaps[0][1] + 1])
    return [{"x0": 0.0, "x1": cut}, {"x0": cut, "x1": page_w}]


def assign_column(b, cols):
    cx = _mid_x(b)
    best = 0
    bestd = 1e9
    for i, c in enumerate(cols):
        d = abs(cx - 0.5 * (c["x0"] + c["x1"]))
        if d < bestd:
            bestd, best = d, i
    return best


def reading_order(blocks, page_w):
    """Order blocks within one page following column reading order.

    Rules:
      - single column: sort by y0.
      - multi-column: header full-width blocks (title/abstract, entirely
        above the first column block) first; then column blocks in
        column-major order (whole left column, then right column); then
        any remaining full-width blocks (mid/bottom wide tables or
        figures) flagged ``_span`` so the caller can reposition them
        against the rendered page.
    """
    blocks = list(blocks)
    if not blocks:
        return blocks
    cols = detect_columns(blocks, page_w)
    single = len(cols) == 1
    for b in blocks:
        b["_col"] = 0 if single else assign_column(b, cols)
        # full-width / spanning block if it covers most of the page width
        b["_span"] = (b["x1"] - b["x0"]) > 0.85 * page_w
    if single:
        return sorted(blocks, key=lambda b: (b["y0"], b["x0"]))

    full = [b for b in blocks if b["_span"]]
    colb = [b for b in blocks if not b["_span"]]
    if colb:
        top_col_y = min(b["y0"] for b in colb)
    else:
        top_col_y = float("inf")
    header = [b for b in full if b["y1"] <= top_col_y + 5.0]
    body_full = [b for b in full if b not in header]
    out = (sorted(header, key=lambda b: b["y0"])
           + sorted(colb, key=lambda b: (b["_col"], b["y0"], b["x0"]))
           + sorted(body_full, key=lambda b: b["y0"]))
    return out


# ----------------------------------------------------------------------
# Structure heuristics (pure python)
# ----------------------------------------------------------------------

_HEADING_RE = re.compile(
    r'^\s*(\d{1,2}(?:\.\d{1,2}){0,4})\.?\s+(\S.*)$')
_UNNUMBERED_HEADINGS = re.compile(
    r'^\s*(Abstract|Keywords|Introduction|Conclusion|Conclusions|Discussion|Methods?|'
    r'Materials?\s+and\s+Methods?|Results?|References?|Bibliography|Acknowledg\w*|'
    r'Appendix|摘要|关键词|引言|绪论|结论|方法|结果|讨论|参考文献|致谢|附录)\s*[.:：]?\s*$',
    re.IGNORECASE)


def classify_block(b, body_size):
    text = b["text"].strip()
    if not text:
        return "empty"
    size = b.get("size", 0) or 0
    flags = set(b.get("flags", []))
    m = _HEADING_RE.match(text)
    if m and (len(m.group(2)) < 90):
        return "heading"
    if _UNNUMBERED_HEADINGS.match(text) and len(text) < 40:
        return "heading"
    if size >= body_size * 1.15 and len(text) < 120 and ("bold" in flags or size >= body_size * 1.25):
        return "heading"
    if re.match(r'^\s*(Figure|Table|Scheme|Fig\.?)\s*\d+', text, re.IGNORECASE):
        return "caption"
    if re.match(r'^\s*(\(|\[)\s*\d+[a-z]?\s*(\)|\])\s*$', text):
        return "equation_number"
    if re.match(r'^\s*\[?\d{1,3}\]?\s', text) or re.match(r'^\s*\d{1,3}\.\s', text):
        return "list_item"
    return "body"


def detect_body_size(blocks):
    sizes = [b.get("size", 0) for b in blocks if b.get("size") and b["text"].strip()]
    if not sizes:
        return 10.0
    sizes.sort()
    return sizes[len(sizes) // 2]


def is_math_heavy(text):
    if not text:
        return False
    return len(re.findall(r'[=+\-*/<>≥≤≈≠∑∫∏∇∂√±×·]|\\[a-zA-Z]+|\^|_', text)) >= 2


# ----------------------------------------------------------------------
# Engines
# ----------------------------------------------------------------------

def extract_with_fitz(path, page_filter=None):
    """Return (words, tables, meta) using PyMuPDF."""
    import fitz  # type: ignore
    doc = fitz.open(path)
    words = []
    tables = []
    page_count = len(doc)
    page_w = page_h = 0.0
    pages = range(page_count)
    if page_filter:
        pages = _resolve_pages(page_filter, page_count)
    for pno in pages:
        page = doc[pno]
        r = page.rect
        page_w = max(page_w, r.width)
        page_h = max(page_h, r.height)
        d = page.get_text("dict")
        for blk in d.get("blocks", []):
            if blk.get("type") != 0:
                continue
            for line in blk.get("lines", []):
                for span in line.get("spans", []):
                    t = span.get("text", "")
                    if not t.strip():
                        continue
                    x0, y0, x1, y1 = span.get("bbox", (0, 0, 0, 0))
                    font = span.get("font", "") or ""
                    words.append({
                        "text": t.strip(),
                        "page": pno,
                        "x0": x0, "y0": y0, "x1": x1, "y1": y1,
                        "size": span.get("size", 0),
                        "bold": bool(span.get("flags", 0) & 16) or ("bold" in font.lower()),
                        "italic": bool(span.get("flags", 0) & 2) or ("italic" in font.lower() or "oblique" in font.lower()),
                        "font": font,
                    })
        # proper ruled/grid table extraction when available (PyMuPDF >=1.23)
        if hasattr(page, "find_tables"):
            try:
                for tab in page.find_tables().tables:
                    try:
                        cells = tab.extract()
                    except Exception:  # noqa: BLE001
                        continue
                    rows = [[("" if c is None else str(c)) for c in row] for row in cells]
                    rows = [r for r in rows if any(x.strip() for x in r)]
                    if rows:
                        bb = tab.bbox
                        tables.append({
                            "page": pno, "rows": len(rows), "cols": max(len(r) for r in rows),
                            "cells": rows, "bbox": list(bb),
                            "source": "pymupdf.find_tables",
                        })
            except Exception:  # noqa: BLE001
                pass
    doc.close()
    return words, tables, {"pages": page_count, "engine": "pymupdf",
                           "page_width": page_w, "page_height": page_h}


def extract_with_pdfplumber(path, page_filter=None):
    """Return (words, tables, meta) using pdfplumber."""
    import pdfplumber  # type: ignore
    words = []
    tables = []
    page_count = 0
    page_w = page_h = 0.0
    with pdfplumber.open(path) as pdf:
        page_count = len(pdf.pages)
        pages = range(page_count)
        if page_filter:
            pages = _resolve_pages(page_filter, page_count)
        for pno in pages:
            page = pdf.pages[pno]
            page_w = max(page_w, float(page.width or 0))
            page_h = max(page_h, float(page.height or 0))
            for w in page.extract_words(use_text_flow=False, extra_attrs=["size", "fontname"]):
                words.append({
                    "text": w.get("text", "").strip(),
                    "page": pno,
                    "x0": w["x0"], "y0": w["top"], "x1": w["x1"], "y1": w["bottom"],
                    "size": w.get("size", 0) or 0,
                    "bold": bool(re.search(r'bold|black|heavy', (w.get("fontname") or ""), re.I)),
                    "italic": bool(re.search(r'italic|oblique', (w.get("fontname") or ""), re.I)),
                    "font": w.get("fontname", "") or "",
                })
            try:
                for t in page.extract_tables():
                    rows = [[("" if c is None else str(c)) for c in row] for row in t]
                    rows = [r for r in rows if any(x.strip() for x in r)]
                    if rows:
                        tables.append({
                            "page": pno, "rows": len(rows), "cols": max(len(r) for r in rows),
                            "cells": rows, "bbox": None,
                            "source": "pdfplumber.extract_tables",
                        })
            except Exception:  # noqa: BLE001
                pass
    return words, tables, {"pages": page_count, "engine": "pdfplumber",
                           "page_width": page_w, "page_height": page_h}


def extract_with_pdftotext(path, page_filter=None):
    """Return (words, tables, meta) using the `pdftotext -bbox` CLI.

    This maps to the platform 'pdf-text-tool'. It yields word boxes and
    page dimensions but NOT font size/bold/italic, so size-dependent
    heading heuristics degrade (numbered-pattern headings still work).
    """
    import subprocess
    words = []
    try:
        proc = subprocess.run(
            ["pdftotext", "-bbox", "-enc", "UTF-8", path, "-"],
            capture_output=True, text=True, timeout=300)
    except Exception as e:  # noqa: BLE001
        raise RuntimeError("pdftotext unavailable: %s" % e)
    if proc.returncode != 0:
        raise RuntimeError("pdftotext exit %s: %s" % (proc.returncode, proc.stderr.strip()[:200]))
    xml = proc.stdout
    page_w = page_h = 0.0
    page_count = 0
    cur_page = 0
    for pm in re.finditer(r'<page\b[^>]*width="([\d.]+)"[^>]*height="([\d.]+)"', xml):
        page_count += 1
        page_w = max(page_w, float(pm.group(1)))
        page_h = max(page_h, float(pm.group(2)))
    # words: <word xMin=".." yMin=".." xMax=".." yMax="..">text</word>
    # page boundaries: split xml by <page ...> ... </page> blocks
    for pidx, chunk in enumerate(re.finditer(r'<page\b.*?</page>', xml, re.DOTALL)):
        pno = pidx
        for wm in re.finditer(
                r'<word\s+xMin="([\d.]+)"\s+yMin="([\d.]+)"\s+xMax="([\d.]+)"\s+yMax="([\d.]+)"\s*>(.*?)</word>',
                chunk.group(0), re.DOTALL):
            t = _xml_unescape(wm.group(5)).strip()
            if not t:
                continue
            words.append({
                "text": t,
                "page": pno,
                "x0": float(wm.group(1)), "y0": float(wm.group(2)),
                "x1": float(wm.group(3)), "y1": float(wm.group(4)),
                "size": 0.0, "bold": False, "italic": False, "font": "",
            })
    if page_filter:
        keep = set(_resolve_pages(page_filter, page_count or len(words)))
        words = [w for w in words if w["page"] in keep]
    return words, [], {"pages": page_count or len(set(w["page"] for w in words)) + (1 if words else 0),
                       "engine": "pdftotext-bbox",
                       "page_width": page_w, "page_height": page_h}


def _xml_unescape(s):
    return (s.replace("&amp;", "&").replace("&lt;", "<").replace("&gt;", ">")
            .replace("&quot;", '"').replace("&#39;", "'"))


def _resolve_pages(spec, page_count):
    """parse '1-5,8' into a list of 0-based page indices."""
    idx = []
    for part in str(spec).split(","):
        part = part.strip()
        if not part:
            continue
        if "-" in part:
            a, b = part.split("-", 1)
            a = int(a) - 1
            b = int(b) - 1
            idx.extend(range(max(0, a), min(page_count, b + 1)))
        else:
            i = int(part) - 1
            if 0 <= i < page_count:
                idx.append(i)
    return sorted(set(idx))


# ----------------------------------------------------------------------
# Ruling-line table detection (requires line info from engine if present)
# ----------------------------------------------------------------------

def detect_table_regions(blocks, page_w, page_h):
    """Heuristic: dense, grid-like aligned text blocks => table candidate."""
    regions = []
    # crude: blocks whose text has many short 'cells' separated by whitespace
    for b in blocks:
        t = b["text"]
        if len(t) < 8:
            continue
        cells = re.split(r'\s{2,}', t)
        if len(cells) >= 4 and all(len(c) < 40 for c in cells[:8]):
            regions.append({
                "page": b["page"],
                "bbox": [b["x0"], b["y0"], b["x1"], b["y1"]],
                "confidence": "low",
                "text": t,
            })
    return regions


# ----------------------------------------------------------------------
# Main
# ----------------------------------------------------------------------

def main():
    ap = argparse.ArgumentParser(description="Coordinate-aware scientific PDF extractor")
    ap.add_argument("pdf")
    ap.add_argument("--out", default=None, help="write JSON here instead of stdout")
    ap.add_argument("--pages", default=None, help="e.g. '1-5,8' (1-based)")
    ap.add_argument("--only-text", action="store_true", help="flat text only")
    args = ap.parse_args()

    if not os.path.exists(args.pdf):
        print(json.dumps({"error": "pdf not found", "path": args.pdf}), file=sys.stderr)
        return 3

    words, tables, meta = None, [], {}
    errors = []
    for fn in (extract_with_fitz, extract_with_pdfplumber, extract_with_pdftotext):
        try:
            words, tables, meta = fn(args.pdf, args.pages)
            if words:
                break
        except Exception as e:  # noqa: BLE001
            errors.append("%s: %s" % (fn.__name__, e))

    if not words:
        print(json.dumps({
            "error": "no text-extraction library available",
            "engines_tried": errors,
            "hint": "fall back to the platform pdf-text-tool for text, and pdf-render-tool + ocr-tool for images",
        }, ensure_ascii=False), file=sys.stderr)
        return 2

    result = {"meta": meta, "input": args.pdf}

    if args.only_text:
        result["text"] = "\n".join(
            "%s" % w["text"] for w in sorted(words, key=_span_key))
        _emit(result, args.out)
        return 0

    lines = cluster_lines(words)
    blocks = cluster_blocks(lines)
    body_size = detect_body_size(blocks)

    # per-page reading order
    pages = sorted(set(b["page"] for b in blocks))
    page_blocks = {}
    page_w = meta.get("page_width") or max((b["x1"] for b in blocks), default=612.0)
    page_h = meta.get("page_height") or max((b["y1"] for b in blocks), default=792.0)
    for p in pages:
        pbl = reading_order([b for b in blocks if b["page"] == p], page_w)
        for b in pbl:
            b["kind"] = classify_block(b, body_size)
            b["math_heavy"] = is_math_heavy(b["text"])
        page_blocks[p] = pbl

    ordered_blocks = [b for p in pages for b in page_blocks[p]]

    # simple page furniture: blocks repeated at same y across >=2 pages
    furniture = _detect_furniture(page_blocks)

    structure = {
        "body_size": body_size,
        "outline": [{
            "level": _heading_level(b), "title": b["text"].strip(),
            "page": b["page"], "bbox": [b["x0"], b["y0"], b["x1"], b["y1"]],
        } for b in ordered_blocks if b["kind"] == "heading"],
        "captions": [{
            "text": b["text"].strip(), "page": b["page"],
            "bbox": [b["x0"], b["y0"], b["x1"], b["y1"]],
        } for b in ordered_blocks if b["kind"] == "caption"],
        "equations": [{
            "text": b["text"], "page": b["page"],
            "bbox": [b["x0"], b["y0"], b["x1"], b["y1"]],
            "basis": "math_heuristic",
        } for b in ordered_blocks if b["math_heavy"] and b["kind"] in ("body", "equation_number")],
        "table_candidates": detect_table_regions(ordered_blocks, page_w, page_h),
        "tables": _normalize_tables(tables),
        "page_furniture": furniture,
    }

    result["blocks"] = [{
        "text": b["text"], "page": b["page"],
        "bbox": [round(b["x0"], 1), round(b["y0"], 1), round(b["x1"], 1), round(b["y1"], 1)],
        "size": round(b.get("size", 0) or 0, 1), "flags": b.get("flags", []),
        "kind": b.get("kind"), "math_heavy": b.get("math_heavy", False),
    } for b in ordered_blocks]
    result["structure"] = structure
    result["reading_order_note"] = "candidate ordering; verify against rendered pages"

    _emit(result, args.out)
    return 0


def _normalize_tables(tables):
    """keep only the best (most structured) table extraction per page"""
    best = {}
    for t in tables:
        key = t["page"]
        cur = best.get(key)
        score = t["rows"] * t["cols"]
        if cur is None or score > cur["rows"] * cur["cols"]:
            best[key] = t
    return sorted(best.values(), key=lambda t: t["page"])


def _heading_level(b):
    t = b["text"].strip()
    m = _HEADING_RE.match(t)
    if m:
        num = m.group(1)
        return num.count(".") + 1
    return 1


def _detect_furniture(page_blocks):
    """blocks whose text (normalized) repeats at same y-band on >=2 pages."""
    from collections import defaultdict
    keycount = defaultdict(set)
    for p, bl in page_blocks.items():
        for b in bl:
            t = re.sub(r'\d+', '#', b["text"].strip().lower())
            if len(t) < 4:
                continue
            key = (round(b["y0"] / 30), t)
            keycount[key].add((p, b["text"]))
    out = []
    for (band, t), pages in keycount.items():
        if len(pages) >= 2:
            out.append({"text": list(pages)[0][1], "pages": sorted(p for p, _ in pages), "kind": "repeat"})
    return out[:50]


def _emit(result, out_path):
    txt = json.dumps(result, ensure_ascii=False, indent=2, default=str)
    if out_path:
        with open(out_path, "w", encoding="utf-8") as f:
            f.write(txt)
        print("wrote %s" % out_path, file=sys.stderr)
    else:
        sys.stdout.write(txt)


if __name__ == "__main__":
    sys.exit(main())
```


## scripts/verify_contract.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
verify_contract.py -- zero-dependency Harbor result.json contract verifier.

Verifies that a Skill's /app/output/result.json satisfies the runtime
contract relative to /input/case.json:

  1. result.json is valid JSON, UTF-8, no BOM problem.
  2. result.json carries case_id and it matches the case identifier found
     in case.json (case_id / id / challenge_id fields, in that order).
  3. Every field required by case.json's `output_contract` is present in
     result.json (recursively for dict contracts; list contracts are
     treated as a set of required top-level keys).
  4. result.json carries status + change records (or change_log).

Also provides `check_bundle_dir()`: enforces the Harbor file budget
(<=50 UTF-8 text files, <=500KB each, <=2MB total, no symlinks, no
__pycache__/.secrets/.git/node_modules).

Usage:
  python verify_contract.py --result /app/output/result.json --case /input/case.json
  python verify_contract.py --self-test          # synthetic pass/fail checks

Exit codes: 0 = PASS, 1 = FAIL, 2 = usage error.
"""
import argparse
import json
import os
import sys

DEFAULT_CONTRACT = {
    "case_id": None,
    "status": None,
    "result": None,
    "sources": None,
    "uncertainty": None,
    "change_log": None,
}


def load_json(path):
    with open(path, "r", encoding="utf-8-sig") as f:
        return json.load(f)


def _pick(obj, keys, default=None):
    for k in keys:
        if isinstance(obj, dict) and k in obj and obj[k] not in (None, "", []):
            return obj[k]
    return default


def find_case_identifier(case):
    if not isinstance(case, dict):
        return None
    return _pick(case, ["case_id", "id", "challenge_id", "challengeId"])


def find_output_contract(case):
    """Return the output_contract as (kind, value) where kind is
    'dict'|'list'|'str'|None."""
    if not isinstance(case, dict):
        return None
    for key in ("output_contract", "outputContract", "required_fields", "requiredFields"):
        if key in case:
            v = case[key]
            if isinstance(v, dict):
                return ("dict", v)
            if isinstance(v, list):
                return ("list", v)
            if isinstance(v, str):
                return ("str", v)
    # nested: task.md often encodes it; try task / spec keys
    for key in ("task", "spec", "contract"):
        if isinstance(case.get(key), dict):
            sub = find_output_contract(case[key])
            if sub:
                return sub
    return None


def _contains_path(obj, parts):
    cur = obj
    for p in parts:
        if isinstance(cur, dict):
            if p not in cur:
                return False
            cur = cur[p]
        elif isinstance(cur, list):
            # list contracts: require the field name to be a top-level key
            return False
        else:
            return False
    return True


def check_contract(result, case):
    """Return (ok, [problems])."""
    problems = []
    # 1. case_id
    case_id = find_case_identifier(case)
    res_id = _pick(result, ["case_id", "id", "challenge_id"]) if isinstance(result, dict) else None
    if case_id is not None:
        if res_id is None:
            problems.append("result.json missing case_id")
        elif str(res_id) != str(case_id):
            problems.append("case_id mismatch: result=%r case=%r" % (res_id, case_id))
    # 2. status
    if not isinstance(result, dict) or not result.get("status"):
        problems.append("result.json missing status")
    # 3. change records
    if isinstance(result, dict) and not result.get("change_log") and not result.get("change_records"):
        problems.append("result.json missing change_log/change_records")
    # 4. output_contract fields
    oc = find_output_contract(case)
    if oc is not None:
        kind, val = oc
        if kind == "dict":
            for key in val:
                if isinstance(result, dict) and key not in result:
                    problems.append("result.json missing required field: %s" % key)
                elif isinstance(result, dict) and isinstance(val[key], dict):
                    for sub in val[key]:
                        if sub not in result.get(key, {}):
                            problems.append("result.json missing %s.%s" % (key, sub))
        elif kind == "list":
            for key in val:
                if isinstance(result, dict) and key not in result:
                    problems.append("result.json missing required field: %s" % key)
        elif kind == "str":
            if isinstance(result, dict) and val not in result:
                problems.append("result.json missing required field: %s" % val)
    return (len(problems) == 0, problems)


def check_bundle_dir(directory):
    """Enforce Harbor file budget. Return (ok, [problems])."""
    problems = []
    files = []
    total = 0
    for root, dirs, names in os.walk(directory):
        for d in list(dirs):
            if d in ("__pycache__", ".git", "node_modules", ".secrets"):
                problems.append("forbidden directory: %s" % os.path.join(root, d))
        for n in names:
            fp = os.path.join(root, n)
            if os.path.islink(fp):
                problems.append("symlink not allowed: %s" % fp)
                continue
            if n.endswith((".pyc", ".pyo")):
                problems.append("cache file not allowed: %s" % fp)
                continue
            sz = os.path.getsize(fp)
            total += sz
            files.append((fp, sz))
    if len(files) > 50:
        problems.append("too many files: %d > 50" % len(files))
    for fp, sz in files:
        if sz > 500 * 1024:
            problems.append("file too large (>500KB): %s (%d bytes)" % (fp, sz))
    if total > 2 * 1024 * 1024:
        problems.append("total size >2MB: %d bytes" % total)
    # UTF-8 check for text files
    for fp, sz in files:
        if sz == 0:
            continue
        try:
            with open(fp, "rb") as f:
                f.read().decode("utf-8")
        except UnicodeDecodeError:
            problems.append("not UTF-8: %s" % fp)
    return (len(problems) == 0, problems)


def self_test():
    ok_all = True
    # case with contract
    case = {"case_id": "c1", "output_contract": {"result": {"summary": None}, "slides": None}}
    good = {"case_id": "c1", "status": "success", "result": {"summary": "x"}, "slides": [], "change_log": ["v1"]}
    bad = {"case_id": "c1", "status": "success", "change_log": []}
    ok, _ = check_contract(good, case)
    if not ok:
        print("SELF-TEST FAIL: good case should pass")
        ok_all = False
    ok, _ = check_contract(bad, case)
    if ok:
        print("SELF-TEST FAIL: missing fields should fail")
        ok_all = False
    # case_id mismatch
    ok, _ = check_contract({"case_id": "c2", "status": "success", "change_log": []}, case)
    if ok:
        print("SELF-TEST FAIL: id mismatch should fail")
        ok_all = False
    print("SELF-TEST %s" % ("PASS" if ok_all else "FAIL"))
    return 0 if ok_all else 1


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--result", default=None)
    ap.add_argument("--case", default=None)
    ap.add_argument("--bundle-dir", default=None)
    ap.add_argument("--self-test", action="store_true")
    args = ap.parse_args()

    if args.self_test:
        return self_test()

    if args.result and args.case:
        if not os.path.exists(args.result) or not os.path.exists(args.case):
            print("FAIL: file not found", file=sys.stderr)
            return 1
        result = load_json(args.result)
        case = load_json(args.case)
        ok, problems = check_contract(result, case)
    elif args.bundle_dir:
        ok, problems = check_bundle_dir(args.bundle_dir)
    else:
        print("usage: --result/--case or --bundle-dir or --self-test", file=sys.stderr)
        return 2

    if ok:
        print("PASS")
        return 0
    print("FAIL")
    for p in problems:
        print("  - " + p)
    return 1


if __name__ == "__main__":
    sys.exit(main())
```
