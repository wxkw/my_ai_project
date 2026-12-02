# 阅读14｜Nanopublication — Skill 作品（BUCT P1）

> 对应赛题：`product-arena-09-0e8befd4`。本文件是该题提交 Skill 包的完整镜像（SKILL.md + 脚本 + 说明 + 示例），供评审免登录查阅。


## GITHUB_URL.txt

```
https://github.com/wxkw/my_ai_project/blob/main/reading14-nanopublication.md
SKILL.md
```


## README.md

# nanopublication-builder — 科研断言结构化与导出 Skill

把一篇真实论文的关键结论拆成**可独立判断真假的科研断言**，逐条绑定最小证据片段与原文位置，记录来源元数据（论文/作者/年份/版本/DOI），用受控词表规范化关系类型，并导出可机器读取的 JSON-LD（Nanopublication 四图模型），输出带 `sources/uncertainty/change_log` 的 `result.json`。

## 交付内容

```
SKILL.md                     Skill 本体（触发条件、运行契约、执行步骤、输出契约、异常与术语纪律）
scripts/nanopub_tool.py      确定性校验与导出工具（断言拆解 / 证据绑定 / 来源元数据 / 质量检查 / JSON-LD）
scripts/pdf_parse.py         坐标级 PDF 结构提取（候选生成器）
scripts/verify_contract.py   result.json 契约验证器
examples/minimal_example.md  最小调用示例（仅示例，非正式评测答案）
README.md                    本说明
```

## 方法概览

1. **读真实 PDF**：`pdf_parse.py`（或平台 `pdf-text-tool`）提坐标级文字 → 渲染图核对栏位/段序/图表公式位置。
2. **来源元数据**：记录论文标识、题名、作者、年份、版本、DOI（真实来源，不猜测）。
3. **断言拆解**：关键结论段拆成单条可判定真假的断言（subject/predicate/object/negation/conditions/confidence），复合句拆细。
4. **证据绑定**：每条断言绑定最小充分证据引文 + 原文位置（page + paragraph/table/figure/formula），区分直接/间接。
5. **质量检查**：`nanopub_tool.py` 检查关系类型受控词表、主体混淆、否定标记、证据充分性、来源元数据完整性。
6. **导出 JSON-LD**：按 head/assertion/provenance/publicationinfo 四图模型输出，下游程序可直接解析。

## 依赖

- 全部脚本**零第三方依赖**，仅 Python 标准库（Python 3.8+，运行时为 `scientific-python`）。
- PDF 提取自动降级：PyMuPDF → pdfplumber → `pdftotext -bbox`（`shutil.which` 探测）→ 无引擎时明确报错并引导使用平台工具，绝不崩溃。
- 本机无 `tesseract` 时 OCR 依赖平台 `ocr-tool`；脚本 `environment` 字段如实标注可用性。

## 使用方法（Agent 视角）

```bash
# 1. 解析原文（候选结构）
python scripts/pdf_parse.py /input/paper.pdf --out /app/work/raw.json

# 2. 整理断言后校验（输入格式见脚本 docstring）
python scripts/nanopub_tool.py validate \
  --nanopub /app/work/nanopub.json \
  --out /app/work/np_report.json

# 3. 导出 JSON-LD
python scripts/nanopub_tool.py export \
  --nanopub /app/work/nanopub.json \
  --out /app/output/nanopub.jsonld

# 4. 终检
python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
```

`nanopub_tool.py` 子命令：`validate`（全量校验）、`export`（导出 JSON-LD）；`--self-test` 运行内置自检。

## 输入 JSON 约定

```json
{
  "source": {"paper_id": "...", "title": "...", "authors": ["..."], "year": 2024, "doi": "...", "version": "v1"},
  "assertions": [
    {"id": "A1", "subject": "Drug X", "predicate": "increases", "object": "survival rate",
     "relation_type": "increases", "negation": false, "conditions": ["in mice"], "confidence": "high",
     "evidence": {"quote": "...", "page": 3, "paragraph": "p2", "kind": "paragraph", "basis": "direct"},
     "source": "Figure 2"}
  ]
}
```

- `relation_type` 受控词表：`causes/inhibits/promotes/increases/decreases/reduces/prevents/correlates/associated_with/regulates/binds/expresses/part_of/has_part/equals/differs_from/measured_by/has_property`
- `confidence`：`high/medium/low`；`evidence.kind`：`page/paragraph/table/figure/formula`；`evidence.basis`：`direct/inference`

## 适用场景与限制

