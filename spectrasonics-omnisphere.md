---
id: spectrasonics-omnisphere
site: prod
cat: C
title: Omnisphere 合成音源
title_en: Spectrasonics Omnisphere
summary: 采样与合成混合的音源，强在织体与氛围，弱在真实乐器与 CPU。
summary_en: A hybrid sample-and-synthesis instrument strong on texture and atmosphere, weak on realism and CPU.
level: standard
tags: [合成器, 采样库, 声音设计, 配乐]
tags_en: [synth, sample library, sound design, scoring]
alias: [Omnisphere, Spectrasonics, STEAM, 大气合成器]
order: 27
tool_kind: instrument
tool_vendor: Spectrasonics
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [声音设计, 配乐, 编曲]
tool_verified: 2026-10-30
links:
  - "[[glossary:sound-design]]"
  - "[[glossary:texture]]"
  - "[[instrument:polysynth]]"
instances:
  - oga-000033 | 游戏配乐的空灵铺底与铃音层，是这类合成音源最常被要求做出的氛围；这是该工具常见产出的参照（C1）
  - oga-000052 | 多层游戏配乐的空间与持续音，用来对照织体音色的层次控制；这是该工具常见产出的参照（C1）
  - oga-000163 | 锯齿主音与鼓的叠加，对应 Omnisphere 在 hybrid 编曲里的 lead 用法；这是该工具常见产出的参照（C1）
  - oga-000143 | 管钟与持续低音的混合，是采样加合成做音效层的典型参照；这是该工具常见产出的参照（C1）
sources:
  - 引擎结构、双层与调制功能，对照厂商公开页面整理。
  - 授权与安装方式（厂商授权说明）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 能替你做完什么

给画面铺一层合成的底，从 pad、脉冲到噪音纹理。用脉冲层给预告片做节奏底，用噪音层做转场。为管弦模板加低频与脉冲，做 hybrid 配乐。给流行或游戏做 lead、bass 与氛围。它也常被用来做游戏的环境音床。用硬件合成器作控制器，把参数映射到宏。做声音设计时，从原厂预设改起比从零搭更快。把同一预设改成自己的版本，存进工程复用。

## 它怎么工作

STEAM 引擎把采样与合成揉在一起：两层音色、滤波器、调制矩阵、8 个宏、琶音器与效果。两层可以各自选采样或合成波形，再经过同一滤波与效果链；宏把常用参数打包，现场只拧几个旋钮。预设量很大，按类别与属性检索；用户音频可以拖进来做颗粒化处理。与 Keyscape、Trilian 共享同一插件壳，键盘与贝斯音色可以并置。

## 哪里会坑你

第一，CPU：多层、unison 与长释放的 pad 很吃 CPU，一台机器开十来个实例就顶。第二，不是真实管弦：独奏小提琴、铜管与合唱都假，别拿它替代采样库。第三，预设太多，找音色比做音色更费时间，要建立自己的收藏。第四，加载时间与体积：核心库数十 GB，SSD 更稳。第五，授权绑定账户、不可转售、没有试用版，买前只能听官方 demo。第六，采样内容不能深度编辑，想拆样本做设计要用别的工具。第七，和弦密集时音色会互相掩蔽，编曲要留频率空位。第八，自定义宏与调制映射跨版本并不保证生效，工程要留原厂预设备份。

## 换成什么

要更强的合成设计，换 Serum 或 Pigments；要真实管弦，换 Spitfire 或 Orchestral Tools；要钢琴与键盘，Keyscape 在同一体系里；想省 CPU，换 u-he Diva 或 Vital。它常与管弦库叠层，用侧链与滤波把低频让出来。

## 先学三件事

先学双层与 8 个宏、调制矩阵、按标签检索预设。别把所有宏都映射满，先在空工程里做一条 8 小节的铺底，再读这里的声音设计、织体、减法合成三篇。

## 读者前提与学习目标

读前你需要知道采样回放与合成波形各是什么，也知道滤波器、宏与调制矩阵大致管什么；不熟悉这些概念时先读这里的声音设计与减法合成两篇。学完这篇，你应该能回答：什么场景值得用它而不是纯合成器或真实管弦库；怎么在一条 8 小节铺底里验证层次与宏是否合用；以及怎么把 CPU 与找预设的时间控制在可接受范围。文中数值都是起点或示例。

