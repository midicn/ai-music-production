---
id: mixing-goals
site: prod
cat: A6
title: 混音的目标
title_en: The Goals of Mixing
summary: 先写清谁该被听见，再决定每件乐器让出多少空间。
summary_en: Decide who should be heard first, then let every other part give up the space it does not need.
level: standard
tags: [混音, 目标, 判断, 层次]
tags_en: [mixing, goals, judgement, hierarchy]
alias: [混音目标, 清楚平衡情绪, mixing goals]
links:
  - "[[glossary:bus]]"
  - "[[glossary:panning]]"
  - "[[instrument:drum-kit]]"
  - "[[period:contemporary]]"
instances:
  - oga-000002 | 游戏场景层次多，适合检查主旋律是否始终站在最前（C1）
  - groove-000000 | 放克鼓组材料单一，适合先建立音量与频段的基线（C1）
  - openscore-000008 | 叙事歌曲角色与钢琴互相让位，能听出目标是否清楚（C1）
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, balance and monitoring chapters.
  - David Gibson, The Art of Mixing, visual mapping of clarity and balance.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
目标不是一句口号，而是一个能决定取舍的句子。这一节把清楚、平衡、情绪排成顺序，说明为什么独奏不能用来判断，并给出在整段与低音量下都能复核的听法。

## 读者前提与学习目标

开始前你需要一段有多声部的节目、一个能旁通处理的工程，以及一张写目标句子的纸。你不必先学会全部插件，但要知道推子、声像与总线处理作用于什么。读完这一节，你应能回答四件事：目标是什么、为什么它必须写成一句话、怎么在副歌与低音量下检验层次、以及哪些做法会让目标变成空话。学习目标是一句可执行的判断：谁领唱、谁支撑、谁只在缝隙里出现，三句话都能落到工程里的具体轨。

## 是什么：问题

每件乐器单独听都成立，合起来却没有主次：主唱被吉他盖住，副歌与主歌一样响，最后只能靠总线限制器硬推。问题不在音色，而在没有说清这首歌要让人先听见什么。没有目标的工程很像一场没有主持人的会议，每条轨都在发言，没有人决定谁先说。把目标写下来这件事之所以重要，是因为它把模糊的偏好变成可以对照的句子，后面的每一次推子移动都能问一句：这一步是在服务哪一句。

## 为什么：目标与判断

把目标写成一句话，按清楚、平衡、情绪排序。清楚是主信息始终可辨；平衡是频段与左右没有长期空缺或堆积；情绪是段落之间有真实的强弱差。判断用整段对比，不用独奏。先问三件事，谁领唱，谁支撑，谁只在缝隙里出现。排序的理由是依赖关系：不清楚就谈不上平衡，因为你还不知道该保护哪条信息；没有平衡就谈不上情绪，因为段落差异会变成单纯的音量差。整段对比之所以必要，是因为层次是一种关系，只在关系里存在；独奏把关系拆掉，听到的只是音色。

## 做法与参数：怎么做

先关掉所有处理，用推子排出静态平衡，让主唱或主奏在副歌最满处仍在前。再给支撑声部让出中频与声像位置，最后才加压缩、空间与自动化。每改一轮只解决一个目标，并保留上一版。这里的“让出”既可以是衰减，也可以是移动声像或改变演奏分布，不一定非要动主角的音量。一轮只解决一个目标是为了保留可归因性：如果一轮里既改平衡又加空间，出了问题就分不清是哪一步造成的。

