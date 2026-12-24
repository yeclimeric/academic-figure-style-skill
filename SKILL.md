---
name: academic-figure-style-skill
version: "0.1.0"
display_name: 学术论文配图规范
display_name_en: Academic Figure Style
description: 把论文配图做到期刊发表标准。内置 Nature、Elsevier、IEEE 的版面与导出要求，覆盖尺寸、字体字号、配色与无障碍、图型选择、统计标注、多面板布局、示意图、导出格式和图像完整性，共 110 条带编号的可执行条款。需要查配图要求、生图前要规范清单、生图后要审查意见时使用；适用于期刊论文和学位论文的科研配图。只提供规范与审查结论，不生成图片、绘图代码或论文文字；不用于海报、PPT、数据看板等非论文场景。
description_zh: 把论文配图做到期刊发表标准。内置 Nature、Elsevier、IEEE 的版面与导出要求，覆盖尺寸、字体字号、配色与无障碍、图型选择、统计标注、多面板布局、示意图、导出格式和图像完整性，共 110 条带编号的可执行条款。需要查配图要求、生图前要规范清单、生图后要审查意见时使用；适用于期刊论文和学位论文的科研配图。只提供规范与审查结论，不生成图片、绘图代码或论文文字；不用于海报、PPT、数据看板等非论文场景。
description_en: Bring your paper figures up to journal publication standards. This skill bundles the layout and export requirements of Nature, Elsevier and IEEE across size, fonts, color and accessibility, chart choice, statistical annotation, multi-panel layout, schematics, export formats and image integrity, in 110 numbered, actionable clauses. Use it to look up figure requirements, to get a standards checklist before making a figure, or to get a clause-by-clause review after one is made. It covers research figures for journal articles and theses. It provides standards and review conclusions only, and never generates images, plotting code or paper text; it is not for posters, slides or dashboards.
---

# 学术论文配图规范

本 skill 是一份可执行的配图标准：把期刊要求与领域惯例整理成带编号的条款，供生图前引用、生图后核对。本 skill 自身不生成任何图件、绘图代码或论文文字。

## 边界

| 做                | 不做                |
| ---------------- | ----------------- |
| 回答规范问题，给出条款编号与出处 | 生成图片、示意图、图表       |
| 生图前输出《配图规范清单》    | 编写或修改绘图代码、SVG、脚本  |
| 生图后按条款输出《合规审查报告》 | 撰写图注、正文、替代文本等论文内容 |
| 维护、增补规范条款        | 替用户决定科学结论或图型取舍    |

遇到"帮我画一张图"类请求时，说明本 skill 只出规范，输出该图的《配图规范清单》；图件由其他生图能力完成。宿主没有生图能力时如实告知，不越界代画。

## 规范优先级

冲突时从高到低：

1. 目标期刊的作者须知（author guidelines）。
2. 用户的明确要求。
3. 本 skill 的【强制】条款。
4. 本 skill 的【推荐】条款与通用基线。

例外：`09-integrity.md` 中标注"不可覆盖"的条款（图像完整性、数据真实性、受试者隐私）优先于用户要求。任何偏离【强制】条款的决定，都要在清单或报告中显式记录。

## 通用基线

未指定期刊时按下表执行；指定期刊后以 `references/01-journal-specs.md` 的对应栏目替换。

| 项    | 基线值                                                 |
| ---- | --------------------------------------------------- |
| 栏宽   | 单栏 89 mm；1.5 栏 120 mm；双栏 183 mm                     |
| 最大高度 | 170 mm（为图注留位）                                       |
| 字体   | Arial 或 Helvetica（Linux 用 Liberation Sans），全文统一     |
| 字号   | 5–7 pt；分图标号 8 pt 粗体小写                               |
| 配色   | 分类色 Okabe–Ito；发散色蓝–白–红；顺序色 viridis                  |
| 色彩空间 | RGB                                                 |
| 线宽   | 坐标轴 0.5–0.6 pt；数据线 0.75–1.5 pt；最细 0.25 pt           |
| 导出   | 矢量 PDF（嵌入 TrueType）+ 300 dpi PNG 预览；位图内容不低于 300 dpi |
| 命名   | Fig1 / Fig2a / FigS1，与正文图号一致                        |

## 工作流

### 1. 定位任务

| 任务   | 触发                      | 读取范围                         | 输出         |
| ---- | ----------------------- | ---------------------------- | ---------- |
| 规范查询 | 问某项要求是多少、怎么规定           | 问题涉及的条款文件                    | 条款编号、要求、出处 |
| 生图前  | 用户准备做图，要规范、约束、验收标准      | 基线 + 该图类型涉及的条款文件             | 配图规范清单     |
| 生图后  | 给出图件、代码或图注，要审查、把关、看是否合规 | 该图类型涉及的条款文件 + `checklist.md` | 合规审查报告     |