- 适用：论文/综述/预印本的关键结论结构化、Nanopublication 生成、断言-证据对、JSON-LD/RDF 导出。
- 已知限制：扫描件与图片型图表依赖 OCR，置信度低于文字层；`nanopub_tool.py` 的复合断言/过宽/证据充分性是**确定性启发式检查**，断言语义正确性仍需人工按原文复核；JSON-LD 使用标准命名空间（np/dct/rdf/xsd），消费端需支持这些前缀。

## 自查方法

1. `python scripts/nanopub_tool.py --self-test` 退出码 0。
2. `python scripts/verify_contract.py --self-test` 退出码 0。
3. 交付前核对：每条断言可独立判真假、证据最小充分且指回原文、来源元数据完整、关系方向正确、JSON-LD 可被 `json.loads` 解析、`output_contract` 全字段覆盖。

## 示意输出

见 `examples/minimal_example.md`（**示意示例，不是任何正式案例的答案**）。


## SKILL.md

---
name: nanopublication-builder
description: 把一篇真实论文的关键结论拆成可独立判断真假的科研断言，逐条绑定最小证据片段与原文位置，记录论文/作者/年份/版本/DOI 来源元数据，用受控词表规范化主体与关系，并导出可机器读取的 JSON-LD（Nanopublication 四图模型），输出含 sources/uncertainty/change_log 的 result.json。当任务要求 Nanopublication 生成、断言拆解、证据绑定、来源追溯或结构化导出时使用。
---

# Nanopublication（nanopublication-builder）

本技能把「论文结论」变成「可逐条复核的机器可读知识单元」：一条断言一个可判定真假的命题，绑定最小充分证据与原文位置，来源链路完整，导出符合约定字段与序列化形态。核心纪律：**拆得细、对得上、追得回、读得懂**。宁可把一条结论拆成多条带条件的断言，也不把整段摘要塞进一个字段。

## 1. 触发与适用条件

- 适用：从科研论文/综述/预印本抽取关键结论，生成 Nanopublication、断言-证据对、来源元数据、JSON-LD/RDF 导出。
- 不适用：仅要求一句话摘要、自由文本笔记、无原文依据的泛化结论。此时不得套用本技能。
- 聚焦方向：**断言拆解 + 证据绑定 + 来源元数据 + 断言质量检查 + JSON-LD 导出**。

## 2. 运行时契约（必须逐条遵守）

- 本 Skill 安装于 `/skills/weekly-skill`；脚本位于 `<skill_dir>/scripts/`，运行时工作目录不同则先按 `SKILL.md` 位置拼接绝对路径。
- 输入固定为 `/input/case.json` 与 `/input/task.md`，以及其指定的真实材料文件（PDF/Office）。**必须读真实 PDF，不得依据文件名、领域标签或题面简介编造内容**；PDF 解析没有预置答案层。
- 中间文件写 `/app/work`（原始解析 JSON、断言草稿、证据片段、来源元数据、校验报告）。
- 最终交付与可编辑文件写 `/app/output`；必须产出合法 `/app/output/result.json`。
- 运行时工具名以 `environment/resources.yaml` 或实际暴露列表为准；至少识别：文字提取（`pdf-text-tool`）、页面渲染（`pdf-render-tool`）、OCR（`ocr-tool`）、科学 Python（`scientific-python`）。不假设工具名。
- 单 case 预算：64 次模型请求 / 900 秒 / 每响应 16384 tokens（含推理）。尽早落盘诚实中间产物。

## 3. 执行步骤

1. **读契约**：读 `/input/case.json`、`/input/task.md`、（可选）`environment/resources.yaml`；确定输入 PDF 路径、抽取范围（全篇/指定章节/指定结论）与 `output_contract` 全部字段。`output_contract` 是权威，最终 `result.json` 必须逐一覆盖。
2. **解析原文**：有文字层优先运行 `scripts/pdf_parse.py` 得到带页码/坐标的块与阅读顺序；再用 `pdf-render-tool` 渲染关键页核对栏位、段序、图表与公式位置。无文字层走 OCR 管线（见第 8 节）。脚本输出为**候选**。
3. **抽取来源元数据**：记录论文标识（`paper_id`）、题名、作者、年份、版本、DOI/标识符、数据来源（若有）。来源元数据必须真实，不猜测、不补造。
4. **断言拆解**：把关键结论段落拆成单条可判定真假的断言。每条断言含 `subject`（主体）、`predicate`（谓词/关系，用受控词表）、`object`（宾语）、`negation`（是否否定）、`conditions`（限定条件列表）、`confidence`（置信依据）。复合句（并列/转折/因果）拆成多条，不整段塞字段。拆解纪律（防漏拆、防重复、防改坏）：
   - **先按句切分**结论段（注意保护 Fig./et al. 等缩写句点与小数点），再按并列/因果/转折锚点把复合句拆成原子候选；
   - **覆盖率**：每个来源句至少对应一条断言；写完后逐句核对，漏拆的句必须补拆或写明"该句无可判真假命题"；
   - **去重**：规范化后近似重复的断言对必须合并，或写明保持分离的理由并记入 `uncertainty`；
   - **守恒**：断言表述不得丢失来源句的限定词（may/suggests/indicates 等）与否定；条件不完整时不写成无条件断言。