```image
{"src":"assets/images/prod-spectrasonics-omnisphere.svg","alt":"Omnisphere 合成音源的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Spectrasonics Omnisphere: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认授权方式与磁盘空间，核心库放 SSD，并按类别建一个自己的预设收藏。
2. 在空工程里做一条 8 小节铺底，只开一层，先听静态谐波。
3. 加入第二层，用标签检索缩小范围，别在预设海里无限挑。
4. 起点只映射两三个宏，比如亮度、空间与层次进出，不要把八个宏全填满。
5. 在调制矩阵里给一个参数加慢速 LFO，听高频有没有真的动起来。
6. 与管弦库叠 hybrid 时，用滤波与侧链给低频让出空位。
7. 实例多了核算开销，必要时渲染冻结；工程里留一份原厂预设备份。

## 具体案例

用 oga-000033（游戏配乐的空灵铺底与铃音层）做八小节铺底，先听铃音层有没有盖住主体。用 oga-000052（多层游戏配乐的空间与持续音）试两层分工：静音其中一层，确认哪层在撑空间。用 oga-000163（锯齿主音与鼓的叠加）检验 hybrid lead 与鼓的低频是否打架。用 oga-000143（管钟与持续低音的混合）检查音效层的尾音与低频会不会糊在一起。四首都在实例清单里，可逐条回放复核。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 只开一层 | 静态谐波更清楚 | 与第二层 A/B |
| 加入第二层 | 空间与厚度增加 | 静音第二层再比 |
| 宏只映射少量（起点） | 现场更可控 | 逐个拧宏听变化 |
| LFO 深度加大 | 高频移动更明显 | 等响 A/B |
| 侧链让出低频 | 与管弦不再冲突 | 合起来听底鼓位置 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| CPU 顶满 | 多层、unison 与长释放 pad | 冻结或减实例 |
| 独奏乐器听着假 | 这不是真实管弦库 | 换专门的采样库 |
| 找音色比做音色久 | 预设太多 | 建自己的收藏 |
| 工程加载慢 | 核心库数十 GB | 用 SSD，分库加载 |
| 换机后宏失效 | 跨版本不保证生效 | 留原厂预设备份 |
| 和弦糊成一团 | 频率空位不足 | 用滤波或侧链让位 |

## 练习与验收标准

练习一：在 oga-000033 上用一层做八小节铺底，验收：静态谐波清楚，铃音层不盖主体。练习二：在 oga-000052 上分两层，验收：静音任一层后空间感明显变化，且两层都不空。练习三：在 oga-000163 上叠 hybrid lead，验收：与鼓齐放时低频不打架，主音仍可辨认。三项通过，才算把这套音色变成能用的素材。

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C3","G3","C4","E4","G4"],"label":"一层合成铺底","label_en":"A synth pad layer","hint":"先听它的高频在不在动，再想这一层该盖住谁、让开谁","hint_en":"Hear whether the top end moves, then decide what this layer covers and what it leaves"}
```

## 相关条目

进一步对照：[[glossary:sound-design]]、[[glossary:texture]]、[[instrument:polysynth]]。
:::

::: en
## What it finishes for you

A synthetic bed for picture, from pads and pulses to noise textures. Pulses give a trailer rhythmic floor, and noise layers make transitions. Low end and pulses for an orchestral template, which is hybrid scoring. Leads, basses and atmospheres for pop or games, and game ambience. Hardware synths can act as controllers, mapping parameters to macros. For sound design, editing a factory preset is faster than building from zero. A preset can be turned into a personal version and saved into the project.

## How it works

STEAM blends samples and synthesis: two layers, filters, a modulation matrix, eight macros, an arpeggiator and effects. Each layer can choose a sample or a synth waveform and pass through the same filter and effect chain; macros bundle common parameters so a live set needs only a few knobs. The preset library is huge and searchable by category and attribute, and user audio can be dragged in for granular work. It shares a plugin shell with Keyscape and Trilian, so keyboard and bass sounds can sit side by side.

## Where it bites

