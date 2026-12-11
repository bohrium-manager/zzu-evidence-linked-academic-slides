# 方法、接口与异常处理

## 1. 适用边界

本 Skill 处理已有科研材料到学术演示稿的重组，以及已有演示稿的受控局部编辑。输入必须是实际提供的论文、研究材料、模板或起始稿；输出必须来自本次运行。它不替代文献综述、科研写作、数据可视化算法或 PowerPoint/LibreOffice 本身，不从错误领域标签补造事实，不生成冒充论文原图的曲线、显微图或示意图。

适用任务通常明确受众、语言、时长、页数、模板和编辑范围。缺少这些约束时，先读实际任务和 `case.json`；仍缺失时才采用保守默认值，并在 `uncertainty` 中记录，不能把默认值说成组织方要求。

## 2. 依赖与来源

- Python 3.10+。
- `python-pptx 1.0.2`：读取/写入 PPTX、占位符和演讲备注。
- `PyMuPDF 1.26.7`：PDF 页级文本、坐标和真实栅格化。
- `Pillow >=10,<13`：图像尺寸、联系表和空白页信号。
- LibreOffice/soffice：实际 PPTX→PDF 渲染；不是可选的“假导出”。
- 实际任务指定的 PDF/OCR/字体工具优先。扫描页需要 OCR 时，将证据标为 `extraction: ocr` 并目视核对数值。

优先使用运行环境已有且兼容的版本。仅在缺失时使用 `python3 -m pip install -r requirements.txt`。这些 Python 包来自 PyPI，LibreOffice 来自运行环境；不要声称未实际调用的软件存在或成功。脚本只使用本地文件，不需要凭据或网络服务。

## 3. 运行目录与尽早保存

正式评测中输入位于 `/input`，工作文件位于 `/app/work`，交付位于 `/app/output`。Skill 安装目录是包含本 `SKILL.md` 的目录，以下记为 `$SKILL_DIR`，不要假设开发机路径。

先完整读取 `/input/case.json`、实际 `task.md` 和能找到的 `environment/resources.yaml`，枚举 `/input` 的真实文件。保留 `case_id` 原值和 `output_contract` 的全部字段、嵌套路径及类型。不要用文件名或领域标签猜论文内容。

```bash
mkdir -p /app/work/versions /app/output/previews
python3 "$SKILL_DIR/scripts/finalize.py" init \
  --case /input/case.json --out /app/output/result.json
```

`init` 是保守的部分结果生成器。若实际契约使用嵌套字段或专门类型，Agent 必须按原契约修正，不能机械接受空骨架。后续每次更新应原子写入；至少保留 `status`、`sources`、`uncertainty`、产物和变更记录。首个可打开版本产生后立即复制到输出目录，但仍标记 `partial`，直至证据和渲染检查完成。

时间预算优先保证真实交付：在总预算约一半前形成完整初稿；最后 90–120 秒不再开始非必要美化，保留最终导出、证据重绑和契约检查。晚到的任何 PPTX 修改都会使旧证据、PDF 和 PNG 失效。

## 4. PDF 页级索引与原图裁切

对每个真实 PDF 指定稳定的 `source_id`：

```bash
python3 "$SKILL_DIR/scripts/source_index.py" index \
  --pdf SRC1=/input/actual-paper.pdf \
  --out /app/work/source_index.json
```

多个 `--pdf` 可重复使用。索引包含源文件 SHA-256、1 起始 PDF 页码、0 起始页索引、文本块及 PDF point 坐标。多栏文本的原生提取顺序可能不等于阅读顺序，需结合页面渲染核对。低文本页会触发 OCR 警告，脚本不会虚构 OCR 内容。

图表优先从原 PDF 页面按坐标裁切，以保留矢量线、独立文字、面板标签和单位：

```bash
python3 "$SKILL_DIR/scripts/source_index.py" clip \
  --pdf /input/actual-paper.pdf --page 7 \
  --bbox 54,180,540,610 --dpi 200 \
  --out /app/work/assets/figure-3.png
```

`bbox` 为 `x0,y0,x1,y1`，单位是 PDF point，不是像素。脚本写出实际裁切范围、源/图像哈希和尺寸 sidecar。检查坐标是否覆盖坐标轴、图例、单位、比例尺、面板标签和必要图注。位图无法可靠取数不等于可以估数；只有实际提供数据或有依据的数字化流程才能重绘，并须记录输入单元格、转换公式和脚本。

