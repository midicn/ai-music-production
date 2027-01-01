---
id: groups-and-buses
site: prod
cat: A1
title: 编组与总线
title_en: Groups and Buses
summary: 把多条轨道汇到一条总线上统一处理，省插件也统一听感。
summary_en: Summing tracks into a bus, or tying their controls together, so a mix can be shaped in fewer, clearer moves.
level: standard
tags: [DAW, 编组, 总线, 混音]
tags_en: [DAW, group, bus, mixing]
alias: [编组, 总线, 分组, group, bus]
links:
  - "[[glossary:bus]]"
  - "[[glossary:compressor]]"
  - "[[glossary:sidechain]]"
instances:
  - pdmx-000368 | 《卡门》配器层次多，适合按弦乐、管乐与打击分总线
  - oga-000011 | 游戏头目曲分层明显，鼓组与合成器可各走一条总线
  - pdmx-000166 | 巴洛克协奏曲的独奏与合奏对比，适合练总线的整体处理
sources:
  - 编组、总线与发送的信号流，对照调音台与 DAW 文档整理。
  - 总线压缩、并联压缩与增益结构的用法（混音教材）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="编组与总线">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">编组与总线</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">把多条轨道汇到一条总线上统一处理，省插件也统一听感。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么会用到</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">原理与做法</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">参数与取舍</text>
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
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">是什么：先划清边界</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么：机制与取舍</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
编组是把几条轨的控制绑在一起，总线是让几条轨的声音汇到一处。前者管动作，后者管信号。

## 为什么会用到

逐轨加压缩与均衡，容易让整体更挤，也难保持一致的听感。把鼓、人声或弦乐先汇到总线，再统一处理，既省插件，也让它们像一件事。

## 原理与做法

编组只影响控制，比如一起推音量、一起静音；总线真的把信号相加。总线可以串联，也可以并联。混响返回是另一种总线，所有发送都汇到那里。增益结构要先对，否则总线压缩只是在压一个已经过载的混合。

## 参数与取舍

总线压缩要轻，表头动一到三 dB 就够。均衡用来看整体掩蔽，不要替单轨修问题。并联压缩保留瞬态。顺序通常是均衡、压缩、饱和，但要以听感为准。

## 耳朵要抓的点

鼓组总线压缩后，底鼓与贝斯会更贴；弦乐总线一压，齐奏的毛边会变整齐。短句演示是合奏音色，先听整体，再想它该不该被压。

```audiolab
{"type":"instrument","gm":"Brass Section","synth":"brass","phrase":["C4","F4","G4","C5"],"label":"一条铜管总线的材料","label_en":"Material for a brass bus","hint":"先听齐奏的毛边，再想象轻度压缩","hint_en":"Hear the unison edge, then imagine gentle compression"}
```

## 容易弄错的

总线不是越多越好，层级越深越难排查。总线压缩也救不了糟糕的平衡，它只会把问题压得更平。

## 读者前提与学习目标

这一篇面向已经会逐轨处理、但整体仍不一致的人。你不需要更多插件，只要能分清绑控制和汇信号。读完应能说出编组与总线的差别，知道增益结构要先对，并能用轻度总线压缩让鼓或弦乐像一件事。目标是少插件、统一听感，而不是搭一座越来越深的层级。

## 是什么：先划清边界

编组是把几条轨的控制绑在一起，总线是让几条轨的声音汇到一处。前者管动作，比如一起推音量、一起静音；后者真的把信号相加。总线可以串联也可以并联，混响返回是另一种总线，所有发送都汇到那里。边界在于动控制还是动信号：编组不改变音频，总线改变。把编组当成总线，会以为控制一起动就等于声音融合了；把总线当成编组，会在错误的层级上修单轨问题。

## 为什么：机制与取舍

逐轨加压缩与均衡，容易让整体更挤，也难保持一致听感。把鼓、人声或弦乐先汇到总线再统一处理，既省插件，也让它们像一件事。增益结构要先对，否则总线压缩只是在压一个已经过载的混合。总线压缩要轻，表头动一到三 dB 就够；均衡用来看整体掩蔽，不替单轨修问题；并联压缩保留瞬态。取舍是：层级越深越难排查，总线不是越多越好，总线压缩也救不了糟糕的平衡。

