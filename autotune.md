---
id: autotune
site: prod
cat: C
order: 21
title: Auto-Tune（音高修正）
title_en: Auto-Tune (Pitch Correction)
summary: 实时把音高拉回音阶，速度决定是修音还是效果。
summary_en: Real-time tuning back to a scale, where the speed decides whether it corrects or becomes an effect.
level: standard
tags: [插件, 音高, 修音, 人声]
tags_en: [plugin, pitch, tuning, vocal]
alias: [Auto-Tune, Antares Auto-Tune, 修音, 音高修正, autotune]
tool_kind: plugin
tool_vendor: Antares
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [混音, 现场演出, 编曲]
tool_verified: 2026-10-30
links:
  - "[[glossary:pitch]]"
  - "[[instrument:popular-voice]]"
  - "[[instrument:voice]]"
instances:
  - mutopia-000795 | 福雷《梦后》，长句与颤音都明显，修正速度稍快就会听出机械感（C1）。
  - mutopia-000929 | 格里格《我爱你》，短句换气多，音高起点清楚，适合看逐句修正（C1）。
  - mutopia-000546 | 勃拉姆斯《萨福颂》，半音进行多，音阶设错会把经过音拉走（C1）。
  - mutopia-000522 | 贝多芬《欢乐颂》的声乐版本，旋律朴素，跑音位置容易定位（C1）。
sources:
  - Antares 官方产品页的实时修音、共振峰与音阶说明，参考公开资料。
  - 音高检测与共振峰补偿的常见做法；人声制作惯例是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 它能完成什么

- 把一条唱得不错的声乐轨修到可发布，不必重录。
- 在现场实时修正音高，监听里听到的就是修过的声音。
- 用极快的修正速度做刻意的电音效果，当成编曲的一部分。
- 给说唱与念白做音高轮廓的微调，不改节奏。
- 单独移动共振峰，改变声音的粗细而不改音高。
- 用 MIDI 控制目标音高，做和声或机器人式的跟唱。

## 读者前提与学习目标

开始前只需要分清两件事：修正速度决定音高多快到位，音阶决定哪些音算对。两者配合不好，修出来的声音比跑音更明显。本节提到的速度、音阶与延迟数字都是起点和示例，用来建立尺度感，不是固定设置。读完应做到四件事：说清慢速与快速各自保留或抹掉什么；按段落设置音阶并处理转调；在共振峰与齿音上做后续修正；把现场监听的延迟算进总延迟。你不需要先学完声学，只要知道一段人声通常是单声部、颤音和滑音都带着信息就够。

## 它怎么工作

插件先检测输入的基本频率，把它和设定的音阶比较，算出偏差，再用变调算法把声音移回目标。修正速度决定多快到位：慢速保留颤音与滑音，快速会把它们抹平。共振峰控制让人在移调后仍保持原来的声道特征；Humanize 让到达目标的过程不那么整齐。音阶可以手设，也可以由 Auto-Key 一类工具从素材里分析。它假设输入是单声部的。检测窗口短，快速转音会被当成两个音，必要时手画音高曲线。

## 边界与坑

- 只处理单声部。合唱、和弦与带强烈伴奏的素材会让检测跳音，修出奇怪的滑音。
- 颤音很宽或气声很重的段落，检测容易抓错周期，宁可分段处理也不要一路加速。
- 音阶设错会把经过音与装饰音拉走；转调段落要分段换音阶。
- 极端移调会改变齿音与气声的比例，修完要重做齿音处理。
- 实时模式有延迟，现场监听要把它算进总延迟，否则唱的人会觉得拖。
- 授权依赖 iLok 账户与激活，换机器或协作前要先把授权迁移。

