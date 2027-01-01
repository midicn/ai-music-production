---
id: studio-one
site: prod
cat: C
order: 4
title: Studio One
title_en: Studio One
summary: 以拖拽与单窗口为核心的 DAW，母带页把成品收在同一个工程体系里。
summary_en: A drag-and-drop, single-window DAW whose Project page keeps mastering inside the same workflow.
level: standard
tags: [DAW, 工作流, 母带]
tags_en: [DAW, workflow, mastering]
alias: [Studio One, S1, PreSonus, 普瑞声纳]
links:
  - "[[glossary:daw]]"
  - "[[glossary:mastering]]"
  - "[[instrument:software-synth]]"
instances:
  - groove-000006 | 138 BPM 的流行鼓循环，适合对照拖拽搭骨架与段落铺排
  - mutopia-000001 | 人声加钢琴的短歌，用来对照录音、comping 与混音的层次
  - oga-000001 | 三分钟的管弦游戏配乐，可对照编曲轨重排与多轨平衡
  - groove-000010 | 两分钟的放克鼓循环，用来对照长时间线的编辑与导出
sources:
  - 厂商公开的产品说明、版本分层与插件格式——（2026-10 复核）。
  - 事件、图层与母带页的功能范围，对照官方文档与音频工程教材整理。
  - 工程交换与版本兼容的限制（DAW 文档）。
updated: 2026-12-18
tool_kind: daw
tool_vendor: PreSonus
tool_form: 桌面应用
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [编曲, 录音, 混音, 母带]
tool_verified: 2026-10-30
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 它能完成什么

从浏览器把循环、插件与预设拖进工程，快速搭出一首歌的骨架。录人声与乐队，用图层做 comping，用集成的修音工具改音高与节奏。用编曲轨重排段落，用草稿板试另一种编曲而不弄乱主工程。在母带页把几首混音排成一张 EP，处理曲间间隔与整体响度。导出成品、分轨与给视频的参考；把常用轨道存成模板，下一次开工不用从零搭。把现场录音的多轨拖进同一个工程，按曲目分批整理与导出；用和弦轨试转调，再把结果写回 MIDI 声部。

## 它怎么工作

单窗口加拖拽是核心：浏览器里的音频、MIDI 与预设都能直接落到时间线或轨道。事件与图层承担 comping，和弦轨与编曲轨承担结构。母带页是独立于歌曲工程的另一份工程，读的是各首歌导出的混音。插件走 AU 与 VST3。拖拽不只搬文件，也能把效果器拖到总线上，路由跟着处理意图走。工程可以把外部素材收进一处，换机器时不会缺件。关键词是事件、图层、编曲轨、草稿板、母带页。

## 边界与坑

- 第三方模板与硬件控制脚本比 Cubase、Logic 少，冷门设备常常没有专门的控制脚本。
- 没有通用的工程交换格式，交给影视后期通常只能导分轨，插件与自动化不跟随。
- 版本分层明显，入门版缺总线与母带页等功能，教程经常对不上你的版本。
- 母带页面向立体声成品，环绕与全景声不是它的战场。
- 记谱与配乐打点弱，写谱或做长片配乐要换工具。
- 大型工程与多插件链吃 CPU，缓冲与冻结要提前规划。
- 自动保存与版本历史省心，但大工程的历史文件会占不少空间。

## 替代与搭配

要影视配乐深度，Cubase 更合适；Mac 上一体化，Logic Pro 更省心；录音棚交换，Pro Tools 是共同语言。搭配修音工具、母带插件与任何 AU 或 VST3 效果器；循环素材来自哪个库都可以，关键在挑选与编辑。

## 上手路径

先学三件事：浏览器拖拽与事件编辑、图层 comping、母带页导出。配合「编组与总线」「母带与混音的分工」「响度表」读。

## 读者前提与学习目标

读前你需要知道混音与母带各管什么、总线与模板怎么省事，也知道 DAW 里一个事件是什么；不清楚时先读这里的编组与总线、母带与混音的分工两篇。学完这篇，你应该能回答：什么工作流适合 Studio One、什么情况下 Cubase 或 Pro Tools 更合适；怎么用拖拽、图层与编曲轨走完一首歌；以及母带页在交付 EP 时到底解决什么。文中数值都是起点或示例。