按内容类型决定读取范围，不预先加载全部文件：数据图读 01–05、08、09；多面板加读 06；示意图、流程图、装置图加读 07；神经影像类稿件加读 10。

### 2. 确认输入

先确认目标期刊与版式。两者缺失时，使用通用基线并在输出中注明"未指定期刊，按通用基线"。

### 3. 输出

按下方两种格式之一输出。条款编号必须与 `references/` 一致，便于交叉引用。

## 输出物格式

### 配图规范清单（生图前）

```text
# 配图规范清单

- 目标：期刊 / 单栏或双栏 / 栏宽 × 最大高度
- 图件构成：面板数；各面板类型与要回答的问题
- 适用条款：
  - 版面：DIM-xx …（条款编号 + 一句话要求）
  - 文字：TYP-xx …
  - 色彩：CLR-xx …
  - …（只列与本图相关的类别）
- 参数取值：宽度、高度、字体、字号、色板、线宽、导出格式与 dpi
- 交付前必检：列出必须通过的【强制】条款编号
- 偏离记录：用户要求与条款冲突之处，以及采用的决定
```

参数取值表只给数值和名称，不给绘图代码。

### 合规审查报告（生图后）

```text
# 配图规范审查报告

- 图件：文件名或图件描述
- 目标：期刊 / 版式
- 结论：通过 / 有条件通过 / 不通过

| 条款 | 级别 | 结果 | 证据 | 整改要求 |
|---|---|---|---|---|
| 编号 | 强制/推荐 | 通过/不通过/未核验/不适用 | 在图件中的具体位置与现象 | 需要达到的状态 |

- 未能核验：缺少哪些输入，导致哪些条款无法判定
- 风险提示：审稿人可能质疑之处
```

判定规则：

- 任一【强制】条款不通过 → 不通过。
- 【强制】条款全部通过，存在【推荐】条款不通过 → 有条件通过。
- 无法核验的条款标"未核验"，不得按通过处理。只拿到代码而未见渲染图时，涉及视觉结果的条款一律标"未核验"。
- 整改要求只描述应达到的状态，不提供改写后的代码或图件。

## 条款体系

| 编号前缀 | 文件                                         | 内容                  |
| ---- | ------------------------------------------ | ------------------- |
| DIM  | `references/01-journal-specs.md`           | 期刊版面规格速查、尺寸、轴标签     |
| TYP  | `references/02-typography.md`              | 字体、字号、嵌入、可读性        |
| CLR  | `references/03-color.md`                   | 配色、色图、无障碍、默认色板      |
| CHT  | `references/04-data-figures.md`            | 图型选择、坐标轴、图例、数据完整    |
| STA  | `references/05-statistics.md`              | 误差线、样本量、显著性标注       |
| LAY  | `references/06-multipanel-layout.md`       | 多面板组织、标号、对齐、叙事顺序    |
| SCH  | `references/07-schematics.md`              | 示意图、流程图、装置图、架构图     |
| EXP  | `references/08-export.md`                  | 格式、分辨率、命名、导出后核对     |
| INT  | `references/09-integrity.md`               | 图像完整性、AI 图像政策、隐私、版权 |
| NEU  | `references/10-neuroimaging-supplement.md` | 神经影像领域补充（可选）        |
| —    | `references/checklist.md`                  | 生成前输入清单、生成后逐条审查表    |

## 核心原则

1. 一图一结论。每张图有唯一的核心结论，每个面板为结论提供不可替代的证据。
2. 按成品尺寸作图。按最终印刷宽度建立画布，事后不缩放。
3. 期刊要求优先。作者须知高于任何通用默认值。
4. 矢量优先。线条、文字、图形保持可编辑的矢量形式。
5. 克制用色。2–4 个主色加 1 个强调色，颜色表达含义而不做装饰。
6. 文字可读。成品尺寸下最小字号不低于 5 pt，同类元素全文一致。
7. 不只靠颜色。关键区分同时使用形状、线型或直接标注。
8. 数据真实可追溯。不挑选、不丢弃、不补造数据；统计量定义完整。
9. 可复现。保留绘图源文件，换期刊时改参数重新导出，而不是缩放成品。
10. 图像合规。不篡改图像，遵守期刊对 AI 生成图像的政策。

## 维护规范

新增条款时，在对应文件末尾续编号，保持"编号 / 级别 / 条款 / 判定依据"四列结构，并同步更新 `checklist.md`。新增期刊时，在 `01-journal-specs.md` 的速查表中加一列，注明核对日期与来源。
