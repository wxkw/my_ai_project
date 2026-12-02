# 阅读01｜文献文档解析 — Skill 作品（BUCT P1）

> 对应赛题：`product-arena-08-3027d350`。本文件是该题提交 Skill 包的完整镜像（SKILL.md + 脚本 + 说明 + 示例），供评审免登录查阅。


## GITHUB_URL.txt

```
https://github.com/wxkw/my_ai_project/blob/main/reading01-document-parsing.md
SKILL.md
```


## README.md

# scientific-pdf-parser — 科研 PDF 结构化解析 Skill

一个可被 Agent 调用的 Skill，把科研文献 PDF 解析为**可复核的结构化结果**：正文按原版面阅读顺序输出，章节层级、复杂表格、公式与特殊字符、图表题注、脚注与参考文献各自还原，且每一项都能指回原文的页码与区块。

## 交付内容

```
SKILL.md                     Skill 本体（触发条件、完整处理流程、输出契约、异常与术语纪律）
scripts/layout_check.py      确定性版面诊断工具（空文字层/乱码/锚点/串栏/页眉泄漏/断号/题注孤儿/重复块）
scripts/pdf_parse.py         坐标级提取脚本（候选生成器，供 scientific-python 运行）
scripts/verify_contract.py   result.json 契约验证器
examples/minimal_example.md  最小调用示例（仅示例，不冒充正式案例结果）
README.md                    本说明
```

## 能力范围

| 能力 | 说明 |
| --- | --- |
| 提得全 | 正文、图表题注、脚注、参考文献逐字提取；页眉页脚单独成列，不混入正文 |
| 排得对 | 双栏/多栏/跨栏/跨页按原版面顺序；通栏块（标题、宽表、整幅图）正确插入主序 |
| 拆得清 | 章节多级层级；表格行列/合并单元格/多层表头/跨页续表；公式上下标与希腊字母保真 |
| 核得回 | 每段正文、每张表、每个公式/图都有页码 + 区块 + 解析依据（文字层/OCR/渲染图） |

## 方法概览

1. **两级提取**：几何层（文字 + 坐标 bbox + 字号字体）与视觉层（页面渲染图）互为证据。
2. **阅读顺序重建**：span→行→块三级聚合；用块中点 x 分布找栏间沟槽判栏；通栏块跨页识别；多栏按"栏顶 y 对齐"交错排序；页眉页脚按跨页重复 + 同 y 带分离。
3. **确定性诊断**：`layout_check.py` 对候选结构核查八类风险——空文字层、乱码、锚点缺失、栏内 y 逆序（串栏）、页眉页脚泄漏、章节断号、题注孤儿、相邻重复块；error 必处置、warning 对照渲染图确认后视需要调参重跑。
4. **结构拆分**：按编号模式（`1` / `1.1` / `1.1.1`）、字号与加粗识别标题，构建带页码的 outline；参考文献按条目编号边界切分。
5. **表格重建**：框线 + 文本网格重建二维 grid，处理 `rowspan/colspan`、多层表头、跨页续表，同时输出 Markdown 与结构化 grid。
6. **公式/符号保真**：原样保留 Unicode 数学符号与上下标；独立公式单独成块并匹配公式编号；重建 LaTeX 时明确标注"推断"。
7. **扫描件 OCR**：300 DPI 渲染 → 去噪/去倾斜/二值化 → 分区 OCR → 上下文后校正，回灌同一条结构化管线。
8. **可复核**：每个关键结论带 `sources`（页码/区块/bbox/依据）；未报告、无法判断、材料冲突分别标注。

## 依赖与回退

`scripts/pdf_parse.py` 的提取引擎按序自动探测：

1. **PyMuPDF**（`import fitz`）— 首选，快速，逐词 bbox + 字体标志
2. **pdfplumber** — 次选，表格几何更强
3. 两者都不可用 → 脚本以退出码 2 明确提示改用平台的 `pdf-text-tool`（文字）+ `pdf-render-tool`/`ocr-tool`（图像）

平台运行时预置的科学 Python 环境（`scientific-python`）通常已含 PyMuPDF；如没有，SKILL 会引导 Agent 用平台工具完成同等提取。

## 使用方法（Agent 视角）

一次完整解析（详见 SKILL.md 第 15 节）：

1. 读 `/input/case.json`、`/input/task.md`（及 `environment/resources.yaml`），确定输入 PDF 路径与 `output_contract`。
2. 判型：有无文字层（有 → 文字层管线；无 → OCR 管线）。
3. 坐标级提取：
   ```bash
   python scripts/pdf_parse.py /input/paper.pdf --out /app/work/raw.json
   ```
4. 确定性版面诊断：
   ```bash
   python scripts/layout_check.py check --parse /app/work/raw.json --out /app/work/layout_report.json
   ```
5. 渲染关键页（正文 150–200 DPI，表格/公式局部 300 DPI）核对栏位与版面。
6. 重建阅读顺序、章节、表格、公式、图表题注、脚注、参考文献（脚本输出为候选，须核验）。
7. 生成 `/app/output/result.json`，覆盖 `output_contract` 全部字段 + `case_id`，写清 `status/sources/uncertainty/change_log`。
8. 终检：`python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json` 输出 `PASS`。

## 输出契约（result.json 字段）

```jsonc
{
  "case_id": "…",                      // 来自 /input/case.json
  "status": "success|partial|failed|refused",
  "input": { "source_file": "…", "task_summary": "…" },
  "result": { /* 严格按 output_contract 的任务答案 */ },
  "document": { /* 可复用结构：title/authors/abstract/outline/sections/tables/equations/figures/footnotes/references/page_furniture */ },
  "sources": { "<结果键>": { "page": 3, "block": "…", "bbox": [..], "basis": "text_layer|ocr|render" } },
  "uncertainty": ["…"],
  "change_log": ["…"],
  "artifacts": ["…"],
  "limits": "…"
}
```