```image
{"src":"assets/images/prod-groups-and-buses.svg","alt":"编组与总线的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Groups and Buses: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 列出轨与角色，按鼓、人声、弦乐等分组，先确认哪些轨需要统一控制。
2. 对只需一起推音量或静音的轨使用编组，对需要相加处理的轨建立总线。
3. 先校准增益结构，确认各轨进入总线时没有过载。
4. 在总线上做轻度压缩，表头动一到三 dB，避免压平。
5. 用均衡看整体掩蔽，不替单轨修问题；需要保留瞬态时用并联压缩。
6. 做 A/B，确认整体更贴、毛边更整齐，而不是更闷。

## 具体案例

设想一首《卡门》式的多编制配器：弦乐、管乐与打击各走一条总线，指挥式的整体处理落在三条总线上，而不是逐轨堆插件。对照一首游戏头目曲：鼓组与合成器分层明显，可各走一条总线，鼓组总线压缩后底鼓与贝斯更贴。再对照巴洛克协奏曲：独奏与合奏对比，适合练总线的整体处理。演示里铜管齐奏有毛边，先听整体，再想象轻度压缩把它变整齐；但若平衡本身错了，压缩只会把问题压得更平。

## 怎么听出来：逐项核查

听总线处理按四遍走。第一遍听融合：鼓组总线压缩后，底鼓与贝斯是否更贴，而不是更闷。第二遍听毛边：弦乐齐奏的毛边是否变整齐，个性是否被压掉。第三遍听瞬态：并联压缩是否保留了起音，而串联压缩是否把鼓压软。第四遍听层级：逐层静音，确认每条总线的贡献清楚，层级不深到难以定位。四遍都通过，总线才有意义。若只听到整体变响或变平，先检查增益结构与压缩量。

## 失败案例与排查

| 症状 | 可能原因 | 排查与补救 |
| --- | --- | --- |
| 总线压缩后变闷 | 压缩量过大或顺序不当 | 减到一到三 dB，按均衡、压缩、饱和重排 |
| 整体仍不一致 | 编组当成总线，信号没相加 | 为需统一处理的轨建立总线 |
| 问题被压得更平 | 平衡本身错了 | 先修单轨平衡，再动总线 |
| 层级太深难排查 | 总线嵌套过多 | 减少层级，按角色重建 |
| 瞬态消失 | 串联压缩压软了鼓 | 改用并联压缩保留起音 |

## 练习与验收标准

取一段多轨工程，建立鼓与人声两条总线，先校准增益结构，再做轻度压缩与一次 A/B。验收标准：编组与总线用途区分清楚；进入总线时无过载；压缩量在一到三 dB 范围；A/B 中整体更贴而音乐性不变；能说出一条不该建立总线的情形。若某项失败，先修增益结构与平衡。练习测的是信号流判断，不是插件数量。

## 相关条目

进一步对照：[[glossary:bus]]、[[glossary:compressor]]、[[glossary:sidechain]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Groups and Buses">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Groups and Buses</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Summing tracks into a bus, or tying their controls together, so a mix can be shaped in fewer,</text>
  <text x="36" y="94" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">clearer moves.</text>
  <line x1="36" y1="120" x2="884" y2="120" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="152" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="152" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why you reach for it</text>
  <rect x="36" y="177" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="177" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="200" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="200" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Principle and practice</text>
  <rect x="36" y="225" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="225" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="248" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="248" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Settings and trade-offs</text>
  <rect x="36" y="273" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="273" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="296" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="296" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What the ear catches</text>
  <rect x="36" y="321" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="321" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="344" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="344" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Easy to get wrong</text>
  <rect x="36" y="369" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="369" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="392" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="392" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Who this is for and what you will learn</text>
  <rect x="36" y="417" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="417" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="440" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="440" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What it is: drawing the boundary</text>
  <rect x="36" y="465" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="465" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="488" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="488" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why it works: mechanism and trade-offs</text>
  <rect x="36" y="513" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="513" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="536" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="536" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Actionable steps</text>
  <rect x="36" y="561" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="561" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="584" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="584" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
Grouping ties the controls of several tracks together; a bus sums their sound. The first manages actions, the second manages signal.

## Why you reach for it

Compressing and EQing every track separately makes the whole mix crowded and inconsistent. Summing drums, vocals or strings to a bus first lets you process them as one thing, saving plug-ins and keeping a common tone.

## Principle and practice

A group affects control only, such as moving or muting tracks together; a bus actually adds the signals. Buses can run in series or parallel. A reverb return is another kind of bus, where all sends meet. Gain staging must be right first, or bus compression only squeezes an already overloaded sum.

## Settings and trade-offs

Keep bus compression light, with one to three dB of movement. Use EQ to see overall masking, not to fix single tracks. Parallel compression keeps transients. The usual order is EQ, compression, saturation, but trust your ears.

## What the ear catches

A compressed drum bus makes kick and bass sit closer; a compressed string bus smooths the roughness of unison. The demo is an ensemble timbre, so hear the whole first, then ask whether it should be compressed.

```audiolab
{"type": "instrument", "gm": "Brass Section", "synth": "brass", "phrase": ["C4", "F4", "G4", "C5"], "label": "Material for a brass bus", "label_en": "Material for a brass bus", "hint": "先听齐奏的毛边，再想象轻度压缩", "hint_en": "Hear the unison edge, then imagine gentle compression"}
```

## Easy to get wrong

More buses is not more professional; deeper hierarchies are harder to troubleshoot. Bus compression cannot rescue a bad balance; it only flattens the problem.

## Who this is for and what you will learn

This is for people already processing tracks individually whose mix still lacks consistency. You do not need more plug-ins; you need to tell tying controls from summing signal. By the end you should explain the difference, know gain staging must be right first, and use light bus compression to make drums or strings feel like one thing. The aim is fewer plug-ins and a consistent sound, not an ever-deeper hierarchy.

## What it is: drawing the boundary

Grouping ties the controls of several tracks together; a bus sums their sound. The first manages actions such as moving or muting tracks together; the second actually adds signals. Buses can run in series or parallel, and a reverb return is another kind of bus where all sends meet. The boundary is controls or signal: a group does not change audio, a bus does. Treating a group as a bus makes you think shared controls equal a fused sound; treating a bus as a group makes you fix single-track problems at the wrong level.

## Why it works: mechanism and trade-offs

Compressing and EQing every track separately makes the mix crowded and inconsistent. Summing drums, vocals or strings to a bus first lets you process them as one thing, saving plug-ins and keeping a common tone. Gain staging must be right first, or bus compression only squeezes an already overloaded sum. Keep compression light, with one to three dB of movement; use EQ to see overall masking, not to fix single tracks; parallel compression keeps transients. The trade-off: deeper hierarchies are harder to troubleshoot, more buses are not more professional, and compression cannot rescue a bad balance.

## Actionable steps

1. List tracks and roles, group them as drums, vocals, strings and so on, and decide which need shared control.
2. Use grouping for tracks that only need to move or mute together; build buses for tracks needing summed processing.
3. Calibrate gain staging first and confirm no track overloads on the way into the bus.
4. Apply light bus compression with one to three dB of movement; avoid flattening.
5. Use EQ to view overall masking rather than fix single tracks; use parallel compression to keep transients.
6. A/B the result and confirm the whole sits closer and the roughness smooths, without going duller.

## A concrete case

Imagine a Carmen-like score with many layers: strings, winds and percussion each go to a bus, and overall processing happens on three buses rather than a pile of per-track plug-ins. Contrast a game boss cue where drums and synths are clearly layered, each on its own bus; a compressed drum bus makes kick and bass sit closer. Contrast a baroque concerto with its solo-tutti contrast, good practice for overall bus treatment. The demo offers a brass unison with roughness; hear the whole first, then imagine gentle compression smoothing it. But if the balance is wrong, compression only flattens the problem.

```image
{"src":"assets/images/prod-groups-and-buses-en.svg","alt":"编组与总线的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Groups and Buses: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: a checklist

Four passes. Pass one, fusion: after drum-bus compression, do kick and bass sit closer rather than duller. Pass two, roughness: does the string unison smooth without losing character. Pass three, transients: does parallel compression keep the attack while series compression may soften the drums. Pass four, hierarchy: mute layer by layer and confirm each bus contributes clearly without depth so great it is hard to locate a problem. Only when all four pass does the bus structure earn its place. If you only hear the whole getting louder or flatter, check gain staging and compression amount.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check and fix |
| --- | --- | --- |
| Bus compression sounds dull | Too much compression or odd order | Reduce to one to three dB, reorder EQ, compression, saturation |
| Whole still inconsistent | Group used where a bus was needed | Build a bus for tracks needing summed processing |
| Problem flattened, not fixed | The balance was wrong | Fix single-track balance before the bus |
| Hierarchy too deep to trace | Too many nested buses | Reduce depth and rebuild by role |
| Transients vanish | Series compression softened the drums | Use parallel compression to keep the attack |

## Exercises and acceptance criteria

Take a multi-track session, build drum and vocal buses, calibrate gain staging, apply light compression and A/B it. Acceptance criteria: group and bus roles clearly separated; no overload entering the buses; compression within one to three dB; the whole sits closer in A/B with musicality unchanged; you can name one case where a bus should not be built. If any item fails, fix gain staging and balance first. The exercise tests signal-flow judgement, not plug-in count.

## Related entries

See also: [[glossary:bus]], [[glossary:compressor]], [[glossary:sidechain]].
:::
