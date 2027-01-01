---
id: layering-and-splits
site: prod
cat: B3
title: 分层与分键
title_en: Layering and Splits
summary: 一个键区叠几层、另一个键区换音色，键盘就这样被切开。
summary_en: Stack several voices in one range and switch timbre in another; the keyboard becomes a map.
level: standard
tags: [合成, 分层, 分键, 键盘]
tags_en: [synthesis, layering, split, keyboard]
alias: [分层与分键, 键盘分层, 键盘分键, layering and splits, split keyboard]
links:
  - "[[glossary:synthesizer]]"
  - "[[instrument:polysynth]]"
  - "[[instrument:organ]]"
  - "[[period:modern]]"
instances:
  - oga-000143 | 风琴、管钟与哨音各占一段音区，叠层与分键同时存在
  - oga-000033 | 弦乐分低高两区，钟琴与管钟再叠在高音区
  - oga-000309 | 大号、弦乐与钢琴共占低音区，音效层单独在高处
sources:
  - Gordon Reid, Sound On Sound Synth Secrets.
  - Curtis Roads, The Computer Music Tutorial.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="分层与分键">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">分层与分键</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">一个键区叠几层、另一个键区换音色，键盘就这样被切开。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">要解决的事</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">一层层看原理</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">旋钮与耳朵</text>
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
## 要解决的事

一只手要弹和弦，另一只手要弹低音，两者音色还不一样；或者一个音要同时像钢琴和弦乐。分层与分键就是为这种需求把键盘分区、分堆。

## 一层层看原理

分层让同一个键同时触发多个声部，每个声部有自己的音色、音量、音区限制与效果。分键把键盘切成上下两段，各自指向不同声部，分界点可以移动。两者可以叠加：低音区一层贝斯加一层钢琴，高音区一层铺底加一层主音。复音数会被层数消耗，叠四层就等于每个音吃掉四个声部。音区限制可以防止两层在同一频段打架。

## 旋钮与耳朵

分层时两层的起音与衰减要接近，否则会听见先后两个音头。音量要让主层突出，副层低 6 到 10 dB 通常够用。分键点要避开旋律常用的音，否则演奏时会突然换音色。两层同音区同波形时，轻微失谐会变宽，完全同相则只是变响。

## 耳朵要抓的点

先听风琴与管钟的叠置，注意同一拍里有两个起音。再听弦乐的低高分区，判断分界大概落在哪个音。最后听低音区的大号、弦乐与钢琴，三层一起响时低频是否糊成一片。

```audiolab
{"type":"instrument","gm":"Drawbar Organ","synth":"blown","phrase":["C3","G3","C4","G4"],"label":"一层风琴加一层钟","label_en":"An organ layer with bells on top","hint":"先听风琴，再想象同键叠一层管钟；起音会变成两个，低音区保持风琴的厚，高音区多出金属边缘","hint_en":"Hear the organ, then imagine bells stacked on the same keys; the attack doubles, the low end keeps the organ body and the top gains a metallic edge"}
```

## 容易弄错的

以为分层越多越好；以为分键只是把键盘切开，忽略两层音区的重叠；忽略复音数被层数吃掉。

## 读者前提与学习目标：这是什么

前提：你知道复音数是什么意思，也知道一个键可以触发多个声部。学完要能回答：分层与分键各解决什么，副层低多少才不抢主线，分界点放在哪里才不会句中换音色。下面的电平、音分与音区都是起点，按乐器与演奏习惯重校。读完你应当能在一段键盘演奏里指出三件事：哪几个声部被同一键触发，分界点落在哪个音，复音数有没有被层数吃掉。

## 为什么这些判据成立

分层让同一个键同时触发多个声部，每个声部有自己的音色、音量、音区限制与效果；分键把键盘切成上下两段，各自指向不同声部，分界点可以移动。两者可以叠加：低音区一层贝斯加一层钢琴，高音区一层铺底加一层主音。复音数会被层数消耗，叠四层就等于每个音吃掉四个声部。音区限制可以防止两层在同一频段打架。分层时两层的起音与衰减要接近，否则会听见先后两个音头；音量要让主层突出，副层低六到十分贝通常够用；分键点要避开旋律常用的音，否则演奏时会突然换音色。两层同音区同波形时，轻微失谐会变宽，完全同相则只是变响。