## 适用场景与限制

- 适用：论文、预印本、综述、技术报告、书籍章节（含扫描版、双栏、多栏、中英混排）。
- 已知限制：加密 PDF 无法解析（如实报 failed）；重度图片型表格/公式依赖 OCR，置信度低于文字层；脚本输出的栏位判定与表格候选是**启发式候选**，必须用渲染图核验后才可作为事实输出。

## 自查方法

1. `python scripts/layout_check.py --self-test` 退出码 0。
2. `python scripts/verify_contract.py --self-test` 退出码 0。
3. 交付前逐项核对（SKILL.md 第 11 节清单）：阅读顺序对照渲染图、结构完整性、表格行列与合并格、公式/希腊字母/上下标未失真、每个关键结论可指回页码与区块、`output_contract` 全字段覆盖、`verify_contract.py` 终检 PASS。

## 示意输出

见 `examples/minimal_example.md`（**示意示例，不是任何正式案例的答案**）。


## SKILL.md

---
name: scientific-pdf-parser
description: 将科研文献 PDF 解析为可复核的结构化结果：按原版面还原多栏/跨栏/跨页阅读顺序、拆分章节层级、重建复杂表格（跨行跨列/多层表头/跨页续表）、保真公式与上下标/希腊字母/特殊符号、识别扫描件（OCR），并让正文/表格/公式/图表题注/脚注/参考文献每项都指回原文页码与区块。当任务要求阅读、提取、翻译、问答、核验或知识结构化一份 PDF 论文、报告或书籍时使用。
---

# 科研 PDF 结构化解析（scientific-pdf-parser）

本技能把「一份 PDF」变成「能逐项指回原文的可复核结构」，而不是一段看起来像全文的文本。核心原则：**提取、重建、核验、指回**。宁可标注"读不出"，也不猜测补齐。

## 0. 目标与适用范围

- 适用：论文、预印本、综述、技术报告、书籍章节等科研 PDF（含扫描版）。
- 重点能力：① 提得全（正文/图表题注/脚注/参考文献逐字提取，页眉页脚不混入正文）② 排得对（双栏/多栏/跨栏/跨页按版面顺序）③ 拆得清（章节层级、表格行列与单元格归属、公式上下标与希腊字母）④ 核得回（每项指回页码与区块）。
- 图表与公式按**结构元素**识别与定位，不要求解释其科学含义；公式的语义理解只在任务明确要求时才做。

## 1. 启动：先读输入与契约（每次必做）

本 Skill 安装于 `/skills/weekly-skill`；脚本位于 `<skill_dir>/scripts/`，运行时工作目录不同则先按 `SKILL.md` 所在位置拼接绝对路径。

1. 读 `/input/case.json` 与 `/input/task.md`，以及（若存在）`environment/resources.yaml`。
2. 从 `case.json` / `task.md` 中确定：输入材料文件路径（PDF 或 Office）、任务要求、以及 **`output_contract`**（输出字段名与约束）。`output_contract` 是权威：最终 `result.json` 必须逐一覆盖其字段。
3. 从 `resources.yaml` 或运行时工具列表确认可用工具的确切名称与调用方式。至少识别：文字提取工具（`pdf-text-tool`）、页面渲染工具（`pdf-render-tool`）、OCR 工具（`ocr-tool`）、Python（`scientific-python`）、LaTeX（`latex-compiler`）、Office 渲染（`office-renderer`）。**不要假设工具名**，以运行时实际暴露的为准；若某工具缺失，用可用的替代并记录。
4. 判明材料是 PDF 还是 Office。Office 文档先用 `office-renderer` 渲染成 PDF/PNG，再走同一管线。
5. 建立工作目录 `/app/work`（中间产物）与 `/app/output`（最终交付）。

## 2. 文档判型（决定走哪条管线）

- **是否有文字层**：用文字提取工具抽第 1 页；若正文几乎为空但页面有内容，判定为扫描件 → 走第 9 节 OCR 管线。
- **语言/栏数**：记录语言（中/英/混排）、栏数（单栏/双栏/多栏）、页数、是否有加密。加密 PDF 直接标记 `status: failed` 并说明原因。
- **预算**：单 case 预算有限（模型请求、时间、每响应 token）。先写一份「最小可用」的 `result.json` 骨架再逐步补全，任何时刻中断都留有可用产出。

## 3. 两级提取：几何 + 视觉（同一页面双证据）

### 3.1 几何层（文字 + 坐标）
- 用文字提取工具以**带坐标/版面**模式（bbox/layout）抽每页，逐词或逐 span 保留：页码、文本、`x0,y0,x1,y1`、字号、字体、粗斜体标记。
- 若工具只给纯文本，则改走渲染+OCR 的视觉层，并明确标记文字保真度受限。
- 若有 `scripts/pdf_parse.py`，用 `scientific-python` 运行它直接产出带坐标的块结构（首选；脚本内含 fitz/pdfplumber 回退）。脚本输出只作**候选**，仍需用渲染图核验。

### 3.2 视觉层（渲染图）
- 用 `pdf-render-tool` 把页面渲染为 PNG（正文 150–200 DPI，表格/公式局部 300 DPI）。
- 渲染图用于：核对栏位与断栏、识别表格框线与合并格、定位公式与图、判定页眉页脚、发现几何层漏掉的边注与竖排/跨栏元素。

## 4. 版面与阅读顺序重建（核心，务必先做对）

阅读顺序错，后面翻译/问答/提取全错。按以下步骤在每页上重建：

