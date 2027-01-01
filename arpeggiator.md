---
id: arpeggiator
site: prod
cat: B2
title: 琶音器
title_en: Arpeggiator
summary: 把按住的和弦拆成依次发声的音符序列。
summary_en: Turns a held chord into a sequence of single notes fired one after another.
level: standard
tags: [音序, 琶音, MIDI, 演奏]
tags_en: [sequencing, arpeggio, MIDI, performance]
alias: [琶音器, 琶音, 自动琶音, arpeggiator, arp]
links:
  - "[[glossary:arpeggio]]"
  - "[[instrument:sequencer]]"
  - "[[glossary:midi-protocol]]"
instances:
  - atepp-002861 | 平均律第一册 C 大调前奏，整段由分解和弦构成
  - thesession-005941 | 曲名即琶音，旋律在和弦音之间来回
  - pdmx-000373 | 左手分解和弦铺底，音型重复且有方向
sources:
  - 琶音器的排序模式与门限参数，对照合成器与音序软件说明整理。
  - 实时琶音与手写琶音的差别（键盘演奏惯例）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="琶音器">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">琶音器</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">把按住的和弦拆成依次发声的音符序列。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">难在哪</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">它怎么工作</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">旋钮与做法</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">耳朵要抓的点</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">容易弄错的</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标：这是什么</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么这些判据成立</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤：怎么听出来</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查：哪里容易错</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
琶音器把按住的音符拆开，按设定顺序与速度依次触发。

## 难在哪

一只手按和弦，另一只手弹旋律，很难再挤出连续的十六分。琶音器把静态和弦变成流动音型，速度与顺序都可控。

## 它怎么工作

它读取当前按住的音，按上行、下行、上下行、随机或按键顺序排列，再以设定的音符时值逐个发声。八度范围决定跨几个八度取音，门限决定每个音响多久，latch 让松手后继续运行。

## 旋钮与做法

速率设十六分，八度取一到二，门限百分之五十到八十；需要呼吸感时把门限缩短，需要铺底时拉长；latch 关闭便于现场换和弦；录成 MIDI 后再手改个别音，比一直挂着琶音器更灵活。

## 耳朵要抓的点

听每个音的间隔是否均匀，重音是否跟着按下的力度走。与手弹琶音对比，机器版更齐，手弹版有轻重与微小提前。

## 容易弄错的