## 5. 页序与证据计划

`slide_plan.json` 的顶层含 `slides` 数组。每个页面对象支持：

| 字段 | 含义 |
|---|---|
| `key` | 本次运行的稳定页面键，如 `s03` |
| `role` | 叙事角色，如问题、方法、关键结果、限制 |
| `title` | 页面级主张或明确结构标题 |
| `layout_index` / `layout_name` | 实际模板布局；均省略时选择含标题和正文占位符的最简布局 |
| `bullets` | 字符串或 `{text, level, evidence_ids}` 数组 |
| `body_box` | 无正文占位符时的 `[left,top,width,height]`，单位英寸 |
| `images` | `{path, box, caption, evidence_ids}` 数组；图像按比例放入框内，不拉伸 |
| `notes` | 字符串或段落数组，写入 PPTX 内嵌备注 |
| `evidence` | 本页证据记录数组 |
| `notes_evidence_ids` | 备注所用证据；省略时引用本页全部证据 |
| `uncertainty` | 本页不确定性和缺失信息 |

证据记录至少包含：

```json
{
  "id": "EV-s03-c01",
  "source_id": "SRC1",
  "source_sha256": "实际源文件哈希",
  "pdf_page": 7,
  "locator": {"section": "Results", "figure_or_table": "Figure 3", "bbox": [54, 180, 540, 610]},
  "quote": "从该页复制的逐字证据",
  "extraction": "native-text",
  "support_type": "direct"
}
```

标题、目录等结构性文字可用 `source_id: structural`；任务给定标题可用 `task_instruction`。 presenter 的解释必须标为 `presenter_inference`，其事实依据仍须列出。引文用于定位与校验，不一定显示在页面上。每页科学内容、图注和备注均须能回溯到证据；不要把更广泛因果解释伪装成图注的直接结论。

页序应围绕研究问题→方法→结果→限制组织，但综述、理论或编辑任务可按材料主线调整。每页只承担一个主要叙事功能。固定页数下优先保留任务要求和核心证据，不用隐藏附录、超小字号或溢出文本规避限制。讲稿用于解释页面，不引入无证据的新结果。

## 6. 从实际模板生成

先检查母版、布局、占位符和页面尺寸：

```bash
python3 "$SKILL_DIR/scripts/deck_tool.py" inspect \
  --deck /input/actual-template.pptx --out /app/work/template_inspection.json
python3 "$SKILL_DIR/scripts/deck_tool.py" build \
  --template /input/actual-template.pptx \
  --plan /app/work/slide_plan.json \
  --expected-slides 8 \
  --out /app/work/versions/v001.pptx \
  --inspection-out /app/work/v001_inspection.json \
  --evidence-out /app/work/v001_evidence.json
```

`build` 删除模板中的示例页但保留母版、布局、主题和备注母版，再从真实布局建页。只有新建页面才直接填占位符。若模板槽位不足，依次尝试其他真实布局、压缩内容或在页数允许时拆页；不得擅自改母版或缩至不可读。没有正文占位符时才使用 `body_box` 文本框。

## 7. 对起始稿进行受控编辑

先保存基线检查与真实基线渲染（若需视觉 diff），再编写 `edit_job.json`。支持：

- `base`、`base_sha256`：原稿及防陈旧前置哈希；
- `edits[]`：按 `slide_id` 或 `display_index` 定位页面，按 `shape_name` 或 `placeholder_idx` 定位形状；
- `expected_text_sha256`：防止修改已变化的目标；
- `text`/`paragraphs`：重写明确指定的文本槽；
- `replace[]`：仅在旧文本完整位于同一 run 时替换，保留其他富文本；跨 run 时失败而不是压平格式；
- `notes`：更新指定页备注；
- `add_images[]`：按比例添加实际图片；
- `remove_display_indexes[]`、`add_slides[]`、`reorder_slide_ids[]`：明确的结构修改；
- `reason`：本轮修改原因。

```bash
python3 "$SKILL_DIR/scripts/deck_tool.py" edit \
  --job /app/work/edit_job.json --out /app/work/versions/v002.pptx \
  --inspection-out /app/work/v002_inspection.json \
  --changes-out /app/work/v002_changes.json
```

