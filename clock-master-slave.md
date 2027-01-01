---
id: clock-master-slave
site: prod
cat: B2
title: 时钟源与主从
title_en: Clock Source and Master-Slave
summary: 多台设备共用一条时间基准，只能有一个主时钟。
summary_en: Several devices can share one time base, but only one of them may be the master clock.
level: standard
tags: [音序, 时钟, 同步, MIDI]
tags_en: [sequencing, clock, sync, MIDI]
alias: [时钟源, 主从时钟, 主时钟, clock source, master clock, slave]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:sample-rate]]"
  - "[[instrument:sequencer]]"
instances:
  - groove-001103 | 迪斯科的四拍脉冲，速度稳定到可以当基准
  - atepp-000195 | 自由速度的钢琴独奏，无法跟随固定时钟
  - mutopia-001330 | 多声部合奏，各声部必须共用一条时间线
sources:
  - MIDI 时钟的二十四拍分辨率与字时钟定义——依据来自MIDI 规范。
  - 主从同步链路与漂移的排查方法，对照录音棚工程惯例整理。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="时钟源与主从">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">时钟源与主从</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">多台设备共用一条时间基准，只能有一个主时钟。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么会碰到</text>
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
多台设备一起工作时，只能有一个时钟源，其余设备跟随它走。

## 为什么会碰到

音源、鼓机、音频接口各有自己的晶振，频率不会完全一致。两台设备各走各的时钟，几分钟后就会错开，录进来的音轨对不上。

## 它怎么工作

主设备发出时钟脉冲，从设备按脉冲推进。MIDI 时钟每四分音符发二十四拍，精度到消息级；字时钟是音频采样的节拍；两者解决的对象不同。主从链越长，累积的抖动越多。

## 旋钮与做法

只设一个主时钟，通常让音频接口当主，DAW 跟随外部时钟；从设备切到外部同步并确认采样率一致；避免把多台设备串成过长的链，能用分配器就用分配器；录音前先跑一分钟，检查有没有漂移。

## 耳朵要抓的点

两台设备漂移时，同一材料会慢慢出现梳状滤波般的金属声。稳定时声像不动，不稳定时高频会周期性摆动。

## 容易弄错的

