# PaperStory Research Slides

**从论文论证链出发，生成逻辑连贯的科研汇报 PPT。**

PaperStory Research Slides 是一个社区维护的 Agent Skill。它先梳理论文的研究问题、研究缺口、方法设计、实验验证和结论，再形成内容大纲、逐页安排与演示文稿。它的目标不是把论文小节机械搬到幻灯片上，而是帮助听众沿着清楚的论证顺序理解研究工作。

## 核心特点

- **逻辑先于排版：** 先整理研究论证链和页面间的递进关系，再制作页面。
- **先完整提纲，再逐页规划：** 先检查研究重点是否覆盖，再按目标页数分配信息。
- **页数可选：** 默认 13 页；使用者可以指定其他页数。页数变化不应删除关键论点或证据。
- **论点由证据支撑：** 方法比较优先使用表格，数量结果使用适配图表，算法机制使用流程图或结构图；关键公式和论文图表放在对应论点附近。
- **投影可读：** 严格遵守标题、正文、表格与导航字号要求，不通过缩小字号塞入内容。
- **逐页检查并修订：** 检查论点、证据、字号、溢出、图像比例、叙事衔接和事实边界。

## 安装

把 `skills/paperstory-research-ppt/` 文件夹安装到你使用的 Agent Skills 目录中。支持的客户端及目录会因工具而异，请按对应客户端的 Skills 安装说明放置。

```text
skills/paperstory-research-ppt/
├── SKILL.md
└── references/
    ├── content-and-story.md
    ├── visual-system.md
    ├── quality-check.md
    └── styles/
        ├── research-editorial.md
        ├── paper2podium-inspired.md
        └── ppt-master-adapter.md
```

将该目录复制到客户端的 Skills 文件夹后，向 Agent 提出论文汇报任务，并说明论文文件、汇报时长、目标页数、受众和语言。未指定页数时默认 13 页。
操作之后生成的是这样的样式，生成之后可以直接用于日常的科研论文汇报：
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/7e78f610-7f48-4615-8464-9379ab8917a8" />
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/7cacd55c-b299-45f6-818c-9f4756e6e2f0" />


## 使用示例

```text
基于这篇论文生成科研汇报 PPT。先梳理论文论证链，再给我完整内容大纲和逐页安排。默认 13 页，使用中文，面向具备机器学习基础的研究者。保留传统方法与本文方法的比较、方法设计理由、实验设置、关键公式、主要结果和局限。不要缩小字号来塞内容。
```

```text
把目标改为 18 页、汇报 25 分钟。重新安排页面递进关系，但保留全部关键研究内容；备查页单独列出，并说明是否计入 18 页。
```

## 项目流程

```text
论文材料
  → 研究论证链
  → 完整内容大纲
  → 逐页叙事编排
  → PPT 制作
  → 逐页检查与修订
```

## 规则优先级

1. 使用者当次明确提出的要求与本项目的科研汇报硬性规则。
2. 使用者选择的风格配置。
3. 本项目默认值，包括未指定时默认 13 页。
4. 上游工具或模板的默认设置。

上游模板不得覆盖内容完整性、论证逻辑、最低字号、语言规范或质量检查要求。详细规则见 [`SKILL.md`](skills/paperstory-research-ppt/SKILL.md) 及其引用的 references。

## 版权与来源

本项目的工作流设计参考了 [Paper2Podium](https://github.com/williamtymhuabian/paper2podium) 的科研演示 skill 组织思路，并为 PPT 制作器预留了 [PPT-Master](https://github.com/hugohe3/ppt-master) 适配配置。当前仓库没有复制这两个项目的代码、文档、模板或示例素材。来源和许可边界记录在 [`NOTICE.md`](NOTICE.md)。

默认许可为 MIT；第三方论文、图片、字体、模板和生成素材仍按其各自许可处理。贡献者若提交第三方内容，需一并注明来源和再分发许可。

## 仓库结构

- `skills/paperstory-research-ppt/SKILL.md`：技能入口与执行流程。
- `skills/paperstory-research-ppt/references/`：内容叙事、视觉系统、风格适配和质检规则。
- `NOTICE.md`：上游致谢、内容来源与许可边界。
- `LICENSE`：本项目许可证。

## 状态

当前为首个公开发布候选版。技能规格以本仓库文件为准；各客户端的安装步骤可按其官方文档更新。
