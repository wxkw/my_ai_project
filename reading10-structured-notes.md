# 阅读10｜文献总结与结构化笔记 — Skill 作品（BUCT P1）

> 对应赛题：`product-arena-06-6d8cf72b`。本文件是该题提交 Skill 包的完整镜像（SKILL.md + 脚本 + 说明 + 示例），供评审免登录查阅。


## GITHUB_URL.txt

```
https://github.com/wxkw/my_ai_project/blob/main/reading10-structured-notes.md
SKILL.md
```


## README.md

# literature-structured-notes — 文献总结与结构化笔记 Skill

把一篇真实论文整理为**与原文章节一一对应、字段齐备、可检索可复核的结构化笔记**：论文卡片字段化（研究问题/数据/方法条件/发现/结论/局限）、每条笔记绑定页码/段落/图表/公式锚点、知识点去重归并，输出带 `sources/uncertainty/change_log` 的 `result.json`。

## 交付内容

```
SKILL.md                     Skill 本体（触发条件、运行契约、执行步骤、输出契约、异常与术语纪律）
scripts/notes_struct.py      确定性校验工具（论文卡片字段 / 章节对齐 / 锚点 / 知识点去重）
scripts/pdf_parse.py         坐标级 PDF 结构提取（候选生成器）
scripts/verify_contract.py   result.json 契约验证器
examples/minimal_example.md  最小调用示例（仅示例，非正式评测答案）
README.md                    本说明
```

## 方法概览

1. **读真实 PDF**：`pdf_parse.py`（或平台 `pdf-text-tool`）提坐标级文字 → 渲染图核对栏位/段序 → 按原文标题层级还原章节 outline（不套通用摘要模板）。
2. **锚点索引优先**：章节/段落/图/表/公式的可引用位置先落成锚点索引；笔记锚点必须命中索引（悬空锚点 = 疑似编造，禁止）；写完笔记后反向检查索引，未被引用的段落逐条确认漏记或略读，并给出段落覆盖率。
3. **论文卡片字段化**：按受控字段记录研究问题、数据、方法、方法条件、主要发现、结论、局限；每卡绑定章节与锚点。
4. **知识点提取**：概念/变量/方法/结论拆成单条可检索条目，术语与同义表述统一归并，避免重复与矛盾。
5. **锚点回链**：每条笔记/知识点带 `page/paragraph/table/figure/formula` 锚点，粒度与可核验性匹配。
6. **确定性校验**：`notes_struct.py` 检查字段完整性、章节对齐、锚点合法性、知识点去重与近重复，error 必改、warning 人工确认。
7. **可复用交付**：`result.json` 覆盖 `output_contract` 全部字段 + `case_id/status/result/sources/uncertainty/change_log`；另落盘 `notes.json`/`notes.md`。

## 依赖

- 全部脚本**零第三方依赖**，仅 Python 标准库（Python 3.8+，运行时为 `scientific-python`）。
- PDF 提取自动降级：PyMuPDF → pdfplumber → `pdftotext -bbox`（`shutil.which` 探测）→ 无引擎时明确报错并引导使用平台工具，绝不崩溃。
- 本机无 `tesseract` 时 OCR 依赖平台 `ocr-tool`；脚本 `environment` 字段如实标注可用性。

## 使用方法（Agent 视角）

```bash
# 1. 解析原文（候选结构）
python scripts/pdf_parse.py /input/paper.pdf --out /app/work/raw.json

# 2. 整理结构化笔记后校验（输入格式见脚本 docstring）
python scripts/notes_struct.py validate \
  --notes /app/work/notes.json \
  --out /app/work/notes_report.json

# 3. 仅做知识点去重归并
python scripts/notes_struct.py dedup --notes /app/work/notes.json --out /app/work/dedup.json

# 4. 终检
python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
```

`notes_struct.py` 子命令：`validate`（全量校验）、`dedup`（仅知识点去重）；`--self-test` 运行内置自检。

## 输入 JSON 约定

```json
{
  "paper": {"title": "...", "authors": ["..."], "year": 2024, "venue": "...", "doi": "...", "abstract": "...", "keywords": ["..."]},
  "sections": [{"id": "S1", "number": "1", "heading": "Introduction", "page": 1}],
  "cards": [
    {"id": "C1", "field": "research_question", "section_id": "S1", "content": "...",
     "anchors": [{"page": 2, "paragraph": "p2", "kind": "paragraph"}]}
  ],
  "knowledge_points": [
    {"id": "K1", "text": "...", "anchors": [{"page": 3, "paragraph": "p1", "kind": "paragraph"}]}
  ]
}
```