```image
{"src":"assets/images/prod-layering-and-splits.svg","alt":"分层与分键的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Layering and Splits: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先决定需求：一个键要变厚，用分层；左右手要不同音色，用分键；两者都需要就叠加。
2. 设副层电平，起点比主层低六到十分贝；先听主层，再逐格推入副层，记录主线变糊的那一点。
3. 对齐起音与衰减，起点偏差不超过五毫秒；听到两个音头就先查起音时间。
4. 设分键点，起点避开旋律常用音区，把它放在两个乐句之间的空隙；演奏一遍确认不会句中换音色。
5. 用音区限制让两层错开，起点是低层只到 C4、高层从 C4 以上开始，按素材调整。
6. 算复音数：叠四层时每个音吃四个声部，起点是预留一半余量给延音与效果尾音。
7. 回到本页 audiolab：先听风琴，再想象同键叠一层管钟；起音会变成两个，低音区保持风琴的厚，高音区多出金属边缘。

## 具体案例

示例一：风琴、管钟与哨音各占一段音区，叠层与分键同时存在；起点是把管钟限制在高音区，避免它和风琴在中音区争频段。示例二：弦乐分低高两区，钟琴与管钟再叠在高音区；听的时候判断分界大约落在哪个音，起点是 C4 附近。示例三：大号、弦乐与钢琴共占低音区，音效层单独在高处；三层一起响时低频容易糊成一片，起点是让其中两层错开八度，并降低一层的电平六到十分贝。三例说明：分层看音头与电平，分键看分界点，两者都要算复音数。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 一个键听见两个音头 | 两层起音时间不齐 | 起点：偏差压到五毫秒以内 |
| 主线被副层盖住 | 副层电平过高 | 起点：副层低六到十分贝 |
| 句中突然换音色 | 分键点落在旋律音上 | 起点：移到乐句空隙 |
| 低频糊成一片 | 多层同频段 | 起点：音区限制，错开八度 |
| 声音只是变响 | 两层完全同相 | 起点：给一层加几音分失谐 |
| 演奏中丢音 | 复音数被层数吃光 | 起点：预留一半余量 |

## 练习与验收标准

练习一：为一个键写两层分工，标出主层、副层电平与起音偏差起点。验收：副层低六到十分贝且偏差不超过五毫秒。练习二：设一个分键点并演奏一条跨越它的旋律。验收：句中没有换音色。练习三：叠四层后数每个音消耗的声部数，写出余量。验收：预留一半给尾音。三项全过，你就能把分层与分键写成可核查的参数表；分层与分键都要写在面板上，否则换人演奏时设置会丢失。

## 相关条目

进一步对照：[[glossary:synthesizer]]、[[instrument:polysynth]]、[[instrument:organ]]、[[period:modern]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Layering and Splits">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Layering and Splits</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Stack several voices in one range and switch timbre in another; the keyboard becomes a map.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">The problem to solve</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Inside the mechanism</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Knobs and ears</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What the ear should catch</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Easy to get wrong</text>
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
```image
{"src":"assets/images/prod-layering-and-splits-en.svg","alt":"分层与分键的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Layering and Splits: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

One hand needs chords, the other bass, and the two want different timbres; or one key must sound like piano and strings. Layering and splits divide and stack the keyboard for these needs.

## Inside the mechanism

Layering makes one key trigger several voices, each with its own timbre, level, range and effects. A split cuts the keyboard into two sections, each aimed at a voice, with a movable break point. The two can combine: a bass and a piano in the low range, a pad and a lead up top. Polyphony is spent by layers, so four layers cost four voices per note. Key-range limits keep two layers from colliding in the same band.

## Knobs and ears

Layered voices need similar attack and decay, or two attacks arrive in sequence. The main layer should lead, and a secondary layer 6 to 10 dB lower is enough. Place the split away from notes the melody uses, or the timbre changes mid-phrase. Two layers in the same range with a slight detune widen; identical phase only makes them louder.

## What the ear should catch

Hear organ and bells stacked and notice two attacks on the same beat. Then hear the strings split between low and high registers and guess where the break sits. Finally hear tuba, strings and piano low and judge whether three layers turn the bass into mud.

```audiolab
{"type": "instrument", "gm": "Drawbar Organ", "synth": "blown", "phrase": ["C3", "G3", "C4", "G4"], "label": "An organ layer with bells on top", "label_en": "An organ layer with bells on top", "hint": "先听风琴，再想象同键叠一层管钟；起音会变成两个，低音区保持风琴的厚，高音区多出金属边缘", "hint_en": "Hear the organ, then imagine bells stacked on the same keys; the attack doubles, the low end keeps the organ body and the top gains a metallic edge"}
```

## Easy to get wrong

That more layers are always better; that a split only cuts the keyboard, when the two ranges may still overlap; that layered voices do not consume polyphony.

## Prerequisites and learning goals: what this is

You know what polyphony means and that one key can trigger several voices. By the end you should answer: what layering and splitting each solve, how far below the main layer a secondary layer should sit, and where to put a split so the timbre does not change mid-phrase. Levels, cents and ranges below are starting points to recheck against the instrument and player. You should finish able to point to three things in a keyboard performance: which voices one key triggers, where the split sits, and whether polyphony has been spent by layers.

## Why these criteria hold

Layering makes one key trigger several voices, each with its own timbre, level, range and effects. A split cuts the keyboard into two sections, each aimed at a voice, with a movable break point. The two can combine: a bass and a piano in the low range, a pad and a lead up top. Polyphony is spent by layers, so four layers cost four voices per note. Key-range limits keep two layers from colliding in the same band. Layered voices need similar attack and decay, or two attacks arrive in sequence. The main layer should lead, and a secondary layer 6 to 10 dB lower is usually enough. Place the split away from notes the melody uses, or the timbre changes mid-phrase. Two layers in the same range with a slight detune widen; identical phase only makes them louder.

## Executable steps: how to hear it

1. Decide the need: layering to thicken one key, splitting for different hands, or both together.
2. Set the secondary level at 6 to 10 dB below the main layer as a starting point; hear the main layer first, ease the secondary in, and note where the lead turns muddy.
3. Align attack and decay within five milliseconds as a starting point; if you hear two attacks, check the timing first.
4. Place the split away from the melody's usual range, in the gap between phrases as a starting point, and play through it once to confirm no mid-phrase change.
5. Use range limits so layers do not collide: as a starting point let the lower layer stop at C4 and the upper begin above it, then adjust for the material.
6. Count polyphony: four layers spend four voices per note, so reserve half the remaining voices for release and effect tails as a starting point.
7. Return to the audiolab: hear the organ, then imagine bells stacked on the same keys; the attack doubles, the low end keeps the organ body and the top gains a metallic edge.

## A concrete case

Case one, organ, chimes and a whistle each in its own range, with layering and splitting at once; as a starting point restrict the chimes to the high range so they do not fight the organ in the mids. Case two, strings split between low and high with glockenspiel and chimes stacked above; guess where the break sits, with C4 as a starting point. Case three, tuba, strings and piano sharing the low range with an effect layer up high; three low layers easily turn to mud, so as a starting point move two of them an octave apart and drop one by 6 to 10 dB. All three show that layering is judged by attack and level, splitting by the break point, and both by polyphony.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Two attacks on one key | Layer attacks not aligned | Starting point: keep the difference under five milliseconds |
| Main layer covered | Secondary layer too loud | Starting point: 6 to 10 dB below the main layer |
| Timbre changes mid-phrase | Split sits on a melody note | Starting point: move it into a phrase gap |
| Low end turns to mud | Several layers in the same band | Starting point: apply range limits and shift an octave |
| Only louder, not wider | Layers exactly in phase | Starting point: add a few cents of detune to one |
| Notes drop out while playing | Polyphony spent by layers | Starting point: reserve half the voices for tails |

## Exercises and acceptance criteria

Exercise one: write a two-layer plan for one key with main layer, secondary level and attack offset starting points. Pass: the secondary is 6 to 10 dB down with under five milliseconds of offset. Exercise two: set a split and play a line that crosses it. Pass: no timbre change inside the phrase. Exercise three: stack four layers, count voices per note and write the remaining headroom. Pass: half is reserved for tails. Pass all three and you can write layering and splits as a checkable parameter table; write both settings on the patch sheet, or another player will lose them.

## Related entries

See also: [[glossary:synthesizer]], [[instrument:polysynth]], [[instrument:organ]], [[period:modern]].
:::
