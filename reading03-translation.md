# 阅读03｜文献翻译 — Skill 作品（BUCT P1）

> 对应赛题：`product-arena-01-5a9928c1`。本文件是该题提交 Skill 包的完整镜像（SKILL.md + 脚本 + 说明 + 示例），供评审免登录查阅。


## GITHUB_URL.txt

```
https://github.com/wxkw/my_ai_project/blob/main/reading03-translation.md
SKILL.md
```


## README.md

# literature-translation — 科研文献双语对照翻译 Skill

把一篇真实科研 PDF 翻译为**可逐段指回原文的双语对照结果**：术语全篇锁定、段号一一对应、数字/单位/公式/引用与否定/限定关系保真，译不准处显式标注，输出带 `sources/uncertainty/change_log` 的 `result.json`。

## 交付内容

```
SKILL.md                       Skill 本体（触发条件、运行契约、执行步骤、输出契约、异常与术语纪律）
scripts/translation_check.py   确定性校验工具（术语锁定 / 段落对齐 / 保真检查 / 未译清单）
scripts/pdf_parse.py           坐标级 PDF 结构提取（候选生成器）
scripts/verify_contract.py     result.json 契约验证器
examples/minimal_example.md    最小调用示例（仅示例，非正式评测答案）
README.md                      本说明
```

## 方法概览

1. **读真实 PDF**：`pdf_parse.py`（或平台 `pdf-text-tool`）提坐标级文字 → 渲染图核对栏位/段序 → 建立「章-段-句」骨架与唯一段号。
2. **术语表驱动 + 译前保真基线**：抽取术语/缩写/公式符号/单位/图表与文献编号，形成术语表与不可译清单；同一术语全篇唯一译名，`do_not_translate` 项原文照录。同一步骤为每段建立译前保真基线（数字/单位/希腊字母/引用/否定/限定标记），供译后逐项回填核对。
3. **语义分段翻译**：按语义边界分段，携带上下文与已锁定术语逐段翻译，处理跨页/跨栏/跨章节，段号与原文一一对应；页底未完句标记为跨页续段，合并上下文翻译，不补齐句号。
4. **双语对照**：每段输出原文/译文/段号/页码/译法依据；图表题注与表头单独翻译并指回编号。
5. **确定性核验**：`translation_check.py` 检查段落对齐、术语锁定、数字/单位/公式/引用/否定/限定保真、未译片段，error 必改、warning 人工确认。
6. **可复核交付**：`result.json` 覆盖 `output_contract` 全部字段 + `case_id/status/result/sources/uncertainty/change_log`。

## 依赖

- 全部脚本**零第三方依赖**，仅 Python 标准库（Python 3.8+，运行时为 `scientific-python`）。
- PDF 提取自动降级：PyMuPDF → pdfplumber → `pdftotext -bbox`（`shutil.which` 探测）→ 无引擎时明确报错并引导使用平台 `pdf-text-tool`/`pdf-render-tool`/`ocr-tool`，绝不崩溃。
- 本机无 `tesseract` 时 OCR 依赖平台 `ocr-tool`；脚本 `environment` 字段如实标注可用性。

## 使用方法（Agent 视角）

```bash
# 1. 解析原文（候选结构）
python scripts/pdf_parse.py /input/paper.pdf --out /app/work/raw.json

# 2. 整理三段结构后核验（输入格式见脚本 docstring）
python scripts/translation_check.py check \
  --source /app/work/source.json \
  --translation /app/work/translation.json \
  --glossary /app/work/glossary.json \
  --out /app/work/check_report.json

# 3. 终检
python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
```

`translation_check.py` 子命令：`check`（全量核验）、`align`（仅段落对齐）、`glossary`（仅术语锁定）、`untranslated`（仅未译清单）；`--self-test` 运行内置自检。

## 输入/输出 JSON 约定

- 原文 `source.json`：`{ "doc_id": "...", "lang": "en", "paragraphs": [ { "id": "P1", "page": 1, "section": "...", "text": "..." } ] }`
- 译文 `translation.json`：`{ "doc_id": "...", "lang": "zh", "paragraphs": [ { "id": "P1", "text": "...", "note": "..." } ] }`
- 术语表 `glossary.json`：`{ "terms": [ { "source": "...", "target": "...", "domain": "...", "do_not_translate": false } ] }`
- 报告字段：`ok/summary/alignment/glossary/fidelity/untranslated/errors/warnings/environment`（`ensure_ascii=False`）。

## 适用场景与限制

- 适用：中英（或反向）科研文献全文/段落区间的术语表驱动翻译、双语对照、译文核验。
- 已知限制：重度扫描件与图片型公式依赖 OCR，置信度低于文字层；公式的 LaTeX 重建为推断，非原文；`translation_check.py` 的术语/单位/引用规则是**确定性候选检查**，最终是否判为错误由人工确认（error 必改、warning 复核）。

## 自查方法

1. `python scripts/translation_check.py --self-test` 退出码 0。
2. `python scripts/verify_contract.py --self-test` 退出码 0。
3. 交付前核对：段号一一对应、术语表全篇一致、数字/单位/公式/引用/否定/限定未丢失、每段可指回页码、`output_contract` 全字段覆盖。

## 示意输出

见 `examples/minimal_example.md`（**示意示例，不是任何正式案例的答案**）。


## SKILL.md

