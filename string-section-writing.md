---
id: string-section-writing
site: prod
cat: A3
title: 弦乐分谱写法
title_en: Writing for the String Section
summary: 弦乐分谱要写出声部、弓法与力度，而不只是一条和弦长音。
summary_en: String parts need voicing, bowing and dynamics, not a single sustained chord.
level: standard
tags: [配器, 弦乐, 分谱, 弓法]
tags_en: [orchestration, strings, part-writing, bowing]
alias: [弦乐分谱, 弦乐写法, 弦乐配器, string section writing, string scoring]
links:
  - "[[glossary:string-quartet]]"
  - "[[glossary:voice-crossing]]"
  - "[[instrument:violin]]"
  - "[[instrument:cello]]"
instances:
  - musicnet-000097 | 贝多芬《第八弦乐四重奏》第一乐章，四个声部的角色交换清楚
  - musicnet-000067 | 贝多芬《第十五弦乐四重奏》第一乐章，内声部与旋律的支撑关系可听
  - mutopia-000497 | 贝多芬《第五交响曲》第一乐章，弦乐组的齐奏与分奏形成对比
sources:
  - 通行配器教材所述弦乐声部、弓法与分奏原则，用于事实核对，未引用原文
  - The New Grove Dictionary of Music and Musicians, 2nd ed., entry "String instruments".
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题

弦乐分谱不是把和弦写成五条长音。要决定分成几个声部、谁奏旋律、谁换弓、谁在低音。谱面写的是动作，听到的才是结果。

## 读者前提与学习目标

读这节前，你只要能分清旋律、内声部与低音，知道一行谱就是一个声部；不必先写过弦乐总谱，也不必背下每件乐器的极限音。读完应做到四件事：说出常规五部是哪五件乐器、各自主要负责哪一层；判断一处内声部拥挤该减音还是加音；用音区、弓法与力度三项写出一个四声部片段的起点；在贝多芬《第五交响曲》的弦乐齐奏里听出齐奏与分奏的差别。下面提到的声部数、音区重叠位置都是起点和示例，不是固定设置，换编制或换音区要重新试。还要接受一个前提：谱面写的是动作，听到的才是结果，写了五个声部不等于听到五条清楚的线。

## 乐器组合

第一、第二小提琴、中提琴、大提琴与低音提琴构成常规五部。分奏让和声更密，但每个声部更薄；齐奏更有重量，却少了内部流动。中提琴常被低估，它填的正是和声最挤的那一层。

## 音区与掩蔽

中提琴容易与大提琴、第二小提琴重叠；低音区堆得太密会浑。把内声部简化，比继续加音更有效。弓法与力度要写清楚，否则分谱到了排练场只能靠猜。

```image
{"src":"assets/images/prod-string-section-writing.svg","alt":"弦乐分谱写法的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Writing for the String Section: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先写出这一段的和声骨架，决定分成几个声部、谁奏旋律、谁换弓、谁在低音，再把决定落到谱上。
2. 按第一小提琴、第二小提琴、中提琴、大提琴、低音提琴的常规五部排列，标出每一部的角色。
3. 检查中提琴与大提琴、第二小提琴有没有长时间停在同一音区；若有，先把内声部简化，而不是继续加音。
4. 给每个声部写弓法与力度，确认分奏不超过四部，避免每部都弱、音准开始漂。
5. 需要更密的和声时用分奏，需要重量时用齐奏，把两种写法的落点分别写清楚。
6. 导出 mockup 逐轨回听，找出低音区堆得太密导致的浑浊，再减掉一层。
7. 把齐奏段与分奏段交替播放，确认整组声音既能合成一块，也能听出内部流动。
8. 最后逐部核对音区是否舒服，把不在强项音区里的长句移回合适位置，再整段回听一次。

## 听什么

贝多芬《第八弦乐四重奏》第一乐章，听四个声部怎样交换角色；《第十五弦乐四重奏》的第一乐章，听内声部怎样支撑旋律；《第五交响曲》的弦乐齐奏，听整组的声音怎样合成一块。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["G3","B3","D4","G4","D5"],"label":"弦乐组的五度叠置","label_en":"A string section built in fifths","hint":"听整组的声音怎样合成一块，再想同样五个音由独奏小提琴拉会薄多少","hint_en":"Hear the section fuse into one body, then imagine the same five notes on a solo violin."}
```