1. **聚块**：把几何层的 span 按纵向间距聚成行、再按行距聚成块（段落/标题/表格/公式块）。
2. **判栏**：对块中点 x 坐标做分布分析，找到栏间"沟槽"（gutter）确定栏数；整页通栏的标题、摘要、大图、宽表识别为**通栏块**。
3. **排序规则**：
   - 通栏块（标题/作者/摘要/整幅图/宽表）跨全页，先按 y 排序参与主序；
   - 同栏内块按 y 升序；
   - 多栏按"左栏→右栏"阅读顺序输出，且**以栏顶 y 对齐**：先完成左栏当前块，再读右栏当前块（用两栏块顶的 y 决定先后，避免简单"先左全读再右全读"造成的错序）。
   - 跨栏的段首、图、表：若某块明显占据两栏或居中通栏，标记为通栏，避免被切成两半。
4. **跨页续接**：段落/句子/表格从页底延续到下一页时，合并并在来源中同时标注两页；页尾未完句不做句号补齐。
5. **页眉页脚分离**：多页同一 y 区、内容重复的块（刊名、页码、DOI、running title）判为页面装饰，单独列入 `page_furniture`，不混入正文。
6. **自检**：把重建后的前 1–2 页正文与渲染图逐句对照，发现串栏/错行即修正算法参数后重跑。

## 5. 结构拆分：标题 / 作者 / 摘要 / 章节 / 参考文献

- **标题、作者、单位、摘要、关键词**：从第 1 页按字号与位置识别，逐字保留。
- **章节层级**：按编号模式（1 / 1.1 / 1.1.1）、字号/加粗、位置识别标题；产出 outline：`level, number, title, page, block`。无编号但明显加粗居中的标题也识别，层级用字号推断并标注"推断"。
- **段落归属**：每段归入所在章节；把章节标题作为锚点。
- **参考文献**：识别 `References/Bibliography` 起止，逐条切分（以 `[n]` 或作者-年份开头），保留编号与原始文本；条目可能跨栏/跨页，切分时按编号边界而非换行边界。
- **脚注**：页底小字号与正文分离，指回其引用位置（页码 + 引用标记）。

## 6. 表格重建（跨行跨列、合并单元格、多层表头、跨页续表）

1. **定位**：用渲染图的框线（横/竖线）+ 几何层的文本网格，找出表格区边界。
2. **建网格**：由文本 span 的 x/y 分布 + 框线确定行边界与列边界，重建二维 grid。
3. **合并单元格**：同一单元格内容跨多行/多列时（框线缺失或内容居中跨越），用框线连通性与对齐关系判定 `rowspan/colspan`；多层表头保留为嵌套结构。
4. **跨页续表**：识别 `(continued)/续表/Table X (续)`，把后续页的网格拼接到原表，并记录每段来源页码。
5. **输出形式**：同时产出 Markdown 表格与结构化 grid（`rows×cols`、每个 cell 的文本 + 归属 + 来源页码/区块）。图片型表格（无文字层）走 OCR 后再建 grid。
6. **核验**：逐格与渲染图对照；行列数与表头层级必须与版面一致。

## 7. 公式与特殊字符保真

- **保真优先**：原样保留 Unicode 数学符号（α β γ δ ∇ ∂ ∑ ∫ ∏ ≈ ≤ ≥ ≠ × · ⊗ ∈ ∪ ∩ √ ± ∝ →），上下标能用 Unicode 保留则保留（如 x²、CO₂），不能则标注 `^{...}`/`_{...}`。
- **内联 vs 独立公式**：独立公式单独成块并给出**公式编号**（如 `(1)`、`(2.3)`）及其页码；内联公式保留在句子内。
- **证据**：对每个独立公式，用渲染图裁出其区块作为视觉证据；若重建 LaTeX，明确标注"LaTeX 为推断重建，非原文"。
- **希腊字母/花体/粗体向量**：不转写错。几何层若给出乱码（如 `α`→`a`），用渲染图或 OCR 校正；校正存疑处写入 `uncertainty`。
- **特殊字体/生僻字**：必要时用 `font-discovery` 确认字体；无法判读的字以 `□` 或 `[unreadable]` 标注，绝不猜字。

## 8. 图表与题注、页眉页脚

- **图**：从渲染图识别图区（大面积非文字区/图元），记录页码 + bbox + 对应题注文本（`Figure N: ...`）。
- **表题注**：`Table N: ...` 与表格本体关联。
- **页眉页脚/页码**：单独成列，不并入正文；脚注指回引用位置。

## 9. 扫描件 / OCR 路径

1. 渲染 300 DPI 灰度图；预处理：去噪、去倾斜（deskew）、二值化、去阴影（按需）。
2. 用 `ocr-tool` 逐页或逐区域识别；对表格区、公式区提高分辨率单独识别。
3. **后处理校验**：用上下文与专业词表修正明显 OCR 错字（如 `l`/`1`、`0`/`O`、`rn`/`m`），但**改动记为推断**；无法确定的字保留为 `[unreadable]`。
4. 识别出的文字带坐标，回灌第 3–8 节同一条管线，得到与文字层 PDF 相同的结构。
5. 页眉页脚/栏位判断依赖 OCR 坐标，置信度低于文字层 PDF，需在 `uncertainty` 中说明。

## 10. 输出契约：`/app/output/result.json`

每个 case 写一份 `result.json`，字段如下（`output_contract` 中的字段全部原样覆盖）：

