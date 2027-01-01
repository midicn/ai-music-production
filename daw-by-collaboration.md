---
id: daw-by-collaboration
site: prod
cat: C
order: 49
title: 按协作与工程交换选
title_en: Choosing a DAW by Collaboration and Exchange
summary: 先定哪些东西必须可改，再选交换格式与宿主，而不是先买软件。
summary_en: Decide what must stay editable first, then pick the interchange format and the host that supports it.
level: standard
tags: [协作, 交换, AAF, 交付]
tags_en: [collaboration, interchange, AAF, delivery]
alias: [按协作选 DAW, 工程交换, AAF 交付, 协作选型]
links:
  - "[[glossary:daw]]"
  - "[[glossary:stems]]"
  - "[[glossary:automation]]"
instances:
  - openscore-000001 | 人声与钢琴的艺术歌曲，谱面与音频都要交给别人，是乐谱交换的参照
  - oga-000004 | 分层战斗曲，层与层要分开交，是分轨交换的参照
  - musicnet-000248 | 木管五重奏，五份分谱各自独立，是多方交付的参照
  - mutopia-000789 | 人声与钢琴的叙事小品，速度与力度变化多，是交换后要不要重建的参照
sources:
  - AAF、OMF 与 MusicXML 能携带的内容——依据来自 DAW 与制谱文档。
  - 声像法则、采样率与时间码对交换的影响，对照后期流程资料整理。
tool_kind: guide
tool_vendor: —
tool_form: 流程
tool_platforms: [通用]
tool_price: 不适用
tool_jobs: [选型, 协作]
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
协作选型的第一步不是选软件，而是问对方拿到工程要改什么。只改平衡，给分轨；要挪片段，给交换格式；要改音符，给乐谱文件。答案不同，宿主也不同。

## 要判断什么

先问对方要改到哪一层：平衡、时值、音符还是触发逻辑。再问版本与插件：有没有同款宿主、同大版本、同插件。最后问交付介质：文件多大、能否嵌入媒体、用什么盘传。

## 读者前提与学习目标

开始前只需要先问一个问题：对方拿到工程到底要改什么。只改平衡，给分轨；要挪片段，给交换格式；要改音符，给乐谱文件。本节提到的格式、采样率与时间码都是起点和示例，用来建立尺度感，不是固定规格。读完应做到四件事：按修改深度反推交换格式；说清 AAF 带不走什么；做一次空工程交换测试；把版本、帧率与起点写成双方确认的一页。你不需要先学完后期流程，只要知道交换的是数据不是意图就够。

## 选择表

交影视后期，用 Pro Tools 的 AAF 导出，保留片段位置、音量与淡变；与编曲或作曲交换，用 MusicXML，Dorico、Sibelius 与 MuseScore 都读得动；与远程混音师交换，用分轨加时间码，统一 48 kHz、24 bit，并从 0:00 开始；与游戏团队交换，用 Wwise 或 FMOD 的工程与 bank 版本，附事件表；现场交接，用工程副本、场景列表与备份机。

## 三种情形

短片交声音后期：在 Cubase 或 Logic Pro 里把音乐并轨，导出 AAF 加参考视频，确认起始时间码与帧率，附一份音乐提示表。跨国编曲：主旋律用 MusicXML 交给 Dorico 或 Sibelius 出谱，音频走分轨，别传整个工程。游戏更新：Wwise 工程与 Unity 插件版本一起锁，事件改名要同步表。

