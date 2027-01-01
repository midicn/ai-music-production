---
id: spitfire-labs
site: prod
cat: C
title: Spitfire Audio 系列
title_en: Spitfire Audio Libraries
summary: 用大厅录制的成套管弦与织体库，把草稿做到能进混音。
summary_en: Hall-recorded orchestral and texture libraries that carry a sketch far enough to mix.
level: standard
tags: [采样库, 管弦, 配乐, 弦乐]
tags_en: [sample library, orchestral, scoring, strings]
alias: [Spitfire, BBCSO, Albion, LABS, 喷火, 管弦采样]
order: 23
tool_kind: instrument
tool_vendor: Spitfire Audio
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [编曲, 配乐, 声音设计]
tool_verified: 2026-10-30
links:
  - "[[glossary:sampler]]"
  - "[[instrument:violin]]"
  - "[[instrument:cello]]"
instances:
  - musicnet-000090 | 弦乐四重奏的力度与连断变化多，是这类库最常被要求还原的写法（C1）。
  - mutopia-000498 | 完整管弦乐的声部层次与长句，用来对照成套音源能否撑住配器（C1）。
  - atepp-000369 | 弱奏钢琴的近距离质感，用来检查织体类音色会不会把细腻动态压平（C1）。
  - oga-000001 | 游戏配乐式的管弦加合成层，正是这类库被叠进 hybrid 音色的典型用法（C1）。
sources:
  - 产品线、播放器与录音场地，对照厂商公开页面整理。
  - 采样库容量与授权条款（厂商授权说明）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 适用工作

给一支短片铺出可信的管弦底色，做到能进混音的 demo。用 BBCSO 把一段总谱写成完整配器，再用 Albion 的弦乐与织体补厚度。用 LABS 的免费音色补钢琴、人声切片或噪音层。把分轨交给混音，或在模板里换成更细的独奏库重做旋律。它也能把旧工程里过时的音色整体替换掉，保留原有演奏数据。草稿阶段就能判断配器成不成立。它最常被用来交「像真的」草稿，而不是终混。

## 原理

核心是采样加自家播放器：每个音记下多个力度层与轮替，按键触发对应录音。力度层之间按演奏力度交叉淡化，轮替避免重复音机械。BBCSO 在 AIR Lyndhurst 大厅录制，声音自带厅堂；麦克风混音决定近场与空间的比例。演奏法用 keyswitch 或 UACC 切换，长音靠 CC1 推表情。旧库仍在 Kontakt 里，加载方式与 Spitfire 播放器不同。

## 边界

第一是湿。大厅是产品的性格，想做成贴耳的流行或电子，减掉混响仍留着空间；Core 版只给固定混音，要拆麦克风得买 Pro。第二是体积与加载：Core 三十 GB 级，Pro 的全麦克风版本数百 GB，必须 SSD，整套模板加载要等，Kontakt 旧库更慢。第三是演奏法：keyswitch 要背键位，legato 只覆盖录过的音程，快速跳进、重复音与大幅滑音会露馅；独奏弦乐不如专门的独奏库，solo 段落常要换库。第四是许可：买断、绑定账户、不可转售，采样不能单独再分发。第五是资源：多麦克风与全套模板吃内存，16 GB 的机器很快见底，CPU 反而不是主要瓶颈。

## 替代

要更干、更可控的厅，换 Orchestral Tools；要一次拿到整套影视管弦并接受订阅，换 EastWest；只做织体与氛围，Heavyocity 的纹理库更轻。它常与 Omnisphere 叠 hybrid 层，用混响补空间，用 EQ 削掉 200–400 Hz 的厅堂堆积。

## 上手

先学三件事：keyswitch 与 UACC 的演奏法切换、麦克风混音的比例、CC1 与 CC11 的表情。先在空工程里跑通一条弦乐，再读这里的管弦乐配器、采样库整理、round-robin 与演奏法三篇，最后建自己的小模板。

## 读者前提与学习目标

读前你需要知道 keyswitch 与 UACC 怎么切演奏法、CC1 与 CC11 分别管表情和音量，也知道麦克风比例会改变近场与空间；这些概念在「采样器」与「管弦乐配器」两篇里有铺垫。学完这篇，你应该能回答：什么场景值得用这套大厅声音，什么场景该换更干的库；怎么在一条弦乐上判断厅堂尾巴是否合用；以及怎么把体积与内存成本算进项目。文中数值都是起点或示例。