```json
{
  "case_id": "<来自 case.json>",
  "status": "success | partial | failed | refused",
  "input": { "source_file": "...", "task_summary": "..." },
  "result": { /* 严格按 output_contract 的任务答案/结构化字段/翻译/知识结构 */ },
  "document": {
    "title": "...", "authors": ["..."], "affiliations": ["..."],
    "abstract": "...", "keywords": ["..."],
    "outline": [ { "level": 1, "number": "1", "title": "...", "page": 2, "block": "..." } ],
    "sections": [ { "number": "1", "title": "...", "paragraphs": [ { "page": 2, "block": "...", "text": "..." } ] } ],
    "tables": [ { "id": "Table 1", "page": 3, "markdown": "|...|", "grid": [...], "source_pages": [3] } ],
    "equations": [ { "id": "(1)", "page": 3, "text": "E = mc^{2}", "latex": "推断", "bbox": [x0,y0,x1,y1] } ],
    "figures": [ { "id": "Figure 1", "page": 4, "caption": "...", "bbox": [...] } ],
    "footnotes": [ { "marker": "†", "page": 3, "text": "...", "ref_page": 3 } ],
    "references": [ { "id": "[1]", "text": "..." } ],
    "page_furniture": [ { "page": 1, "kind": "header|footer|page_number", "text": "..." } ]
  },
  "sources": { "<结果键或段落索引>": { "page": 3, "block": "左栏第2段", "bbox": [x0,y0,x1,y1], "basis": "text_layer|ocr|render" } },
  "uncertainty": [ "..." ],
  "change_log": [ "..." ],
  "artifacts": [ "page renders, 裁图, 中间 JSON 的相对路径" ],
  "limits": "..."
}
```

要点：
- `result` 是对任务问题的直接回答；`document` 是可复用的结构；`sources` 让每个关键结论可复核。
- 未报告、无法判断、材料冲突**分别**写明，不写成事实。
- `status` 如实：完整为 `success`，缺块为 `partial`（列出缺什么），无法读取为 `failed`（给出原因与可人工接管位置）。

## 11. 质量自检（交付前逐项过）

- [ ] 阅读顺序：抽 2–3 页与渲染图逐句对照，无串栏/错行/漏段。
- [ ] 完整性：标题/作者/单位/摘要/章节/图表题注/公式编号/参考文献/页眉页脚/脚注均已覆盖。
- [ ] 表格：行列、合并格、多层表头与版面一致；跨页表已拼接并标来源页。
- [ ] 公式/符号：希腊字母、上下标、特殊符号未失真；乱码已标注或修正为推断。
- [ ] 指回：每个关键结论有页码 + 区块；读不出的部分如实标注。
- [ ] `output_contract` 字段全部覆盖，`case_id` 正确。
- [ ] 终检：`python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json` 输出 `PASS`（退出码 0）。

## 12. 异常处理

- **加密 PDF**：`status: failed`，写明"encrypted / 无权限"，不强行破解。
- **无文字层扫描件**：走 OCR 管线（第 9 节）。
- **乱码字体 / 内嵌字无法映射**：用渲染图 + OCR 复核，存疑标 `[unreadable]`。
- **页码错乱 / 缺页**：按物理页序处理，页码仅作来源标注，不据此排序。
- **图片型表格 / 公式**：高分辨率渲染 + OCR，重建后标 `basis: ocr` 且置信度降低。
- **工具缺失**：用可用替代完成并记录偏差；确实无法完成则如实 `failed`。

## 13. 术语与专业表达纪律（必写，硬要求）

- 内置**术语表/不可译清单**：领域术语、缩写（首次出现给全称+缩写）、专有名词（人名/机构/产品/基因与蛋白名）、公式符号、单位、图表编号（Figure/Table/Scheme N）、文献编号（[n]、作者-年份）。
- **原文照录**：上述条目在正文提取、结构化字段与任何复述中一律原文照录，不转写、不音译发挥、不做"规范化"改字；希腊字母与上下标按第 7 节保真。
- **不改变语义骨架**：解析结果与任务答案引用原文时，不改变限定强度（only/at least/approximately/significantly…）、否定范围（no/not/without/absence…）、因果与让步关系（because/although/however/whereas…）、数字与单位。
- 任何 OCR 校正、公式 LaTeX 重建、阅读顺序修正均在 `basis`/`uncertainty` 中标注为"推断"，与原文事实严格分层。

## 14. 预算与增量交付

- 单 case 硬预算：**64 次模型请求 / 900 秒 / 每响应 16384 tokens（含推理）**。
- 先写 `result.json` 骨架（含 `case_id`、`status`、`input`、空的 `document`/`sources`），立刻落盘；再按「结构 → 正文顺序 → 表格 → 公式 → 参考文献」优先级补全。
- 批量调用工具减少往返；渲染只覆盖需要核验的页与局部区域。
- 时间/请求接近上限时，确保已落盘的结果包含 `limits` 与 `uncertainty`，明确哪些已完成、哪些未完成。

## 15. 复用脚本

- `scripts/pdf_parse.py`：用 `scientific-python` 运行，产出带坐标的块、阅读顺序、章节、表格候选、公式候选、页眉页脚候选。**首选可用时运行**；其输出为候选，须按第 4–11 节用渲染图核验。
- `scripts/layout_check.py`：确定性版面诊断（空文字层/乱码/锚点缺失/栏内 y 逆序串栏/页眉页脚泄漏/章节断号/题注孤儿/相邻重复块），对 `pdf_parse.py` 候选输出逐项核查并给出带页码/bbox 的 error/warning 报告；error 必处置、warning 逐条对照渲染图确认。交付自检 `--self-test` 退出码 0。
- `scripts/verify_contract.py`：result.json 契约验证（终检用）。
- 路径解析：本 Skill 目录为基准，脚本位于 `<skill_dir>/scripts/`；若运行时工作目录不是 Skill 目录，先根据 `SKILL.md` 所在位置拼接绝对路径。
- 运行示例见 `README.md`；`examples/minimal_example.md` 为示意输出（**仅示例，不冒充正式案例结果**）。

## 16. 最小调用流程（一次完整解析）

1. 读 `/input/case.json`、`/input/task.md`、（可选）`environment/resources.yaml`。
2. 判型 → 选管线（文字层 or OCR）。
3. 几何提取（`pdf_parse.py` 或 `pdf-text-tool` 带坐标）。
4. 确定性诊断：`python scripts/layout_check.py check --parse /app/work/raw.json --out /app/work/layout_report.json`，按 error/warning 处置并视需要调参重跑。
5. 渲染关键页核验版面 → 重建阅读顺序与章节结构。
6. 提取/重建表格、公式、图表题注、脚注、参考文献。
7. 生成 `result.json`（覆盖 `output_contract` + `case_id`），写 `/app/output/`。
8. 自检清单核对 → 补 `sources`/`uncertainty`/`change_log` → 落盘。
9. **终检**：`python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json`，确认 `PASS`（退出码 0）后再结束。