```image
{"src":"assets/images/prod-daw-by-collaboration.svg","alt":"按协作与工程交换选的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Choosing a DAW by Collaboration and Exchange: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先问对方要改到哪一层：平衡、时值、音符还是触发逻辑，再决定交什么。
2. 再问版本与插件：有没有同款宿主、同大版本、同插件，缺一项就先说明。
3. 约定采样率、位深、时间码起点与帧率，让双方在同一份一页说明上签字。
4. 选格式：影视后期用 AAF，编曲交换用 MusicXML，远程混音用分轨加时间码，游戏用工程与 bank 版本加事件表。
5. 做一次空工程交换测试：一段音乐、一条对白、一个淡变，导出后再导入，逐项比对。
6. 按测试结果补交说明：哪些插件、自动化与映射没有过去，需要对方重建什么。
7. 现场交接附工程副本、场景列表与备份机，不只发一个文件。
8. 云盘只传归档副本，不在同步目录里直接编辑工程，避免冲突损坏二进制文件。

## 边界与坑

- 插件与自动化基本带不走，AAF 只保留基础音量与淡变。
- 声像法则不同，导入后平衡会变，要重新对一遍。
- OMF 是旧格式，长工程与嵌入媒体容易出问题，优先 AAF。
- 采样率与时间码不一致，整条会偏移，交付前双方确认。
- 工程版本不同，打开会提示缺失或静默替换。
- 云盘同步工程时，二进制文件冲突会损坏工程。

## 具体案例

用本页四首实例对应四种可核查的交接：openscore-000001 是人声与钢琴的艺术歌曲，谱面与音频都要交给别人，是乐谱交换的参照；oga-000004 是分层战斗曲，层与层要分开交，是分轨交换的参照；musicnet-000248 是木管五重奏，五份分谱各自独立，是多方交付的参照；mutopia-000789 是人声与钢琴的叙事小品，速度与力度变化多，是交换后要不要重建的参照。核查动作是：先在第三首上确认分谱独立可用，再用第二首走分轨，用第一首走 MusicXML，最后用第四首检查速度与力度有没有在交换后重建。四首都列在本页实例里，可以在库中回听核查；这里不声称任何格式能带走全部信息。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 对面只剩位置与电平 | AAF 不带插件、自动化与映射 | 交前做空工程测试并附重建说明 |
| 导入后平衡变了 | 两边声像法则不同 | 用参照重新对一遍声像与电平 |
| 长工程导入出错 | OMF 老旧、嵌入媒体易出问题 | 优先 AAF，并拆成较短段落交付 |
| 整条素材时间偏移 | 采样率或时间码不一致 | 交付前双方确认起点、帧率与采样率 |
| 打开后提示缺失或被静默替换 | 工程版本不同 | 统一版本，附一份插件与素材清单 |
| 云盘里工程损坏 | 同步冲突发生在二进制文件上 | 归档后再传，不在同步目录直接编辑 |
| 交接后对方无从下手 | 只发了工程没有说明 | 附场景列表、事件表与一页说明 |

## 怎么开始

先做一次空工程交换测试：一段音乐、一条对白、一个淡变，走完导出与导入再正式交付。读这里的工程交换格式、协作与工程交付、Stems 交付三页。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","B4","A4","G4","E4","D4"],"label":"一段要被别人接着改的素材","label_en":"Material someone else has to keep editing","hint":"听句尾有没有留出余地，再想交换后哪一处最难重建","hint_en":"Hear whether the phrase leaves room, then judge what would be hardest to rebuild after the handoff"}
```
## 练习与验收标准

练习一：为 openscore-000001 做一次 MusicXML 交换测试，确认谱面与音频都能打开。验收标准是能列出对方需要重建的部分。

练习二：用 oga-000004 走一次分轨交付，核对起点与采样率。验收标准是导入后没有时间偏移，分层仍然独立。

练习三：用 musicnet-000248 做多方分谱交付，再拿 mutopia-000789 检查速度与力度。验收标准是能说明哪一项交换后必须重建。

练习四：为一版真实交付写一页确认单，含版本、插件、帧率与起点。验收标准是另一团队照单能复核全部四项。

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:stems]]、[[glossary:automation]]。
:::

::: en
The first step in choosing for collaboration is not choosing software. It is asking what the other person must change. Balance only, send stems. Move clips, send an interchange file. Change notes, send a score. Each answer points to a different host.

## What you are deciding

Ask how deep the other side must edit: balance, timing, notes or trigger logic. Ask about versions and plug-ins: same host, same major version, same plug-ins. Ask about delivery media: file size, embedded or referenced audio, and which drive carries it.

## Prerequisites and learning goals

Start with one question: what does the other person actually need to change? Balance only, send stems. Move clips, send an interchange file. Change notes, send a score. The formats, sample rates and timecode values here are starting points and examples for scale, not fixed specifications. By the end you should be able to do four things: infer the format from the depth of edit; say what AAF leaves behind; run an empty-session exchange; and write a one-page confirmation of version, frame rate and time origin. You do not need post-production first — knowing that you exchange data, not intent, is enough.

## The decision table

For picture post, export AAF from Pro Tools, keeping clip positions, levels and fades. For arranging and composition, use MusicXML, which Dorico, Sibelius and MuseScore all read. For a remote mixer, send stems with timecode, all at 48 kHz and 24 bit, starting at 0:00. For a game team, exchange Wwise or FMOD projects and bank versions with an event list. For a stage handoff, supply a project copy, a scene list and a spare machine.

## Three cases

