---
id: cubase
site: prod
cat: C
order: 3
title: Cubase
title_en: Cubase
summary: 以 MIDI 编辑深度与影视配乐流程见长的 DAW，管弦与打点工作常用。
summary_en: A DAW known for deep MIDI editing and picture-scoring workflow, common in orchestral mockups and cues.
level: standard
tags: [DAW, MIDI, 影视配乐]
tags_en: [DAW, MIDI, film scoring]
alias: [Cubase, Cubase Pro, 斯坦伯格, Steinberg]
links:
  - "[[glossary:daw]]"
  - "[[glossary:incidental-music]]"
  - "[[glossary:automation]]"
instances:
  - oga-000002 | 一分半的动作游戏配乐，适合对照打点、段落切换与配器密度
  - oga-000008 | 两分钟的战斗配乐，用来对照长 cue 的结构与力度层次
  - mutopia-000511 | 贝多芬《埃格蒙特》序曲，可对照管弦 mockup 的声部与动态
  - musicnet-000111 | 小提琴奏鸣曲乐章，用来对照演奏法与表情映射的处理
sources:
  - 厂商公开的产品说明、平台与插件格式要求（2026-10 复核）。
  - MIDI 编辑、演奏法映射与时间码功能；官方文档与配乐流程教材是主要依据。
  - AAF 与 OMF 的交换范围——依据来自后期文档。
updated: 2026-12-18
tool_kind: daw
tool_vendor: Steinberg
tool_form: 桌面应用
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [编曲, 影视配乐, 录音, 混音]
tool_verified: 2026-10-30
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 它能完成什么

写一段三十秒的影视 cue：打点、配器、导视频参考，按时间码交付。深度编辑 MIDI，做力度、时值与演奏法，把采样库做成接近实录的管弦 mockup。录乐队与人声，做 comping，缩混并导出分轨。用和弦轨试和声走向，用编曲轨重排曲式，不动音频。接收 AAF 或 OMF，把别的部门的工程接进来继续做。给同一段音乐做长短两个版本，靠段落顺序切换而不是重写；配乐之外的流行编曲与缩混也能做，只是工作流要自己搭。

## 读者前提与学习目标

开始前只需要分清两件事：工程里哪些东西能跟着交换格式走，哪些只会留在你这台机器上。MIDI 编辑、演奏法映射与时间码是三段不同的能力，不必一次全学。本节提到的版本、格式与通道数字都是起点和示例，用来建立尺度感，不是固定规格。读完应做到四件事：说清 AAF 或 OMF 能带走什么；用键编辑器加演奏法映射做一次试音；用段落顺序做出同曲的长短两版；在导出前做一次空工程交换测试。你不需要先学完配乐，只要知道打点与交付靠时间码就够。

## 它怎么工作

MIDI 编辑分三层：键编辑器改音符，列表编辑器改数值，逻辑编辑器按条件批量改。演奏法映射把弓法、连奏与强弱接到采样库的键位与控制器上，换音色不必重画。和弦轨记录和声，编曲轨记录段落顺序。视频轨与时间码是配乐流程的骨架。采样库的键位因厂商而异，映射做好后可以反复用。关键词是演奏法映射、逻辑编辑器、和弦轨、时间码、AAF。

## 边界与坑

- 学习曲线陡：菜单深、概念多，第一周很容易只学会一小部分，然后靠习惯硬撑。
- 只支持 VST 系插件，AU 不能直接用；换到 Mac 上的 Logic 要另找插件。
- 工程跨大版本不兼容，新版本存的工程旧版本打不开，协作前要统一版本。
- AAF 与 OMF 只带素材、位置与基本电平，插件、自动化与演奏法映射不跟随。
- 大模板加采样库吃内存，配乐工程对机器要求高，冻结与多机是常用手段。
- 自带音源够用但不全面，管弦与鼓通常还要另配采样库。
- 键编辑器里的逻辑操作很强，但不会用时会拖慢简单编辑。