## examples/minimal_example.md

# 最小调用示例（scientific-pdf-parser）

> **仅示例，非正式评测答案。** 以下内容用于说明接口与完整调用流程，不冒充任何正式案例结果，不含真实 benchmark 分数或评测结论。正式运行时按 `/input/case.json` 的 `output_contract` 与真实 PDF 内容生成。

## 1. 假设输入

`/input/case.json` 示意（正式字段以平台为准）：

```json
{
  "case_id": "example-case-000",
  "task": "解析论文 PDF：提取摘要、方法与表格参数，并逐项指回原文页码与区块。",
  "materials": [{ "path": "/input/example.pdf" }]
}
```

## 2. 候选提取

```bash
python scripts/pdf_parse.py /input/example.pdf --out /app/work/raw.json
```

## 3. 确定性版面诊断

```bash
python scripts/layout_check.py check --parse /app/work/raw.json --out /app/work/layout_report.json
```

示意诊断结论：`ok: true`（无 error），或发现 `ORDER_SUSPECT`/`FURNITURE_LEAK` 等 warning 时按 SKILL.md 第 15 节处置规则修正后重跑。

## 4. 终检

```bash
python scripts/verify_contract.py --result /app/output/result.json --case /input/case.json
```

## 5. 示意 `result.json`（节选，全部为占位数据）

```json
{
  "case_id": "example-case-000",
  "status": "partial",
  "input": {"source_file": "example.pdf", "task_summary": "示例：提取摘要、方法与表格参数并指回原文"},
  "result": {"_example_placeholder": "这里放 output_contract 要求的任务答案/结构化字段"},
  "document": {
    "title": "示例标题（占位）",
    "authors": ["Author A", "Author B"],
    "outline": [{"level": 1, "number": "1", "title": "Introduction", "page": 1, "block": "p1-b3"}],
    "tables": [{"id": "Table 1", "page": 3,
                "markdown": "| Parameter | Value |\n|---|---|\n| k | 0.5 |",
                "grid": [["Parameter", "Value"], ["k", "0.5"]], "source_pages": [3]}],
    "equations": [{"id": "(1)", "page": 2, "text": "E = mc^{2}", "latex": "推断", "bbox": [100, 200, 400, 220]}],
    "figures": [{"id": "Figure 1", "page": 4, "caption": "（示例题注）", "bbox": [80, 300, 500, 560]}],
    "references": [{"id": "[1]", "text": "Author A, et al. (2020) ..."}],
    "page_furniture": [{"page": 1, "kind": "header", "text": "Journal Name"}]
  },
  "sources": {"document.tables[0]": {"page": 3, "block": "左栏第2段", "bbox": [120, 300, 280, 340], "basis": "text_layer"}},
  "uncertainty": ["示例：第 2 页公式下标经 OCR 识别，置信度较低"],
  "change_log": ["v1: 完成版面与正文提取", "v2: 诊断通过，补表格 grid 与公式定位"],
  "artifacts": ["work/page_1.png", "work/table_1_crop.png"],
  "limits": "示意示例，不含真实数据"
}
```

以上均为示意数据，正式评测由平台提供固定案例与白板。


## scripts/layout_check.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
layout_check.py -- 科研 PDF 解析产物的确定性版面诊断工具（零第三方依赖）。

本工具不解析 PDF，只做「诊断」：对坐标级解析候选（pdf_parse.py 的输出，
或任何符合同构 schema 的解析产物 JSON）逐项核查版面与结构风险，给出带
页码/bbox 锚点的 error/warning 报告，供 Agent 决定修正参数重跑或如实标注：

  1. 空文字层      —— 判定扫描件/无文字层，应改走 OCR 管线（error）
  2. 乱码          —— U+FFFD 或典型编码错乱残留（error，逐条锚点）
  3. 锚点完整性    —— 每个块必须带 page + 4 元 bbox，否则不可指回（error）
  4. 阅读顺序      —— 双栏页面同栏内 y 逆序 = 疑似串栏/错行（warning）
  5. 页眉页脚泄漏  —— 跨页同 y 带重复文本却标为正文（warning）
  6. 章节编号断号  —— outline 出现 1.2 而无 1.1（warning）
  7. 题注孤儿      —— Table/Figure N 题注找不到对应表格/图（warning）
  8. 相邻重复块    —— 同页相邻块文本完全相同（疑似拼接错误，warning）

输入 JSON 约定（UTF-8，兼容 scripts/pdf_parse.py 的输出）：

  parse.json:
    { "meta":  {"pages": 12, "engine": "...", "page_width": 612, "page_height": 792},
      "blocks": [ {"text": "...", "page": 0, "bbox": [x0,y0,x1,y1],
                   "size": 10.0, "flags": [], "kind": "body", "math_heavy": false} ],
      "structure": { "outline": [...], "captions": [...], "tables": [...],
                     "figures": [...], "page_furniture": [...] } }

外部工具探测：本工具不依赖 pdftotext/tesseract，但报告 environment 字段
如实标注两者可用性（shutil.which 探测，缺失不报错、不崩溃）。

用法：
  python layout_check.py check --parse raw.json [--out report.json]
  python layout_check.py --self-test