```image
{"src":"assets/images/prod-autotune.svg","alt":"Auto-Tune（音高修正）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Auto-Tune (Pitch Correction): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认素材是单声部，把强伴奏或其他人声去掉，只听要修的这一条。
2. 设定音阶；不确定时由工具分析，再人工核对转调处是否需要分段。
3. 从一个较慢的修正速度起点开始，听颤音与滑音还剩多少，再逐步加快。
4. 按乐句分段处理，音阶随转调分段更换，不要一条设置走完全曲。
5. 检查共振峰：移调后声音粗细是否变了，再用共振峰让它回到原来的声道特征。
6. 修完再接去齿音与压缩，极端移调后齿音与气声的比例要重新听。
7. 现场使用时把插件延迟算进返听总延迟，先小规模试再上演出。
8. 换机器或协作前先确认授权迁移，避免到现场才发现不可用。

## 替代与搭配

Melodyne 更适合逐音精细编辑与多声部素材；Waves Tune Real-Time 偏现场；Graillon 有免费档可先试。它常与去齿音、压缩串联：先修音高，再管动态与齿音。需要改时值就不要用它，换能编辑音符的工具。

## 具体案例

用本页四首实例做一次可核查的分段对照：mutopia-000795 是福雷《梦后》，长句与颤音都明显，修正速度稍快就会听出机械感；mutopia-000929 是格里格《我爱你》，短句换气多、音高起点清楚，适合看逐句修正；mutopia-000546 是勃拉姆斯《萨福颂》，半音进行多，音阶设错会把经过音拉走；mutopia-000522 是贝多芬《欢乐颂》的声乐版本，旋律朴素，跑音位置容易定位。可核查的动作是：先在最后一首上定位跑音，再到第二首上练逐句分段，最后用前两首检查颤音与经过音。四首都列在本页实例里，可以在库中回听核查；这里不给定任何音高测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 经过音与装饰音被拉走 | 音阶设错或转调没分段 | 核对调性，在转调处换音阶 |
| 颤音被抹平成机器声 | 修正速度太快 | 放慢速度，逐句听颤音是否回来 |
| 起音被当成两个音、出现滑音 | 检测窗口短，快速转音被误读 | 分段处理，必要时手画音高曲线 |
| 气声段落检测乱跳 | 气声太重抓错周期 | 宁可分段处理，也不要一路加速 |
| 移调后齿音刺耳 | 齿音与气声比例变了 | 修完重做去齿音，再听一次 |
| 现场监听觉得拖 | 实时模式延迟没算进总延迟 | 测量总延迟并调整返听 |
| 换机器后插件不可用 | 授权没有迁移 | 协作或演出前先迁移授权 |

## 上手路径

先学音阶与修正速度的配合，再学共振峰的作用，最后学分段处理转调。配合「音高」「流行唱法」「人声」三篇读。

```audiolab
{"type":"instrument","gm":"Voice Oohs","synth":"vocal","phrase":["G3","A3","B3","D4","B3","A3","G3"],"label":"一条待修的声乐线","label_en":"A vocal line to tune","hint":"先听每个音的起音，再想慢速修音会留下多少滑音","hint_en":"Hear the onset of each note first, then imagine how much glide a slow retune leaves behind"}
```
## 练习与验收标准

练习一：在 mutopia-000522 上定位跑音，写出你设的音阶与速度起点。验收标准是能说清为什么先把音阶设对再谈速度。

练习二：用 mutopia-000929 做逐句分段，记录换气处如何处理。验收标准是能指出接缝处没有留下不自然的滑音。

练习三：在 mutopia-000795 上比较快与慢两种修正速度，写出颤音的变化。验收标准是能用颤音是否被保留作判断，而不是只写速度数值。

练习四：用 mutopia-000546 检查经过音，再做一次去齿音复核。验收标准是能说明音阶设错与齿音比例变化是两类不同问题。

## 相关条目

进一步对照：[[glossary:pitch]]、[[instrument:popular-voice]]、[[instrument:voice]]。
:::

::: en

```image
{"src":"assets/images/prod-autotune-en.svg","alt":"Auto-Tune（音高修正）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Auto-Tune (Pitch Correction): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What it lets you finish

- Bring a well-sung vocal take to release quality without recording it again.
- Correct pitch in real time on stage, so the monitors carry the tuned voice.
- Use a very fast retune as a deliberate vocal effect inside the arrangement.
- Nudge the pitch contour of a rap or spoken phrase without touching its timing.
- Shift formants alone to make a voice thicker or thinner without changing pitch.
- Drive target pitches from MIDI for harmonies or a robotic follow.

## Prerequisites and learning goals

Before starting, separate two things: retune speed decides how fast pitch arrives, and the scale decides which notes count as correct. A bad pairing is more obvious than the original tuning error. The speed, scale and latency values here are starting points and examples for scale, not fixed settings. By the end you should be able to do four things: say what slow and fast settings keep or erase; set the scale by section and handle modulations; fix formants and sibilance after tuning; and count live monitoring latency into the total. You do not need acoustics first — knowing that a vocal is usually monophonic and that vibrato and glides carry information is enough.

## How it works

The plugin detects the incoming fundamental, compares it with the chosen scale, calculates the error, and pitch-shifts the signal back to target. Retune speed sets how quickly it arrives: slow settings keep vibrato and glides, fast settings erase them. Formant control preserves the vocal tract character after shifting, and a humanise control makes the arrival less uniform. The scale can be set by hand or analysed from the material by a companion tool. It assumes a monophonic input. The detection window is short, so a fast turn can read as two notes and may need a drawn pitch curve.

## Limits and traps

- It handles one voice only. Choirs, chords and material with strong backing confuse detection and produce odd glides.
- Wide vibrato and breathy passages are easy to misread, so process in sections rather than speeding up the whole take.
- A wrong scale pulls passing tones and ornaments off course; modulate sections need their own scale.
- Extreme shifts change the balance of sibilance and breath, so the de-esser pass has to be redone afterwards.
- Real-time mode adds latency, and live monitoring must count it in or the singer feels dragged.
- Authorisation depends on an iLok account and activation, so migrate it before changing machines or collaborating.

## Executable steps

1. Confirm the material is monophonic: remove strong backing and other voices, then listen to the line alone.
2. Set the scale; analyse it with a tool if unsure, then check by hand whether modulations need separate sections.
3. Start from a slower retune setting, hear how much vibrato and glide remain, then increase gradually.
4. Process phrase by phrase, changing the scale at modulations instead of using one setting for the whole song.
5. Check formants: after shifting, has the voice's thickness changed, and can formant control bring back the original tract character?
6. After tuning, add de-essing and compression; extreme shifts change the balance of sibilance and breath, so listen again.
7. For live use, count the plug-in latency into the total and test at small scale before a show.
8. Confirm authorisation migration before changing machines or collaborating, so it is still available at the venue.

## Alternatives and pairings

Melodyne suits detailed note-by-note work and polyphonic material. Waves Tune Real-Time leans toward live use. Graillon has a free tier for trying the approach. Auto-Tune usually runs before de-essing and compression: fix pitch, then manage dynamics and sibilance. If timing needs changing, this is the wrong tool; use one that edits notes.

## A concrete case

Use the four instances for a verifiable section-by-section comparison: mutopia-000795, Fauré's after a dream, has long lines and clear vibrato, so too fast a retune becomes mechanical; mutopia-000929, Grieg's I love thee, has many short breaths and clear pitch starts, ideal for phrase-by-phrase work; mutopia-000546, Brahms's Sapphic Ode, has many chromatic notes, so a wrong scale pulls passing tones away; mutopia-000522, a vocal version of Beethoven's Ode to Joy, has a plain melody where tuning errors are easy to locate. The verifiable action is to locate errors first on the last one, practise sectioning on the second, then check vibrato and passing tones on the first two. All four are listed in this page's instances and can be re-listened to in the library; no pitch measurement figures are given.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Passing tones and ornaments are pulled away | Wrong scale, or no section at a modulation | Check the key and change scale at the modulation |
| Vibrato is flattened into a machine | Retune speed too fast | Slow down and listen phrase by phrase for vibrato's return |
| An onset is read as two notes and glides | Short detection window misreads a fast turn | Process in sections or draw a pitch curve by hand |
| Detection jumps on breathy passages | Too much breath confuses the period | Split the passage instead of speeding up the whole take |
| Sibilance stings after shifting | The sibilance-to-breath balance changed | De-ess after tuning and listen again |
| Monitoring feels late on stage | Real-time latency was not counted in the total | Measure total latency and adjust the cue mix |
| The plug-in is unavailable on another machine | Authorisation was not migrated | Migrate it before collaborating or performing |

## First three things to learn

Learn scale against retune speed, then what formant control does, then how to split a take at modulations. Read the site's pages on pitch, popular voice and the voice alongside it.

```audiolab
{"type":"instrument","gm":"Voice Oohs","synth":"vocal","phrase":["G3","A3","B3","D4","B3","A3","G3"],"label":"一条待修的声乐线","label_en":"A vocal line to tune","hint":"先听每个音的起音，再想慢速修音会留下多少滑音","hint_en":"Hear the onset of each note first, then imagine how much glide a slow retune leaves behind"}
```
## Exercises and acceptance criteria

Exercise one: locate tuning errors on mutopia-000522 and write down your scale and starting retune speed. The acceptance criterion is explaining why the scale must be right before speed matters.

Exercise two: section mutopia-000929 phrase by phrase and record how breaths were handled. The acceptance criterion is that no unnatural glide is left at a join.

Exercise three: compare fast and slow retune on mutopia-000795 and write down the change in vibrato. The acceptance criterion is using preserved vibrato as evidence rather than only listing speed values.

Exercise four: check passing tones on mutopia-000546 and then re-check sibilance. The acceptance criterion is telling a wrong scale apart from a changed sibilance balance.

## Related entries

See also: [[glossary:pitch]], [[instrument:popular-voice]], [[instrument:voice]].
:::
