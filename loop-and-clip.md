---
id: loop-and-clip
site: prod
cat: B2
title: 循环与片段
title_en: Loops and Clips
summary: 循环决定重复哪一段，片段决定这段装什么。
summary_en: A loop decides which range repeats, while a clip decides what that range contains.
level: core
tags: [音序, 循环, 片段, 编排]
tags_en: [sequencing, loop, clip, arrangement]
alias: [循环, 片段, 循环区间, loop, clip, loop region]
links:
  - "[[glossary:sequence]]"
  - "[[glossary:daw]]"
  - "[[glossary:tempo]]"
instances:
  - oga-000009 | 半分钟的海滩场景配乐，短到能整段反复
  - groove-000035 | 三十秒的爵士放克过门，接缝处最容易听出问题
  - groove-001103 | 迪斯科循环，四拍结构适合按小节回卷
sources:
  - 工程循环与片段循环的差别——依据来自 DAW 文档。
  - 循环接缝的尾音与渲染处理，对照数字音频工作流惯例整理。
  - "https://en.wikipedia.org/wiki/Special:Search?search=Loops%20and%20Clips · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
循环决定重复哪一段，片段决定这一段里装什么，两者常被混为一谈。把它们分开，重复就成了可编辑的结构；混在一起，导出时就会出现接缝被裁掉、尾音消失这类问题。

## 读者前提与学习目标

读这一条前，应已知道时间线上的小节与拍号，也用过某种音序器或 DAW 的循环播放。不必熟悉某一款软件的具体按钮，但要能区分「播放头走到哪里回头」与「一个片段自己重复几次」。读完应能做到：说清工程循环点与片段循环点各自由谁带着走；把循环边界落在小节线上并留出尾音；导出前确认渲染范围，避免接缝被裁掉。相关术语可回查 [[glossary:sequence]] 与 [[glossary:tempo]]。

## 难在哪

八小节副歌要重复十六遍，逐段复制既费事又容易漏改。循环与片段让重复成为结构，而不是体力活。

真正的难点不在重复本身，而在重复之后还要改。逐段复制的版本，改一处要改十六处；用共享片段的版本，改一次全跟着变。这个差别在编曲后期才显出来：当客户要求副歌的第三遍加一层，共享结构能让你只改一个引用，而复制结构只能从头再来。

## 背后的机制

循环是时间线上的一个区间，播放头到终点就跳回起点；片段是容器，装着音符或音频，可以独立复制、裁剪与再循环。片段内的循环点与工程循环点是两套设置，前者跟着片段走，后者跟着播放头走。

两套循环点之所以容易混，是因为它们在界面上的图标往往相似。判断方法很简单：把片段拖到时间线的另一个位置，如果循环点跟着走，那是片段循环；如果循环点留在原地，那是工程循环。理解这一点，才能解释为什么同样的片段在不同工程里表现不同。

```image
{"src":"assets/images/prod-loop-and-clip.svg","alt":"循环与片段的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Loops and Clips: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先把循环起止落在小节线上，长度取四或八的倍数，起点可设为四小节。
2. 把要重复的乐句做成片段，检查片段内是否还有自己的循环点，避免双层循环。
3. 复制片段时选共享副本，改一处确认所有引用一起变。
4. 在接缝处留出释放尾音，混响与延迟不设零，让回卷时仍有延续。
5. 用循环点前后各留一小节的范围试听，检查咔哒声、尾音截断与律动断拍。
6. 导出前把循环渲染成完整长度，确认渲染范围包含接缝之后的尾音。
7. 最后把渲染结果整段听一遍，而不是只听循环区间内。

## 旋钮与做法

循环起止落在小节线上，长度取四或八的倍数；片段复制用共享副本，改一处即全改；循环接缝处留出释放尾音，混响与延迟不设零；导出前把循环渲染成完整长度，避免接缝被裁掉。

这几条做法围绕同一个目标：让接缝不发生。落在小节线上是为了让回卷与拍号对齐；留尾音是为了让上一个循环的自然衰减不被下一个音头切断；渲染成完整长度是为了让导出文件里真的包含这段衰减。少做其中任何一步，循环在编辑时听着没问题，导出后却会露出破绽。

## 具体案例

oga-000009 是半分钟的海滩场景配乐，短到能整段反复。它适合练习把整个段落当成一个循环单元，检查长尾音能否顺利接回开头。groove-000035 是三十秒的爵士放克过门，接缝处最容易听出问题，用来检验咔哒声与律动断拍最合适。

groove-001103 是迪斯科循环，四拍结构适合按小节回卷，可用来练习把循环边界落在小节线上并听回卷是否稳。三条素材都在库中有真实 ID，可按 ID 检索核对；它们提供的是可循环的配乐与节奏素材，不是已经设置好循环点的工程文件。

## 耳朵要抓的点

听接缝有没有咔哒声，尾音是否被切断，律动是否在回卷时断一拍。把循环点前后各留一小节，更容易听出问题。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"可循环的短句","label_en":"A phrase made to loop","hint":"听结尾能否直接接回开头","hint_en":"Hear whether the end returns to the start"}
```

