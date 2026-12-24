# academic-figure-style-skill

学术论文配图规范 skill。只提供规范和审查结论，不生成图件、绘图代码或论文文字。

## 许可证

[MIT](LICENSE)。可自由使用、修改、分发和商用，须保留版权声明和许可声明。

## 用途

| 场景 | 输出 |
|---|---|
| 查询某项配图要求 | 条款编号、要求和出处 |
| 生图前 | 配图规范清单：适用条款、参数取值、交付前必检项 |
| 生图后 | 合规审查报告：逐条款的判定、证据和整改要求 |

生图由其他绘图 skill 或工具完成，本 skill 为其提供约束和验收标准。

## 结构

```text
academic-figure-style-skill/
├── SKILL.md                                 入口：边界、优先级、通用基线、工作流
└── references/
    ├── 01-journal-specs.md                  期刊速查表、尺寸、轴标签
    ├── 02-typography.md                     字体、字号、嵌入、可读性
    ├── 03-color.md                          配色、色图、无障碍、默认色板
    ├── 04-data-figures.md                   图型选择、坐标轴、图例
    ├── 05-statistics.md                     误差线、样本量、显著性标注
    ├── 06-multipanel-layout.md              多面板组织与去冗余
    ├── 07-schematics.md                     示意图、流程图、装置图
    ├── 08-export.md                         格式、分辨率、命名、导出后核对
    ├── 09-integrity.md                      图像完整性、AI 图像政策、隐私、版权
    ├── 10-neuroimaging-supplement.md        神经影像领域补充（可选）
    └── checklist.md                         审查清单
```

## 条款结构

每条规范由四部分组成：编号、级别（强制或推荐）、条款内容、判定依据。

- 编号前缀对应文件：DIM、TYP、CLR、CHT、STA、LAY、SCH、EXP、INT、NEU。
- 任一【强制】条款不通过，审查结论为不通过。
- 只满足【强制】条款而未满足【推荐】条款的，结论为有条件通过。

## 安装

把本仓库放入所用 agent 的 skills 目录，使 `SKILL.md` 位于 skill 目录的根。

| Agent | 位置 |
|---|---|
| WorkBuddy（用户级） | `~/.workbuddy/skills/academic-figure-style-skill/` |
| WorkBuddy（项目级） | `<项目>/.workbuddy/skills/academic-figure-style-skill/` |
| Claude Code | `~/.claude/skills/academic-figure-style-skill/` |
| Codex | `~/.codex/skills/academic-figure-style-skill/` |

需要在本机直接编辑本仓库时，用符号链接指向仓库目录，而不是复制。

## 维护

- 新增条款：在对应文件末尾续编号，保持四列结构，同步更新 `references/checklist.md`。
- 新增期刊：在 `01-journal-specs.md` 的速查表中加一列，注明核对日期和来源。
- 期刊数值和出版商政策会变化。速查表标注了核对日期，超过一年时重新核对。

## 依据

- 期刊要求：Nature 研究配图指南（research-figure-guide.nature.com）；Elsevier artwork 指南；IEEE Author Center；Springer Nature 作者 AI 政策。
- 方法学文献：Rougier 等，Ten Simple Rules for Better Figures，PLOS Computational Biology，2014；Weissgerber 等，Beyond Bar and Line Graphs，PLOS Biology，2015；Crameri 等，The misuse of colour in science communication，Nature Communications，2020。
- 色板：Okabe–Ito 色觉障碍友好色板；ColorBrewer 色板。
- 规范设计参考了两个开源 skill 的组织方式：[TingxiYu/academic-figure-skill](https://github.com/TingxiYu/academic-figure-skill)（条款化 QA 与期刊规格）和 [yjz211/vivid-illustration-skill](https://github.com/yjz211/vivid-illustration-skill)（按任务分派、按需读取、示意图保真要求）。本仓库的条款文字为独立撰写。