- `field` 受控词表：`research_question/data/methods/conditions/findings/conclusion/limitations/contributions/gap/variables/metrics`
- `anchors[].kind` 受控词表：`page/paragraph/table/figure/formula`

## 适用场景与限制

- 适用：论文/综述/预印本的章节对齐笔记、论文卡片、知识点清单、可检索笔记。
- 已知限制：加密/权限受限文档无法解析（如实 `refused`）；扫描件与图片型图表依赖 OCR，置信度低于文字层；`notes_struct.py` 的字段与锚点检查是**确定性结构校验**，笔记内容的语义正确性仍需人工按原文复核。

## 自查方法

1. `python scripts/notes_struct.py --self-test` 退出码 0。
2. `python scripts/verify_contract.py --self-test` 退出码 0。
3. 交付前核对：章节骨架与原文一致、卡片字段齐备、每条笔记可指回锚点、知识点无重复/矛盾、`output_contract` 全字段覆盖。

## 示意输出

见 `examples/minimal_example.md`（**示意示例，不是任何正式案例的答案**）。


## SKILL.md

---
name: literature-structured-notes
description: 把一篇真实论文整理为与原文章节一一对应、字段齐备、可检索可复核的结构化笔记：先解析真实 PDF 还原章节与段落顺序，再按受控字段制作论文卡片（研究问题/数据/方法条件/发现/结论/局限），每条笔记绑定页码/段落/图表/公式锚点，最后用脚本做章节对齐、字段化与知识点去重归并校验，输出含 sources/uncertainty/change_log 的 result.json。当任务要求文献总结、结构化笔记、论文卡片、知识点提取或可检索笔记时使用。
---

# 文献总结与结构化笔记（literature-structured-notes）

本技能把「一篇论文」变成「能对上原文骨架、留得住关键条件、找得回出处、用得下去的笔记」，而不是一段压缩后的通读摘要。核心纪律：**对得上、留得住、找得回、用得上**。宁可标注「未报告」，也不把推测写成事实。

## 1. 触发与适用条件

- 适用：科研论文/综述/预印本的结构化笔记、章节总结、论文卡片、知识点清单、可检索笔记。
- 不适用：仅要求一句话摘要、纯润色改写、无原文依据的泛化总结。此时不得套用本技能。
- 聚焦方向：**论文卡片字段化 + 章节对齐 + 锚点回链 + 知识点去重归并**。

## 2. 运行时契约（必须逐条遵守）

- 本 Skill 安装于 `/skills/weekly-skill`；脚本位于 `<skill_dir>/scripts/`，运行时工作目录不同则先按 `SKILL.md` 位置拼接绝对路径。
- 输入固定为 `/input/case.json` 与 `/input/task.md`，以及其指定的真实材料文件（PDF/Office）。**必须读真实 PDF，不得依据文件名、领域标签或题面简介编造内容**；PDF 解析没有预置答案层。
- 中间文件写 `/app/work`（原始解析 JSON、章节切分、卡片与知识点草稿、校验报告）。
- 最终交付与可编辑文件写 `/app/output`；必须产出合法 `/app/output/result.json`。
- 运行时工具名以 `environment/resources.yaml` 或实际暴露列表为准；至少识别：文字提取（`pdf-text-tool`）、页面渲染（`pdf-render-tool`）、OCR（`ocr-tool`）、科学 Python（`scientific-python`）。不假设工具名。
- 单 case 预算：64 次模型请求 / 900 秒 / 每响应 16384 tokens（含推理）。尽早落盘诚实中间产物。

## 3. 执行步骤