A short film to sound post: bounce the music in Cubase or Logic Pro, export AAF plus a reference video, confirm start timecode and frame rate, and attach a music cue sheet. A co-arranger abroad: send the melody as MusicXML for Dorico or Sibelius to engrave, send audio as stems, and never send the whole project. A game update: lock the Wwise project and the Unity plug-in version together, and update the event table when names change.

## Executable steps

1. Ask how deep the edit goes: balance, timing, notes or trigger logic, then decide what to send.
2. Ask about versions and plug-ins: same host, same major version, same plug-ins; flag anything missing.
3. Agree on sample rate, bit depth, time origin and frame rate, and put them in a one-page note both sides confirm.
4. Choose the format: AAF for picture post, MusicXML for arranging, stems with timecode for a remote mixer, project and bank versions plus an event list for games.
5. Run an empty-session exchange: one cue, one dialogue line, one fade, exported and reimported with a point-by-point comparison.
6. Add a note based on the result: which plug-ins, automation and maps did not travel and what must be rebuilt.
7. For a stage handoff, supply a project copy, a scene list and a spare machine, not just a single file.
8. Use cloud storage for archived copies only; never edit a live project inside a sync folder, where conflicts corrupt binary files.

## Limits and traps

- Plug-ins and automation rarely travel; AAF keeps basic level and fades only.
- Pan law differs, so the balance shifts on import and must be checked again.
- OMF is an old format; long sessions and embedded media break easily, so prefer AAF.
- A sample-rate or timecode mismatch shifts everything; both sides confirm before delivery.
- Different project versions produce missing items or silent substitutions on open.
- Cloud sync of a live project can corrupt binary files on a conflict.

## A concrete case

Map the four instances to four verifiable handoffs: openscore-000001 is an art song with voice and piano where both score and audio go to someone else, the score-exchange reference; oga-000004 is a layered battle cue whose layers must be delivered separately, the stem reference; musicnet-000248 is a woodwind quintet with five independent parts, the multi-party delivery reference; mutopia-000789 is a narrative piece with many tempo and dynamic changes, the reference for deciding what must be rebuilt after exchange. The verifiable action is to confirm independent parts on the third, run stems on the second, MusicXML on the first, and check tempo and dynamics on the fourth. All four are listed in this page's instances and can be re-listened to in the library; this entry makes no claim that any format carries everything.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Only positions and levels arrive | AAF does not carry plug-ins, automation or maps | Run an empty-session exchange and attach rebuild notes |
| The balance changes on import | Pan law differs between systems | Re-check pan and level against a reference |
| A long session fails to import | OMF is old and embedded media breaks easily | Prefer AAF and split into shorter passages |
| The whole asset shifts in time | Sample rate or timecode mismatch | Confirm origin, frame rate and sample rate before delivery |
| Missing items or silent substitutions on open | Project versions differ | Agree on a version and attach a plug-in and material list |
| A cloud-synced project is corrupted | A sync conflict hit a binary file | Archive before transfer and never edit inside the sync folder |
| The other side cannot start | Only the project file was sent | Attach a scene list, event table and one-page note |

```image
{"src":"assets/images/prod-daw-by-collaboration-en.svg","alt":"按协作与工程交换选的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Choosing a DAW by Collaboration and Exchange: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to start

Run an empty-session exchange first: one music cue, one dialogue line, one fade, exported and imported before the real delivery. Read Session Interchange Formats, Collaboration and Handoff, and Delivering Stems alongside.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","B4","A4","G4","E4","D4"],"label":"Material someone else has to keep editing","label_en":"Material someone else has to keep editing","hint":"Hear whether the phrase leaves room, then judge what would be hardest to rebuild after the handoff","hint_en":"Hear whether the phrase leaves room, then judge what would be hardest to rebuild after the handoff"}
```
## Exercises and acceptance criteria

Exercise one: run a MusicXML exchange for openscore-000001 and confirm score and audio both open. The acceptance criterion is listing what the other side must rebuild.

Exercise two: deliver stems for oga-000004 and check origin and sample rate. The acceptance criterion is no time shift after import and layers still independent.

Exercise three: deliver separate parts for musicnet-000248, then check tempo and dynamics on mutopia-000789. The acceptance criterion is naming which item must be rebuilt after exchange.

Exercise four: write a one-page confirmation for a real delivery with version, plug-ins, frame rate and time origin. The acceptance criterion is that another team can verify all four from your note.

## Related entries

See also: [[glossary:daw]], [[glossary:stems]], [[glossary:automation]].
:::