```image
{"src":"assets/images/prod-studio-one.svg","alt":"Studio One 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Studio One: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认版本分层是否含总线与母带页，别照着高版本教程选了低版本。
2. 从浏览器把鼓循环拖进工程，按拍对齐并切开事件（起点做法）。
3. 录人声与乐器，用图层 comping 挑出一条主轨。
4. 用和弦轨试转调，再把结果写回 MIDI 声部。
5. 用编曲轨排段落，在草稿板试另一种顺序而不动主工程。
6. 把各首混音导出到母带页，排成 EP，设曲间间隔与整体响度（起点）。
7. 导出成品与分轨；交给影视后期时只交分轨，别指望插件与自动化跟过去。

## 具体案例

用 groove-000006（138 BPM 流行鼓循环）搭骨架：拖进工程后按拍切事件，对照拖拽与网格的关系。用 mutopia-000001（人声加钢琴的短歌）走录音与 comping：图层挑完后接修音工具，听层次是否干净。用 oga-000001（三分钟管弦游戏配乐）试编曲轨重排：把段落换序后听多轨平衡有没有跟着乱。用 groove-000010（两分钟放克鼓循环）做长时间线编辑与导出：检查循环拼接处和最终分轨。四首都在实例清单里，可逐条回放复核。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 图层 comping 后只留一条 | 接缝更少、主唱更连贯 | 全程播放听接缝 |
| 编曲轨重排段落 | 结构变化更清楚 | 与原顺序对照 |
| 和弦轨转调写回 MIDI | 调性一致 | 听写回后的 MIDI 声部 |
| 曲间间隔调整 | EP 更连贯 | 连播两首 |
| 响度目标设起点 | 各首整体一致 | 看响度表 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 教程里的功能找不到 | 版本分层不同 | 核对版本再操作 |
| 影视后期只收到音频 | 没有通用交换格式 | 交分轨，并说明不含插件自动化 |
| 母带页打不开 | 入门版缺功能 | 升级版本或换工具 |
| 大工程卡顿 | 多插件链吃 CPU | 提高缓冲或冻结已定轨 |
| 冷门设备没有控制脚本 | 第三方生态较少 | 改用手动映射 |
| 历史文件占满磁盘 | 自动保存版本历史 | 定期清理旧版本 |

## 练习与验收标准

练习一：在 groove-000006 上用拖拽搭出八小节骨架，验收：事件对齐网格且切点没有空隙。练习二：在 mutopia-000001 上做图层 comping，验收：整段播放听不出拼接接缝。练习三：在 oga-000001 上用编曲轨换一次段落顺序，验收：结构更清楚且多轨平衡没有乱。三项通过，才算把这个单窗口流程跑通。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q e e q q e e","bpm":100,"label":"100 BPM 的流行骨架","label_en":"A pop skeleton at 100 BPM","hint":"先听四拍落点，再想哪一层该留白让主唱进来","hint_en":"Hear the four-beat pulse, then leave room for the vocal"}
```

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:mastering]]、[[instrument:software-synth]]。
:::

::: en
## What it lets you finish

Drag loops, plug-ins and presets from the browser and assemble the skeleton of a song in minutes. Record vocals and a band, comp with layers and fix pitch and timing with the integrated tuning tools. Reorder sections on an arranger track, or try a different arrangement on a scratch pad without disturbing the main song. Lay several mixes out as an EP on the Project page, setting gaps and overall loudness. Export a master, stems and a reference for picture, and save the tracks you reuse as a template so the next session does not start from zero. Batch-organise and export a live multitrack session in the same project.

## How it works

One window plus drag-and-drop is the core: audio, MIDI and presets in the browser land directly on the timeline or a track. Events and layers handle comping, while chord and arranger tracks handle structure. The Project page is a separate document from the song, reading the exported mixes of each song. Plug-ins run as AU and VST3. Vocabulary: event, layer, arranger track, scratch pad, Project page.

## Limits and traps