---
name: literature-translation
description: 把一篇真实科研文献（PDF）翻译为可逐段指回原文的双语对照结果：先解析真实 PDF 建立带页码/段号的原文章节，再抽取并锁定领域术语表，按语义边界分段翻译并保留数字、单位、公式、图表与文献编号及否定/限定关系，最后用脚本核验术语一致率、段落完整率与保真度，输出含 sources/uncertainty/change_log 的 result.json。当任务要求文献翻译、术语表驱动翻译、双语对照或译文核验时使用。
---

# 文献翻译（literature-translation）

本技能完成「科研文献 → 可复核双语对照译文」的完整闭环。核心纪律是四条：**术语稳、段落全、关系准、可核验**。宁可把译不准的地方显式标出，也不做含混改写或遗漏。

## 1. 触发与适用条件

- 适用：论文、预印本、综述、技术报告等科研 PDF 的中英（或反向）文献翻译；要求输出双语对照、术语表、或译文核验报告的任意组合。
- 不适用：仅要求大意摘要、营销文案翻译、无原文依据的润色改写。此时不得套用本技能。
- 聚焦方向：**术语表强制锁定 + 段落级双语对齐 + 译文保真核验 + 未译项清单**。

## 2. 运行时契约（必须逐条遵守）

- 本 Skill 安装于 `/skills/weekly-skill`；脚本位于 `<skill_dir>/scripts/`，若运行时工作目录不同，先按 `SKILL.md` 所在位置拼接绝对路径。
- 输入固定为 `/input/case.json` 与 `/input/task.md`，以及 `case.json`/`task.md` 指定的真实材料文件（PDF/Office）。**必须读真实 PDF，不得依据文件名、领域标签或题面简介编造原文内容**；PDF 解析没有预置答案层。
- 中间文件写 `/app/work`（原始解析 JSON、分段草稿、术语表草稿、核验中间报告）。
- 最终交付与可编辑文件写 `/app/output`；必须产出合法 `/app/output/result.json`。
- 运行时工具名以 `environment/resources.yaml` 或实际暴露的工具列表为准；至少识别：文字提取（`pdf-text-tool`）、页面渲染（`pdf-render-tool`）、OCR（`ocr-tool`）、科学 Python（`scientific-python`）。不假设工具名。
- 单 case 预算：64 次模型请求 / 900 秒 / 每响应 16384 tokens（含推理）。尽早落盘诚实中间产物，任何中断都留有可用结果。

## 3. 执行步骤

1. **读契约**：读 `/input/case.json`、`/input/task.md`、（可选）`environment/resources.yaml`；确定输入 PDF 路径、翻译方向、目标语、覆盖范围（全文/指定段落区间）、以及 `output_contract` 全部字段。`output_contract` 是权威，最终 `result.json` 必须逐一覆盖。
2. **判型解析**：判断 PDF 有无文字层。有文字层优先运行 `scripts/pdf_parse.py` 得到带页码/坐标的块结构与阅读顺序；无文字层走 OCR 管线（见第 8 节）。脚本输出为**候选**，必须用 `pdf-render-tool` 渲染关键页核对栏位、段序与图表位置，尤其双栏跨页处。
3. **建原文骨架**：把原文按「章（section）→ 段（paragraph）→ 句（sentence）」切分，为每段分配唯一段号（如 `S1-P3` 或沿用 `pdf_parse.py` 的页/块），保留页眉页脚与正文的区分；跨页/跨栏段落合并并在来源中标注两页。
4. **抽术语表并锁定 + 建译前保真基线**：从标题、摘要、关键词、各章正文、图注、表头抽取术语与专有名词候选；连同缩写展开、公式符号、单位、图表编号、文献编号一起进入**术语表/不可译清单**（字段：`source`、`target`、`domain`、`do_not_translate`、`basis`）。锁定规则：同一术语全篇唯一译名；`do_not_translate=true` 的项原文照录。术语表不是提示，是强制约束，逐段执行。**同一步骤内**，为每段建立译前保真基线清单（可用脚本或人工逐段列出）：数字、单位、希腊字母/公式符号、文献编号、图表编号、否定标记、限定标记——这份清单是第 7 步核验时逐项回填核对的依据，先于翻译存在。
5. **分段翻译**：按语义边界分段（不要按屏幕行切），携带上一段末尾与已锁定术语翻译下一段；处理跨页/跨栏/跨章节衔接，段号与原文一一对应，不漏段、不重复、不错位。长文采用「术语表 + 上下文 + 本段原文」三件套输入。**跨页续段标记**：上一段未以终止标点结尾时，把下一段标记为续段，与上一段合并上下文翻译，不得单独断译、不得为页底未完句补齐句号。
6. **双语对照输出**：每段给出 `原文`、`译文`、`段号`、`页码/区块`、`译法依据`（术语依据/改写依据/未译原因）；图表题注与表头单独翻译并指回图表编号；公式按第 9 节纪律处理。
7. **核验**：先对照第 4 步的译前保真基线逐段回填核对（数字/单位/希腊字母/文献编号/图表编号应原样在译文出现，否定与限定强度不得改变），再用 `scientific-python` 运行 `scripts/translation_check.py check --source /app/work/source.json --translation /app/work/translation.json --glossary /app/work/glossary.json --out /app/work/check_report.json` 做确定性复核；按报告修正 error 级违规（漏译/术语未锁/数字单位丢失/否定丢失/引用丢失），warning 级逐条人工确认并在 `uncertainty` 中说明。
8. **写结果**：生成 `/app/output/result.json`（见第 5 节），并同步落盘 `/app/output/glossary.json`、`/app/output/bilingual.md`（可编辑双语对照）等可复用产物。
9. **终检**：运行 `python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json`，确认 PASS。