```image
{"src":"assets/images/prod-cubase.svg","alt":"Cubase 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Cubase: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先建模板并设好音频连接，确认输入、输出与监听路径，再开始写音乐。
2. 在键编辑器里改一个音符的力度与时值，再用列表编辑器看同一处数值，确认两种视图对应。
3. 给一条轨做演奏法映射，把弓法与连奏接到采样库的键位上，换音色后检查是否还在。
4. 用和弦轨试一段和声走向，再用编曲轨重排段落顺序，确认音频没有被改动。
5. 在视频轨上放参考画面，核对时间码与帧率，再按标记点试一次打点。
6. 导出一份 AAF 到空工程，重新导入后检查片段位置、音量与淡变，确认哪些信息丢了。
7. 大模板加采样库吃内存时先冻结重轨，再考虑多机方案。
8. 协作前统一大版本与插件清单，交出前另存一份兼容副本。

## 替代与搭配

Mac 上要一体化，Logic Pro 更省心；现场与电子，Ableton Live 更直接；轻量可定制，REAPER 的授权更宽松、改动空间更大。搭配采样库、多机采样主机与后期软件；出谱可以交给专门的记谱软件。

## 具体案例

用本页四首实例做一次可核查的配乐对照：oga-000002 是一分半的动作游戏配乐，适合对照打点、段落切换与配器密度；oga-000008 是两分钟的战斗配乐，用来对照长 cue 的结构与力度层次；mutopia-000511 是贝多芬《埃格蒙特》序曲，可对照管弦 mockup 的声部与动态；musicnet-000111 是小提琴奏鸣曲乐章，用来对照演奏法与表情映射的处理。核查动作是：先在第二首上确认段落结构，再用第三首检查演奏法映射是否留住动态，最后用第一首对照打点，用第四首检查弓法。四首都列在本页实例里，可以在库中回听核查；这里不声称 mockup 能替代实录。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 旧版本打不开新工程 | 大版本不一致 | 协作前统一版本，另存兼容副本 |
| Mac 上插件找不到替代品 | 只支持 VST 系，AU 不能直接用 | 提前准备对应版本或换宿主 |
| AAF 到对面只剩位置与电平 | 插件、自动化与映射不跟随 | 交前做空工程交换测试并附说明 |
| 大工程卡顿、内存吃紧 | 大模板加采样库 | 先冻结重轨，再考虑多机采样主机 |
| 换音色后演奏法全乱 | 采样库键位因厂商而异 | 按库重做映射并保存复用 |
| 第一周只学会一小部分 | 学习曲线陡、菜单深 | 按模板、编辑、映射、时间码分步练 |
| 简单编辑反而变慢 | 逻辑编辑器用在不合适的地方 | 简单改动回到键编辑器 |

## 上手路径

先学三件事：模板与音频连接、键编辑器加演奏法映射、视频轨与时间码。配合「配乐工作流程」「轮替采样与奏法切换」「参数自动化」读。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e s s e s s e s s e s s","bpm":120,"label":"120 BPM 的十六分驱动","label_en":"A driving sixteenth pattern at 120 BPM","hint":"先听重音如何推动段落，再想配乐里哪一层该承担这个推力","hint_en":"Hear how the accents push the bar, then decide which layer carries that push"}
```
## 练习与验收标准

练习一：用 oga-000002 试一次打点，核对标记点前后有没有错位。验收标准是能说明时间码与帧率一致为什么重要。

练习二：在 musicnet-000111 上做演奏法映射，换一次音色后再听。验收标准是弓法与连奏没有因为换音色而重画。

练习三：用 mutopia-000511 做一次段落重排，做出长短两版。验收标准是音频没有被改动，两版只靠段落顺序切换。

练习四：为 oga-000008 导出一份 AAF 到空工程，列出丢失的信息。验收标准是能在交付前说明哪些内容需要另附。

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:incidental-music]]、[[glossary:automation]]。
:::

::: en

