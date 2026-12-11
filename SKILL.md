---
name: evidence-linked-academic-slides
description: 将真实论文、研究材料、PPT 模板或起始演示稿组织为可编辑、证据可追溯的学术 PPT；适用于页序规划、模板槽位填充、局部修改、图表引用、内嵌讲稿/备注、逐页证据映射、真实 PDF/PNG 渲染和版本复核。不用于论文/综述写作、纯文献检索、无科研材料的视觉海报或凭空生成科研图表。
---

# 证据可追溯的学术演示稿

## 必须遵守

1. 先完整读取实际 `case.json`、`task.md`、资源清单和输入文件；页数、受众、语言、时长、编辑范围及 `output_contract` 以当前任务为准。不得从文件名或领域标签猜内容。
2. 只根据实际材料陈述科学事实。保留数字的符号、精度、区间、单位和限定语；材料缺失、无法判断和运行失败分别记录。不得编造论文内容、软件状态、正式案例结果、对照或分数。
3. 使用真实模板的母版/布局和真实起始稿；不得重建为空白模板，不得擅自改主题、母版、页脚或未授权页面。论文图优先引用原图裁切，不生成替代数据图。
4. 最终 PPTX 必须可编辑，备注须嵌入最终文件；每页保留证据定位。PDF 和逐页 PNG 必须由最终保存的 PPTX 实际渲染，不能用示意图或旧版截图替代。
5. 先保存诚实的 `partial` 结果和首个可打开版本，再迭代。最终 `result.json` 保留原始 `case_id` 和 `output_contract` 的所有字段、路径和类型；任何未满足的强制要求都使状态保持 `partial` 或 `failed`。

完整字段、命令和异常处理见 [references/method.md](references/method.md)。合成接口示例见 `assets/`；示例不是正式案例答案。

## 执行流程

设 `$SKILL_DIR` 为包含本文件的目录。正式评测使用 `/input`、`/app/work` 和 `/app/output`。

### 1. 建立契约和部分结果

枚举真实输入，识别论文、模板、起始稿及数据表，记录实际工具可用性。保留不可变基线和哈希。立即执行：

```bash
mkdir -p /app/work/versions /app/output/previews
python3 "$SKILL_DIR/scripts/finalize.py" init --case /input/case.json --out /app/output/result.json
```

`init` 只生成保守骨架；嵌套或专用契约必须按实际结构修正。缺失的强制输入不阻塞其他可用工作，但必须写入 `uncertainty`。

### 2. 建立来源索引

对每个 PDF 使用稳定 `source_id`，提取 1 起始页码、文本块和 PDF point 坐标：

```bash
python3 "$SKILL_DIR/scripts/source_index.py" index --pdf SRC1=/input/actual-paper.pdf --out /app/work/source_index.json
```

低文本页按需 OCR 并标记 `extraction: ocr`，关键数值和符号须对照页面渲染。用 `source_index.py clip` 从实际页裁切图表；保留坐标轴、图例、单位、比例尺和面板标签。不要依据位图印象取数。

### 3. 规划主线和逐页证据

建立 `slide_plan.json`，严格满足实际页数。每页指定 `role`、一个主要 `title`、有界正文、图表、内嵌 `notes` 和 `evidence`。正文条目用 `evidence_ids` 绑定证据；备注也不得加入无来源的新主张。研究问题、方法、结果和限制按论文实际主线排序，而不是复制摘要或堆满段落。

证据记录给出 `source_id`、源哈希、PDF 页、章节/图表/坐标、逐字 `quote` 和提取方式。结构标签用 `structural`，任务给定文字用 `task_instruction`，解释性推断标为 `presenter_inference` 并列出事实依据。

### 4. 从模板生成或局部编辑

先生成实际模板/原稿的 inspection。新稿使用：

```bash
python3 "$SKILL_DIR/scripts/deck_tool.py" build --template /input/actual-template.pptx --plan /app/work/slide_plan.json --out /app/work/versions/v001.pptx --inspection-out /app/work/v001_inspection.json --evidence-out /app/work/v001_evidence.json
```

已有稿使用 `deck_tool.py edit` 和声明式 `edit_job.json`。优先按持久化 `slide_id` 定位页面，以 `shape_name`/`placeholder_idx` 定位槽位，使用原稿及目标文本哈希作为前置条件。跨 run 富文本替换会安全失败；不得为省事压平格式。结构修改、删除和重排必须显式记录。

首个可用版本立即复制为 `/app/output/presentation.pptx`，但保持 `partial`。槽位不足时更换真实布局、压缩或按允许页数拆页，不以小字、越界或改母版规避。

### 5. 重绑最终证据并保留版本差异

每次修改生成新版本和变更原因。最终保存后重新绑定页序、slide ID、文本、备注和资产哈希：

```bash
python3 "$SKILL_DIR/scripts/deck_tool.py" bind --deck /app/output/presentation.pptx --plan /app/work/final_evidence_plan.json --out /app/output/evidence_map.json
python3 "$SKILL_DIR/scripts/deck_tool.py" diff --before /input/actual-start.pptx --after /app/output/presentation.pptx --out /app/output/slide_diff.json
```

生成任务没有起始稿时，对相邻版本做 diff。未授权页面和受保护模板部件若变化，必须调查或回退。`speaker_notes.md` 从最终 PPTX 备注导出。

### 6. 真实渲染和视觉复核

```bash
python3 "$SKILL_DIR/scripts/render_audit.py" --deck /app/output/presentation.pptx --output-dir /app/output --expected-slides ACTUAL_REQUIRED_COUNT --report-out /app/output/render_report.json
```

检查实际生成的 PDF、逐页 PNG 和 `contact_sheet.png`，放大复核密集页、图表页和所有警告页。修复科学/证据错误，再修复契约、裁切、字体、重叠和可读性问题。每次改稿后重跑绑定、diff 和渲染；时间不足时回退最近通过版本，不交付旧预览对应的新 PPTX。

### 7. 契约终检

按实际契约命名产物；无另行规定时遵循 `references/method.md` 的推荐清单。写出 `change_records.json`、实际来源、运行状态和不确定性，再运行：

```bash
python3 "$SKILL_DIR/scripts/finalize.py" check --case /input/case.json --result /app/output/result.json --deck /app/output/presentation.pptx --evidence /app/output/evidence_map.json --source-index /app/work/source_index.json --render-report /app/output/render_report.json --output-dir /app/output --report-out /app/output/contract_report.json
```

终检失败时修复具体问题或降为诚实状态。自动技术检查不能认证科学质量；最终还需逐页对照引文与源区域，确认图注、数字、因果强度和限制未改写成更强结论。

## 依赖与失败恢复

依赖、版本、安装方式和最小合成调用见 `references/method.md` 与 `requirements.txt`。优先使用预装兼容工具；缺少 Python 包时才按 requirements 安装，缺少 LibreOffice 时不得声称已真实导出。

- 缺论文/图/模板：保留可用部分，标记 `material_missing`，不生成替代事实。
- 扫描页或符号不明：OCR 后目视复核；仍不明则省略该主张并标 `indeterminate`。
- 位图无原始数据：引用原图，不估算曲线数值。
- 模板槽位不足/字体缺失/页数冲突：记录具体约束，采用授权布局或兼容回退；未解决则 `partial`。
- 渲染失败：保留 PPTX 和证据，使用干净 renderer profile 重试一次；仍失败则明确缺少真实预览。
- 修改回归或前置哈希不符：停止该事务并回退，不在错误目标上继续修改。
- 预算不足：完成最佳可用版本的契约记录和状态，不开始无法复核的新美化。