1. **读契约**：读 `/input/case.json`、`/input/task.md`、（可选）`environment/resources.yaml`；确定输入 PDF 路径、任务范围（全篇/指定章节/指定问题）与 `output_contract` 全部字段。`output_contract` 是权威，最终 `result.json` 必须逐一覆盖。
2. **解析原文**：有文字层优先运行 `scripts/pdf_parse.py` 得到带页码/坐标的块与阅读顺序；再用 `pdf-render-tool` 渲染关键页核对栏位、段序、图表位置，双栏跨页尤其要核。无文字层走 OCR 管线（见第 8 节）。脚本输出为**候选**。
3. **建章节骨架与锚点索引**：按原文标题层级（编号 + 字号/加粗 + 位置）还原章节 outline，保留章节间承接关系；每段归入章节，段落分配唯一锚点（`page/paragraph`），图表/公式分配编号锚点。这些锚点合在一起构成**锚点索引**（原文全部可引用位置的清单，落盘 `/app/work/anchors.json` 或同构结构）：后续每条笔记的锚点必须从索引中选取，**不得引用索引中不存在的位置（悬空锚点 = 疑似编造，禁止）**；写完全部笔记后反向检查索引——未被任何笔记引用的段落逐条人工确认是漏记（补笔记）还是确属略读（写入 `uncertainty`），并给出段落覆盖率说明。**不套用通用摘要模板**，笔记骨架必须与论文自身结构一致。
4. **填论文卡片**：按受控字段记录——`research_question`（研究问题）、`data`（数据）、`methods`（方法）、`conditions`（方法条件，尤其是让结论成立的前提）、`findings`（主要发现）、`conclusion`（结论）、`limitations`（局限）；可选 `contributions/gap/variables/metrics`。每条卡片绑定 `section_id` 与锚点。
5. **提知识点**：把重要概念、变量、方法、结论拆成单条可检索知识点；术语/缩写/同义表述统一（见第 7 节），避免条目重复或彼此矛盾；每条知识点带锚点。
6. **确定性校验**：用 `scientific-python` 运行 `scripts/notes_struct.py validate --notes /app/work/notes.json --out /app/work/notes_report.json`；修正 error（字段缺失/章节错位/锚点缺失/知识点重复），warning（近重复/定位过粗）人工确认并写入 `uncertainty`。
7. **写结果**：生成 `/app/output/result.json`（见第 5 节），并落盘 `/app/output/notes.json`、`/app/output/notes.md`（可检索笔记）等可复用产物。
8. **终检**：运行 `python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json`，确认 PASS。

## 4. 笔记字段与锚点格式

- 论文卡片字段受控词表：`research_question / data / methods / conditions / findings / conclusion / limitations / contributions / gap / variables / metrics`。
- 锚点对象：`{ "page": 3, "paragraph": "p2", "kind": "paragraph" }`；`kind` 受控词表 `page / paragraph / table / figure / formula`；表格/图/公式用对应编号（如 `table: "Table 1"`）。
- 知识点条目：`{ "id": "K1", "text": "...", "anchors": [...] }`。

## 5. result.json 契约

每个 case 写一份 `/app/output/result.json`，字段如下，并**覆盖 `output_contract` 声明的全部字段**：

```json
{
  "case_id": "<来自 case.json>",
  "status": "success | partial | unclear | refused",
  "result": {
    "paper_card": { "research_question": "...", "data": "...", "methods": "...", "conditions": "...", "findings": "...", "conclusion": "...", "limitations": "..." },
    "sections": [ { "id": "S1", "number": "1", "heading": "Introduction", "page": 1, "summary": "..." } ],
    "cards": [ { "id": "C1", "field": "research_question", "section_id": "S1", "content": "...", "anchors": [...] } ],
    "knowledge_points": [ { "id": "K1", "text": "...", "anchors": [...] } ]
  },
  "sources": { "<卡片/知识点/结论键>": { "page": 2, "paragraph": "p2", "table": null, "figure": null, "formula": null, "basis": "text_layer|ocr|render" } },
  "uncertainty": [ "..." ],
  "change_log": [ "..." ],
  "artifacts": [ "notes.json", "notes.md" ]
}
```

- `status` 如实：字段/章节/知识点全部覆盖且锚点可核验为 `success`；部分章节或字段缺失为 `partial`；无法判断材料内容为 `unclear`；不可读/加密且拒绝推断为 `refused`。
- 未报告项（如论文未报告数据量/局限）在 `result` 对应字段写「未报告」，并在 `uncertainty` 说明，不写成事实。

## 6. 证据回链纪律

- 每条关键笔记、每条知识点必须有 `sources` 锚点（页码 + 段落/图表/公式编号），锚点粒度与可核验性匹配。
- 锚点必须命中第 3 步锚点索引中的真实位置；**悬空锚点（索引中不存在的页码/段落/图表编号）一律视为疑似编造，必须修正或剔除**，不得带入交付物。
- 论断、数值、变量、方法条件必须与原文一致；锚点必须指向真正对应的位置，不得笼统给一个出处。
- 未报告、无法判断、材料冲突**分别**写入 `uncertainty`；无法判断不得写成事实。

## 7. 术语与专业表达纪律（必写，硬要求）

- 内置**术语表/不可译清单**：领域术语、缩写（首次出现全称+缩写）、专有名词、变量与参数名、单位、公式符号、图表编号、文献编号。
- **原文照录**：专有名词、缩写、公式符号、单位、图表编号、文献编号一律照录，不改写、不音译发挥。
- **不改变语义骨架**：笔记中的论断不改变限定强度（only/at least/approximately/significantly…）、否定范围、因果与让步关系、数字与单位；让结论成立的前提条件必须完整保留。
- 同义表述归并到同一规范词条（术语表控制），避免同概念多写法造成条目重复或矛盾。