5. **证据绑定**：为每条断言绑定**最小充分**证据片段（原文引文 `quote`）+ 原文位置（`page` + `paragraph/table/figure/formula`），区分 `basis: direct`（直接陈述）与 `basis: inference`（间接推论）；间接推论必须显式标注。
6. **质量检查**：用 `scientific-python` 运行 `scripts/nanopub_tool.py validate --nanopub /app/work/nanopub.json --out /app/work/np_report.json`；修正 error（关系类型越界/证据缺失/主体混淆/来源元数据缺失），warning（复合断言/证据过长/间接推论/谓词与关系不一致）人工确认并写入 `uncertainty`。
7. **导出**：`scripts/nanopub_tool.py export --nanopub /app/work/nanopub.json --out /app/output/nanopub.jsonld`，产出按 Nanopublication 四图（head/assertion/provenance/publicationinfo）组织的 JSON-LD。
8. **写结果**：生成 `/app/output/result.json`（见第 5 节），并落盘 `/app/output/nanopub.json`、`/app/output/nanopub.jsonld` 等可复用产物。
9. **终检**：运行 `python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json`，确认 PASS。

## 4. 断言字段与受控词表

- 断言条目：`{ "id": "A1", "subject": "...", "predicate": "...", "object": "...", "relation_type": "...", "negation": false, "conditions": ["..."], "confidence": "high|medium|low", "evidence": { "quote": "...", "page": 3, "paragraph": "p2", "kind": "paragraph", "basis": "direct|inference" }, "source": "Figure 2" }`。
- `relation_type` 受控词表：`causes/inhibits/promotes/increases/decreases/reduces/prevents/correlates/associated_with/regulates/binds/expresses/part_of/has_part/equals/differs_from/measured_by/has_property`。
- `evidence.kind`：`page/paragraph/table/figure/formula`；`evidence.basis`：`direct/inference`。

## 5. result.json 契约

每个 case 写一份 `/app/output/result.json`，字段如下，并**覆盖 `output_contract` 声明的全部字段**：

```json
{
  "case_id": "<来自 case.json>",
  "status": "success | partial | unclear | refused",
  "result": {
    "source": { "paper_id": "...", "title": "...", "authors": ["..."], "year": 2024, "doi": "...", "version": "v1" },
    "assertions": [
      { "id": "A1", "subject": "...", "predicate": "...", "object": "...", "relation_type": "...", "negation": false, "conditions": ["..."], "confidence": "high", "evidence": { "quote": "...", "page": 3, "paragraph": "p2", "kind": "paragraph", "basis": "direct" }, "source": "Figure 2" }
    ]
  },
  "sources": { "A1": { "page": 3, "paragraph": "p2", "table": null, "figure": "Figure 2", "formula": null, "basis": "text_layer|ocr|render" } },
  "uncertainty": [ "..." ],
  "change_log": [ "..." ],
  "artifacts": [ "nanopub.json", "nanopub.jsonld" ]
}
```

- `status` 如实：断言全部可核验、证据直接、元数据完整为 `success`；部分断言缺证据/间接推论/来源待补为 `partial`；无法判断材料内容为 `unclear`；不可读/加密且拒绝推断为 `refused`。
- 断言与证据冲突、找不到支撑片段、跨图表证据等情况**分别**写入 `uncertainty`，不写成事实。

## 6. 证据回链纪律

- 每条断言必须绑定**最小充分**证据引文与原文位置；引文过长、未含主语、位置缺失均为质量问题，需修正或标注。
- 直接证据与间接推论必须区分；间接推论不得写成直接陈述。
- 断言、证据、论文、作者、年份、版本之间的链路完整，他人能按记录回到原文逐条复核。
- 未报告、无法判断、材料冲突**分别**说明，无法判断不得写成事实。

## 7. 术语与专业表达纪律（必写，硬要求）

- 内置**术语表/不可译清单**与**关系受控词表**：主体（基因/蛋白/药物/方法名）、关系谓词、变量与参数名、单位、公式符号、图表编号、文献编号。
- **原文照录**：主体与宾语中的专有名词、缩写（首次出现全称+缩写）、公式符号、单位、图表编号、文献编号一律照录，不改写、不音译发挥。
- **不改变语义骨架**：断言不改变限定强度、否定范围（`negation` 必须如实）、因果与让步关系、数字与单位、条件与适用范围；条件不完整时不写成无条件断言。
- 关系方向（subject→object）必须与原文一致，不得主体/客体颠倒；同义关系归并到受控词表唯一规范词条。