## 4. 双语对照与术语表格式

- 段落条目：`{ "id": "S1-P3", "page": 2, "section": "1 Introduction", "source": "...", "target": "...", "basis": "...", "notes": "..." }`。
- 术语表条目：`{ "source": "deep learning", "target": "深度学习", "domain": "AI", "do_not_translate": false, "basis": "Abstract P1" }`。
- 未译/待确认条目：`{ "fragment": "...", "paragraph": "S1-P3", "reason": "不可译|存疑|OCR模糊", "action": "照录|人工确认" }`。

## 5. result.json 契约

每个 case 写一份 `/app/output/result.json`，字段如下，并**覆盖 `output_contract` 声明的全部字段**：

```json
{
  "case_id": "<来自 case.json>",
  "status": "success | partial | unclear | refused",
  "result": {
    "translation": [ { "id": "S1-P3", "page": 2, "section": "...", "source": "...", "target": "...", "basis": "..." } ],
    "glossary": [ { "source": "...", "target": "...", "domain": "...", "do_not_translate": false } ],
    "untranslated_items": [ { "fragment": "...", "paragraph": "...", "reason": "..." } ],
    "quality": { "terms_locked": 0, "paragraphs_aligned": 0, "errors": [], "warnings": [] }
  },
  "sources": { "<结果键或段号>": { "page": 2, "paragraph": "S1-P3", "table": null, "figure": null, "formula": null, "basis": "text_layer|ocr|render" } },
  "uncertainty": [ "..." ],
  "change_log": [ "..." ],
  "artifacts": [ "bilingual.md", "glossary.json", "check_report.json" ]
}
```

- `status` 如实：全范围完成且核验通过为 `success`；缺段落/术语待确认/OCR 存疑为 `partial`；无法判断材料或结论为 `unclear`；无权/加密/不可读且拒绝推断为 `refused`。
- `sources` 至少给出页/段锚点，涉及表格/图/公式时填对应编号；无法判断不得写成事实。

## 6. 证据回链纪律

- 每段译文必须有段号 + 页码/区块，能指回原文；术语译法依据写明出处（如「Abstract 第 1 段」）。
- 未报告、无法判断、材料冲突**分别**写入 `uncertainty`，不得混写、不得写成已确认事实。
- 任何 OCR 校正、公式重建、推断性补全，必须在 `basis` 或 `notes` 中标注为「推断」，并降低置信描述。

## 7. 术语与专业表达纪律（必写，硬要求）

- 内置**术语表/不可译清单**，逐段强制执行：同一术语在标题、摘要、正文、图注、结论中始终同一译名；术语表不是装饰。
- **原文照录**：专有名词（人名、机构、产品、基因/蛋白名）、缩写（首次出现给全称+缩写）、公式符号、单位、图表编号（Figure/Table/Scheme N）、文献编号（[n]、作者-年份）一律照录，不做音译发挥。
- **不改变语义骨架**：不改变限定强度（only/at least/approximately/significantly…）、否定范围（no/not/without/absence…）、因果与让步关系（because/although/however/whereas…）、数字与单位、时态所表达的事实时点。
- 改写/翻译只动语言外壳；拿不准的限定、否定、因果处，显式标注为待人工确认项，禁止自行减弱或加强。

## 8. 异常处理

- **文字层缺失/扫描件模糊**：走 OCR 管线——`pdf-render-tool` 300 DPI 渲染 → 去噪/去倾斜 → `ocr-tool` 分区识别（表格/公式局部提高分辨率）→ 后校正；OCR 结果标 `basis: ocr` 且置信度下降，存疑字以 `[unreadable]` 标注。
- **双栏错序/跨页**：优先用 `pdf_parse.py` 的阅读顺序，再用渲染图逐页核对；跨栏/跨页段落合并并标两处来源。
- **图表/公式为图片**：渲染 + OCR 提取题注与公式；公式重建时明确标注「LaTeX 为推断重建，非原文」。
- **参考文献无法解析**：逐条按 `[n]` 或作者-年份边界切分原文照录；无法切分时整块照录并标 `uncertainty`，不猜测拆分。
- **材料残缺/语言混杂**：缺页/缺段在 `sources` 与 `uncertainty` 中列明；混排文本按原文语言照录，不强行翻译非目标语片段。
- **工具缺失**：用可用替代并记录偏差；确实无法完成则如实 `refused` 并给出手工接管位置。

## 9. 预算纪律

- 64 次模型请求 / 900 秒 / 16384 tokens（含推理）内完成一个 case。
- 优先顺序：先落盘 `result.json` 骨架（`case_id/status/input/result 空骨架`）→ 术语表 → 分段译文 → 核验报告 → 补全 `sources/uncertainty/change_log`。
- 分段翻译用「术语表 + 上下文 + 单段原文」控制单次 token；批量运行核验脚本减少往返；接近上限时确保已落盘结果含 `limits` 与 `uncertainty`。

## 10. 终检

最后必须运行：

```bash
python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
```

确认输出 `PASS`（退出码 0）后再结束；同时确认 `scripts/translation_check.py --self-test` 退出码 0（交付自检）。

## 11. 复用脚本

- `scripts/pdf_parse.py`：坐标级 PDF 结构提取（候选生成器，需渲染图核验）。
- `scripts/translation_check.py`：确定性校验（对齐/术语锁定/保真/未译项），用法见 `README.md` 与脚本 `--help`。
- `scripts/verify_contract.py`：result.json 契约验证。