```image
{"src":"assets/images/prod-mixing-goals.svg","alt":"混音的目标的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Goals of Mixing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 写一页目标句：主信息是谁，支撑是谁，缝隙声部是谁，按清楚、平衡、情绪各写一行。
2. 旁通全部处理，只用推子做静态平衡，在副歌最满处确认主信息仍在前。
3. 为支撑声部让出中频与声像位置，每移动一条都回到整段检查。
4. 处理频段与左右空缺或堆积，只修长期存在的问题，不追瞬时现象。
5. 最后加压缩、空间与自动化，让段落之间的强弱差成为真实差异。
6. 每轮存一版并写一句归因说明，下一轮只处理一个目标。

## 具体案例

第一个案例是 oga-000002 的游戏场景编制。它层次多，适合检查主旋律是否始终站在最前：在战斗层加入时，主旋律不能被音效盖住；回到探索段时，主旋律仍要在，但可以让位给环境声。这个案例练的是清楚。第二个案例是 groove-000000 的放克鼓组。材料单一，适合先建立音量与频段的基线：先把鼓组内部平衡定住，再把主奏加进来，判断主奏一出现是否就在前。这个案例练的是平衡。第三个案例是 openscore-000008 的叙事歌曲。角色与钢琴互相让位，能听出目标是否清楚：当角色唱到关键句，钢琴应当退到背景；当角色停顿时，钢琴才接管前景。这个案例练的是情绪与层次的动态交换。三个案例分别从复杂编制、单一材料和叙事交换三个角度，把一句话目标落到具体轨上。

## 怎么听出来：听什么

从副歌最满的八小节开始，确认主唱字字清楚；切到主歌，听是否突然塌掉；把总音量降到很小，听层次是否还在。下面四个音先听谁最突出。八小节是起点示例，可按作品段落长度调整。检查时把三件事分开问：第一遍只问主信息是否可辨，第二遍只问支撑是否稳定，第三遍只问段落是否有真实落差。一遍里问三件事，往往会得到三个都“还行”的模糊答案；分开问，问题才会浮出来。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["G3","B3","D4","G4"],"label":"四个音里谁最突出","label_en":"Which of the four notes stands out","hint":"先听整体，再追问哪个音最先抓住注意力","hint_en":"Hear the whole first, then ask which note grabs attention first"}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 副歌与主歌一样响 | 情绪目标没有落到段落处理 | 标出两段的强弱差并回到编曲与推子 | 副歌明显更有推力 |
| 主唱被吉他盖住 | 支撑声部未让出中频 | 找到重叠频段，小幅衰减吉他或移动声像 | 主唱字字可辨 |
| 独奏都好，合起来没主次 | 用独奏做了判断 | 旁通处理，只用整段对比重排 | 整段里能指出主线 |
| 低音量下层次消失 | 平衡依赖响度 | 降低总音量重新检查 | 低音量下主次仍在 |
| 每轮改完都说不清改了什么 | 一轮里混了多个目标 | 每轮只处理一个目标并写归因 | 每版都有对应的目标句 |

## 哪里容易错：常见误解

以为目标是每件乐器都清楚；以为更响就是更有情绪；以为加效果器能让混乱变整齐。三条误解都绕开了取舍。每件都清楚等于没有主角；更响只是响度变化，情绪来自段落之间的真实落差；效果器会放大已有秩序，也会放大混乱。目标句贴在工程里，每轮只回答一个目标，能挡住这三种偏差。

## 练习与验收标准

练习一：在一段多声部素材上写出三句目标，再请一位听众只听副歌八小节，说出他认为的主线，与你的句子比对。练习二：旁通全部处理做静态平衡，隔一天后在低音量下复听，记录层次是否还在。练习三：做一版只提高响度、一版制造真实段落落差的版本，匹配响度后比较哪版更有情绪。验收标准是：能说明三个目标的排序理由；能用三句话落定领唱、支撑与缝隙声部；能描述从静态平衡到空间与自动化的顺序；看到更响就更有情绪的说法时，能指出它混淆了响度与落差。四项都做到，这一节就算读完。

## 相关条目

进一步对照：[[glossary:bus]]、[[glossary:panning]]、[[instrument:drum-kit]]、[[period:contemporary]]。
:::

::: en
A goal is not a slogan but a sentence that can decide trade-offs. This section orders clarity, balance and emotion, explains why solo cannot be used for judgement, and gives a listening method that works both across full sections and at low volume.

## Reader prerequisites and learning goals

You need a programme with several parts, a session where processing can be bypassed, and a written goal sentence. You do not need every plug-in, but you should know what faders, panning and bus processing act on. By the end you should answer four questions: what the goal is, why it must be one sentence, how to check hierarchy in the chorus and at low volume, and which practices turn the goal into words without consequence. The goal is one usable judgement: who leads, who supports, who appears only in the gaps, with all three tied to specific tracks.

## What it is: the problem

Every instrument sounds fine alone, yet together they have no hierarchy. The vocal sits behind the guitar, the chorus is as loud as the verse, and the mix bus limiter is asked to create excitement. The problem is not timbre but an unstated answer to what should be heard first. A session without a goal resembles a meeting without a chair: every track speaks and nobody decides who goes first. Writing the goal down turns a vague preference into a sentence you can check, so every fader move can ask which sentence it serves.

## Why: goal and judgement

Write the goal in one sentence and rank it as clarity, balance, emotion. Clarity means the main message stays legible. Balance means no band or side is permanently empty or crowded. Emotion means the sections differ in real intensity. Judge whole sections, never solos. Ask three questions: who leads, who supports, who appears only in the gaps. The order reflects dependency: without clarity you cannot balance, because you do not know which message to protect; without balance you cannot create emotion, because section differences collapse into mere level differences. Whole-section comparison matters because hierarchy is a relationship that exists only inside relationships; solo removes it and leaves only timbre.

## Method and settings: how to do it

Bypass all processing and set static faders so the lead still sits in front at the fullest chorus. Then make room for supporting parts in the midrange and stereo field. Add compression, space and automation last. Each pass should solve one goal, and keep the previous version. Making room can mean attenuation, a pan move or a change in performance distribution, not necessarily raising the lead. One goal per pass preserves attribution: if you change balance and space together, you cannot tell which step caused a problem.

## Actionable steps

1. Write a page of goals: who carries the message, who supports, who appears in the gaps, one line each for clarity, balance and emotion.
2. Bypass all processing and set static faders, confirming the main message stays in front at the fullest chorus.
3. Make room for supporting parts in the midrange and stereo field, returning to the full section after each move.
4. Treat long-standing band or side gaps and build-ups, ignoring momentary events.
5. Add compression, space and automation last so section differences become real contrast.
6. Save a version each round with one line of attribution, and address only one goal in the next round.

## A concrete case

The first case is the game scene in oga-000002, with many layers, used to check whether the main melody always stays in front: when the battle layer enters, the melody must not be covered by effects, and in the exploration section it can yield to ambience while remaining present. This trains clarity. The second is the funk kit in groove-000000, with minimal material, good for establishing a level and spectral baseline: fix the internal drum balance first, add the lead on top and judge whether it is in front from its first note. This trains balance. The third is the narrative song in openscore-000008, where voice and piano trade places: on a key line the piano steps back, and during pauses it takes the foreground. This trains emotion and moving hierarchy. The three cases apply one written goal to concrete tracks from a dense arrangement, a minimal one and a narrative exchange.

```image
{"src":"assets/images/prod-mixing-goals-en.svg","alt":"混音的目标的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Goals of Mixing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: what to listen for

Start with the fullest eight bars of the chorus and check that every word of the lead is clear. Drop to the verse and hear whether the arrangement collapses. Lower the whole mix and see if the hierarchy survives. In the four notes below, notice which one stands out first. Eight bars is a starting example and can be adapted to the piece. Ask three things separately: first only whether the main message is legible, second only whether support is steady, third only whether sections have real contrast. Asking three things at once tends to produce three vague answers; asking them apart lets problems surface.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["G3", "B3", "D4", "G4"], "label": "Which of the four notes stands out", "label_en": "Which of the four notes stands out", "hint": "先听整体，再追问哪个音最先抓住注意力", "hint_en": "Hear the whole first, then ask which note grabs attention first"}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Chorus and verse equally loud | Emotion goal not applied to sections | Mark the contrast and return to arrangement and faders | Chorus clearly pushes harder |
| Vocal covered by guitar | Supporting part did not give up midrange | Find the overlap and attenuate guitar or move its pan | Every word of the lead is legible |
| Solos good but no hierarchy | Judgement made in solo | Bypass processing and rebuild with full sections | A lead is identifiable in the full mix |
| Hierarchy disappears at low volume | Balance depends on loudness | Re-check with the master turned down | Hierarchy survives low level |
| No one can say what a round changed | Several goals mixed in one round | Address one goal per round with attribution | Each version maps to a goal sentence |

## Common misconceptions

That the goal is to make every instrument clear; that louder means more emotion; that effects can organize a confused arrangement. All three avoid making choices. Everything clear means no lead; louder is only a level change, while emotion comes from real section contrast; effects amplify existing order and existing confusion alike. Keep the goal sentence in view and answer only one goal per round, and these deviations are caught early.

## Practice and acceptance criteria

Practice one: write three goal sentences for a multi-part passage and have a listener who hears only eight chorus bars name the lead, then compare. Practice two: make a static-balance version with processing bypassed and, the next day, check at low volume whether hierarchy survives. Practice three: make one version that only raises level and one that creates real section contrast, then compare at matched loudness. Acceptance: you can justify the order of the three goals; you can name the lead, support and gap parts in three sentences; you can describe the order from static balance to space and automation; and when someone claims louder is more emotional, you can name the confusion between level and contrast. All four mean this section is done.

## Related entries

See also: [[glossary:bus]], [[glossary:panning]], [[instrument:drum-kit]], [[period:contemporary]].
:::