## 8. 异常处理

- **文字层缺失/扫描件**：`pdf-render-tool` 300 DPI 渲染 → 去噪/去倾斜 → `ocr-tool` 分区识别 → 后校正；OCR 结果标 `basis: ocr`，存疑字 `[unreadable]`。
- **加密/权限受限文档**：如实 `refused`，写明原因，不强行破解。
- **双栏错序/跨页**：用 `pdf_parse.py` 阅读顺序 + 渲染图核对；跨栏/跨页段落合并并标来源。
- **图表/公式缺失或为图片**：渲染 + OCR 提取题注与公式；无法提取的图表在 `uncertainty` 列明，公式重建标「推断」。
- **超长文/非中文论文**：按章节分块处理，术语表统一口径；非中文术语保留原文并给译名对照。
- **工具缺失**：用可用替代并记录偏差；确实无法完成则如实 `refused` 并给出手工接管位置。

## 9. 预算纪律

- 64 次模型请求 / 900 秒 / 16384 tokens（含推理）内完成一个 case。
- 优先顺序：先落盘 `result.json` 骨架 → 章节骨架 → 论文卡片 → 知识点 → 校验报告 → 补 `sources/uncertainty/change_log`。
- 按章节分块提取，批量运行校验脚本；接近上限时确保已落盘结果含 `limits` 与 `uncertainty`。

## 10. 终检

最后必须运行：

```bash
python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
```

确认 `PASS`（退出码 0）后再结束；同时确认 `scripts/notes_struct.py --self-test` 退出码 0（交付自检）。

## 11. 复用脚本

- `scripts/pdf_parse.py`：坐标级 PDF 结构提取（候选生成器，需渲染图核验）。
- `scripts/notes_struct.py`：确定性校验（论文卡片字段/章节对齐/锚点/知识点去重），用法见 `README.md` 与脚本 `--help`。
- `scripts/verify_contract.py`：result.json 契约验证。


## examples/minimal_example.md

# 最小调用示例（literature-structured-notes）

> **仅示例，非正式评测答案。** 以下内容用于说明接口与完整调用流程，不冒充任何正式案例结果，不含任何真实 benchmark 分数或评测结论。

## 1. 假设输入

`/input/case.json` 示意（正式字段以平台为准）：

```json
{
  "case_id": "demo-case-06",
  "task": "阅读论文并输出章节对齐的结构化笔记与论文卡片，关键结论回原文位置。",
  "materials": [{ "path": "/input/paper.pdf" }]
}
```

## 2. 解析原文（候选结构，需渲染图核验）

```bash
python scripts/pdf_parse.py /input/paper.pdf --out /app/work/raw.json
```

## 3. 整理结构化笔记（示意）

`/app/work/notes.json`：

```json
{
  "paper": {
    "title": "Example Study", "authors": ["Alice", "Bob"], "year": 2024,
    "venue": "J. Example", "doi": "10.0000/example",
    "abstract": "...", "keywords": ["method", "benchmark"]
  },
  "sections": [
    {"id": "S1", "number": "1", "heading": "Introduction", "page": 1},
    {"id": "S2", "number": "2", "heading": "Methods", "page": 3}
  ],
  "cards": [
    {"id": "C1", "field": "research_question", "section_id": "S1",
     "content": "研究问题……", "anchors": [{"page": 1, "paragraph": "p1", "kind": "paragraph"}]},
    {"id": "C2", "field": "methods", "section_id": "S2",
     "content": "方法……", "anchors": [{"page": 3, "paragraph": "p2", "kind": "paragraph"}]}
  ],
  "knowledge_points": [
    {"id": "K1", "text": "模型 A 优于基线 B", "anchors": [{"page": 5, "paragraph": "p1", "kind": "paragraph"}]}
  ]
}
```

## 4. 运行校验

```bash
python scripts/notes_struct.py validate --notes /app/work/notes.json --out /app/work/notes_report.json
```

示意报告（节选）：

```json
{
  "tool": "notes_struct",
  "ok": true,
  "summary": {
    "sections": 2,
    "uncovered_sections": 0,
    "cards": 2,
    "knowledge_points": 1,
    "dedup_kept": 1,
    "duplicate_groups": 0
  }
}
```

## 5. 终检

```bash
python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
```

示意 `result.json`（节选）：