## 具体案例

拿 musicnet-000097 做第一组对照：贝多芬《第八弦乐四重奏》第一乐章，四个声部的角色交换清楚；听主题从一部转到另一部时，另外几部怎样从支撑变成旋律，再数一次同一时刻能听出几条独立的线。第二组用 musicnet-000067，《第十五弦乐四重奏》第一乐章，内声部与旋律的支撑关系可听；把注意力放在中提琴与大提琴，听它们在什么位置让旋律显出来，又在什么位置抢了位置。第三组用 mutopia-000497，贝多芬《第五交响曲》第一乐章，弦乐组的齐奏与分奏形成对比；听齐奏怎样合成一块，分奏怎样把和声摊开。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 五个声部只听到两三条线 | 内声部长时间同音区重叠 | 把重叠的声部移开八度或简化 |
| 低音区发浑 | 低音堆得太密 | 减去一层，再听轮廓是否回来 |
| 每个声部都弱、音准漂 | 分奏超过四部 | 合回较少的声部重排 |
| 到了排练场各拉各的 | 弓法与力度没写清 | 逐部补齐弓法与力度再发谱 |
| 齐奏听着薄 | 只用了一两层而没用整组 | 把齐奏落在整组上，再对照分奏 |
| 和声更密却更不清楚 | 用分奏代替了减音 | 先简化内声部，再决定是否分奏 |
| 长句不在乐器的强项音区 | 只按音高安排没看音区 | 把长句移回舒服音区后回听 |
| 分谱在 mockup 里像一片长音 | 只写了和弦长音没写动作 | 补写换弓点与力度层次再导一次 |

## 常见误解

以为弦乐可以无限分奏。分得越多，每个声部越弱，音准也越难；很多时候，减少声部反而让音乐更清楚。

## 练习与验收标准

练习一：在 musicnet-000097 里标出主题从哪个声部转到哪个声部。验收标准是能同时说出另外几部当时的角色，而不是只跟着旋律听。

练习二：在 musicnet-000067 里找出中提琴支撑旋律的一处。验收标准是说明它靠什么让旋律显出来：音区错开、节奏让位，还是力度退后。

练习三：对 mutopia-000497 的齐奏段与分奏段各写一段听感描述。验收标准是能指出哪一段合成一块、哪一段听出内部流动。

练习四：把一个四声部片段先写成五部再减回四部，两版都导出回听。验收标准是能说出减掉哪一部之后更清楚，并用音区拥挤来解释原因。

## 相关条目

进一步对照：[[glossary:string-quartet]]、[[glossary:voice-crossing]]、[[instrument:violin]]、[[instrument:cello]]。
:::

::: en