听结尾能否直接接回开头。这是合成演示，没有真实录音的房间尾音，所以它练的是对「接得顺不顺」的注意力。听的时候特别留意最后一音的衰减：如果它在回卷处被硬切，换成带尾音的素材再听一次，差别会更明显。

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 接缝有咔哒声 | 循环点是否落在波形非零处、尾音是否被切断 | 把边界移到小节线，留出释放尾音 |
| 导出后尾音消失 | 渲染范围是否止于循环终点 | 渲染成完整长度，包含终点之后 |
| 回卷时律动断一拍 | 循环长度是否与拍号对齐 | 改用四或八小节的长度 |
| 改一处其他副本没变 | 复制时是否用了独立副本 | 改用共享副本，重新复制 |
| 片段循环与工程循环打架 | 两套循环点是否同时生效 | 关掉其中一层，只留需要的那套 |
| 混响在回卷处突然消失 | 延迟与混响是否被设为零或尾音太短 | 保留混响尾音，延长释放时间 |

## 容易弄错的

循环不等于精确复制，带尾音的片段回卷时会重叠。片段循环也不会真的生成新事件，导出前要确认渲染范围。

还有一点容易被忽略：共享副本意味着所有引用一起变。如果你只想在第三遍加一层，直接改共享片段会让所有遍数都变，这时要先「制作独立」再改。共享与独立不是非此即彼，而是按需要切换的两种状态。

## 练习与验收标准

做三个练习。第一，做一个四小节循环，故意把边界放在小节中间，听咔哒声，再移到小节线上重听。第二，用共享副本复制四次，改一次确认四处一起变，然后制作独立副本再改一次，确认只影响一处。第三，把同一循环分别按「止于循环终点」和「完整长度」渲染，对比尾音是否保留。

验收标准是：能说清工程循环点与片段循环点分别由谁带着走；能列出让接缝消失的三件事——小节线、释放尾音、完整渲染；遇到咔哒声、尾音消失或律动断拍，能分别定位到边界位置、渲染范围与拍号对齐中的某一处。做到这三点，循环与片段就从「按播放键」变成了可控的编排结构。
:::

::: en
A loop decides which passage repeats, while a clip decides what that passage contains, and the two are often confused. Keep them apart and repetition becomes an editable structure; mix them up and you get a trimmed seam or a vanished tail on export.