```json
{
  "case_id": "demo-case-06",
  "status": "success",
  "result": {
    "paper_card": {
      "research_question": "……", "data": "……", "methods": "……",
      "conditions": "……", "findings": "……", "conclusion": "……", "limitations": "未报告"
    },
    "sections": [{"id": "S1", "number": "1", "heading": "Introduction", "page": 1, "summary": "……"}],
    "cards": [{"id": "C1", "field": "research_question", "section_id": "S1", "content": "……", "anchors": [{"page": 1, "paragraph": "p1", "kind": "paragraph"}]}],
    "knowledge_points": [{"id": "K1", "text": "模型 A 优于基线 B", "anchors": [{"page": 5, "paragraph": "p1", "kind": "paragraph"}]}]
  },
  "sources": {"C1": {"page": 1, "paragraph": "p1", "basis": "text_layer"}},
  "uncertainty": ["论文未报告 limitations"],
  "change_log": ["v1 章节骨架", "v2 填充卡片并校验"]
}
```

以上均为示意数据，正式评测由平台提供固定案例与白板。


## scripts/notes_struct.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
notes_struct.py -- 文献总结与结构化笔记的确定性校验工具（零第三方依赖）。

本工具只做「校验与结构化」，不生成笔记内容。对一份已整理的结构化笔记
JSON，逐项核验"对得上、留得住、找得回、用得上"四类风险：

  1. 论文卡片字段化    —— 研究问题/数据/方法条件/发现/结论/局限是否字段齐备
  2. 章节对齐          —— 每条笔记是否落到真实存在的章节，章节覆盖是否完整
  3. 锚点校验          —— 每个关键结论能否指回页码/段落/表/图/公式
  4. 知识点去重归并    —— 归一化后识别重复与近重复条目，输出可合并清单

输入 JSON 约定（UTF-8）：

  notes.json:
    {
      "paper": {"title":"...", "authors":["..."], "year":2024,
                "venue":"...", "doi":"...", "abstract":"...", "keywords":["..."]},
      "sections": [{"id":"S1","number":"1","heading":"Introduction","page":1}],
      "cards": [
        {"id":"C1","field":"research_question","section_id":"S2",
         "content":"...","anchors":[{"page":2,"paragraph":"p2","kind":"paragraph"}]}
      ],
      "knowledge_points": [
        {"id":"K1","text":"...","anchors":[{"page":3,"paragraph":"p1","kind":"paragraph"}]}
      ]
    }

  field 受控词表：research_question / data / methods / conditions /
  findings / conclusion / limitations / contributions / gap /
  variables / metrics
  anchor.kind 受控词表：page / paragraph / table / figure / formula

外部工具探测：本工具不依赖 pdftotext/tesseract，但报告 environment 字段
如实标注两者可用性（shutil.which 探测，缺失不报错）。

用法：
  python notes_struct.py validate --notes notes.json [--out report.json]
  python notes_struct.py dedup --notes notes.json [--out dedup.json]
  python notes_struct.py --self-test