- There are fewer third-party templates and hardware control scripts than for Cubase or Logic, so an obscure device may have no dedicated support.
- There is no universal project interchange format; picture-post handoffs are usually stems, without plug-ins or automation.
- Editions differ sharply, and the entry tier lacks buses and the Project page, so tutorials often describe functions you do not have.
- The Project page is built for stereo masters; surround and immersive formats are not its ground.
- Notation and picture hit-points are weak, so scores and long-form scoring belong in another tool.
- Large sessions with many plug-in chains are CPU-hungry, so buffer size and freezing need planning.

## Alternatives and pairings

For picture-scoring depth, Cubase is the better fit. On a Mac, Logic Pro is the lower-friction all-in-one. For studio interchange, Pro Tools is the shared language. Pair it with tuning tools, mastering plug-ins and any AU or VST3 processor; the loop library matters less than how carefully you choose and edit.

## First three things to learn

Learn three things first: dragging from the browser into events, comping with layers, and exporting from the Project page. Read the entries on groups and buses, the split between mixing and mastering, and loudness metering.

## Reader prerequisites and learning goals

Before reading, you should know what mixing and mastering each handle, how buses and templates save work, and what an event is on a DAW timeline. If not, read the groups and buses and mixing-versus-mastering pages first. By the end you should be able to answer: which workflow fits Studio One and when Cubase or Pro Tools fits better; how to take one song through dragging, layers and an arranger track; and what the Project page actually solves when delivering an EP. All values are starting points or examples.

## Executable steps

1. Confirm the edition includes buses and the Project page before following a tutorial written for a higher tier.
2. Drag a drum loop from the browser, align it to the beat and split the event as a starting practice.
3. Record vocals and instruments, then comp a single lead track from layers.
4. Try a key change on a chord track and write the result back into the MIDI parts.
5. Lay out sections on an arranger track and try another order on the scratch pad without touching the main song.
6. Export each song's mix into the Project page, lay out an EP and set gaps and overall loudness as starting points.
7. Export a master and stems; for picture post, deliver stems only and do not expect plug-ins or automation to follow.

## Concrete cases

Use groove-000006 (a 138 BPM pop drum loop) to build a skeleton: drag it in and split events on the beat to see how dragging meets the grid. Use mutopia-000001 (a short song for voice and piano) for recording and comping: after choosing a comp, add tuning tools and listen for a clean result. Use oga-000001 (a three-minute orchestral game cue) to test the arranger track: reorder sections and see whether the balance holds. Use groove-000010 (a two-minute funk loop) for long-timeline editing and export: check the joins and the final stems. All four tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-studio-one-en.svg","alt":"Studio One 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Studio One: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| One comp after layer editing | Fewer seams, a more coherent lead | Play the whole take and listen for joins |
| Sections reordered on the arranger track | Clearer structure | Compare with the original order |
| Key change written back to MIDI | Consistent tonality | Listen to the written-back MIDI parts |
| Gap between songs adjusted | A more coherent EP | Play two songs back to back |
| Loudness target set as a starting point | Consistent overall level | Watch the loudness meter |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| A tutorial's feature is missing | Different edition tier | Verify the edition before following steps |
| Picture post receives audio only | No universal interchange format | Deliver stems and state that plug-ins and automation are absent |
| Project page will not open | Entry edition lacks it | Upgrade or use another tool |
| Large session stutters | Many plug-in chains cost CPU | Raise the buffer or freeze finished tracks |
| No control script for a device | Smaller third-party ecosystem | Map controls manually |
| History files fill the disk | Automatic version history | Clean up old versions regularly |

## Exercises and acceptance criteria

Exercise one: build an eight-bar skeleton by dragging on groove-000006. Pass when events align to the grid without gaps at the cuts. Exercise two: comp layers on mutopia-000001. Pass when no join is audible across the whole take. Exercise three: reorder sections on oga-000001. Pass when the structure is clearer and the balance still holds. All three mean the single-window workflow is running.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q e e q q e e","bpm":100,"label":"A pop skeleton at 100 BPM","label_en":"A pop skeleton at 100 BPM","hint":"Hear the four-beat pulse, then leave room for the vocal","hint_en":"Hear the four-beat pulse, then leave room for the vocal"}
```

## Related entries

See also: [[glossary:daw]], [[glossary:mastering]], [[instrument:software-synth]].
:::
