---
id: "lab-index"
site: "ai"
cat: "COURSE"
title: "AI 音乐实验室 · 本地部署与全流程实作（目录）"
title_en: "AI Music Lab · Local Models and End-to-End Practice (Catalogue)"
summary: "16 课实战栏目：本地部署、多模型对比、授权核验与完整作品交付。"
summary_en: "A 16-lesson flagship lab: local models, comparisons, licence checks and a full deliverable."
level: "page"
tags: ["课程", "本地部署", "模型对比", "实战", "授权"]
tags_en: ["course", "local deployment", "model comparison", "practice", "licensing"]
alias: ["AI 音乐实验室", "本地 AI 音乐课", "AI music lab", "local AI music course"]
order: 100
links: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/stabilityai/stable-audio-open-1.0
  - https://github.com/facebookresearch/demucs
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

**AI 音乐实验室**是 AI 分站的实战主打栏目。它不急着教你更多名词，而是带你从一台自己的电脑开始，完整走通这条链路：**装好本地环境 → 跑通第一个模型 → 用同一套流程做出作品 → 对比不同模型的差异 → 判断商业或非商业使用边界 → 把成品交付出去**。

如果你还没有学过 AI 做音乐的基础地图，建议先读[《AI 音乐课 · 从零起步》](../course-index/)；本栏目是它的进阶实战篇，默认你愿意动手操作电脑，但不要求你会编程或乐理。