```image
{"src":"assets/images/prod-spitfire-labs.svg","alt":"Spitfire Audio 系列的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Spitfire Audio Libraries: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先核对磁盘与内存：Core 是三十 GB 级，必须 SSD；先装当前项目需要的一套，别一次装全套。
2. 在空工程里跑一条弦乐长音，先听厅堂尾巴有多长（起点判断）。
3. 用 keyswitch 与 UACC 切演奏法，逐一把录过的连奏音程边界试出来。
4. 调麦克风混音比例：近场与厅堂起点各半，听密集配器里旋律是否还清楚。
5. 用 CC1 推表情、CC11 做音量，听长句有没有明显的阶梯感。
6. 对厅堂堆积做一次窄范围 EQ 削减，起点在 200–400 Hz 一带，别整段拉低。
7. 与 Omnisphere 叠 hybrid 时分层静音检查，最后把这套设置存成小模板。

## 具体案例

用 musicnet-000090（弦乐四重奏，力度与连断变化多）检验演奏法切换：力度层与轮替在这里最容易被听出来，重点试 legato 的边界。用 mutopia-000498（完整管弦乐的声部层次与长句）判断成套音源能否撑住配器，同时听厅堂尾巴会不会把层次糊掉。用 atepp-000369（弱奏钢琴的近距离质感）检查织体类音色有没有把细腻动态压平。用 oga-000001（管弦加合成层）试 hybrid：分层静音后确认管弦与合成各自在撑什么。四首都在实例清单里，可逐条回放复核。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 近场麦比例提高 | 细节更清楚、厅堂变小 | 切 solo 对比 |
| 厅堂尾巴收短 | 密集配器更清楚 | 在齐奏处判断 |
| CC1 幅度加大 | 长句更有起伏 | 听同一句的两遍 |
| 切到 legato 演奏法 | 连音更顺 | 只试录过的音程 |
| EQ 削 200–400 Hz（起点） | 厅堂堆积减少 | 等响 A/B |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 密集段落糊成一团 | 厅堂尾巴太长 | 收短或用更多近场 |
| 快速跳进露馅 | legato 只覆盖录过的音程 | 改音或换库 |
| 独奏弦乐听着假 | 不如专门的独奏库 | solo 段落换库 |
| 加载慢或爆音 | 多麦克风模板吃内存 | 减麦克风组、加内存或用 SSD |
| Core 里拆不了麦克风 | 固定混音 | 升级 Pro 或接受这个起点 |
| 换机后音色缺失 | 旧库在 Kontakt，授权绑定 | 确认安装与授权状态 |

## 练习与验收标准

练习一：在 musicnet-000090 上切三种演奏法，验收：legato 边界处没有明显的断层。练习二：在 mutopia-000498 上做一次麦克风比例调整，验收：长句里每个声部仍读得出来。练习三：在 oga-000001 上叠一层 hybrid，验收：静音合成层后管弦仍成立，静音管弦后合成层不显得空。三项通过，才算把这套库接进工作流。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["D3","A3","D4","F4","A4"],"label":"一段大厅弦乐的长音","label_en":"A hall string line","hint":"先听厅堂尾巴有多长，再想它适不适合贴耳的编曲","hint_en":"Hear how long the hall tail runs, then ask whether it suits an intimate arrangement"}
```

## 相关条目

进一步对照：[[glossary:sampler]]、[[instrument:violin]]、[[instrument:cello]]。
:::

::: en
## Jobs it covers

A short film can get a credible orchestral bed that survives to the mix. BBCSO covers a full score draft; Albion adds weight with strings and textures. LABS fills gaps with free pianos, vocal slices and noise layers. Stems can go to a mixer, or the melodic lines can be replaced with a dedicated solo library. It can also swap dated sounds across an old project while keeping the performance data. This is sketching that sounds finished enough to judge, not a final orchestral recording.

## How it works

Samples plus a proprietary player. Each note stores several dynamic layers and round robins, triggered from the keyboard. Layers crossfade with playing strength, and round robins keep repeated notes from sounding mechanical. BBCSO was recorded in the AIR Lyndhurst hall, so the room is part of the sound; microphone mixes set the balance of close and far. Articulations switch by keyswitch or UACC, and long notes take expression from CC1. Older libraries still run in Kontakt, with different loading behaviour.

## Limits