CPU is the first limit: layered, unison and long-release pads are expensive, and a dozen instances can saturate a machine. It is not a real orchestra; solo violin, brass and choir sound synthetic, so it cannot replace a sample library. Too many presets make finding a sound slower than making one, and a personal collection is necessary. Load times follow, with a core library of tens of gigabytes that behaves better on an SSD. The licence is account-bound, non-transferable and has no demo, so buying means trusting official examples. Sample content cannot be edited deeply, and cutting samples for design needs another tool. Dense chords also mask each other, so arrangements must leave frequency space. Custom macros and mod routings are not guaranteed across versions, so projects should keep a factory preset backup.

## What to swap in

Serum or Pigments is stronger for pure synthesis; Spitfire or Orchestral Tools covers real orchestra; Keyscape covers pianos and keys in the same ecosystem; u-he Diva or Vital is lighter on CPU. It layers well with orchestral libraries, with sidechain and filtering to clear low end.

## First three things

Learn the two layers and eight macros, the modulation matrix, and tag-based preset search. Do not fill every macro; build one eight-bar bed, then read the site's sound design, texture, and subtractive synthesis entries.

## Reader prerequisites and learning goals

Before reading, you should know what sample playback and a synth waveform each are, and roughly what a filter, a macro and a modulation matrix do. If those are unfamiliar, read the site's sound design and subtractive synthesis pages first. By the end you should be able to answer: which situations justify this instrument over a pure synth or a real orchestral library; how to verify layers and macros on one eight-bar bed; and how to keep CPU and preset-search time inside reasonable limits. All values are starting points or examples.

## Executable steps

1. Confirm the licence route and disk space, keep the core library on an SSD, and build a personal preset collection by category.
2. Build an eight-bar bed in an empty session with only one layer on, and hear its static harmonics first.
3. Add the second layer, narrowing the search with tags rather than browsing endlessly.
4. Map only two or three macros as a starting point, such as brightness, space and layer presence; do not fill all eight.
5. Add a slow LFO to one parameter in the matrix and listen for audible movement in the top end.
6. When layering with an orchestra, use filtering and sidechain to leave room in the low end.
7. Count the cost as instances grow, render and freeze where needed, and keep a factory preset backup inside the project.

## Concrete cases

Use oga-000033 (an ethereal bed with bell layers) for an eight-bar pad, checking whether the bells cover the main body. Use oga-000052 (a layered game score with space and sustained tones) to divide two layers: mute one and see which carries the space. Use oga-000163 (a saw lead over drums) to check whether the hybrid lead fights the kit in the low end. Use oga-000143 (tubular bells over a sustained bass) to hear whether the effect layer's tail and low end blur together. All four tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-spectrasonics-omnisphere-en.svg","alt":"Omnisphere 合成音源的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Spectrasonics Omnisphere: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| One layer only | Static harmonics read clearly | A/B against two layers |
| Second layer added | More space and weight | Mute the second layer and compare |
| Few macros mapped (starting point) | Easier live control | Turn each macro and listen |
| Deeper LFO | More audible top-end movement | Compare at matched loudness |
| Sidechain clears the low end | No clash with the orchestra | Listen to the kick with everything on |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| CPU saturates | Layered, unison and long-release pads | Freeze or reduce instances |
| Solo instruments sound fake | This is not a real orchestral library | Use a dedicated sample library |
| Finding a sound takes longer than making one | Too many presets | Build a personal collection |
| Project loads slowly | Tens of gigabytes of core library | Use an SSD and split libraries |
| Macros fail on another machine | Not guaranteed across versions | Keep a factory preset backup |
| Chords turn to mud | Not enough frequency space | Use filtering or sidechain |

## Exercises and acceptance criteria

Exercise one: make an eight-bar bed with one layer on oga-000033. Pass when static harmonics are clear and the bells do not cover the body. Exercise two: divide two layers on oga-000052. Pass when muting either one changes the space and neither layer feels empty. Exercise three: add a hybrid lead on oga-000163. Pass when the low end does not clash with the drums and the lead stays legible. All three mean the instrument has become usable material.

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C3","G3","C4","E4","G4"],"label":"一层合成铺底","label_en":"A synth pad layer","hint":"先听它的高频在不在动，再想这一层该盖住谁、让开谁","hint_en":"Hear whether the top end moves, then decide what this layer covers and what it leaves"}
```

## Related entries

See also: [[glossary:sound-design]], [[glossary:texture]], [[instrument:polysynth]].
:::