琶音器不是音源，它只重排已有音符；上下行模式不一定在两端重复，具体取决于实现。画好的琶音与实时琶音听感接近，可改性完全不同。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"plucked","phrase":["C4","E4","G4","C5","G4","E4"],"label":"上行再下行的琶音","label_en":"An arpeggio up and back","hint":"听顺序与间隔，再想按住的和弦","hint_en":"Hear order and spacing, then picture the held chord"}
```

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道和弦是同时响的几个音，也知道音型是一串按顺序出现的音。你不必先学合成器内部，但要分清两件事：琶音器不改变音源，它只改变音符出现的顺序与时间。学完应该能回答三个问题：琶音器是什么，为什么它能把手按不住的连续十六分交出来，以及怎么从间隔与重音上判断它的设置是否合适。下面的十六分、一到两个八度、百分之五十到八十的门限都只是起点和示例，用来建立第一次试听的尺度，不是固定值；真正的设置要跟着乐句走。本节之后的所有判据都围绕三条线：顺序是什么、每个音响多久、松手之后还走不走。

## 为什么这些判据成立
琶音器读取的是当前按住的音，它把这些音排成上行、下行、上下行、随机或按键顺序，再按设定的音符时值逐个触发。它不发声，只是重排已有的音符，所以换音源并不会改变它的工作。速率决定音与音之间的间隔，八度范围决定跨几个八度取音，门限决定每个音响多久，latch 决定松手后是否继续——这四个量各管一件事，混在一起调就找不到原因。门限短时音与音之间留出空隙，听感有呼吸；门限长时相邻音叠在一起，适合铺底。latch 关闭便于现场换和弦，打开则让音型在松手后继续跑。录成 MIDI 后手改个别音之所以更灵活，是因为琶音器的输出本身只是一串音符，落盘之后就脱离了它；一直挂着琶音器，等于把每次的变化都交给同一套规则。

```image
{"src":"assets/images/prod-arpeggiator.svg","alt":"琶音器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Arpeggiator: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先按住一个三和弦，确认音源本身不会自己衰减；起点是用一个音色中性的钢琴类音色，避免被音源特性误导。
2. 把速率设到十六分作为起点，听音与音之间的间隔是否均匀；不要一开始就同时改八度与门限。
3. 把八度范围从一到二之间切换，起点是一，听音型是否跨过八度、两端是否对称。
4. 把门限从短往长调，起点是百分之五十到八十这个区间，听什么时候音型从有呼吸变成铺底。
5. 打开与关闭 latch 各试一次，起点是关闭，听松手后音型是否继续，并想清楚它在现场换和弦时会怎样。
6. 录成 MIDI，停掉琶音器，再手改个别音；起点是改一个重音，比较机器版与手改版的差别。
7. 回到本页 audiolab，听上行再下行的琶音，先听顺序与间隔，再想按住的和弦是什么。

## 具体案例
示例一：平均律第一册 C 大调前奏整段由分解和弦构成，适合对照琶音器的上行与下行模式；起点是把同一和弦按住，让音型按上下行走一遍，再与手弹的分解和弦比均匀度。示例二：曲名即琶音的那首曲子，旋律在和弦音之间来回，适合听按键顺序与上下行模式的区别；起点是留意旋律来回时，音型有没有在两个端点重复。示例三：左手分解和弦铺底的段落，音型重复且有方向，适合练门限——起点是把门限拉长，听铺底是否连成一片，再缩短听呼吸感回来。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，十六分、八度与百分比都只是起点，结论要来自你按住和弦后实际听到的音型。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 音型听起来赶 | 速率设得太快 | 起点是把十六分降一级再听，不要同时改门限 |
| 音与音黏在一起 | 门限过长 | 起点是把门限缩到区间下限，听呼吸是否回来 |
| 松手后还在响 | latch 被打开 | 起点是关闭 latch，再想现场换和弦是否方便 |
| 两端重复音不对 | 上下行实现不同 | 起点是切换到按键顺序模式，比较端点行为 |
| 换和弦时音型错乱 | 琶音器读的是按住的音 | 起点是先松开再重新按，避免新旧和弦混在一起 |
| 导出后无法改单个音 | 一直挂着琶音器没有落盘 | 起点是录成 MIDI 后停掉琶音器再编辑 |

## 练习与验收标准
练习一：按住同一个和弦，分别用上行、下行、上下行三种模式各走一遍，写出音序。验收：能说出三种模式在端点上的差别，而不是只说"方向不同"。练习二：只改门限，做出有呼吸与铺底两种听感，写出门限区间。验收：能指出是哪一处设置让音型连成一片。练习三：用 latch 开与关各录一小节，比较现场换和弦的可行性。验收：能说明 latch 适合什么场合、不适合什么场合。练习四：把琶音器输出录成 MIDI，停掉琶音器后改一个重音再听。验收：能说明输出只是一串音符，可改性来自落盘。四项全过，才说明你能把琶音器当成可核查的工具，而不是一个固定音效。

## 相关条目

进一步对照：[[glossary:arpeggio]]、[[instrument:sequencer]]、[[glossary:midi-protocol]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Arpeggiator">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Arpeggiator</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Turns a held chord into a sequence of single notes fired one after another.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Where it gets hard</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it works</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Settings and practice</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What the ear catches</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Common misunderstandings</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Prerequisites and learning goals: what this is</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why these criteria hold</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps: how to hear it</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting: where it goes wrong</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
An arpeggiator breaks a held chord into single notes, firing them in a set order and rate.

```image
{"src":"assets/images/prod-arpeggiator-en.svg","alt":"琶音器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Arpeggiator: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it gets hard

One hand holds the chord and the other plays the melody, leaving no hand for continuous sixteenths. The arpeggiator turns a static chord into a moving figure with controllable order and speed.

## How it works

It reads the held notes, orders them up, down, up-down, randomly or as played, then triggers them one by one at the chosen note value. Octave range sets how far it reaches, gate sets how long each note sounds, and latch keeps it running after release.

## Settings and practice

Use a sixteenth rate, one or two octaves and a gate of fifty to eighty percent. Shorten the gate for air and lengthen it for a pad. Leave latch off when changing chords live, and record to MIDI so individual notes can be edited later.

## What the ear catches

Hear whether the spacing is even and whether accents follow the velocity you played. Against a hand-played arpeggio, the machine is tighter while the hand carries weight and small anticipations.

## Common misunderstandings

An arpeggiator is not a sound source; it only reorders existing notes. Up-down patterns do not always repeat the end notes, depending on the implementation. A drawn arpeggio can sound close to a live one but edits very differently.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "plucked", "phrase": ["C4", "E4", "G4", "C5", "G4", "E4"], "label": "An arpeggio up and back", "label_en": "An arpeggio up and back", "hint": "听顺序与间隔，再想按住的和弦", "hint_en": "Hear order and spacing, then picture the held chord"}
```

## Prerequisites and learning goals: what this is
Before reading, you only need to know that a chord is several notes sounding together and that a figure is a sequence of notes arriving one after another. You need no synthesis background, but you must separate two things: an arpeggiator makes no sound of its own, it changes only the order and timing of notes. By the end you should answer three questions: what an arpeggiator is, why it can produce the continuous sixteenths a hand cannot hold, and how spacing and accents tell you whether the settings fit. The sixteenth rate, one or two octaves and the fifty-to-eighty percent gate below are starting points and examples for a first listen, not fixed values; real settings follow the phrase. Every criterion that follows turns on three lines: what the order is, how long each note sounds, and whether it keeps running after release.

## Why these criteria hold
An arpeggiator reads the notes currently held, orders them up, down, up-down, randomly or as played, and triggers them one at a time at the chosen note value. It makes no sound; it only reorders existing notes, so changing the sound source does not change how it works. Rate sets the spacing between notes, octave range sets how far it reaches, gate sets how long each note sounds, and latch decides whether it continues after release — each controls one thing, and mixing them while adjusting hides the cause. A short gate leaves air between notes; a long gate overlapped them into a pad. Latch off suits live chord changes, latch on keeps the pattern running. Recording to MIDI and then editing individual notes is more flexible because the arpeggiator's output is itself just a string of notes; once on disk it is free of the device, while leaving the arpeggiator on hands every variation to the same rule.

## Executable steps: how to hear it
1. Hold a triad and confirm the source does not decay on its own; start with a neutral piano-like tone so the source does not mislead you.
2. Set the rate to sixteenths as a starting point and hear whether the spacing is even; do not change octave and gate at the same time.
3. Switch the octave range between one and two, starting at one, and hear whether the figure crosses an octave and whether the ends are symmetrical.
4. Move the gate from short to long, starting inside the fifty-to-eighty percent range, and hear when the figure turns from breathing into a pad.
5. Try latch on and off once each, starting off, and hear whether the figure continues after release while thinking about live chord changes.
6. Record to MIDI, stop the arpeggiator and edit one note; start by changing one accent and compare the machine version with the edited one.
7. Return to the audiolab on this page, hear the arpeggio up and back, first the order and spacing, then picture the held chord.

## A concrete case
Case one, the C major prelude from Book One of the Well-Tempered Clavier: the whole piece is built from broken chords, ideal for comparing an arpeggiator's up and down modes. Hold the same chord and run the figure up-down once, then compare its evenness against a hand-played broken chord. Case two, the tune whose very title is "Arpeggio": the melody moves back and forth among chord tones, ideal for hearing the difference between as-played order and up-down mode; notice whether the figure repeats the endpoint tones as it turns. Case three, the passage with a left-hand broken-chord bed: the figure repeats and has direction, ideal for practising gate; start by lengthening the gate to hear the bed fuse, then shorten it to hear the breath return. All three are in this page's instance list and can be re-listened to in the library; no figures beyond what can be heard are given here. The sixteenth, octave and percentage are starting points, and the conclusion must come from the figure you actually heard while holding the chord.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Figure feels rushed | Rate set too fast | Start by lowering the rate one step, without changing gate |
| Notes stick together | Gate too long | Start by shortening the gate to the lower end and hear the breath return |
| It keeps sounding after release | Latch switched on | Start by turning latch off and think about live chord changes |
| End notes repeat wrongly | Up-down behaviour differs by implementation | Start by switching to as-played order and compare the endpoints |
| Figure scrambles on a chord change | Arpeggiator reads currently held notes | Start by releasing before re-pressing, so old and new chords do not mix |
| Single notes cannot be edited after export | Arpeggiator left running, never recorded | Start by recording to MIDI, then stop it before editing |

## Exercises and acceptance criteria
Exercise one: hold one chord and run up, down and up-down patterns once each, writing out the note order. Pass: you can state how the three differ at the endpoints, not merely that "direction differs". Exercise two: change only the gate and make a breathing version and a pad version, writing down the gate range. Pass: you can name which setting fused the figure. Exercise three: record one bar with latch on and one with it off and compare live chord changes. Pass: you can say which situations suit latch and which do not. Exercise four: record the arpeggiator output to MIDI, stop it, edit one accent and listen again. Pass: you can explain that the output is just a string of notes and that editability comes from recording. Pass all four and you can treat an arpeggiator as a checkable tool rather than a fixed effect.

## Related entries

See also: [[glossary:arpeggio]], [[instrument:sequencer]], [[glossary:midi-protocol]].
:::