## examples/minimal_example.md

# 最小调用示例（literature-translation）

> **仅示例，非正式评测答案。** 以下内容用于说明接口与完整调用流程，不冒充任何正式案例结果，不含任何真实 benchmark 分数或评测结论。

## 1. 假设输入

`/input/case.json` 示意（正式字段以平台为准）：

```json
{
  "case_id": "demo-case-01",
  "task": "将论文第 1–2 页摘要与引言翻译为中文，并输出术语表与双语对照。",
  "materials": [{ "path": "/input/paper.pdf" }]
}
```

## 2. 解析原文（候选结构，需渲染图核验）

```bash
python scripts/pdf_parse.py /input/paper.pdf --pages 1-2 --out /app/work/raw.json
```

## 3. 整理三段结构（原文/译文/术语表，示意）

`/app/work/source.json`：

```json
{
  "doc_id": "demo-case-01",
  "lang": "en",
  "paragraphs": [
    {"id": "P1", "page": 1, "section": "Abstract", "text": "Deep learning models achieved an accuracy of 92.3% (P < 0.01) on 5 mM NaCl buffer."},
    {"id": "P2", "page": 2, "section": "1 Introduction", "text": "However, the method does not fail even without labeled data [12,14]."}
  ]
}
```

`/app/work/translation.json`：

```json
{
  "doc_id": "demo-case-01",
  "lang": "zh",
  "paragraphs": [
    {"id": "P1", "text": "深度学习模型在 5 mM NaCl 缓冲液上取得了 92.3% 的准确率（P < 0.01）。"},
    {"id": "P2", "text": "然而，即使没有标注数据，该方法也不会失效 [12,14]。"}
  ]
}
```

`/app/work/glossary.json`：

```json
{
  "terms": [
    {"source": "Deep learning", "target": "深度学习", "domain": "AI", "do_not_translate": false},
    {"source": "accuracy", "target": "准确率", "domain": "ML", "do_not_translate": false}
  ]
}
```

## 4. 运行核验

```bash
python scripts/translation_check.py check \
  --source /app/work/source.json \
  --translation /app/work/translation.json \
  --glossary /app/work/glossary.json \
  --out /app/work/check_report.json
```

示意报告（节选）：

```json
{
  "tool": "translation_check",
  "ok": true,
  "summary": {
    "source_paragraphs": 2,
    "translation_paragraphs": 2,
    "aligned": 2,
    "glossary_locked": 2,
    "glossary_missing": 0,
    "error_count": 0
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
  "case_id": "demo-case-01",
  "status": "success",
  "result": {
    "translation": [
      {"id": "P1", "page": 1, "section": "Abstract",
       "source": "Deep learning models achieved an accuracy of 92.3% (P < 0.01) on 5 mM NaCl buffer.",
       "target": "深度学习模型在 5 mM NaCl 缓冲液上取得了 92.3% 的准确率（P < 0.01）。",
       "basis": "术语表锁定 deep learning=深度学习、accuracy=准确率；数字单位照录"}
    ],
    "glossary": [
      {"source": "Deep learning", "target": "深度学习", "domain": "AI", "do_not_translate": false}
    ],
    "untranslated_items": []
  },
  "sources": {"P1": {"page": 1, "paragraph": "P1", "basis": "text_layer"}},
  "uncertainty": [],
  "change_log": ["v1 初译", "v2 锁定术语表并核验通过"]
}
```

以上均为示意数据，正式评测由平台提供固定案例与白板。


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


## scripts/translation_check.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
translation_check.py -- 文献翻译的确定性校验工具（零第三方依赖）。

本工具只做「校验与结构化」，不生成译文。对一份原文结构 + 译文结构 +
术语表，逐项核验翻译过程中最容易失真的四类问题，并给出可复核的报告：

  1. 段落级双语对齐      —— 段号是否一一对应、无漏段/错位
  2. 术语表锁定          —— 术语表是否真的被执行（全篇同一译名 / 不可译照录）
  3. 保真检查            —— 数字、单位、公式符号、文献引用编号、
                             否定范围、限定强度是否与原文一致
  4. 未译项清单          —— 疑似整段漏译 / 未译词项 / 需人工确认项

输入 JSON 约定（均为 UTF-8 文本）：

  source.json:
    { "doc_id": "...", "lang": "en",
      "paragraphs": [ {"id": "P1", "page": 1, "section": "1 Introduction",
                       "text": "..."} ] }

  translation.json:
    { "doc_id": "...", "lang": "zh",
      "paragraphs": [ {"id": "P1", "text": "...", "note": "可选"} ] }

  glossary.json（可选）:
    { "terms": [ {"source": "Deep learning", "target": "深度学习",
                  "domain": "AI", "do_not_translate": false} ] }

外部工具探测：本工具不需要 pdftotext/tesseract，但会在报告的 environment
字段中如实标注两者可用性（shutil.which 探测，缺失不报错、不崩溃）。

用法：
  python translation_check.py check --source s.json --translation t.json \
        [--glossary g.json] [--out report.json]
  python translation_check.py --self-test

退出码：0=通过（含仅警告），1=存在 error 级违规，2=用法/输入错误，
        3=自检失败。