```image
{"src":"assets/images/prod-string-section-writing-en.svg","alt":"弦乐分谱写法的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Writing for the String Section: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Writing for strings is not turning a chord into five sustained lines. It means deciding how many parts there are, who carries the melody, who changes bow, and who holds the bass. The page describes actions; the ear hears the result.

## Prerequisites and learning goals

You only need to tell melody, inner parts and bass apart, and to know that one line of score is one part. You need not have written a string score before, nor memorise the extreme range of every instrument. By the end you should be able to do four things: name the standard five parts and the layer each mainly covers; decide whether a crowded inner part needs fewer notes or more; write a starting point for a four-part passage using register, bowing and dynamics; and hear the difference between unison and divisi in the string tutti of Beethoven's Fifth. The number of parts and the overlapping positions given below are starting points and examples, not fixed settings; retry them with another ensemble or register. Accept one premise too: the page describes actions while the ear hears results, and writing five parts does not guarantee five clear lines.

## Instrument combination

First and second violins, viola, cello and double bass make the standard five parts. Divisi thickens the harmony but thins each line; unison has more weight but less inner motion. The viola is often undervalued, yet it fills the layer where the harmony is most crowded.

## Register and masking

The viola easily overlaps cello and second violin, and too much density low down turns muddy. Simplifying an inner part is more effective than adding notes. Bowing and dynamics must be written out, or the section will guess at the first rehearsal.

## Executable steps

1. Write the harmonic skeleton first, decide how many parts there are, who carries the melody, who changes bow and who holds the bass, then put those decisions on the page.
2. Lay out the standard five parts, first and second violins, viola, cello and double bass, and label the role of each.
3. Check whether viola sits in the same register as cello or second violin for long stretches; if so, simplify the inner part before adding anything.
4. Write bowing and dynamics for each part, and keep divisi to four parts or fewer so no part becomes weak and drifting in pitch.
5. Use divisi for denser harmony and unison for weight, and mark clearly where each change happens.
6. Export the mockup, listen track by track for mud caused by low-register density, and remove one layer.
7. Alternate the unison passage with the divisi passage and confirm the section can both fuse into one body and show inner motion.
8. Finally check each part's register, move any long line out of its comfortable range back into it, and listen to the whole passage again.

## What to listen for

In the first movement of Beethoven's Eighth Quartet, hear the four parts exchange roles. In the first movement of the Fifteenth, hear the inner parts support the melody. In the Fifth Symphony, hear a string tutti fuse into one body.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["G3", "B3", "D4", "G4", "D5"], "label": "A string section built in fifths", "label_en": "A string section built in fifths", "hint": "听整组的声音怎样合成一块，再想同样五个音由独奏小提琴拉会薄多少", "hint_en": "Hear the section fuse into one body, then imagine the same five notes on a solo violin."}
```

## A concrete case

Use musicnet-000097 for the first comparison: in the first movement of Beethoven's Eighth Quartet, the four parts exchange roles clearly. Hear how, as the theme moves from one part to another, the others shift from supporting to carrying, and count how many independent lines you can hear at once. Next, musicnet-000067, the first movement of the Fifteenth Quartet, where inner parts support the melody audibly; focus on viola and cello and hear where they let the melody through and where they get in its way. Third, mutopia-000497, the first movement of Beethoven's Fifth, where unison and divisi contrast; hear the unison fuse into one body and the divisi spread the harmony open. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Five parts yield only two or three audible lines | Inner parts share one register for too long | Move the overlap by an octave or simplify it |
| The bass turns muddy | Too much density low down | Remove one layer and hear whether the outline returns |
| Every part is weak and pitch drifts | More than four divisions | Merge back into fewer parts and rewrite |
| Players improvise at rehearsal | Bowing and dynamics were not written | Fill in bowing and dynamics for every part before issuing parts |
| Unison sounds thin | Only one or two layers were used instead of the group | Put the unison on the full section and compare with divisi |
| Denser harmony is less clear | Divisi was used instead of removing notes | Simplify inner parts first, then decide whether to divide |
| A long line sits outside the instrument's range | Notes were placed by pitch, not by register | Move the line back into a comfortable range and listen again |
| The mockup sounds like one sustained chord | Chords were written with no actions | Add bow changes and dynamic layers, then export again |

## Common misconceptions

Strings cannot be divided indefinitely. The more parts, the weaker each one and the harder the intonation; often the clearer choice is to use fewer parts.

## Exercises and acceptance criteria

Exercise one: mark in musicnet-000097 which part the theme moves from and to. The acceptance criterion is naming the role of the other parts at that moment, not only following the melody.

Exercise two: find one place in musicnet-000067 where the viola supports the melody. The acceptance criterion is saying how it does so: register offset, rhythmic give-way or dynamic backing off.

Exercise three: write two listening descriptions of the unison and divisi passages in mutopia-000497. The acceptance criterion is identifying which fuses into one body and which reveals inner motion.

Exercise four: write a four-part passage first as five parts, then reduce it back to four, and export both. The acceptance criterion is saying which part was better removed and explaining it through register crowding.

## Related entries

See also: [[glossary:string-quartet]], [[glossary:voice-crossing]], [[instrument:violin]], [[instrument:cello]].
:::