```image
{"src":"assets/images/prod-loop-and-clip-en.svg","alt":"循环与片段的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Loops and Clips: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know about bars and time signatures on a timeline and have used a sequencer or a DAW's loop playback. You need not know the exact buttons of any one program, but you should be able to separate "where the playhead turns around" from "how many times a clip repeats itself". By the end you should be able to: say whether the project loop point or the clip loop point travels with what; place loop boundaries on bar lines and leave a release tail; and confirm the render range before export so the seam survives. Revisit [[glossary:sequence]] and [[glossary:tempo]] for terminology.

## Where it gets hard

An eight-bar chorus must repeat sixteen times, and copying it section by section is slow and easily inconsistent. Loops and clips make repetition a structure rather than labour.

The real difficulty appears after the repetition, when something has to change. With copied sections, one edit becomes sixteen; with shared clips, one edit propagates everywhere. The difference shows up late in arrangement: when a client wants one extra layer in the third chorus, a shared structure lets you change a single reference, while a copied one sends you back to the beginning.

## The mechanism

A loop is a range on the timeline; playback jumps back at its end. A clip is a container holding notes or audio that can be copied, trimmed and looped on its own. Clip loop points and project loop points are separate: one travels with the clip, the other with the playhead.

The two are easy to confuse because their icons often look alike. A simple test tells them apart: drag the clip to another position on the timeline. If the loop point moves with it, that is a clip loop; if it stays put, that is the project loop. Understanding this explains why the same clip behaves differently in different sessions.

## Actionable steps

1. Put the loop boundaries on bar lines and use a length of four or eight bars; four is a sensible starting point.
2. Turn the phrase to be repeated into a clip and check whether it carries its own loop point, to avoid double looping.
3. Copy clips as shared instances so one edit changes all references.
4. Leave release tails at the seam and never set reverb or delay to zero, so the wrap keeps a sense of continuity.
5. Audition a range with one bar on each side of the loop and check for clicks, cut tails and a lost beat.
6. Render the loop to full length before export so the file actually contains the tail after the seam.
7. Finally listen to the rendered result end to end, not only inside the loop range.

## Settings and practice

Place loop boundaries on bar lines and use lengths of four or eight bars. Copy clips as shared instances so one edit changes all. Leave release tails at the seam and never set reverb or delay to zero. Render the loop to full length before export so the seam survives.

These practices share one goal: making the seam disappear. Bar lines align the wrap with the metre; the release tail keeps the previous note's decay from being cut by the next attack; full-length rendering makes sure the exported file really contains that decay. Skip any one and a loop that sounds fine while editing will show its flaw after export.

## Concrete cases

oga-000009 is a half-minute beach-scene cue, short enough to repeat as a whole. It suits practising treating an entire passage as one loop unit and checking whether a long tail can still return to the start. groove-000035 is a thirty-second jazz-funk turnaround whose seam is the most likely place for problems, ideal for checking clicks and a dropped beat.

groove-001103 is a disco loop whose four-beat structure suits bar-aligned wrapping; use it to place boundaries on bar lines and hear whether the wrap stays steady. All three have real library IDs and can be checked by ID; they supply loopable music and rhythm material, not session files with loop points already set.

## What the ear catches

Check for a click at the seam, a cut tail, or a lost beat when playback wraps. One bar on each side of the loop makes faults easier to hear.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5"], "label": "A phrase made to loop", "label_en": "A phrase made to loop", "hint": "听结尾能否直接接回开头", "hint_en": "Hear whether the end returns to the start"}
```

Hear whether the end returns to the start. This is a synthesis demo with no real room tail, so it trains attention to smoothness rather than anything about a specific recording. Listen closely to the decay of the last note: if it is hard-cut at the wrap, try material with a real tail and the difference becomes obvious.

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Click at the seam | Boundary at a non-zero waveform point, tail cut? | Move the boundary to a bar line, leave a release tail |
| Tail vanishes after export | Render range stopped at the loop end | Render full length, including what follows the end |
| Beat dropped at the wrap | Loop length not aligned with the metre | Use a four- or eight-bar length |
| One copy does not follow an edit | Independent copies used | Use shared instances and copy again |
| Clip and project loops fight | Both loop layers active at once | Disable one layer and keep only the one you need |
| Reverb disappears at the wrap | Reverb or delay set to zero, tail too short | Keep the reverb tail and lengthen the release |

## Common misunderstandings

A loop is not an exact copy; clips with tails overlap when they wrap. Clip looping does not create new events either, so confirm the render range before export.

Another easy oversight: shared instances mean all references change together. If you want an extra layer only in the third pass, editing the shared clip changes every pass, so you must "make unique" first. Shared and independent are not opposites but two states to switch between as needed.

## Exercises and acceptance criteria

Run three exercises. First, make a four-bar loop, deliberately place the boundary mid-bar, hear the click, then move it to the bar line and listen again. Second, copy a shared clip four times, change one and confirm all four change, then make one unique and change it again to confirm only that copy changes. Third, render the same loop twice, once stopping at the loop end and once at full length, and compare whether the tail survives.

The acceptance criteria are these: you can say which entity carries each loop point; you can name the three things that remove a seam — bar line, release tail and full render; and you can locate a click, a vanished tail and a dropped beat respectively in boundary position, render range and metre alignment. Reach that point and loops and clips stop being a play button and become a controllable arrangement structure.
:::