MIDI 时钟不传音频，字时钟也不传音符。设备越多不代表同步越好，主从关系混乱才是常见故障源。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q","bpm":120,"label":"一台机器的脉冲","label_en":"Pulse from one machine","hint":"听它有多稳，再想第二台设备如何跟上","hint_en":"Hear its steadiness, then how a second device follows"}
```

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道电子设备靠晶振产生节拍，也知道两台设备各自走时会出现微小差别。你不必先学锁相环电路，但要分清两种时钟：MIDI 时钟传的是拍子消息，字时钟传的是采样节拍，它们解决的不是同一件事。学完应该能回答三个问题：时钟源与主从是什么，为什么只能有一个主时钟，以及怎么从声像与高频的摆动判断同步是否稳定。下面的二十四拍、跑一分钟都只是起点和示例，用来建立第一次检查的尺度，不是固定规程；真正的判断要来自你自己的链路。本节之后的所有判据都围绕三条线：谁在发脉冲、谁在跟随、跑了多久之后还齐不齐。

## 为什么这些判据成立
音源、鼓机、音频接口各有自己的晶振，频率不会完全一致；两台设备各走各的时钟，几分钟后就会错开，录进来的音轨对不上。主从结构之所以必要，是因为只有把一条时间基准定为唯一来源，所有设备才有共同的"现在"。MIDI 时钟每四分音符发二十四拍，精度到消息级，它告诉设备"走到第几拍"；字时钟是音频采样的节拍，它告诉设备"什么时候取下一个样本"；两者解决的对象不同，所以不能用其中一个代替另一个。主从链越长，累积的抖动越多，因此能用分配器就把设备并联，而不要串成一条长链。录音前先跑一分钟再检查漂移，是因为短时间对齐不能证明长期稳定；漂移是缓慢积累的，只有跑过一段时间才会暴露。声像不动、高频不摆动，正是共用一条时间线的听觉证据。

```image
{"src":"assets/images/prod-clock-master-slave.svg","alt":"时钟源与主从的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Clock Source and Master-Slave: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先画出设备清单，起点是只标出谁能发时钟、谁能接收；确认全链路只有一个设备处于主模式。
2. 通常让音频接口当主，DAW 跟随外部时钟；起点是把 DAW 的外部同步打开，而不是让两边各走各的。
3. 把从设备切到外部同步，起点是逐台确认采样率与主设备一致；任何一台不一致都会留下隐患。
4. 避免把多台设备串成长链，起点是用分配器并联；若没有分配器，记录链路长度并在检查时重点关注末端设备。
5. 录音前先跑一分钟，起点是让同一段节拍材料在两台设备上同时走，检查有没有缓慢错开。
6. 听同一材料在漂移时的变化，起点是留意金属声与高频的周期性摆动；稳定时声像应该不动。
7. 回到本页 audiolab，听一台机器的四拍脉冲有多稳，再想第二台设备如何跟上；若你能说出"谁跟谁"，这套判据已经可用。

## 具体案例
示例一：迪斯科的四拍脉冲速度稳定到可以当基准，起点是把它当主时钟的听感参照，先记住四拍均匀落地时声像不动的样子。示例二：自由速度的钢琴独奏无法跟随固定时钟，起点是确认它不能被硬套到主时钟上——把 rubato 强行同步，只会破坏演奏。示例三：多声部合奏的各声部必须共用一条时间线，起点是让所有声部在同一时钟下走一分钟，再判断是否有声部慢慢错开。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，二十四拍与一分钟都只是起点示例，结论要来自你自己的链路检查。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 同一材料出现金属声 | 两台设备缓慢漂移 | 起点是确认只有一个主时钟，再跑一分钟复听 |
| 高频周期性摆动 | 同步不稳定 | 起点是检查从设备是否真的切到外部同步 |
| 声像慢慢偏移 | 链路时钟不一致 | 起点是逐台确认采样率与主设备相同 |
| 末端设备总是错开 | 主从链过长 | 起点是改用分配器并联，缩短链路 |
| 钢琴独奏听起来被拽住 | 把自由速度强套固定时钟 | 起点是让该声部脱离固定时钟，保留 rubato |
| 以为设备越多越稳 | 主从关系混乱 | 起点是画出谁主谁从的清单，再重新设一遍 |

## 练习与验收标准
练习一：画出一套三设备链路的主从关系，标出谁发脉冲、谁跟随。验收：能说明为什么只能有一个主时钟。练习二：把 DAW 分别从内部时钟与外部时钟启动，比较一分钟后的对齐情况。验收：能说清漂移是缓慢积累的，而不是立刻出现。练习三：听同一段节拍在同步与漂移两种状态下的高频与声像。验收：能指出摆动来自不同步，而不是音色本身。练习四：用分配器并联两台从设备，与串联版本比较。验收：能说明链路长度与抖动的关系。四项全过，才说明你能把主从同步当成可核查的工程问题。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:sample-rate]]、[[instrument:sequencer]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Clock Source and Master-Slave">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Clock Source and Master-Slave</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Several devices can share one time base, but only one of them may be the master clock.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why you meet it</text>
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
When several devices play together, only one can be the clock source and the rest must follow it.

```image
{"src":"assets/images/prod-clock-master-slave-en.svg","alt":"时钟源与主从的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Clock Source and Master-Slave: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Why you meet it

Synths, drum machines and audio interfaces each run on their own crystal, and the frequencies never match exactly. Two free-running clocks drift apart within minutes, and the recorded tracks no longer line up.

## How it works

A master sends pulses and slaves advance on them. MIDI clock sends twenty-four pulses per quarter note and works at message resolution; word clock is the beat of audio samples. They solve different problems, and a longer master-slave chain accumulates more jitter.

## Settings and practice

Set one master, usually the audio interface, with the DAW following external clock. Switch slaves to external sync and confirm matching sample rates. Avoid long chains and use a distributor where possible. Run for a minute before recording and check for drift.

## What the ear catches

Drift between two devices adds a metallic, comb-filtered colour to the same material. When locked, the image stays still; when not, high frequencies sway periodically.

## Common misunderstandings

MIDI clock carries no audio, and word clock carries no notes. More devices do not improve sync; confused master-slave roles are the usual fault.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q q q", "bpm": 120, "label": "Pulse from one machine", "label_en": "Pulse from one machine", "hint": "听它有多稳，再想第二台设备如何跟上", "hint_en": "Hear its steadiness, then how a second device follows"}
```

## Prerequisites and learning goals: what this is
Before reading, you only need to know that devices generate beats from crystals and that two devices keeping their own time drift slightly apart. You need no phase-locked-loop theory, but you must separate two kinds of clock: MIDI clock carries beat messages, word clock carries the sample beat, and they solve different problems. By the end you should answer three questions: what a clock source and master-slave are, why only one master is allowed, and how a still image or swaying highs tell you whether sync is stable. The twenty-four pulses and the one-minute run below are starting points and examples for a first check, not fixed procedure; the real judgement must come from your own chain. Every criterion that follows turns on three lines: who sends the pulse, who follows, and whether they are still aligned after running.

## Why these criteria hold
Synths, drum machines and audio interfaces each run on their own crystal, and the frequencies never match exactly. Two free-running clocks drift apart within minutes, so recorded tracks no longer line up. A master-slave structure is necessary because only one time base gives every device the same "now". MIDI clock sends twenty-four pulses per quarter note at message resolution, telling a device which beat it is on; word clock is the beat of audio samples, telling it when to take the next sample. They solve different problems, so neither can replace the other. A longer master-slave chain accumulates more jitter, so a distributor is better than a long serial chain. Running a minute before recording checks long-term stability, since alignment at a moment proves nothing about drift that builds slowly. A still image and steady highs are the audible evidence that one time line is shared.

## Executable steps: how to hear it
1. Draw the device list first, starting by marking which devices can send clock and which can receive; confirm exactly one device is in master mode.
2. Usually let the audio interface be master and have the DAW follow external clock; start by enabling the DAW's external sync rather than letting both run freely.
3. Switch slaves to external sync, starting by confirming one by one that sample rates match the master; any mismatch leaves a hidden fault.
4. Avoid a long serial chain, starting with a distributor to connect devices in parallel; without one, record the chain length and watch the end device during checks.
5. Run for a minute before recording, starting with the same beat material on two devices at once and listening for a slow drift.
6. Listen to the material while drifting, starting with metallic colour and periodic sway in the highs; when locked, the image should stay still.
7. Return to the audiolab on this page, hear how steady one machine's four-beat pulse is, then picture a second device following it. If you can say who follows whom, the criteria are working.

## A concrete case
Case one, the steady four-beat disco pulse: use it as an audible reference for a master clock, starting by memorising how the image stays still when the four beats land evenly. Case two, a free-tempo piano solo: it cannot follow a fixed clock, so start by confirming it should not be forced onto one — syncing rubato rigidly only breaks the performance. Case three, a multi-part ensemble: all parts must share one time line, so start by running every part under one clock for a minute, then judge whether any part slowly drifts. All three are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here, and twenty-four pulses and a minute are starting examples. The conclusion must come from your own chain check.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Metallic colour on the same material | Two devices slowly drifting | Start by confirming one master, then run a minute and listen again |
| Highs sway periodically | Sync is unstable | Start by checking whether slaves really are on external sync |
| Image drifts sideways | Device clock rates disagree | Start by matching each device's sample rate to the master |
| End device always misaligns | Master-slave chain too long | Start with a distributor to shorten the chain |
| Piano feels dragged | Free tempo forced onto a fixed clock | Start by letting that part run free and keeping the rubato |
| More devices assumed more stable | Master-slave roles confused | Start by drawing who is master and who follows, then set it again |

## Exercises and acceptance criteria
Exercise one: draw a three-device chain and mark who sends the pulse and who follows. Pass: you can say why only one master is allowed. Exercise two: start the DAW once on internal clock and once on external clock and compare alignment after a minute. Pass: you can explain that drift builds slowly rather than appearing at once. Exercise three: hear the same beat material locked and drifting, and compare highs and image. Pass: you can attribute sway to sync rather than tone. Exercise four: connect two slaves in parallel with a distributor and compare with the serial version. Pass: you can describe the link between chain length and jitter. Pass all four and you can treat master-slave sync as a checkable engineering problem.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:sample-rate]], [[instrument:sequencer]].
:::