## 8. 异常处理

- **文字层缺失/扫描件**：`pdf-render-tool` 300 DPI 渲染 → 去噪/去倾斜 → `ocr-tool` 分区识别 → 后校正；OCR 结果标 `basis: ocr`，存疑字 `[unreadable]`。
- **原文无法访问/加密**：如实 `refused` 并写明原因，不强行破解、不凭标签编造断言。
- **证据跨图表/公式**：证据位置填图表/公式编号，渲染局部核对；图片型图表用 OCR 提取后标 `basis: ocr`。
- **断言找不到支撑片段**：该断言降级为 `uncertainty` 或删除，不得无证据输出。
- **断言与证据冲突**：写入 `uncertainty`，保留冲突原文，不做单方面取舍。
- **字段缺失**：关系类型/证据/来源元数据缺失逐一列出，按第 3 节修正；无法补齐则 `partial` 并说明可人工接管位置。

## 9. 预算纪律

- 64 次模型请求 / 900 秒 / 16384 tokens（含推理）内完成一个 case。
- 优先顺序：先落盘 `result.json` 骨架 → 来源元数据 → 断言草稿 → 证据绑定 → 校验报告 → JSON-LD 导出 → 补 `sources/uncertainty/change_log`。
- 按章节/结论段分块抽取，批量运行校验与导出脚本；接近上限时确保已落盘结果含 `limits` 与 `uncertainty`。

## 10. 终检

最后必须运行：

```bash
python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
```

确认 `PASS`（退出码 0）后再结束；同时确认 `scripts/nanopub_tool.py --self-test` 退出码 0（交付自检）。

## 11. 复用脚本

- `scripts/pdf_parse.py`：坐标级 PDF 结构提取（候选生成器，需渲染图核验）。
- `scripts/nanopub_tool.py`：确定性校验与 JSON-LD 导出（断言拆解/证据绑定/来源元数据/质量检查），用法见 `README.md` 与脚本 `--help`。
- `scripts/verify_contract.py`：result.json 契约验证。


## examples/minimal_example.md

# 最小调用示例（nanopublication-builder）

> **仅示例，非正式评测答案。** 以下内容用于说明接口与完整调用流程，不冒充任何正式案例结果，不含任何真实 benchmark 分数或评测结论。

## 1. 假设输入

`/input/case.json` 示意（正式字段以平台为准）：

```json
{
  "case_id": "demo-case-09",
  "task": "将论文关键结论拆解为可核验断言，绑定证据与来源，并导出 JSON-LD。",
  "materials": [{ "path": "/input/paper.pdf" }]
}
```

## 2. 解析原文（候选结构，需渲染图核验）

```bash
python scripts/pdf_parse.py /input/paper.pdf --out /app/work/raw.json
```

## 3. 整理断言（示意）

`/app/work/nanopub.json`：

```json
{
  "source": {
    "paper_id": "demo-2024", "title": "Example", "authors": ["Alice"],
    "year": 2024, "doi": "10.0000/demo", "version": "v1"
  },
  "assertions": [
    {
      "id": "A1", "subject": "Drug X", "predicate": "increases", "object": "survival rate",
      "relation_type": "increases", "negation": false, "conditions": ["in mice"],
      "confidence": "high",
      "evidence": {"quote": "Drug X increased survival rate in mice", "page": 3,
                   "paragraph": "p2", "kind": "paragraph", "basis": "direct"},
      "source": "Figure 2"
    }
  ]
}
```

## 4. 校验与导出

```bash
python scripts/nanopub_tool.py validate --nanopub /app/work/nanopub.json --out /app/work/np_report.json
python scripts/nanopub_tool.py export   --nanopub /app/work/nanopub.json --out /app/output/nanopub.jsonld
```

示意校验报告（节选）：

```json
{
  "tool": "nanopub_tool",
  "ok": true,
  "summary": {
    "assertions": 1,
    "source_meta_complete": true,
    "jsonld_nanopublications": 1,
    "error_count": 0
  }
}
```

示意 JSON-LD（节选）：

```json
{
  "@context": {
    "np": "http://www.nanopub.org/nschema#",
    "dct": "http://purl.org/dc/terms/",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "xsd": "http://www.w3.org/2001/XMLSchema#"
  },
  "@graph": [
    {"@id": "urn:np:A1", "@type": ["np:Nanopublication"],
     "np:hasAssertion": {"@id": "urn:np:A1#assertion"},
     "np:hasProvenance": {"@id": "urn:np:A1#provenance"},
     "np:hasPublicationInfo": {"@id": "urn:np:A1#publicationinfo"}}
  ]
}
```