最终所有页面（包括未编辑页）需有证据计划，再重绑：

```bash
python3 "$SKILL_DIR/scripts/deck_tool.py" bind \
  --deck /app/work/versions/v002.pptx \
  --plan /app/work/final_evidence_plan.json \
  --out /app/output/evidence_map.json
python3 "$SKILL_DIR/scripts/deck_tool.py" diff \
  --before /input/actual-start.pptx --after /app/work/versions/v002.pptx \
  --out /app/output/slide_diff.json
```

未授权页面应保持语义不变；全局母版、主题、页脚变化或未要求的页序变化必须调查。若本工具不能安全完成某种局部操作，使用实际 OOXML/PPTX 工具并补充检查，不能假装操作成功。

## 8. 真实渲染、复核与回退

将当前最佳版本复制为 `/app/output/presentation.pptx`，然后只从这一最终文件导出：

```bash
python3 "$SKILL_DIR/scripts/render_audit.py" \
  --deck /app/output/presentation.pptx \
  --output-dir /app/output --expected-slides 8 \
  --report-out /app/output/render_report.json
```

产物包括 `presentation.pdf`、`previews/slide-001.png` 等逐页 PNG 和 `contact_sheet.png`。必须实际查看联系表，并放大查看 dense、图表多或被警告的页面。重点检查裁切、文字溢出、字体替换/缺字、图片变形、空白页、图例和单位缺失。几何和文本检查只是信号，不能证明科学质量。

修改后生成新版本号及变更原因，再重跑证据绑定、diff 和渲染。若新版本退化且时间不足，回退到最近通过版本；不得让旧预览冒充新稿。输出 `change_records.json`，逐版记录父版本、PPTX/任务哈希、修改页、原因、发现的问题和回退目标。

## 9. 最终契约与状态

最终至少保留实际契约要求的文件。若契约未另命名，建议：`result.json`、`presentation.pptx`、`presentation.pdf`、`speaker_notes.md`、`slide_plan.json`、`evidence_map.json`、`source_index.json`、`slide_diff.json`、`change_records.json`、`render_report.json`、`contract_report.json`、`run_manifest.json`、`contact_sheet.png` 和逐页预览。`speaker_notes.md` 应从最终 PPTX 的备注导出，而非另写一套可能不一致的讲稿。

```bash
python3 "$SKILL_DIR/scripts/finalize.py" check \
  --case /input/case.json --result /app/output/result.json \
  --deck /app/output/presentation.pptx \
  --evidence /app/output/evidence_map.json \
  --source-index /app/work/source_index.json \
  --render-report /app/output/render_report.json \
  --output-dir /app/output --report-out /app/output/contract_report.json
```

`source_index.json` 可同步复制到输出以便独立复核。终检会核对最终 PPTX 哈希、页序/持久化 slide ID、页面和备注文本、证据 ID、源哈希和逐页引文。数值不能逐字匹配时，核实是否为经任务允许且已记录公式/输入的派生值；不得为通过检查擅改数值。

状态定义：

- `complete`：所有强制产物和硬检查通过，只有已记录的非阻塞不确定性。
- `partial`：存在可用产物，但材料缺失、证据不明、渲染失败或其他强制要求未满足。
- `failed`：未形成可用演示稿。

材料缺失（`material_missing`）、无法判断（`indeterminate`）、运行失败（`runtime_failure`）、契约冲突（`contract_conflict`）和模板槽位不足（`template_insufficient`）应分别记录，不混写成“完成”。

## 10. 最小合成示例

`assets/slide_plan.example.json` 和 `assets/edit_job.example.json` 仅展示接口，内容均为合成文本，不是正式案例答案。最小生成调用：

```bash
python3 "$SKILL_DIR/scripts/deck_tool.py" build \
  --template /path/to/real-template.pptx \
  --plan "$SKILL_DIR/assets/slide_plan.example.json" \
  --out /tmp/example.pptx \
  --inspection-out /tmp/example-inspection.json \
  --evidence-out /tmp/example-evidence.json
```

示意输出为包含两页、可编辑标题/正文、内嵌备注和页级证据映射的 PPTX/JSON；只有实际执行后才存在。示例中的论文、数值和路径不得用于正式案例。