The hall is the point and also the problem. Pull the reverb down and space remains, which fights tight pop or electronic arrangements; Core offers a fixed mix, and separating microphones means buying Pro. Size and load times follow: Core is around thirty gigabytes, the full-mic Pro runs to hundreds, an SSD is mandatory, and a large template takes time to load, with Kontakt libraries slower still. Articulation switching has limits. Keyswitches must be memorised, legato only covers recorded intervals, and fast leaps, repeated notes and wide slides expose the joins. Solo strings are weaker than dedicated solo libraries, so exposed lines often need a swap. Licences are perpetual, account-bound and non-transferable, and samples cannot be redistributed on their own. Multi-mic templates are also memory-hungry, and a 16 GB machine runs out quickly; CPU is not the usual bottleneck.

## Alternatives

Orchestral Tools gives a drier, more controllable room; EastWest bundles a film orchestra on subscription; for texture work alone, Heavyocity's libraries are lighter. It pairs well with Omnisphere for hybrid layers, a reverb for extra space, and EQ to cut the 200–400 Hz build-up from the hall.

## First three things

Learn keyswitch and UACC articulation switching, how microphone mixes change the image, and CC1 with CC11 for expression. Then read the site's orchestration, sample library organisation, and round-robin and articulation entries, and build a small template of your own.

## Reader prerequisites and learning goals

Before reading, you should know how keyswitch and UACC switch articulations, that CC1 and CC11 shape expression and level, and that microphone balance changes the image; the sampler and orchestration pages cover these. By the end you should be able to answer: when this hall sound is worth using and when a drier library fits; how to judge on one string line whether the hall tail works; and how to budget disk and memory for the project. All values are starting points or examples.

## Executable steps

1. Check disk and RAM first: Core is in the tens of gigabytes and needs an SSD, so install the set the project needs rather than everything.
2. Run one sustained string line in an empty session and hear how long the hall tail is, as a starting judgement.
3. Switch articulations with keyswitch and UACC, and test the boundaries of the recorded legato intervals one by one.
4. Set the microphone mix with close and hall roughly balanced as a starting point, then check whether the melody still reads in dense writing.
5. Shape expression with CC1 and level with CC11, listening for steps in a long phrase.
6. Cut the hall build-up with a narrow EQ move, starting around 200–400 Hz rather than pulling down a whole range.
7. When layering with Omnisphere, mute layers separately to check them, then save the setup as a small template.

## Concrete cases

Use musicnet-000090 (a string quartet with many dynamic and articulation changes) to test articulations: layers and round robins are easiest to hear here, so focus on legato boundaries. Use mutopia-000498 (a full orchestral score with layers and long lines) to judge whether the whole set carries the orchestration and whether the hall tail blurs the layers. Use atepp-000369 (a soft piano with an intimate texture) to check whether a texture patch flattens fine dynamics. Use oga-000001 (orchestra plus synth layer) for hybrid: mute layers separately and confirm what each one carries. All four tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-spitfire-labs-en.svg","alt":"Spitfire Audio 系列的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Spitfire Audio Libraries: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| More close microphones | More detail, smaller hall | Solo and compare |
| Shorter hall tail | Denser writing reads better | Judge at a unison |
| Wider CC1 movement | More shape in a long phrase | Hear the same phrase twice |
| Legato articulation selected | Smoother connection | Test only recorded intervals |
| EQ cut at 200–400 Hz (starting point) | Less hall build-up | A/B at matched loudness |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Dense passages turn to mud | Hall tail too long | Shorten it or raise the close share |
| Fast leaps expose the joins | Legato covers only recorded intervals | Rewrite the line or change library |
| Solo strings sound fake | Not a dedicated solo library | Swap libraries for exposed lines |
| Slow load or dropouts | Multi-mic template eats memory | Fewer mic groups, more RAM or an SSD |
| Microphones cannot be split in Core | Fixed mix | Upgrade to Pro or accept the starting point |
| Sounds missing on another machine | Older library in Kontakt, bound licence | Confirm installation and authorisation |

## Exercises and acceptance criteria

Exercise one: switch three articulations on musicnet-000090. Pass when legato boundaries show no obvious break. Exercise two: adjust the microphone balance on mutopia-000498. Pass when every voice still reads in a long line. Exercise three: add a hybrid layer on oga-000001. Pass when the orchestra holds with the synth muted and the synth is not empty with the orchestra muted. All three mean the library is connected to the workflow.

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["D3","A3","D4","F4","A4"],"label":"一段大厅弦乐的长音","label_en":"A hall string line","hint":"先听厅堂尾巴有多长，再想它适不适合贴耳的编曲","hint_en":"Hear how long the hall tail runs, then ask whether it suits an intimate arrangement"}
```

## Related entries

See also: [[glossary:sampler]], [[instrument:violin]], [[instrument:cello]].
:::