## 5. 终检

```bash
python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
```

示意 `result.json`（节选）：

```json
{
  "case_id": "demo-case-09",
  "status": "success",
  "result": {
    "source": {"paper_id": "demo-2024", "title": "Example", "authors": ["Alice"], "year": 2024, "doi": "10.0000/demo", "version": "v1"},
    "assertions": [
      {"id": "A1", "subject": "Drug X", "predicate": "increases", "object": "survival rate",
       "relation_type": "increases", "negation": false, "conditions": ["in mice"], "confidence": "high",
       "evidence": {"quote": "Drug X increased survival rate in mice", "page": 3, "paragraph": "p2", "kind": "paragraph", "basis": "direct"},
       "source": "Figure 2"}
    ]
  },
  "sources": {"A1": {"page": 3, "paragraph": "p2", "figure": "Figure 2", "basis": "text_layer"}},
  "uncertainty": [],
  "change_log": ["v1 拆解断言并绑定证据", "v2 校验导出通过"]
}
```

以上均为示意数据，正式评测由平台提供固定案例与白板。


## scripts/nanopub_tool.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
nanopub_tool.py -- Nanopublication 的确定性校验与导出工具（零第三方依赖）。

本工具只做「校验、结构化与导出」，不生成断言内容。对一份已拆解好的
Nanopublication JSON，逐项核验"拆得细、对得上、追得回、读得懂"四类风险：

  1. 断言拆解校验    —— 每条断言单句可判真假；主语/谓词/宾语齐备；
                        检测仍为复合断言或断言过宽
  2. 证据绑定校验    —— 最小证据片段 + 原文位置；区分直接证据/间接推论
  3. 来源元数据校验  —— 论文/作者/年份/版本/DOI 链路完整
  4. 断言质量检查    —— 关系类型受控词表、否定标记、条件限定、主体混淆
  5. 导出 JSON-LD    —— 按 Nanopublication 四图（head/assertion/provenance/
                        publicationinfo）输出可机器读取结构

输入 JSON 约定（UTF-8）：

  nanopub.json:
    {
      "source": {"paper_id":"...","title":"...","authors":["..."],"year":2024,
                 "doi":"...","version":"v1"},
      "assertions": [
        {"id":"A1","subject":"Drug X","predicate":"increases",
         "object":"survival rate","relation_type":"increases","negation":false,
         "conditions":["in mice"],"confidence":"high",
         "evidence":{"quote":"...","page":3,"paragraph":"p2","kind":"paragraph",
                     "basis":"direct"},
         "source":"Figure 2"}
      ]
    }

  relation_type 受控词表：causes/inhibits/promotes/increases/decreases/
  reduces/prevents/correlates/associated_with/regulates/binds/expresses/
  part_of/has_part/equals/differs_from/measured_by/has_property
  confidence 受控词表：high/medium/low
  evidence.kind 受控词表：page/paragraph/table/figure/formula
  evidence.basis 受控词表：direct/inference

外部工具探测：本工具不依赖 pdftotext/tesseract，但报告 environment 字段
如实标注两者可用性（shutil.which 探测，缺失不报错）。

用法：
  python nanopub_tool.py validate --nanopub np.json [--out report.json]
  python nanopub_tool.py export --nanopub np.json [--out nanopub.jsonld]
  python nanopub_tool.py --self-test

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

RELATION_TYPES = {
    "causes", "inhibits", "promotes", "increases", "decreases", "reduces",
    "prevents", "correlates", "associated_with", "regulates", "binds",
    "expresses", "part_of", "has_part", "equals", "differs_from",
    "measured_by", "has_property",
}
CONFIDENCE = {"high", "medium", "low"}
EVIDENCE_KINDS = {"page", "paragraph", "table", "figure", "formula"}
EVIDENCE_BASIS = {"direct", "inference"}
SOURCE_META = [
    ("paper_id", "论文标识"), ("title", "题名"), ("authors", "作者"),
    ("year", "年份"), ("doi", "DOI/标识符"), ("version", "版本"),
]
# 复合断言 / 断言过宽的启发式标记
_COMPOUND_MARKERS = re.compile(
    r"\b(?:and|or|however|but|although|whereas|because|therefore|which|"
    r"due\s+to|as\s+well\s+as|in\s+addition|moreover|furthermore)\b", re.IGNORECASE)
_VAGUE_OBJECTS = {
    "all", "everything", "nothing", "everyone", "none", "always", "never",
    "some", "many", "few", "things", "results", "data",
}


