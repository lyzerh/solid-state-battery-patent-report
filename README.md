# Solid-State Battery Patent Report

**Live Interactive Report (GitHub Pages):** https://lyzerh.github.io/solid-state-battery-patent-report/

An editorial-monograph, zero-dependency, single-file interactive patent intelligence report on solid-state batteries, with 100% English / Simplified Chinese (`EN` / `中文`) bilingual switching.

---

## English Overview

### What This Report Contains
This static web monograph strictly separates external published macro benchmarks from curated, publication-verified patent cases—avoiding fabricated time series, unverified industry share estimates, or unsupported legal conclusions:

- **01 · Global Benchmark (`Overview`)**: Published WIPO *Technology Trends 2025* Technical Annex endpoints (`2010 = 290` → `2023 = 2,033` patent family publications; 13-year derived CAGR and endpoint multiple) and 2000–2023 Top 5 inventor-origin distribution (EconSight / IFI Claims; data cutoff October 2024).
- **02 · Cases & Data Scope**: Strict scope disclosure contrasting external WIPO aggregates against the two curated sulfide solid-electrolyte cases (`US9172113B2`, Toyota Motor Corp., priority 2011; `EP3171444A1`, Mitsui Mining & Smelting, priority 2014).
- **03 · Technology & Layer Structure**: Text-grounded material/process evidence matrix and an interactive conceptual battery cross-section schematic mapped exclusively to `EP3171444A1` Claims 5–6 (supports hover, click/tap lock, and keyboard navigation).
- **04 · Applicant Samples**: Side-by-side display of printed original applicants and provider-reported current assignees without undocumented corporate normalization.
- **05 · Patent Case Explorer**: Instant multi-facet filtering across titles, classifications, material tags, technical problems, and full bilingual claim text.
- **06 · Claim Architecture & Scientific Models**:
  - Interactive layered claim dependency DAGs with upstream protection-chain tracing (`6` claims for `EP3171444A1`; `11` claims for `US9172113B2`).
  - `EP3171444A1`: Progressive Claims 1→2→3 constraint stepper, live stoichiometry crosshair probe (`Li₇₋ₓ₋₂ᵧPS₆₋ₓ₋ᵧClₓ`, mouse & touch supported), strictly separated Table 1 dry-air conductivity retention comparison, and Claim 4 inert / `H₂S` calcination window switcher.
  - `US9172113B2`: Magnetic open/closed `LiX` molar boundary scrubber (`14% / 25% / 30%`, mouse & touch supported), conceptual CuKα XRD peak-intensity ratio gauge (`I(20.2°)/I(21.0°) ≥ 1`), and published Examples 1–5 table.
  - Bilingual technical feature ↔ English/Chinese claim text cross-highlighting across all 17 claims.
  - **Table 6.2 Dual-Case Claim Strategy Matrix**: Side-by-side structural comparison of `US9172113B2` vs. `EP3171444A1`.
- **07 · Data, Methods & Audit Appendix**: Exploratory search transparency, 7 USPTO CPC `H01M (2026.08)` candidate codes, 5 `EP3171444A1` description references, coverage audit table, and full 10-source bibliography.

### Enterprise Delivery Features
- **Zero External Dependencies**: Entire application, SVG visualizations, and verified JSON dataset are self-contained inside [`index.html`](./index.html).
- **One-Click Print / PDF Export**: Built-in `@media print` monograph stylesheet expands all 7 chapters and folded audit appendices automatically.
- **One-Click JSON Export**: Download the embedded verified structured dataset (`solidstate-patent-intelligence-dataset.json`) directly from the masthead or Chapter 07.
- **Online Source Fallback**: Companion Google Patents links and archive path notes are provided wherever local repository PDFs are referenced.

### Data & Legal Scope Notice
- Official patent registers (USPTO / EPO) were not verified in real time; provider status labels (`Active`, `Granted`) are recorded as snapshots only.
- Technical categories, interactive models, and Simplified Chinese claim translations are AI-assisted reading aids and do **not** constitute legal claim construction, patent validity, or Freedom to Operate (FTO) opinions.

---

## 中文说明（Chinese Translation）

**在线交互式报告（GitHub Pages）：** https://lyzerh.github.io/solid-state-battery-patent-report/

这是一份单文件、零外部依赖的「固态电池专利情报研究」专著式交互分析报告，支持 100% 纯英文 / 简体中文（`EN` / `中文`）双语一键切换。