```image
{"src":"assets/images/lab-local-flow.svg","alt":"AI 音乐实验室五段工作流：环境、模型、生成、后期、交付。","alt_en":"The five-stage AI Music Lab workflow: environment, models, generation, post-production, delivery.","caption":"栏目主线：每一课都沿着环境、模型、生成、后期、交付推进。","caption_en":"The through-line: environment, models, generation, post-production and delivery.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 学完你会得到什么

- 能在自己的电脑上准备隔离环境，判断显存和磁盘够不够跑一个模型；
- 能按任务选择本地模型，而不是只看排行榜或别人的推荐；
- 能用同一套记录方法比较不同模型的输出：结构、音色、人声、可控性、速度、显存和导出文件；
- 能把生成结果导入 DAW，做成有分轨、有混音、有母带、有文件目录的完整作品；
- 能逐项核对模型权重、平台条款、声音/肖像授权、署名披露和商业使用边界；
- 最终完成一个从 brief 到交付的毕业项目，并留下可复查的工程档案。

## 课程目录

### 模块 0 · 开始之前与本地环境

- [第 0 课 · 开始之前：硬件、目录与授权底线](../lab-l00-start-here/) — 先建立可复现的项目档案，知道自己的电脑能跑什么、什么不能碰。
- [第 1 课 · 环境搭建：跑通第一个本地音乐模型](../lab-l01-first-local-model/) — 从检查显卡到生成第一段可复现音频，只验证链路，不急着追求好听。
- [第 2 课 · 模型安装、权重管理、量化与显存/速度取舍](../lab-l02-models-weights-quantisation/) — 固定版本、记录许可、用同一协议测出峰值显存、RTF 与量化带来的音质代价。
- [第 3 课 · 本地模型与云端工具的混合工作流](../lab-l03-hybrid-local-cloud/) — 按敏感度、质量、迭代与授权分流任务，用统一规格交接无损素材。

### 模块 1 · 生成与编辑实战

- [第 4 课 · 把需求写成可执行 brief：曲式、段落、配器、情绪与时长](../lab-l04-executable-brief/) — 用六段式任务单、小节换算和能量曲线，把感觉变成可生成、可验收的定义。
- [第 5 课 · 文生音乐、参考音频、续写与局部重绘](../lab-l05-generation-control/) — 按问题选输入通道，做好候选矩阵、续写接缝与边界检查。
- [第 6 课 · 人声、歌词、发音、换气与可编辑导出](../lab-l06-vocals-lyrics-editability/) — 整理可唱歌词、短句试唱、核对换气与尾音，分清五种「可编辑」。
- [第 7 课 · 分轨、修复、重混与局部返修](../lab-l07-stems-repair-remix/) — 用求和残差与独听合听检查分离轨，修局部问题并判断何时该重生成。
- [第 8 课 · 导入 DAW、MIDI 编辑与编曲补完](../lab-l08-daw-midi-arrangement/) — 对齐小节、无损剪辑、MIDI 校对与补编曲，把工程整理到可交接。
- [第 9 课 · 混音、母带、响度与交付格式](../lab-l09-mix-master-delivery/) — 按顺序混音、读 LUFS/dBTP、按用途导出，完成十项交付终检。

### 模块 2 · 模型横向对比

- [第 10 课 · 按任务选模型：歌曲小样、纯音乐、人声、影视、游戏、音效、分轨与修复](../lab-l10-task-model-selection/) — 从交付物反推能力与许可，用 P0 过滤、加权评分与同题短测做选择。
- [第 11 课 · 同题盲测：结构、音色、人声、可控性、速度、显存与导出对比](../lab-l11-blind-model-test/) — 控制响度与顺序、隐藏品牌、录音与工程指标分开记，如实报告样本量。
- [第 12 课 · 失败模式与修复手册](../lab-l12-failure-repair/) — 按症状定位环境、显存、生成、人声、分轨与交付故障，知道何时停止修复。

### 模块 3 · 授权与交付

- [第 13 课 · 授权地图：模型权重、训练数据、输出权属与平台条款](../lab-l13-licence-map/) — 六层授权框架、真实许可案例阅读与项目授权登记表。
- [第 14 课 · 商业/非商业使用、署名披露、客户合同与交付边界](../lab-l14-commercial-delivery/) — 商业放行清单、中立披露模板、合同检查项与可签收的交付包。
- [第 15 课 · 毕业项目：从 brief 到成品交付](../lab-l15-capstone/) — 用七个验收门、100 分评分表与一票否决项完成一次真实交付。

## 每一课长什么样

每一课按同一个结构写，方便你按清单推进，也方便回查：

1. **学习目标**：这一课结束时你能独立完成什么；
2. **前置条件**：硬件、软件、上一课产物；
3. **概念讲清**：只讲这一课会用到的原理和术语；
4. **跟着做**：命令、参数、界面步骤与检查点；
5. **实测记录**：显存、耗时、输出文件、听感判断；
6. **对比与边界**：不同模型/工具的差异，以及授权提醒；
7. **本课验收**：没通过就不进入下一课；
8. **下一课入口**与可继续阅读的相关条目。

## 开跑前的硬件参考

下面是栏目规划时的**显存档位参考**，不是对所有模型的硬性承诺；具体以模型卡和官方 README 为准：

| 档位 | 显存 / 内存 | 适合的起步任务 |
|---|---|---|
| 入门体验 | 6–8 GB 显存，16 GB 内存，≥30 GB 可用磁盘 | 短片段、轻量模型、低步数试验 |
| 主力创作 | 12–16 GB 显存，32 GB 内存，≥100 GB 可用磁盘 | 多模型试跑、歌曲/分轨与基础后期 |
| 高阶实验 | 24 GB+ 显存，64 GB 内存，≥300 GB 可用磁盘 | 长曲、多模型并行、更多候选与本地缓存 |
| Apple Silicon | 以统一内存为准，建议 16 GB 起 | 适配 Metal 的轻量模型与短片段 |
| 仅 CPU | 可运行部分轻量模型但速度慢 | 验证流程与学习命令，不适合大量试听 |

## 三条底线

- **不写没验证过的命令**：模型版本变化快，课程中的安装命令与参数以官方 README 和本机实测为准，并记录版本日期。
- **不伪造来源与实测结果**：每课来源、许可证和测试环境可复查；没跑通的结果不写成“已跑通”。
- **不使用未授权素材**：音频、截图、歌词、声音克隆与模型权重都要有明确来源和许可记录；课程中的授权说明不替代法律意见。


> 所属路径：[全站学习路径中心 · 8 条跨站路线](https://midicn.com/learning-paths/)

## 实验室统一拍点

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q q q", "bpm": 84, "label": "实验室统一拍点", "label_en": "Shared lab pulse", "hint": "浏览器合成示意；做任何生成或编辑实验前，先用稳定拍点对齐时间轴。", "hint_en": "Browser-synthesised illustration; align the timeline to a steady pulse before any experiment."}
```