def load_json_file(path):
    with open(path, "r", encoding="utf-8-sig") as f:
        return json.load(f)


def probe_tools():
    return {
        "pdftotext": shutil.which("pdftotext") or None,
        "tesseract": shutil.which("tesseract") or None,
    }


def _source(nanopub):
    s = nanopub.get("source") if isinstance(nanopub, dict) else {}
    return s if isinstance(s, dict) else {}


def _assertions(nanopub):
    a = nanopub.get("assertions") if isinstance(nanopub, dict) else []
    return a if isinstance(a, list) else []


def _norm(s):
    return re.sub(r"\s+", " ", str(s or "")).strip().lower()


def validate_source(nanopub):
    src = _source(nanopub)
    problems = []
    for key, label in SOURCE_META:
        val = src.get(key)
        if val in (None, "", []):
            problems.append({"item_id": "source", "severity": "error",
                             "detail": "来源元数据缺少 %s(%s)" % (key, label)})
    return problems


def validate_evidence(evidence, assertion_id, subject):
    problems = []
    if not isinstance(evidence, dict):
        problems.append({"item_id": assertion_id, "severity": "error",
                         "detail": "缺少 evidence 证据对象"})
        return problems
    quote = evidence.get("quote")
    if quote is None or str(quote).strip() == "":
        problems.append({"item_id": assertion_id, "severity": "error",
                         "detail": "证据 quote 为空，无法复核"})
    kind = evidence.get("kind")
    if kind not in EVIDENCE_KINDS:
        problems.append({"item_id": assertion_id, "severity": "error",
                         "detail": "evidence.kind=%r 不在受控词表 %s"
                                   % (kind, sorted(EVIDENCE_KINDS))})
    basis = evidence.get("basis")
    if basis not in EVIDENCE_BASIS:
        problems.append({"item_id": assertion_id, "severity": "error",
                         "detail": "evidence.basis=%r 不在受控词表 %s"
                                   % (basis, sorted(EVIDENCE_BASIS))})
    elif basis == "inference":
        problems.append({"item_id": assertion_id, "severity": "warning",
                         "detail": "证据为间接推论（inference），非直接原文陈述"})
    page = evidence.get("page")
    locators = [k for k in ("paragraph", "table", "figure", "formula")
                if evidence.get(k) not in (None, "")]
    if page is None and not locators:
        problems.append({"item_id": assertion_id, "severity": "error",
                         "detail": "证据缺少位置（page 或 paragraph/table/figure/formula）"})
    if page is not None and (not isinstance(page, int) or isinstance(page, bool) or page < 1):
        problems.append({"item_id": assertion_id, "severity": "error",
                         "detail": "evidence.page=%r 不是正整数" % page})
    if quote and subject and _norm(subject) not in _norm(quote):
        problems.append({"item_id": assertion_id, "severity": "warning",
                         "detail": "证据 quote 未包含主语词形，请确认证据与主语对齐"})
    if quote and len(str(quote).split()) > 60:
        problems.append({"item_id": assertion_id, "severity": "warning",
                         "detail": "证据 quote 过长（>60 词），非最小充分证据"})
    return problems


def validate_assertion(assertion):
    problems = []
    aid = assertion.get("id") if isinstance(assertion, dict) else None
    if not isinstance(assertion, dict):
        return [{"item_id": None, "severity": "error", "detail": "断言不是对象"}]
    if not aid:
        problems.append({"item_id": None, "severity": "error", "detail": "断言缺少 id"})
    subject = assertion.get("subject")
    predicate = assertion.get("predicate")
    obj = assertion.get("object")
    for name, val in (("subject", subject), ("predicate", predicate), ("object", obj)):
        if val is None or str(val).strip() == "":
            problems.append({"item_id": aid, "severity": "error",
                             "detail": "断言缺少 %s" % name})
    if subject and obj and _norm(subject) == _norm(obj):
        problems.append({"item_id": aid, "severity": "error",
                         "detail": "主语与宾语相同（主体混淆/自指）"})
    rel = assertion.get("relation_type")
    if rel not in RELATION_TYPES:
        problems.append({"item_id": aid, "severity": "error",
                         "detail": "relation_type=%r 不在受控词表" % rel})
    if rel and predicate and rel != _norm(predicate):
        problems.append({"item_id": aid, "severity": "warning",
                         "detail": "predicate=%r 与 relation_type=%r 不一致，请确认" % (predicate, rel)})
    conf = assertion.get("confidence")
    if conf not in CONFIDENCE:
        problems.append({"item_id": aid, "severity": "error",
                         "detail": "confidence=%r 不在受控词表 %s" % (conf, sorted(CONFIDENCE))})
    neg = assertion.get("negation")
    if neg is not None and not isinstance(neg, bool):
        problems.append({"item_id": aid, "severity": "error",
                         "detail": "negation=%r 不是布尔值" % neg})
    conds = assertion.get("conditions")
    if conds is not None and not isinstance(conds, list):
        problems.append({"item_id": aid, "severity": "error",
                         "detail": "conditions=%r 不是列表" % conds})
    # 复合断言 / 过宽检测
    combined = " ".join(str(x) for x in (subject, predicate, obj) if x)
    if _COMPOUND_MARKERS.search(combined):
        problems.append({"item_id": aid, "severity": "warning",
                         "detail": "断言疑似仍为复合句（含并列/转折/因果连词），建议进一步拆细"})
    if obj and _norm(obj) in _VAGUE_OBJECTS:
        problems.append({"item_id": aid, "severity": "warning",
                         "detail": "宾语为过宽泛词（%r），断言粒度不足" % obj})
    problems.extend(validate_evidence(assertion.get("evidence"), aid, subject))
    return problems