"""
import argparse
import json
import re
import shutil
import sys
from collections import Counter, OrderedDict

# Windows 控制台可能不是 UTF-8，强制 UTF-8 输出避免中文报告编码失败
for _stream in (sys.stdout, sys.stderr):
    try:
        _stream.reconfigure(encoding="utf-8")
    except Exception:  # noqa: BLE001
        pass

# ----------------------------------------------------------------------
# 1. 保真检查规则（全部为确定性判定，逐条附原文锚点）
# ----------------------------------------------------------------------

# 数字：整数 / 小数 / 千分位 / 科学计数法，避免把单词内字母误判
_NUMBER_RE = re.compile(
    r"(?<![A-Za-z0-9])"
    r"(?:[+-]?\d+(?:[.,]\d+)+(?:[eE][+-]?\d+)?"
    r"|[+-]?\d+[eE][+-]?\d+"
    r"|[+-]?\d+)"
    r"(?![A-Za-z])")

# 多字符单位（可独立出现，如 "mM NaCl" 中的 mM）
_MULTI_UNITS = [
    "μM", "µM", "mM", "nM", "pM", "fM", "aM",
    "μmol", "µmol", "mmol", "nmol", "pmol", "fmol",
    "μL", "µL", "mL", "nL", "pL", "fL", "nL",
    "μg", "µg", "mg", "ng", "pg", "fg", "kg",
    "μm", "µm", "mm", "nm", "pm", "cm", "dm", "km",
    "kDa", "Da", "bp", "kb", "Mb", "Gb",
    "°C", "°F", "Pa", "kPa", "MPa", "GPa", "hPa",
    "Hz", "kHz", "MHz", "GHz", "THz",
    "mV", "kV", "mA", "kW", "kJ", "kN", "kΩ", "MΩ",
    "rpm", "min", "ppm", "ppb", "‰",
    "mol/L", "mg/mL", "g/L", "U/mL", "IU/mL", "m/z",
]
# 单字符单位：必须紧跟数字（如 "5 g"、"10 s"、"3 V"），避免误匹配普通字母
_SINGLE_UNITS = ["g", "s", "V", "A", "m", "L", "K", "h", "N", "J", "W", "F"]

_GREEK_RE = re.compile(r"[α-ωΑ-Ω]")
_MATH_SYMBOL_RE = re.compile(r"[∑∫∏∇∂√±×·≈≤≥≠∞→∈∝⊗⊕−]")
_SUBSCRIPT_RE = re.compile(r"[A-Za-z]\s*[_{][^}\n]{1,16}\s*[}]")
_TEX_RE = re.compile(r"\\[A-Za-z]+\s*(?:\{[^}]*\}|\[[^\]]*\])?")

# 文献引用（编号引用必须原文照录）
_NUMERIC_CITE_RE = re.compile(
    r"\[\s*\d+(?:\s*[,\-–—]\s*\d+)*\s*"
    r"(?:,\s*\d+(?:\s*[,\-–—]\s*\d+)*)*\s*\]")
_AUTHOR_YEAR_RE = re.compile(
    r"\b[A-Z][A-Za-z'’\-]+\s+(?:et al\.?|and|&)\s+[A-Z][A-Za-z'’\-]*\s*,?\s*\(?\d{4}[a-z]?\)?"
    r"|\b[A-Z][A-Za-z'’\-]+\s*\(?\d{4}[a-z]?\)?")

# 否定词（源语 → 目标语否定标记）
_NEGATION_EN_RE = re.compile(
    r"\b(?:no|not|none|never|neither|nor|without|absence|absent|"
    r"unable|fail(?:ed|s|ure)?|impossible|negative|lack(?:ing)?\s+of)\b",
    re.IGNORECASE)
_NEGATION_ZH_RE = re.compile(r"不|非|无|未|没有|无法|不能|未曾|从不|缺失|缺如|缺|不具|不再")

# 限定词 / 强度词（原文出现后，译文须保留等价限定，不得增强/减弱）
_HEDGE_MAP = OrderedDict([
    ("only", ["仅", "只", "唯一", "只有"]),
    ("at least", ["至少", "不低于", "不少于"]),
    ("at most", ["至多", "不超过", "不大于"]),
    ("no more than", ["不超过", "至多"]),
    ("more than", ["超过", "多于", "大于"]),
    ("less than", ["低于", "少于", "小于", "不足"]),
    ("approximately", ["约", "大约", "近似", "左右"]),
    ("about", ["约", "大约", "左右"]),
    ("nearly", ["接近", "将近", "几乎"]),
    ("almost", ["几乎", "将近"]),
    ("up to", ["高达", "最多", "至多"]),
    ("significantly", ["显著", "明显"]),
    ("markedly", ["显著", "明显"]),
    ("primarily", ["主要", "首要"]),
    ("mainly", ["主要"]),
    ("predominantly", ["主要", "占主导"]),
    ("typically", ["通常", "典型"]),
    ("generally", ["通常", "一般"]),
    ("potentially", ["可能", "潜在"]),
    ("possibly", ["可能"]),
    ("likely", ["可能", "很可能"]),
    ("unlikely", ["不太可能", "不大可能"]),
    ("not necessarily", ["未必", "不一定"]),
    ("in contrast", ["相反", "相比之下", "对比"]),
    ("however", ["然而", "但是"]),
    ("although", ["虽然", "尽管"]),
    ("despite", ["尽管"]),
    ("whereas", ["而", "然而"]),
])


def _norm_key(s):
    return re.sub(r"\s+", " ", str(s).strip().lower())


# ----------------------------------------------------------------------
# 2. 核心校验函数
# ----------------------------------------------------------------------

def load_json_file(path):
    with open(path, "r", encoding="utf-8-sig") as f:
        return json.load(f)


def probe_tools():
    return {
        "pdftotext": shutil.which("pdftotext") or None,
        "tesseract": shutil.which("tesseract") or None,
    }


def _paragraphs(doc):
    paras = doc.get("paragraphs") if isinstance(doc, dict) else None
    return paras if isinstance(paras, list) else []


def _pair(doc, kind):
    out = OrderedDict()
    for i, p in enumerate(_paragraphs(doc)):
        pid = p.get("id") if isinstance(p, dict) else None
        if pid is None:
            pid = "%s%04d" % (kind, i + 1)
        out[str(pid)] = p if isinstance(p, dict) else {"id": pid, "text": ""}
    return out


def align_paragraphs(source, translation):
    src = _pair(source, "S")
    trg = _pair(translation, "T")
    paired, source_only, translation_only = [], [], []
    for pid in src:
        if pid in trg:
            paired.append({"id": pid, "source_page": src[pid].get("page"),
                           "source_section": src[pid].get("section"),
                           "translation_note": trg[pid].get("note")})
        else:
            source_only.append(pid)
    for pid in trg:
        if pid not in src:
            translation_only.append(pid)
    return {
        "paired": paired,
        "source_only": source_only,
        "translation_only": translation_only,
        "source_count": len(src),
        "translation_count": len(trg),
    }


def glossary_lock(source, translation, glossary):
    """术语表锁定：术语若在原文出现，则目标译名（或不可译原文）须在译文中出现。"""
    src_text = "\n".join(p.get("text", "") for p in _paragraphs(source))
    trg_text = "\n".join(p.get("text", "") for p in _paragraphs(translation))
    terms = glossary.get("terms", []) if isinstance(glossary, dict) else []
    locked, missing = [], []
    for t in terms:
        if not isinstance(t, dict):
            continue
        src_term = t.get("source")
        target = t.get("target")
        if not src_term:
            continue
        do_not_translate = bool(t.get("do_not_translate"))
        needle = _norm_key(src_term)
        # 词边界子串检索：原文中出现即视为需执行术语表
        pattern = re.escape(needle)
        if re.match(r"^[a-z0-9]+$", needle):
            pattern = r"(?<![a-z0-9])" + pattern + r"(?![a-z0-9])"
        if not re.search(pattern, _norm_key(src_text)):
            continue  # 术语未在原文出现，不判违规
        expected = src_term if do_not_translate else (target or "")
        if not expected:
            missing.append({"source_term": src_term, "target_term": target,
                            "detail": "术语表缺少 target，且未标记 do_not_translate"})
            continue
        hit = _norm_key(expected) in _norm_key(trg_text)
        rec = {"source_term": src_term, "target_term": target,
               "do_not_translate": do_not_translate, "applied": bool(hit)}
        (locked if hit else missing).append(rec)
    return {"locked": locked, "missing": missing}


def _iter_sentences(text):
    for sent in re.split(r"(?<=[.!?。！？；;])\s+|\n", text or ""):
        s = sent.strip()
        if s:
            yield s


def fidelity_check(source, translation, glossary):
    src_paras = _pair(source, "S")
    trg_paras = _pair(translation, "T")
    errors, warnings = [], []

    def add(sev, ptype, pid, page, src_frag, detail):
        rec = {"type": ptype, "severity": sev, "anchor": {"paragraph": pid, "page": page},
               "source_fragment": src_frag, "detail": detail}
        (errors if sev == "error" else warnings).append(rec)

    # 术语表锁定的违规并入保真结果
    gl = glossary_lock(source, translation, glossary)
    for m in gl["missing"]:
        errors.append({
            "type": "glossary_term_missing",
            "severity": "error",
            "anchor": {"paragraph": None, "page": None},
            "source_fragment": m["source_term"],
            "detail": "术语出现在原文，但译文未出现目标译名（target=%r）" % m["target_term"],
        })

    for pid in src_paras:
        if pid not in trg_paras:
            continue
        sp = src_paras[pid]
        tp = trg_paras[pid]
        s_text = sp.get("text", "")
        t_text = tp.get("text", "")
        page = sp.get("page")

        # 数字
        for m in _NUMBER_RE.finditer(s_text):
            num = m.group(0)
            if num not in t_text:
                errors.append({
                    "type": "number_missing", "severity": "error",
                    "anchor": {"paragraph": pid, "page": page},
                    "source_fragment": num,
                    "detail": "原文数字在译文中缺失或被改写（应原文照录）",
                })
        # 单位
        for unit in _MULTI_UNITS:
            for m in re.finditer(r"(?<![A-Za-z0-9])" + re.escape(unit) + r"(?![A-Za-z0-9])", s_text):
                if unit not in t_text:
                    errors.append({
                        "type": "unit_missing", "severity": "error",
                        "anchor": {"paragraph": pid, "page": page},
                        "source_fragment": unit,
                        "detail": "原文单位在译文中缺失（单位应原文照录）",
                    })
        for unit in _SINGLE_UNITS:
            for m in re.finditer(r"(?<=\d)\s*" + re.escape(unit) + r"(?![A-Za-z0-9])", s_text):
                if unit not in t_text:
                    errors.append({
                        "type": "unit_missing", "severity": "error",
                        "anchor": {"paragraph": pid, "page": page},
                        "source_fragment": m.group(0).strip(),
                        "detail": "原文单位在译文中缺失（单位应原文照录）",
                    })
        # 公式符号 / 希腊字母 / 上下标 / TeX
        for regex, ptype in ((_GREEK_RE, "greek_symbol_missing"),
                             (_MATH_SYMBOL_RE, "math_symbol_missing"),
                             (_SUBSCRIPT_RE, "formula_subscript_missing"),
                             (_TEX_RE, "tex_token_missing")):
            for m in regex.finditer(s_text):
                tok = m.group(0)
                if tok not in t_text:
                    warnings.append({
                        "type": ptype, "severity": "warning",
                        "anchor": {"paragraph": pid, "page": page},
                        "source_fragment": tok,
                        "detail": "公式/符号在译文中未按原文保留，请人工确认",
                    })
        # 编号引用（数字引用必须原文照录）
        for m in _NUMERIC_CITE_RE.finditer(s_text):
            cite = m.group(0)
            if cite not in t_text:
                errors.append({
                    "type": "citation_missing", "severity": "error",
                    "anchor": {"paragraph": pid, "page": page},
                    "source_fragment": cite,
                    "detail": "文献编号引用未原文照录",
                })
        # 作者-年份引用：至少年份数字需保留
        for m in _AUTHOR_YEAR_RE.finditer(s_text):
            cite = m.group(0)
            years = re.findall(r"\d{4}", cite)
            if years and not any(y in t_text for y in years):
                errors.append({
                    "type": "citation_year_missing", "severity": "error",
                    "anchor": {"paragraph": pid, "page": page},
                    "source_fragment": cite,
                    "detail": "作者-年份引用的年份在译文中缺失",
                })
        # 否定范围（句子级）
        for sent in _iter_sentences(s_text):
            if _NEGATION_EN_RE.search(sent) and not _NEGATION_ZH_RE.search(t_text):
                errors.append({
                    "type": "negation_lost", "severity": "error",
                    "anchor": {"paragraph": pid, "page": page},
                    "source_fragment": sent[:160],
                    "detail": "原文否定范围在译文中疑似丢失（无否定标记）",
                })
        # 限定强度（段落级：任一中文等价限定出现即视为保留）
        for marker, zh_variants in _HEDGE_MAP.items():
            if re.search(r"(?<![A-Za-z])" + re.escape(marker) + r"(?![A-Za-z])", s_text, re.IGNORECASE):
                if not any(v in t_text for v in zh_variants):
                    warnings.append({
                        "type": "hedge_maybe_dropped", "severity": "warning",
                        "anchor": {"paragraph": pid, "page": page},
                        "source_fragment": marker,
                        "detail": "限定/强度词 %r 在译文中未找到等价中文限定，请人工确认" % marker,
                    })
    return {"errors": errors, "warnings": warnings}


def untranslated_items(translation, glossary):
    """识别疑似未译片段：连续拉丁词串 / 仍为源语的整段。"""
    do_not = set()
    if isinstance(glossary, dict):
        for t in glossary.get("terms", []):
            if isinstance(t, dict) and t.get("do_not_translate"):
                do_not.add(_norm_key(t.get("source", "")))
    items = []
    for p in _paragraphs(translation):
        pid = p.get("id")
        text = p.get("text", "")
        # 拉丁词 token 串
        runs = re.findall(r"[A-Za-z][A-Za-z'’\-]{1,}(?:\s+[A-Za-z][A-Za-z'’\-]{1,})*", text)
        for run in runs:
            words = run.split()
            if all(_norm_key(w) in do_not for w in words):
                continue
            latin_chars = len(re.sub(r"[^A-Za-z]", "", run))
            if latin_chars < 2:
                continue
            severity = "error" if len(words) >= 4 else "warning"
            items.append({
                "type": "untranslated_run", "severity": severity,
                "anchor": {"paragraph": pid, "page": p.get("page")},
                "source_fragment": run,
                "detail": "疑似未译源语片段（%d 个拉丁词）" % len(words),
            })
    return items


def build_report(source, translation, glossary, align_result=None,
                 gl=None, fid=None, untr=None):
    if align_result is None:
        align_result = align_paragraphs(source, translation)
    if gl is None:
        gl = glossary_lock(source, translation, glossary)
    if fid is None:
        fid = fidelity_check(source, translation, glossary)
    if untr is None:
        untr = untranslated_items(translation, glossary)
    errors = list(fid["errors"]) + [{
        "type": "paragraph_missing", "severity": "error",
        "anchor": {"paragraph": pid, "page": None},
        "source_fragment": None,
        "detail": "原文段落缺少对应译文段（漏译/错位）",
    } for pid in align_result["source_only"]]
    errors += [{
        "type": "extra_paragraph", "severity": "error",
        "anchor": {"paragraph": pid, "page": None},
        "source_fragment": None,
        "detail": "译文存在原文没有的段落（疑似重复/错位）",
    } for pid in align_result["translation_only"]]
    errors += [u for u in untr if u["severity"] == "error"]
    warnings = list(fid["warnings"]) + [u for u in untr if u["severity"] == "warning"]
    return {
        "tool": "translation_check",
        "ok": len(errors) == 0,
        "summary": {
            "source_paragraphs": align_result["source_count"],
            "translation_paragraphs": align_result["translation_count"],
            "aligned": len(align_result["paired"]),
            "glossary_terms": len(glossary.get("terms", [])),
            "glossary_locked": len(gl["locked"]),
            "glossary_missing": len(gl["missing"]),
            "error_count": len(errors),
            "warning_count": len(warnings),
        },
        "alignment": align_result,
        "glossary": gl,
        "fidelity": {"errors": fid["errors"], "warnings": fid["warnings"]},
        "untranslated": untr,
        "errors": errors,
        "warnings": warnings,
        "environment": probe_tools(),
    }


def emit(report, out_path):
    txt = json.dumps(report, ensure_ascii=False, indent=2)
    if out_path:
        with open(out_path, "w", encoding="utf-8") as f:
            f.write(txt)
        print("wrote %s" % out_path, file=sys.stderr)
    else:
        print(txt)


# ----------------------------------------------------------------------
# 3. 自检
# ----------------------------------------------------------------------

def _make_good_inputs():
    source = {
        "doc_id": "demo",
        "lang": "en",
        "paragraphs": [
            {"id": "P1", "page": 1, "section": "Abstract", "text":
             "Deep learning models achieved an accuracy of 92.3% (P < 0.01) on 5 mM NaCl buffer."},
            {"id": "P2", "page": 2, "section": "1 Introduction", "text":
             "However, the method does not fail even without labeled data [12,14]."},
        ],
    }
    translation = {
        "doc_id": "demo",
        "lang": "zh",
        "paragraphs": [
            {"id": "P1", "text":
             "深度学习模型在 5 mM NaCl 缓冲液上取得了 92.3% 的准确率（P < 0.01）。"},
            {"id": "P2", "text":
             "然而，即使没有标注数据，该方法也不会失效 [12,14]。"},
        ],
    }
    glossary = {"terms": [
        {"source": "Deep learning", "target": "深度学习", "domain": "AI", "do_not_translate": False},
        {"source": "accuracy", "target": "准确率", "domain": "ML", "do_not_translate": False},
    ]}
    return source, translation, glossary


def _make_bad_inputs():
    source, _, glossary = _make_good_inputs()
    translation = {
        "doc_id": "demo",
        "lang": "zh",
        "paragraphs": [
            # 丢 92.3%、5 mM、以及术语表目标译名“深度学习/准确率”
            {"id": "P1", "text": "模型取得了（P < 0.01）。"},
        ],
    }
    return source, translation, glossary


def self_test():
    failures = []
    src, trg, gl = _make_good_inputs()
    rep = build_report(src, trg, gl)
    if rep["ok"] is not True:
        failures.append("good case 应通过，实际 ok=%s" % rep["ok"])
    if rep["summary"]["aligned"] != 2:
        failures.append("good case 对齐段数应为 2，实际 %d" % rep["summary"]["aligned"])
    if rep["summary"]["glossary_missing"] != 0:
        failures.append("good case 术语应全部锁定")

    src2, trg2, gl2 = _make_bad_inputs()
    rep2 = build_report(src2, trg2, gl2)
    if rep2["ok"] is not False:
        failures.append("bad case 应失败，实际 ok=%s" % rep2["ok"])
    types = {e["type"] for e in rep2["errors"]}
    for need in ("number_missing", "paragraph_missing"):
        if need not in types:
            failures.append("bad case 应含违规 %s，实际类型=%s" % (need, sorted(types)))
    # 术语锁定：源术语出现而译文缺失目标译名
    if not any(e["type"] == "glossary_term_missing" for e in rep2["errors"]):
        failures.append("bad case 应报 glossary_term_missing")

    # 否定/限定单独单元测试
    src3 = {"doc_id": "n", "paragraphs": [{"id": "P1", "page": 1, "text": "The effect was significant only at 37°C."}]}
    trg3 = {"doc_id": "n", "paragraphs": [{"id": "P1", "text": "该效应在 37°C 时存在。"}]}  # 丢 significant/only
    rep3 = build_report(src3, trg3, {})
    if not any(e["type"] == "hedge_maybe_dropped" for e in rep3["warnings"]):
        failures.append("限定词丢失应产生警告")

    if failures:
        for f in failures:
            print("SELF-TEST FAIL: %s" % f)
        return 3
    print("SELF-TEST PASS")
    return 0


# ----------------------------------------------------------------------
# 4. 命令行
# ----------------------------------------------------------------------

def main():
    ap = argparse.ArgumentParser(description="文献翻译确定性校验工具")
    ap.add_argument("command", nargs="?", default="check",
                    choices=["check", "align", "glossary", "untranslated", "self-test"])
    ap.add_argument("--source", default=None, help="原文结构 JSON")
    ap.add_argument("--translation", default=None, help="译文结构 JSON")
    ap.add_argument("--glossary", default=None, help="术语表 JSON（可选）")
    ap.add_argument("--out", default=None, help="报告输出路径")
    ap.add_argument("--self-test", action="store_true", help="运行内置自检")
    args = ap.parse_args()

    if args.self_test or args.command == "self-test":
        return self_test()

    if args.source is None:
        print("error: --source 必填", file=sys.stderr)
        return 2
    try:
        source = load_json_file(args.source)
        translation = load_json_file(args.translation) if args.translation else {"paragraphs": []}
        glossary = load_json_file(args.glossary) if args.glossary else {"terms": []}
    except FileNotFoundError as e:
        print("error: 文件不存在 %s" % e, file=sys.stderr)
        return 2
    except json.JSONDecodeError as e:
        print("error: JSON 解析失败 %s" % e, file=sys.stderr)
        return 2

    if args.command == "align":
        emit(align_paragraphs(source, translation), args.out)
        return 0
    if args.command == "glossary":
        emit(glossary_lock(source, translation, glossary), args.out)
        return 0
    if args.command == "untranslated":
        emit(untranslated_items(translation, glossary), args.out)
        return 0

    rep = build_report(source, translation, glossary)
    emit(rep, args.out)
    return 0 if rep["ok"] else 1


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