:::

::: en

**AI Music Lab** is the flagship hands-on column of the AI subsite. It does not stop at terminology: it takes you from your own computer through a complete chain — **prepare a local environment → run your first model → make work with a repeatable workflow → compare models → judge commercial and non-commercial boundaries → deliver the finished piece**.

If you have not yet learned the basic map of making music with AI, start with [AI Music Course · From Zero](../course-index/) first. This lab is its advanced, practice-first companion; you should be willing to operate a computer, but no programming or music-theory background is required.

```image
{"src":"assets/images/lab-local-flow-en.svg","alt":"The five-stage AI Music Lab workflow: environment, models, generation, post-production, delivery.","alt_en":"The five-stage AI Music Lab workflow: environment, models, generation, post-production, delivery.","caption":"The through-line: environment, models, generation, post-production and delivery.","caption_en":"The through-line: environment, models, generation, post-production and delivery.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What you will leave with

- An isolated local environment and a realistic sense of whether your VRAM and disk can run a given model;
- A task-based way to choose local models instead of following leaderboards or other people's recommendations;
- A repeatable comparison method for outputs: structure, timbre, vocals, controllability, speed, VRAM and exported files;
- A finished piece with stems, a DAW project, a mix, a master and an organised delivery folder;
- A checklist for model weights, platform terms, voice/likeness consent, attribution, disclosure and commercial boundaries;
- A capstone project that runs from brief to delivery with an auditable project archive.

## Lesson catalogue

### Module 0 · Before You Start and the Local Environment

- [Lesson 0 · Before You Start: Hardware, Folders and Licence Bottom Lines](../lab-l00-start-here/) — Build a reproducible project archive and learn what your computer can and cannot run.
- [Lesson 1 · Environment Setup: Run Your First Local Music Model](../lab-l01-first-local-model/) — From checking the GPU to producing a first reproducible clip; verify the chain before chasing quality.
- [Lesson 2 · Model Installation, Weights, Quantisation and VRAM/Speed Trade-offs](../lab-l02-models-weights-quantisation/) — Pin versions, record licences, benchmark peak VRAM, RTF and the quality cost of quantisation on one protocol.
- [Lesson 3 · Hybrid Workflows: Local Models and Cloud Tools](../lab-l03-hybrid-local-cloud/) — Route tasks by sensitivity, quality, iteration and licensing, and hand off lossless assets to one spec.

### Module 1 · Generation and Editing in Practice

- [Lesson 4 · Turn a Brief into an Executable Task: Form, Sections, Instrumentation, Mood and Length](../lab-l04-executable-brief/) — Six-part task sheet, bar arithmetic and energy curve turn feeling into a testable definition.
- [Lesson 5 · Text-to-Music, Reference Audio, Continuation and Local Inpainting](../lab-l05-generation-control/) — Choose the input channel by problem, run candidate matrices, and check seams and boundaries.
- [Lesson 6 · Vocals, Lyrics, Pronunciation, Phrasing and Editable Exports](../lab-l06-vocals-lyrics-editability/) — Format singable lyrics, audition short lines, check breaths and tails, and separate five meanings of "editable".
- [Lesson 7 · Stems, Restoration, Remixing and Local Repairs](../lab-l07-stems-repair-remix/) — Check separated stems by residual and solo/combined listening, repair locally and know when to regenerate.
- [Lesson 8 · Importing into a DAW, MIDI Editing and Arrangement Completion](../lab-l08-daw-midi-arrangement/) — Align bars, edit losslessly, verify MIDI, add arrangement and organise a handoff-ready session.
- [Lesson 9 · Mixing, Mastering, Loudness and Delivery Formats](../lab-l09-mix-master-delivery/) — Mix in order, read LUFS/dBTP, export by use and run the ten-line delivery check.

### Module 2 · Model Comparisons

- [Lesson 10 · Choosing a Model by Task: Song Demos, Instrumentals, Vocals, Film, Games, SFX, Stems and Restoration](../lab-l10-task-model-selection/) — Work backwards from deliverables to capability and licence with P0 filters, weighted scores and short trials.
- [Lesson 11 · Same-Brief Blind Test: Structure, Timbre, Vocals, Controllability, Speed, VRAM and Exports](../lab-l11-blind-model-test/) — Match loudness and order, hide brands, separate listening from engineering metrics and report sample size honestly.
- [Lesson 12 · Failure Modes and Repair Handbook](../lab-l12-failure-repair/) — Locate environment, VRAM, generation, vocal, stem and delivery faults by symptom, and know when to stop fixing.

### Module 3 · Licensing and Delivery

- [Lesson 13 · Licence Map: Model Weights, Training Data, Output Ownership and Platform Terms](../lab-l13-licence-map/) — Six-layer map, real licence reading and a project licence register.
- [Lesson 14 · Commercial and Non-Commercial Use, Attribution, Disclosure, Client Contracts and Delivery Boundaries](../lab-l14-commercial-delivery/) — Commercial release checklist, neutral disclosure templates, contract checks and a signable delivery pack.
- [Lesson 15 · Capstone: From Brief to Finished Delivery](../lab-l15-capstone/) — Complete one real delivery with seven gates, a 100-point rubric and veto conditions.

## How every lesson is built

Each lesson follows the same structure so you can work from a checklist and audit it later:

1. **Learning goals**: what you can do independently by the end;
2. **Prerequisites**: hardware, software and the previous lesson's output;
3. **Concepts**: only the principles and terms needed for this lesson;
4. **Do it with me**: commands, settings, interface steps and checkpoints;
5. **Measured record**: VRAM, time, output files and listening notes;
6. **Comparison and boundaries**: differences between models/tools and licence reminders;
7. **Self-check**: do not move on until it passes;
8. **Next lesson** and related entries for further reading.

## Hardware reference before you start

The following VRAM tiers are **planning guidance**, not a guarantee for every model; always check the model card and official README:

| Tier | VRAM / RAM | Suitable starting tasks |
|---|---|---|
| Starter | 6–8 GB VRAM, 16 GB RAM, 30 GB+ free disk | Short clips, lightweight models, low-step experiments |
| Main creative | 12–16 GB VRAM, 32 GB RAM, 100 GB+ free disk | Multiple model trials, song/stem work and basic post-production |
| Advanced | 24 GB+ VRAM, 64 GB RAM, 300 GB+ free disk | Long pieces, parallel model trials, more candidates and local caches |
| Apple Silicon | Unified memory; 16 GB or more recommended | Metal-compatible lightweight models and short clips |
| CPU only | Some lightweight models run, but slowly | Learn the workflow and commands, not bulk listening tests |

## Three bottom lines

- **No untested commands**: model projects change quickly; installation commands and parameters follow the official README and actual local tests, with versions and dates recorded.
- **No invented sources or test results**: every lesson's sources, licences and test environment are auditable; a result that did not run is never written as "tested".
- **No unauthorised assets**: audio, screenshots, lyrics, voice cloning and model weights must have clear provenance and licence notes. Licence notes here are not legal advice.


> Part of: [Cross-site Learning Paths](https://midicn.com/en/learning-paths/)

## A shared pulse for the labs

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q q q", "bpm": 84, "label": "实验室统一拍点", "label_en": "Shared lab pulse", "hint": "浏览器合成示意；做任何生成或编辑实验前，先用稳定拍点对齐时间轴。", "hint_en": "Browser-synthesised illustration; align the timeline to a steady pulse before any experiment."}
```

:::