def build_report(nanopub):
    source_problems = validate_source(nanopub)
    assertions = _assertions(nanopub)
    assertion_reports = []
    for a in assertions:
        assertion_reports.append({
            "id": a.get("id") if isinstance(a, dict) else None,
            "problems": validate_assertion(a),
        })
    errors = list(source_problems)
    warnings = []
    for ar in assertion_reports:
        for p in ar["problems"]:
            (errors if p["severity"] == "error" else warnings).append(p)
    jsonld = export_jsonld(nanopub)
    return {
        "tool": "nanopub_tool",
        "ok": len(errors) == 0,
        "summary": {
            "assertions": len(assertions),
            "source_meta_complete": len(source_problems) == 0,
            "jsonld_nanopublications": len(assertions),
            "error_count": len(errors),
            "warning_count": len(warnings),
        },
        "source": _source(nanopub),
        "assertions": assertion_reports,
        "jsonld": jsonld,
        "errors": errors,
        "warnings": warnings,
        "environment": probe_tools(),
    }


def export_jsonld(nanopub):
    """按 Nanopublication 四图模型导出 JSON-LD（确定性映射）。"""
    src = _source(nanopub)
    assertions = _assertions(nanopub)
    graph = []
    for a in assertions:
        if not isinstance(a, dict):
            continue
        aid = str(a.get("id") or "A")
        np_id = "urn:np:" + aid
        head = {
            "@id": np_id,
            "@type": ["np:Nanopublication"],
            "np:hasAssertion": {"@id": np_id + "#assertion"},
            "np:hasProvenance": {"@id": np_id + "#provenance"},
            "np:hasPublicationInfo": {"@id": np_id + "#publicationinfo"},
        }
        assertion_node = {
            "@id": np_id + "#assertion",
            "@type": ["rdf:Statement"],
            "rdf:subject": {"@value": a.get("subject")},
            "rdf:predicate": {"@value": a.get("predicate")},
            "rdf:object": {"@value": a.get("object")},
        }
        if a.get("negation") is True:
            assertion_node["np:isNegated"] = {"@value": True, "@type": "xsd:boolean"}
        if a.get("conditions"):
            assertion_node["np:hasCondition"] = [
                {"@value": c} for c in a["conditions"]]
        if a.get("relation_type"):
            assertion_node["np:relationType"] = {"@value": a["relation_type"]}
        if a.get("confidence"):
            assertion_node["np:confidence"] = {"@value": a["confidence"]}
        ev = a.get("evidence") if isinstance(a.get("evidence"), dict) else {}
        prov = {
            "@id": np_id + "#provenance",
            "@type": ["np:Provenance"],
            "np:assertedBy": {"@value": ev.get("asserted_by", "paper-evidence")},
            "np:evidenceQuote": {"@value": ev.get("quote")},
            "np:evidenceLocation": {
                "@value": json.dumps({k: ev.get(k) for k in
                                      ("page", "paragraph", "table", "figure", "formula", "kind", "basis")
                                      if ev.get(k) not in (None, "")}, ensure_ascii=False)},
        }
        pubinfo = {
            "@id": np_id + "#publicationinfo",
            "@type": ["np:PublicationInfo"],
            "dct:title": {"@value": src.get("title")},
            "dct:creator": [{"@value": x} for x in (src.get("authors") or [])],
            "dct:created": {"@value": str(src.get("year") or "")},
            "dct:identifier": {"@value": src.get("doi")},
        }
        graph.extend([head, assertion_node, prov, pubinfo])
    return {
        "@context": {
            "np": "http://www.nanopub.org/nschema#",
            "dct": "http://purl.org/dc/terms/",
            "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
            "xsd": "http://www.w3.org/2001/XMLSchema#",
            "prov": "http://www.w3.org/ns/prov#",
        },
        "@id": "urn:np:collection",
        "@graph": graph,
    }