```image
{"src":"assets/images/prod-cubase-en.svg","alt":"Cubase 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Cubase: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What it lets you finish

Write a thirty-second cue: hit the marks, orchestrate, lay in a video reference and deliver against timecode. Edit MIDI in depth — velocity, timing and articulation — until a sample library behaves like a recorded orchestra. Track a band and vocals, comp the takes, mix and export stems. Test harmony on a chord track and reorder sections on an arranger track without touching the audio. Import an AAF or OMF from another department and keep working. Produce long and short versions of one cue by changing section order.

## Prerequisites and learning goals

Before starting, separate two things: what travels with an interchange format, and what stays only on your machine. MIDI editing, articulation mapping and timecode are three separate skills and need not be learned at once. The version, format and channel numbers here are starting points and examples for scale, not fixed specifications. By the end you should be able to do four things: say what AAF or OMF carries; make a test sound with the key editor and an articulation map; build long and short versions by reordering sections; and run an empty-session exchange before delivery. You do not need scoring first — knowing that spotting and delivery depend on timecode is enough.

## How it works

MIDI editing comes in layers: a key editor for notes, a list editor for values, and a logical editor for conditional batch changes. Articulation maps connect bowings, legato and dynamics to a library's keyswitches and controllers, so swapping sounds does not mean redrawing. A chord track records harmony and an arranger track records section order. A video track and timecode form the spine of scoring work. Library key layouts differ by vendor, so a good map pays off repeatedly. Vocabulary: articulation map, logical editor, chord track, timecode, AAF.

## Limits and traps

- The learning curve is steep: menus are deep and concepts are many, so the first week covers only a slice.
- VST only. AU plug-ins do not load, and moving to Logic on a Mac means finding new versions.
- Projects are not compatible across major versions; a newer file will not open in an older install, so agree on a version before collaborating.
- AAF and OMF carry material, positions and basic levels only — no plug-ins, automation or articulation maps.
- Large templates plus sample libraries eat memory; scoring sessions demand a strong machine, and freezing only partly helps.
- Stock sounds are serviceable but not complete; orchestras and drums usually mean buying libraries.

## Executable steps

1. Build a template and set audio connections first; confirm inputs, outputs and monitoring paths before writing.
2. Change one note's velocity and duration in the key editor, then inspect the same values in the list editor to see how the two views correspond.
3. Map articulations on one track: connect bowings and legato to a library's keyswitches, then swap sounds and check the map survives.
4. Try a harmony on the chord track and reorder sections on the arranger track, confirming the audio is untouched.
5. Put a reference video on the video track, confirm timecode and frame rate, then test one spotting pass against marks.
6. Export an AAF into an empty project, reimport it, and check clip positions, levels and fades to see what was lost.
7. When a large template and libraries eat memory, freeze heavy tracks before considering a multi-machine setup.
8. Agree on a major version and plug-in list before collaborating, and save a compatible copy before handing off.

## Alternatives and pairings

On a Mac, Logic Pro is the lower-friction all-in-one. For live and electronic work, Ableton Live is more direct. For a light, customisable setup, REAPER is freer in licensing. Pair Cubase with sample libraries, a multi-machine sample host and post-production software; send notation to a dedicated scoring app.

## A concrete case

Use the four instances for a verifiable scoring comparison: oga-000002 is a one-and-a-half-minute action game cue, good for spotting, section changes and orchestration density; oga-000008 is a two-minute battle cue for long-cue structure and dynamic shape; mutopia-000511 is Beethoven's Egmont overture for checking voices and dynamics in an orchestral mockup; musicnet-000111 is a violin sonata movement for articulation and expression mapping. The verifiable action is to confirm section structure on the second, check whether articulation mapping preserves dynamics on the third, then spot against the first and inspect bowings on the fourth. All four are listed in this page's instances and can be re-listened to in the library; this entry does not claim a mockup replaces a recording.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| An older build cannot open the project | Major versions differ | Agree on a version and save a compatible copy |
| Plug-ins are missing on a Mac | VST only, AU does not load | Prepare matching versions in advance or change host |
| The AAF arrives with only positions and levels | Plug-ins, automation and maps do not travel | Run an empty-session exchange and attach a note |
| A big session stutters and eats memory | Large template plus libraries | Freeze heavy tracks first, then consider a sample host |
| Articulations break after a sound swap | Library key layouts differ | Rebuild the map per library and save it for reuse |
| Only a slice is learned in week one | Steep learning curve and deep menus | Practise in steps: template, editing, mapping, timecode |
| Simple edits become slow | The logical editor was used where it does not fit | Go back to the key editor for simple changes |

## First three things to learn

Learn three things first: templates and audio connections, the key editor with articulation maps, and the video track with timecode. Read the entries on the scoring workflow, articulation switching and parameter automation.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e s s e s s e s s e s s","bpm":120,"label":"A driving sixteenth pattern at 120 BPM","label_en":"A driving sixteenth pattern at 120 BPM","hint":"Hear how the accents push the bar, then decide which layer carries that push","hint_en":"Hear how the accents push the bar, then decide which layer carries that push"}
```
## Exercises and acceptance criteria

Exercise one: make one spotting pass on oga-000002 and check for shifts around the marks. The acceptance criterion is explaining why timecode and frame rate must agree.

Exercise two: map articulations on musicnet-000111 and listen again after swapping sounds. The acceptance criterion is that bowings and legato survive without redrawing.

Exercise three: reorder sections of mutopia-000511 into long and short versions. The acceptance criterion is that audio is untouched and the two versions differ only by section order.

Exercise four: export an AAF of oga-000008 into an empty project and list what was lost. The acceptance criterion is knowing before delivery what must be supplied separately.

## Related entries

See also: [[glossary:daw]], [[glossary:incidental-music]], [[glossary:automation]].
:::