退出码：0=通过（含仅警告），1=存在 error 级违规，2=用法/输入错误，3=自检失败。
"""
import argparse
import json
import re
import shutil
import sys
from collections import OrderedDict

for _stream in (sys.stdout, sys.stderr):
    try:
        _stream.reconfigure(encoding="utf-8")
    except Exception:  # noqa: BLE001
        pass

CARD_FIELDS = {
    "research_question", "data", "methods", "conditions", "findings",
    "conclusion", "limitations", "contributions", "gap", "variables", "metrics",
}
ANCHOR_KINDS = {"page", "paragraph", "table", "figure", "formula"}
PAPER_META = [
    ("title", "题名"), ("authors", "作者"), ("year", "年份"),
    ("venue", "期刊/会议/来源"), ("doi", "DOI/标识符"),
    ("abstract", "摘要"), ("keywords", "关键词"),
]


def load_json_file(path):
    with open(path, "r", encoding="utf-8-sig") as f:
        return json.load(f)


def probe_tools():
    return {
        "pdftotext": shutil.which("pdftotext") or None,
        "tesseract": shutil.which("tesseract") or None,
    }


def _sections(notes):
    secs = notes.get("sections") if isinstance(notes, dict) else []
    return secs if isinstance(secs, list) else []


def _cards(notes):
    cs = notes.get("cards") if isinstance(notes, dict) else []
    return cs if isinstance(cs, list) else []


def _kps(notes):
    ks = notes.get("knowledge_points") if isinstance(notes, dict) else []
    return ks if isinstance(ks, list) else []


def validate_paper(notes):
    paper = notes.get("paper") if isinstance(notes, dict) else {}
    if not isinstance(paper, dict):
        paper = {}
    present, missing = [], []
    for key, label in PAPER_META:
        val = paper.get(key)
        if val not in (None, "", []):
            present.append(key)
        else:
            missing.append({"key": key, "label": label})
    return {
        "card": {
            "title": paper.get("title"),
            "authors": paper.get("authors"),
            "year": paper.get("year"),
            "venue": paper.get("venue"),
            "doi": paper.get("doi"),
            "abstract": paper.get("abstract"),
            "keywords": paper.get("keywords"),
        },
        "present": present,
        "missing": missing,
    }


def validate_anchors(anchors, item_id):
    problems = []
    if not isinstance(anchors, list) or len(anchors) == 0:
        problems.append({"item_id": item_id, "severity": "error",
                         "detail": "缺少锚点（anchors 为空），关键结论无法指回原文"})
        return problems
    for i, a in enumerate(anchors):
        if not isinstance(a, dict):
            problems.append({"item_id": item_id, "severity": "error",
                             "detail": "anchors[%d] 不是对象" % i})
            continue
        kind = a.get("kind")
        if kind not in ANCHOR_KINDS:
            problems.append({"item_id": item_id, "severity": "error",
                             "detail": "anchors[%d].kind=%r 不在受控词表 %s"
                                       % (i, kind, sorted(ANCHOR_KINDS))})
        page = a.get("page")
        if page is not None and (not isinstance(page, int) or isinstance(page, bool) or page < 1):
            problems.append({"item_id": item_id, "severity": "error",
                             "detail": "anchors[%d].page=%r 不是正整数" % (i, page)})
        locators = [k for k in ("paragraph", "table", "figure", "formula")
                    if a.get(k) not in (None, "")]
        if page is None and not locators:
            problems.append({"item_id": item_id, "severity": "warning",
                             "detail": "anchors[%d] 既无 page 也无 paragraph/table/figure/formula 定位" % i})
    return problems


def validate_section_alignment(notes):
    secs = _sections(notes)
    sec_ids = []
    sec_by_id = {}
    problems = []
    for i, s in enumerate(secs):
        if not isinstance(s, dict):
            problems.append({"item_id": "sections[%d]" % i, "severity": "error",
                             "detail": "章节条目不是对象"})
            continue
        sid = s.get("id")
        if sid is None or str(sid).strip() == "":
            problems.append({"item_id": "sections[%d]" % i, "severity": "error",
                             "detail": "章节缺少 id"})
            continue
        if sid in sec_by_id:
            problems.append({"item_id": sid, "severity": "error",
                             "detail": "章节 id 重复"})
        sec_by_id[sid] = s
        sec_ids.append(sid)
        if not s.get("heading"):
            problems.append({"item_id": sid, "severity": "warning",
                             "detail": "章节缺少 heading（题目）"})
    coverage = OrderedDict((sid, 0) for sid in sec_ids)
    for c in _cards(notes):
        if not isinstance(c, dict):
            problems.append({"item_id": "card", "severity": "error",
                             "detail": "卡片条目不是对象"})
            continue
        sid = c.get("section_id")
        if sid is None:
            problems.append({"item_id": c.get("id"), "severity": "error",
                             "detail": "卡片缺少 section_id，无法章节对齐"})
        elif sid not in sec_by_id:
            problems.append({"item_id": c.get("id"), "severity": "error",
                             "detail": "section_id=%r 在 sections 中不存在" % sid})
        else:
            coverage[sid] = coverage.get(sid, 0) + 1
    uncovered = [sid for sid, n in coverage.items() if n == 0]
    return {
        "section_ids": sec_ids,
        "coverage": coverage,
        "uncovered_sections": uncovered,
        "problems": problems,
    }


def validate_card(card, sec_ids):
    problems = []
    cid = card.get("id") if isinstance(card, dict) else None
    if not isinstance(card, dict):
        return [{"item_id": None, "severity": "error", "detail": "卡片不是对象"}]
    if not cid:
        problems.append({"item_id": None, "severity": "error", "detail": "卡片缺少 id"})
    field = card.get("field")
    if field not in CARD_FIELDS:
        problems.append({"item_id": cid, "severity": "error",
                         "detail": "field=%r 不在受控词表 %s" % (field, sorted(CARD_FIELDS))})
    content = card.get("content")
    if content is None or str(content).strip() == "":
        problems.append({"item_id": cid, "severity": "error", "detail": "卡片 content 为空"})
    problems.extend(validate_anchors(card.get("anchors"), cid))
    return problems


def _norm_text(s):
    s = str(s or "")
    s = s.lower()
    s = re.sub(r"\s+", " ", s)
    s = re.sub(r"[^\w\u4e00-\u9fff]", "", s)
    return s


def dedup_knowledge_points(kps):
    groups = OrderedDict()
    order = []
    problems = []
    for kp in kps:
        if not isinstance(kp, dict):
            problems.append({"item_id": None, "severity": "error", "detail": "知识点条目不是对象"})
            continue
        kid = kp.get("id")
        if not kid:
            problems.append({"item_id": None, "severity": "error", "detail": "知识点缺少 id"})
            continue
        text = kp.get("text", "")
        if not str(text).strip():
            problems.append({"item_id": kid, "severity": "error", "detail": "知识点 text 为空"})
            continue
        norm = _norm_text(text)
        if not norm:
            problems.append({"item_id": kid, "severity": "error", "detail": "知识点归一化后为空"})
            continue
        if norm not in groups:
            groups[norm] = {"canonical_id": kid, "text": text, "ids": [kid]}
            order.append(norm)
        else:
            groups[norm]["ids"].append(kid)
    duplicates = []
    near_duplicates = []
    kept = []
    for norm in order:
        g = groups[norm]
        if len(g["ids"]) > 1:
            duplicates.append({"canonical_id": g["canonical_id"], "merged_ids": g["ids"],
                               "text": g["text"]})
        else:
            kept.append({"id": g["canonical_id"], "text": g["text"]})
    # 近重复候选：一条归一化文本是另一条的子串（长度相近）
    keys = list(groups.keys())
    seen = set()
    for i in range(len(keys)):
        for j in range(i + 1, len(keys)):
            a, b = keys[i], keys[j]
            if a == b:
                continue
            short, long_ = (a, b) if len(a) <= len(b) else (b, a)
            if len(short) >= 12 and short in long_ and len(short) / max(1, len(long_)) >= 0.7:
                pair = tuple(sorted([groups[a]["canonical_id"], groups[b]["canonical_id"]]))
                if pair not in seen:
                    seen.add(pair)
                    near_duplicates.append({
                        "pair": [groups[a]["canonical_id"], groups[b]["canonical_id"]],
                        "texts": [groups[a]["text"], groups[b]["text"]],
                    })
    return {
        "total": len(kps),
        "kept": len(kept),
        "duplicate_groups": duplicates,
        "near_duplicate_candidates": near_duplicates,
        "canonical": kept,
        "problems": problems,
    }


def build_report(notes):
    secs = _sections(notes)
    cards = _cards(notes)
    kps = _kps(notes)
    sec_align = validate_section_alignment(notes)
    sec_ids = sec_align["section_ids"]
    paper = validate_paper(notes)
    card_problems = []
    for c in cards:
        card_problems.append({"id": c.get("id") if isinstance(c, dict) else None,
                              "problems": validate_card(c, sec_ids)})
    kp_anchor_problems = []
    for kp in kps:
        if isinstance(kp, dict):
            kp_anchor_problems.extend(validate_anchors(kp.get("anchors"), kp.get("id")))
    dedup = dedup_knowledge_points(kps)

    errors = list(paper["missing"])  # 元数据缺失按 error 计入（可复用笔记需要）
    errors = [{"item_id": "paper", "severity": "error",
               "detail": "论文元数据缺少 %s(%s)" % (m["key"], m["label"])}
              for m in paper["missing"]]
    errors += [p for p in sec_align["problems"] if p["severity"] == "error"]
    warnings = [p for p in sec_align["problems"] if p["severity"] == "warning"]
    for cp in card_problems:
        for p in cp["problems"]:
            (errors if p["severity"] == "error" else warnings).append(p)
    for p in kp_anchor_problems:
        (errors if p["severity"] == "error" else warnings).append(p)
    for p in dedup["problems"]:
        errors.append(p)
    for d in dedup["duplicate_groups"]:
        errors.append({"item_id": d["canonical_id"], "severity": "error",
                       "detail": "知识点重复，需归并：%s" % d["merged_ids"]})
    for nd in dedup["near_duplicate_candidates"]:
        warnings.append({"item_id": nd["pair"][0], "severity": "warning",
                         "detail": "疑似近重复条目，请人工确认：%s" % nd["pair"]})

    return {
        "tool": "notes_struct",
        "ok": len(errors) == 0,
        "summary": {
            "sections": len(secs),
            "uncovered_sections": len(sec_align["uncovered_sections"]),
            "cards": len(cards),
            "knowledge_points": len(kps),
            "dedup_kept": dedup["kept"],
            "duplicate_groups": len(dedup["duplicate_groups"]),
            "near_duplicate_candidates": len(dedup["near_duplicate_candidates"]),
            "error_count": len(errors),
            "warning_count": len(warnings),
        },
        "paper_card": paper,
        "section_alignment": sec_align,
        "cards": card_problems,
        "knowledge_point_dedup": dedup,
        "errors": errors,
        "warnings": warnings,
        "environment": probe_tools(),
    }


def emit(obj, out_path):
    txt = json.dumps(obj, ensure_ascii=False, indent=2)
    if out_path:
        with open(out_path, "w", encoding="utf-8") as f:
            f.write(txt)
        print("wrote %s" % out_path, file=sys.stderr)
    else:
        print(txt)


def _make_good_notes():
    return {
        "paper": {"title": "Example Study", "authors": ["A", "B"], "year": 2024,
                  "venue": "J. Example", "doi": "10.0000/example",
                  "abstract": "...", "keywords": ["x"]},
        "sections": [
            {"id": "S1", "number": "1", "heading": "Introduction", "page": 1},
            {"id": "S2", "number": "2", "heading": "Methods", "page": 3},
        ],
        "cards": [
            {"id": "C1", "field": "research_question", "section_id": "S1",
             "content": "研究问题", "anchors": [{"page": 1, "paragraph": "p1", "kind": "paragraph"}]},
            {"id": "C2", "field": "methods", "section_id": "S2",
             "content": "方法", "anchors": [{"page": 3, "paragraph": "p2", "kind": "paragraph"}]},
        ],
        "knowledge_points": [
            {"id": "K1", "text": "模型 A 优于基线 B", "anchors": [{"page": 5, "paragraph": "p1", "kind": "paragraph"}]},
            {"id": "K2", "text": "基线 B 用于对照", "anchors": [{"page": 3, "table": "T1", "kind": "table"}]},
        ],
    }


def _make_bad_notes():
    notes = _make_good_notes()
    notes["paper"] = {"title": "Example Study"}  # 缺元数据
    notes["cards"][0]["section_id"] = "S999"     # 章节不存在
    notes["cards"][0]["anchors"] = []            # 无锚点
    notes["cards"][1]["field"] = "unknown_field"  # 字段越界
    notes["knowledge_points"][1]["text"] = notes["knowledge_points"][0]["text"]  # 重复
    notes["knowledge_points"][1]["id"] = "K2"
    return notes


def self_test():
    failures = []
    good = build_report(_make_good_notes())
    if good["ok"] is not True:
        failures.append("good case 应通过，实际 ok=%s" % good["ok"])
    if good["summary"]["uncovered_sections"] != 0:
        failures.append("good case 章节应全覆盖")
    if good["summary"]["duplicate_groups"] != 0:
        failures.append("good case 不应有重复知识点")

    bad = build_report(_make_bad_notes())
    if bad["ok"] is not False:
        failures.append("bad case 应失败，实际 ok=%s" % bad["ok"])
    btypes = {e["detail"].split("：")[0].split(" ")[0] for e in bad["errors"]}
    has_meta = any(e["detail"].startswith("论文元数据缺少") for e in bad["errors"])
    has_section = any("section_id" in e["detail"] for e in bad["errors"])
    has_anchor = any(e["detail"].startswith("缺少锚点") for e in bad["errors"])
    has_field = any("field" in e["detail"] for e in bad["errors"])
    has_dup = any(e["detail"].startswith("知识点重复") for e in bad["errors"])
    for cond, name in ((has_meta, "元数据缺失"), (has_section, "章节错位"),
                       (has_anchor, "锚点缺失"), (has_field, "字段越界"), (has_dup, "知识点重复")):
        if not cond:
            failures.append("bad case 应报：%s" % name)

    if failures:
        for f in failures:
            print("SELF-TEST FAIL: %s" % f)
        return 3
    print("SELF-TEST PASS")
    return 0


def main():
    ap = argparse.ArgumentParser(description="文献结构化笔记确定性校验工具")
    ap.add_argument("command", nargs="?", default="validate",
                    choices=["validate", "dedup", "self-test"])
    ap.add_argument("--notes", default=None, help="结构化笔记 JSON")
    ap.add_argument("--out", default=None, help="报告输出路径")
    ap.add_argument("--self-test", action="store_true", help="运行内置自检")
    args = ap.parse_args()

    if args.self_test or args.command == "self-test":
        return self_test()

    if args.notes is None:
        print("error: --notes 必填", file=sys.stderr)
        return 2
    try:
        notes = load_json_file(args.notes)
    except FileNotFoundError as e:
        print("error: 文件不存在 %s" % e, file=sys.stderr)
        return 2
    except json.JSONDecodeError as e:
        print("error: JSON 解析失败 %s" % e, file=sys.stderr)
        return 2

    if args.command == "dedup":
        emit(dedup_knowledge_points(_kps(notes)), args.out)
        return 0

    rep = build_report(notes)
    emit(rep, args.out)
    return 0 if rep["ok"] else 1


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