def emit(obj, out_path):
    txt = json.dumps(obj, ensure_ascii=False, indent=2)
    if out_path:
        with open(out_path, "w", encoding="utf-8") as f:
            f.write(txt)
        print("wrote %s" % out_path, file=sys.stderr)
    else:
        print(txt)


def _make_good_nanopub():
    return {
        "source": {"paper_id": "demo-2024", "title": "Example", "authors": ["A"],
                   "year": 2024, "doi": "10.0000/demo", "version": "v1"},
        "assertions": [
            {"id": "A1", "subject": "Drug X", "predicate": "increases",
             "object": "survival rate", "relation_type": "increases", "negation": False,
             "conditions": ["in mice"], "confidence": "high",
             "evidence": {"quote": "Drug X increased survival rate in mice",
                          "page": 3, "paragraph": "p2", "kind": "paragraph",
                          "basis": "direct"},
             "source": "Figure 2"},
            {"id": "A2", "subject": "Drug X", "predicate": "has_part",
             "object": "compound Y", "relation_type": "has_part", "negation": False,
             "conditions": [], "confidence": "medium",
             "evidence": {"quote": "Drug X contains compound Y", "page": 2,
                          "paragraph": "p1", "kind": "paragraph", "basis": "direct"},
             "source": "Table 1"},
        ],
    }


def _make_bad_nanopub():
    np = _make_good_nanopub()
    np["source"] = {"title": "Example"}  # 缺元数据
    np["assertions"][0]["relation_type"] = "unknown_rel"     # 关系越界
    np["assertions"][0]["evidence"]["quote"] = ""            # 证据为空
    np["assertions"][0]["object"] = "Drug X"                 # 主体混淆
    np["assertions"][0]["negation"] = "yes"                  # 非布尔
    return np


def self_test():
    failures = []
    good = build_report(_make_good_nanopub())
    if good["ok"] is not True:
        failures.append("good case 应通过，实际 ok=%s" % good["ok"])
    if good["summary"]["assertions"] != 2:
        failures.append("good case 断言数应为 2")
    g = good["jsonld"]["@graph"]
    if len(g) != 8:  # 每条断言 4 节点
        failures.append("JSON-LD 图节点数应为 8，实际 %d" % len(g))

    bad = build_report(_make_bad_nanopub())
    if bad["ok"] is not False:
        failures.append("bad case 应失败，实际 ok=%s" % bad["ok"])
    bd = {e["detail"] for e in bad["errors"]}
    checks = [
        (any("来源元数据缺少" in d for d in bd), "来源元数据缺失"),
        (any("relation_type" in d for d in bd), "关系类型越界"),
        (any("证据 quote 为空" in d for d in bd), "证据为空"),
        (any("主语与宾语相同" in d for d in bd), "主体混淆"),
        (any("negation" in d for d in bd), "negation 非布尔"),
    ]
    for cond, name in checks:
        if not cond:
            failures.append("bad case 应报：%s" % name)

    # 导出应可被 json.loads 重新解析（机器可读）
    try:
        json.loads(json.dumps(good["jsonld"], ensure_ascii=False))
    except Exception as e:  # noqa: BLE001
        failures.append("JSON-LD 导出不可解析: %s" % e)

    if failures:
        for f in failures:
            print("SELF-TEST FAIL: %s" % f)
        return 3
    print("SELF-TEST PASS")
    return 0


def main():
    ap = argparse.ArgumentParser(description="Nanopublication 确定性校验与导出工具")
    ap.add_argument("command", nargs="?", default="validate",
                    choices=["validate", "export", "self-test"])
    ap.add_argument("--nanopub", default=None, help="Nanopublication JSON")
    ap.add_argument("--out", default=None, help="输出路径")
    ap.add_argument("--self-test", action="store_true", help="运行内置自检")
    args = ap.parse_args()

    if args.self_test or args.command == "self-test":
        return self_test()

    if args.nanopub is None:
        print("error: --nanopub 必填", file=sys.stderr)
        return 2
    try:
        nanopub = load_json_file(args.nanopub)
    except FileNotFoundError as e:
        print("error: 文件不存在 %s" % e, file=sys.stderr)
        return 2
    except json.JSONDecodeError as e:
        print("error: JSON 解析失败 %s" % e, file=sys.stderr)
        return 2

    if args.command == "export":
        emit(export_jsonld(nanopub), args.out)
        return 0

    rep = build_report(nanopub)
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