### 报告核心内容
本静态研究页面严格区分「外部公开宏观基准统计」与「逐页核对的代表性专利案例」，不虚构缺失年份曲线、不从少量案例推算全行业份额，也不输出缺乏依据的法律结论：

- **01 · 布局概览**：呈现 WIPO《Technology Trends 2025》陆路交通技术附录公开端点（`2010 年 290 件` → `2023 年 2,033 件` 专利族公开量，及派生 13 年复合增长率与倍数）以及 2000–2023 年发明人来源地前五分布（底层提供方 EconSight / IFI Claims，数据截点 2024 年 10 月）。
- **02 · 案例与口径**：明确界定 WIPO 宏观统计与两件定点核验硫化物电解质案例（丰田汽车 `US9172113B2`，2011 年优先权；三井金属矿业 `EP3171444A1`，2014 年优先权）的数据边界与同族核验局限。
- **03 · 技术路线**：展示绑定权利要求及实施例文本出处的材料/工艺标注矩阵，并提供严格对应 `EP3171444A1` 权利要求 5–6 的电池层级概念交互示意图（支持鼠标悬停、触屏点击锁定与键盘操作）。
- **04 · 申请人样本**：并列保留公开文本原始申请人与提供方当前权利人字段，不做未经核实的机构名称合并。
- **05 · 专利检索**：支持按中英文关键词、申请人、优先权年份、司法辖区、首页 IPC/CPC、材料体系与技术问题实时筛选已整理案例。
- **06 · 权利要求分析**：
  - 分层权利要求依赖关系图（DAG），支持上游保护链自动高亮溯源（`EP3171444A1` 共 6 项；`US9172113B2` 共 11 项）。
  - `EP3171444A1`：权利要求 1→2→3 约束步进演示、实时化学计量十字探针（`Li₇₋ₓ₋₂ᵧPS₆₋ₓ₋ᵧClₓ`，兼容桌面与平板触屏）、与数学平面严格分栏的表 1 干燥空气 6h 电导率保持率对比、以及权利要求 4 惰性/`H₂S` 煅烧温区切换器。
  - `US9172113B2`：`LiX` 摩尔组成开闭边界磁吸游标（`14% / 25% / 30%`，兼容触屏拖动）、概念性 CuKα XRD 峰强比滑块（`I(20.2°)/I(21.0°) ≥ 1`）以及公开实施例 1–5 汇总表。
  - 全 17 项权利要求的中英技术特征与原文词句双向同步高亮。
  - **表 6.2 双专利权利要求策略横向对标**：按 5 个核心维度并列对照 `US9172113B2` 与 `EP3171444A1`，并支持点击表头公开号一键切换视图。
- **07 · 方法与来源**：透明披露探索性检索状态与未执行环节，收纳 7 项 USPTO CPC `H01M (2026.08)` 候选分类号、5 条 `EP3171444A1` 说明书参考文献、数据覆盖审计总表及 10 项完整原始来源目录。

### 交付与使用特性
- **单文件零依赖**：全部交互逻辑、SVG 科学图表与已核验结构化数据均完整内嵌于 [`index.html`](./index.html)，离线双击即可打开。
- **一键打印 / 导出 PDF**：内置专著打印样式表（`@media print`），打印或另存 PDF 时自动展开全部 7 个章节与折叠附录。
- **一键导出 JSON**：可通过顶部报头或第 07 章工具栏直接下载内置已核验数据集（`solidstate-patent-intelligence-dataset.json`）。
- **离线链接降级兜底**：所有本地归档 PDF 引用旁均配有 Google Patents 在线全文入口及相对路径说明浮窗，避免单文件分发时出现断链。

### 数据口径与法律边界声明
- 两件案例的官方法律状态（USPTO / EPO 官方登记簿）尚未逐项核验，页面所列 `Active` / `Granted` 仅作为提供方检索当日快照保留。
- 页面中的技术分类、交互图解与中文分析译文均属于辅助技术阅读材料，**不构成**正式法律保护范围认定、专利有效性判断或自由实施（FTO）结论。

---

## Local Usage / 本地打开

Download or clone this repository and open [`index.html`](./index.html) directly in any modern browser—no build step or web server required.

直接下载或克隆本仓库后，使用任意现代浏览器双击打开 [`index.html`](./index.html) 即可运行，无需构建或启动服务器。