退出码：0=通过（含仅警告），1=存在 error 级问题，2=用法/输入错误，3=自检失败。
"""
import argparse
import json
import re
import shutil
import sys

for _stream in (sys.stdout, sys.stderr):
    try:
        _stream.reconfigure(encoding="utf-8")
    except Exception:  # noqa: BLE001
        pass

_MOJIBAKE_RE = re.compile(r"�|Ã[\x80-\xbf]|â€[œœ\x80-\xbf]|ð[\x80-\xbf]")
_CAPTION_RE = re.compile(r"^\s*(Figure|Table|Scheme|Fig\.?)\s*(\d+)", re.IGNORECASE)
_HEAD_NUM_RE = re.compile(r"^\s*(\d{1,2}(?:\.\d{1,2}){0,4})\.?\s")
_TERMINAL_PUNCT = "。．.!！?？;；:：\"\u201d\u2019)]}%"


def load_json_file(path):
    with open(path, "r", encoding="utf-8-sig") as f:
        return json.load(f)


def probe_tools():
    return {
        "pdftotext": shutil.which("pdftotext") or None,
        "tesseract": shutil.which("tesseract") or None,
    }


def _blocks(doc):
    bs = doc.get("blocks") if isinstance(doc, dict) else None
    return bs if isinstance(bs, list) else []


def _bbox(block):
    bb = block.get("bbox")
    if isinstance(bb, list) and len(bb) == 4 and all(
            isinstance(v, (int, float)) for v in bb):
        return [float(v) for v in bb]
    return None


def _anchor(block):
    return {"page": block.get("page"), "bbox": block.get("bbox"),
            "text": (block.get("text") or "")[:60]}


def check_empty_text_layer(doc, errors):
    blocks = [b for b in _blocks(doc) if (b.get("text") or "").strip()]
    meta = doc.get("meta") or {}
    pages = meta.get("pages")
    if not blocks:
        errors.append({
            "code": "EMPTY_TEXT_LAYER",
            "message": "解析产物无任何非空文本块：判定为无文字层/扫描件，应改走 OCR 管线，不得猜测补齐。",
            "anchor": None,
        })
        return 0
    if isinstance(pages, int) and pages > 0:
        chars = sum(len(b.get("text") or "") for b in blocks)
        if chars / pages < 20:
            errors.append({
                "code": "NEAR_EMPTY_TEXT_LAYER",
                "message": "平均每页提取字符数 %.1f < 20：疑似扫描件或文字层残缺，应核验并考虑 OCR。" % (chars / pages),
                "anchor": None,
            })
    return len(blocks)


def check_mojibake(doc, errors):
    for b in _blocks(doc):
        t = b.get("text") or ""
        if _MOJIBAKE_RE.search(t):
            errors.append({
                "code": "MOJIBAKE",
                "message": "文本含乱码/替换字符，须用渲染图或 OCR 复核，存疑处标 [unreadable]，不得猜字。",
                "anchor": _anchor(b),
            })


def check_anchor_integrity(doc, errors):
    for i, b in enumerate(_blocks(doc)):
        if not isinstance(b.get("page"), int) or _bbox(b) is None:
            errors.append({
                "code": "MISSING_ANCHOR",
                "message": "块 #%d 缺少合法 page 或 4 元 bbox，无法指回原文。" % i,
                "anchor": _anchor(b),
            })


def _page_columns(blocks, page_w):
    """Detect one/two columns from mid-x distribution of non-spanning blocks."""
    cand = [b for b in blocks
            if _bbox(b) and (b["bbox"][2] - b["bbox"][0]) < 0.72 * page_w
            and (b["bbox"][2] - b["bbox"][0]) > 0.04 * page_w]
    if len(cand) < 4:
        return None
    xs = sorted(0.5 * (b["bbox"][0] + b["bbox"][2]) for b in cand)
    gaps = [(xs[i + 1] - xs[i], i) for i in range(len(xs) - 1)]
    gaps.sort(reverse=True)
    best_gap, bi = gaps[0]
    if best_gap < max(8.0, 0.03 * page_w):
        return None
    return 0.5 * (xs[bi] + xs[bi + 1])


def check_reading_order(doc, warnings):
    meta = doc.get("meta") or {}
    page_w = float(meta.get("page_width") or 0) or 612.0
    by_page = {}
    for b in _blocks(doc):
        if isinstance(b.get("page"), int) and _bbox(b):
            by_page.setdefault(b["page"], []).append(b)
    for page, pbs in sorted(by_page.items()):
        gutter = _page_columns(pbs, page_w)
        if gutter is None:
            continue  # 单栏页不做栏序诊断
        last_y = {}
        for b in pbs:  # 按产物给定的输出顺序
            x0, y0, x1, y1 = _bbox(b)
            if (x1 - x0) > 0.85 * page_w:
                continue  # 通栏块
            col = 0 if 0.5 * (x0 + x1) < gutter else 1
            prev = last_y.get(col)
            if prev is not None and y0 < prev - 2.0:
                warnings.append({
                    "code": "ORDER_SUSPECT",
                    "message": "第 %d 页栏 %d 内出现 y 逆序（%.1f < %.1f），疑似串栏/错行，须对照渲染图修正阅读顺序。" % (
                        page + 1, col + 1, y0, prev),
                    "anchor": _anchor(b),
                })
            last_y[col] = max(prev if prev is not None else y0, y0)


def check_furniture_leak(doc, warnings):
    meta = doc.get("meta") or {}
    page_h = float(meta.get("page_height") or 0) or 792.0
    seen = {}
    for b in _blocks(doc):
        if b.get("kind") != "body" or not _bbox(b) or not isinstance(b.get("page"), int):
            continue
        t = re.sub(r"\d+", "#", (b.get("text") or "").strip().lower())
        if len(t) < 4:
            continue
        band = round(b["bbox"][1] / 30)
        seen.setdefault((band, t), []).append(b)
    for (band, t), bs in seen.items():
        pages = set(b["page"] for b in bs)
        if len(pages) < 2:
            continue
        y0 = bs[0]["bbox"][1]
        if y0 < 0.08 * page_h or y0 > 0.90 * page_h:
            warnings.append({
                "code": "FURNITURE_LEAK",
                "message": "文本 %r 在 %d 个页面的同一页眉/页脚 y 带重复却标为正文，疑似页眉页脚混入正文。" % (
                    t[:40], len(pages)),
                "anchor": _anchor(bs[0]),
            })


def check_heading_gaps(doc, warnings):
    outline = ((doc.get("structure") or {}).get("outline")) or []
    seen = set()
    for h in outline:
        title = h.get("title") or h.get("text") or ""
        m = _HEAD_NUM_RE.match(title.strip())
        if not m:
            continue
        num = m.group(1)
        parts = num.split(".")
        for i in range(1, len(parts) + 1):
            prefix = ".".join(parts[:i])
            if i == len(parts):
                continue
            seen.add(prefix)
        if len(parts) >= 2 and int(parts[-1]) > 1:
            prev = ".".join(parts[:-1] + [str(int(parts[-1]) - 1)])
            if prev not in seen and prev != num:
                warnings.append({
                    "code": "HEADING_GAP",
                    "message": "章节编号 %s 之前未见 %s，疑似标题漏识别或编号断号。" % (num, prev),
                    "anchor": {"page": h.get("page"), "text": title[:60]},
                })
        seen.add(num)


def check_caption_orphans(doc, warnings):
    structure = doc.get("structure") or {}
    captions = structure.get("captions") or []
    tables = structure.get("tables") or []
    figures = structure.get("figures") or []
    haystack = json.dumps({"tables": tables, "figures": figures},
                          ensure_ascii=False)
    for c in captions:
        t = c.get("text") or ""
        m = _CAPTION_RE.match(t.strip())
        if not m:
            continue
        label = "%s %s" % (m.group(1).rstrip(".").capitalize(), m.group(2))
        if label.lower().replace("fig", "figure") not in haystack.lower():
            warnings.append({
                "code": "CAPTION_ORPHAN",
                "message": "题注 %r 未找到对应的表格/图结构条目，须确认是否漏建或跨页。" % label,
                "anchor": {"page": c.get("page"), "text": t[:60]},
            })


def check_duplicate_blocks(doc, warnings):
    prev = None
    for b in _blocks(doc):
        t = re.sub(r"\s+", " ", (b.get("text") or "").strip().lower())
        if prev is not None and t and t == prev and isinstance(b.get("page"), int):
            warnings.append({
                "code": "DUP_BLOCK",
                "message": "相邻块文本完全重复（%r），疑似跨页/拼接错误，须对照渲染图。" % t[:40],
                "anchor": _anchor(b),
            })
        prev = t or prev


def diagnose(doc):
    errors, warnings = [], []
    n_blocks = check_empty_text_layer(doc, errors)
    if n_blocks:
        check_mojibake(doc, errors)
        check_anchor_integrity(doc, errors)
        check_reading_order(doc, warnings)
        check_furniture_leak(doc, warnings)
        check_heading_gaps(doc, warnings)
        check_caption_orphans(doc, warnings)
        check_duplicate_blocks(doc, warnings)
    summary = {
        "blocks": len(_blocks(doc)),
        "error_count": len(errors),
        "warning_count": len(warnings),
        "codes": sorted(set(e["code"] for e in errors) | set(w["code"] for w in warnings)),
    }
    return errors, warnings, summary


def build_report(doc):
    errors, warnings, summary = diagnose(doc)
    return {
        "tool": "layout_check",
        "ok": len(errors) == 0,
        "summary": summary,
        "errors": errors,
        "warnings": warnings,
        "environment": probe_tools(),
        "note": "确定性启发式诊断：error 必处置（修正/OCR/如实标注），warning 逐条对照渲染图人工确认。",
    }


def _mkdir_local(name):
    """Create a scratch dir in the current working directory (fallback)."""
    import os
    path = os.path.join(os.getcwd(), name)
    os.makedirs(path, exist_ok=True)
    return path


def _mk_block(text, page, x0, y0, x1, y1, kind="body"):
    return {"text": text, "page": page, "bbox": [x0, y0, x1, y1],
            "size": 10.0, "flags": [], "kind": kind, "math_heavy": False}


def self_test():
    ok_all = True

    def expect(name, doc, want_errors=None, want_warnings=None):
        nonlocal ok_all
        errors, warnings, _ = diagnose(doc)
        codes_e = set(e["code"] for e in errors)
        codes_w = set(w["code"] for w in warnings)
        for c in (want_errors or []):
            if c not in codes_e:
                print("SELF-TEST FAIL [%s]: expected error %s, got %s" % (name, c, codes_e))
                ok_all = False
        for c in (want_warnings or []):
            if c not in codes_w:
                print("SELF-TEST FAIL [%s]: expected warning %s, got %s" % (name, c, codes_w))
                ok_all = False
        if not want_errors and errors:
            print("SELF-TEST FAIL [%s]: unexpected errors %s" % (name, codes_e))
            ok_all = False

    # 1) 正常单栏文档：无任何 error
    good = {
        "meta": {"pages": 2, "engine": "selftest", "page_width": 612, "page_height": 792},
        "blocks": [
            _mk_block("1 Introduction", 0, 72, 100, 300, 114, "heading"),
            _mk_block("We study the effect of temperature on yield.", 0, 72, 130, 540, 144),
            _mk_block("Results are reported in Table 1 below.", 0, 72, 160, 500, 174),
            _mk_block("Table 1: Reaction yields at three temperatures.", 0, 72, 200, 540, 214, "caption"),
            _mk_block("2 Methods", 1, 72, 100, 300, 114, "heading"),
            _mk_block("Samples were prepared in 5 mM NaCl buffer.", 1, 72, 130, 540, 144),
        ],
        "structure": {
            "outline": [{"level": 1, "title": "1 Introduction", "page": 0},
                        {"level": 1, "title": "2 Methods", "page": 1}],
            "captions": [{"text": "Table 1: Reaction yields at three temperatures.", "page": 0}],
            "tables": [{"id": "Table 1", "page": 0, "cells": [["t", "y"], ["25", "0.9"]]}],
            "figures": [],
        },
    }
    expect("normal", good)

    # 2) 双栏串栏：栏内 y 逆序
    mixed = {
        "meta": {"pages": 1, "engine": "selftest", "page_width": 612, "page_height": 792},
        "blocks": [
            _mk_block("left column paragraph one", 0, 50, 100, 280, 114),
            _mk_block("left column paragraph two", 0, 50, 200, 280, 214),
            _mk_block("right column paragraph one", 0, 330, 100, 560, 114),
            _mk_block("left column paragraph three", 0, 50, 300, 280, 314),
            _mk_block("right column paragraph two", 0, 330, 200, 560, 214),
            _mk_block("right column back to top", 0, 330, 105, 560, 119),
        ],
        "structure": {},
    }
    expect("column-mix", mixed, want_warnings=["ORDER_SUSPECT"])

    # 3) 空文字层：必须报 EMPTY_TEXT_LAYER
    empty = {"meta": {"pages": 3, "engine": "selftest"}, "blocks": [], "structure": {}}
    expect("empty-layer", empty, want_errors=["EMPTY_TEXT_LAYER"])

    # 4) 乱码 + 缺锚点
    bad = {
        "meta": {"pages": 1, "engine": "selftest", "page_width": 612, "page_height": 792},
        "blocks": [
            _mk_block("RÃ©sumÃ© of the rÃ©sults", 0, 72, 100, 540, 114),
            {"text": "block without bbox", "page": 0, "kind": "body"},
        ],
        "structure": {},
    }
    expect("mojibake+anchor", bad, want_errors=["MOJIBAKE", "MISSING_ANCHOR"])

    # 5) 章节断号 + 题注孤儿
    gap = {
        "meta": {"pages": 1, "engine": "selftest", "page_width": 612, "page_height": 792},
        "blocks": [
            _mk_block("1 Intro", 0, 72, 100, 300, 114, "heading"),
            _mk_block("body text here", 0, 72, 130, 540, 144),
            _mk_block("Figure 3: Schematic of the reactor.", 0, 72, 400, 540, 414, "caption"),
        ],
        "structure": {
            "outline": [{"level": 1, "title": "1 Intro", "page": 0},
                        {"level": 2, "title": "1.2 Setup", "page": 0}],
            "captions": [{"text": "Figure 3: Schematic of the reactor.", "page": 0}],
            "tables": [], "figures": [],
        },
    }
    expect("heading-gap+caption-orphan", gap,
           want_warnings=["HEADING_GAP", "CAPTION_ORPHAN"])

    # 6) CLI 级冒烟：临时文件跑 check，退出码必须为 1（有 error）。
    #    沙箱/只读环境下系统临时目录可能不可写：逐级降级，绝不崩溃。
    import os
    import tempfile
    tmpdir = None
    for maker in (
            lambda: tempfile.mkdtemp(prefix="layout_check_selftest_"),
            lambda: _mkdir_local(".layout_check_selftest_tmp")):
        try:
            tmpdir = maker()
            break
        except OSError:
            continue
    cli_done = False
    while tmpdir is not None and not cli_done:
        try:
            src = os.path.join(tmpdir, "parse.json")
            out = os.path.join(tmpdir, "report.json")
            with open(src, "w", encoding="utf-8") as f:
                json.dump(empty, f, ensure_ascii=False)
            rc = main(["check", "--parse", src, "--out", out])
            if rc != 1:
                print("SELF-TEST FAIL [cli]: expected exit 1 on empty layer, got %s" % rc)
                ok_all = False
            if not os.path.exists(out):
                print("SELF-TEST FAIL [cli]: report not written")
                ok_all = False
            else:
                rep = load_json_file(out)
                if rep.get("ok") is not False or "environment" not in rep:
                    print("SELF-TEST FAIL [cli]: report malformed")
                    ok_all = False
            cli_done = True
        except OSError:
            shutil.rmtree(tmpdir, ignore_errors=True)
            tmpdir = None
            try:
                tmpdir = _mkdir_local(".layout_check_selftest_tmp")
            except OSError:
                tmpdir = None
        finally:
            if cli_done:
                shutil.rmtree(tmpdir, ignore_errors=True)
    if not cli_done:
        print("SELF-TEST NOTE: no writable temp dir; CLI smoke skipped "
              "(function-level checks already passed)")

    print("SELF-TEST %s" % ("PASS" if ok_all else "FAIL"))
    return 0 if ok_all else 3


def main(argv=None):
    ap = argparse.ArgumentParser(description="科研 PDF 解析产物确定性版面诊断工具")
    ap.add_argument("command", nargs="?", default="check", choices=["check"])
    ap.add_argument("--parse", default=None, help="解析候选 JSON（pdf_parse.py 输出或同构 schema）")
    ap.add_argument("--out", default=None, help="报告输出路径（缺省打印到 stdout）")
    ap.add_argument("--self-test", action="store_true", help="运行内置自检")
    args = ap.parse_args(argv)

    if args.self_test:
        return self_test()
    if not args.parse:
        print("usage: layout_check.py check --parse raw.json [--out report.json]", file=sys.stderr)
        return 2
    try:
        doc = load_json_file(args.parse)
    except Exception as e:  # noqa: BLE001
        print(json.dumps({"error": "cannot read parse json: %s" % e},
                         ensure_ascii=False), file=sys.stderr)
        return 2
    report = build_report(doc)
    txt = json.dumps(report, ensure_ascii=False, indent=2)
    if args.out:
        with open(args.out, "w", encoding="utf-8") as f:
            f.write(txt)
        print("wrote %s" % args.out, file=sys.stderr)
    else:
        sys.stdout.write(txt + "\n")
    return 0 if report["ok"] else 1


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
