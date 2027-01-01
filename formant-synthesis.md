---
id: formant-synthesis
site: prod
cat: B3
title: 形式合成
title_en: Formant Synthesis
summary: 用几个共振峰代替滤波器，让合成器唱出元音。
summary_en: Replace the filter with a few resonant peaks and a synth can sing vowels.
level: standard
tags: [合成, 形式, 元音, 共振峰]
tags_en: [synthesis, formant, vowel, resonance]
alias: [形式合成, 共振峰合成, 元音合成, formant synthesis]
links:
  - "[[glossary:timbre]]"
  - "[[glossary:synthesizer]]"
  - "[[instrument:vocoder]]"
  - "[[period:contemporary]]"
instances:
  - oga-000008 | 合唱音色贯穿全曲，元音般的共振峰最容易听出
  - oga-000135 | 合唱铺底连奏整段，峰位移动带来的元音变化清楚
  - oga-000040 | 合唱与打击乐并置，人声的喉音与气声可分开听
sources:
  - Miller Puckette, The Theory and Technique of Electronic Music.
  - Curtis Roads, The Computer Music Tutorial.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="形式合成">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">形式合成</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">用几个共振峰代替滤波器，让合成器唱出元音。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么会用到它</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">声音是怎么来的</text>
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
## 为什么会用到它

人声唱「啊」和「呜」时，声带给的音高差不多，差别全在口腔的共振。合成器能不能不录人声，只靠几个峰就做出元音？

## 声音是怎么来的

元音的能量集中在几个共振峰上，第一峰约在 300 至 800 Hz，第二峰约在 800 至 2500 Hz，第三峰再往上。形式合成不去模拟声带波形，而是把一串谐波送进几个窄带谐振器，峰的位置决定听到哪个元音。峰越窄越高，元音越清楚；峰太宽则像含混的哼声。声码器走的是另一条路，用真实人声去控制滤波器组，但两者都靠共振峰工作。

## 旋钮与耳朵

第一峰抬高会让声音更「喉」，第二峰前移会让「啊」偏向「诶」。峰的带宽决定清晰度，窄带宽像机器在念字，宽带像捂着嘴唱。加一点气声噪声会更像人，但太多会盖住音高。滑音从一个元音过渡到另一个元音时，峰要跟着移动，否则会听见断裂。

## 耳朵要抓的点

先听合唱铺底的长音，注意它有一种「有字但听不清」的感觉。再听哨音，窄峰让高音像「呜」。最后对比纯锯齿，锯齿没有峰，所以只是亮，不会像在唱。

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"vocal","phrase":["A3","E4","A4","E5"],"label":"共振峰堆出的元音","label_en":"Vowels built from formant peaks","hint":"先听合唱长音，再想象只留下第一峰与第二峰；峰位一改，同一个音会从「啊」滑向「呜」","hint_en":"Hear the choir tone, then imagine keeping only the first two peaks; moving them slides the same note from an ah toward an oo"}
```

## 容易弄错的

以为形式合成只能做人声；以为峰越多越像人，其实前两峰最关键；把它和声码器混为一谈。

## 读者前提与学习目标：这是什么

前提：你知道谐波是什么，也知道滤波器能改变频谱。学完要能回答：形式合成为什么只用几个峰就能唱出元音，前两峰各管什么，怎么区分它和声码器。下面的频点与带宽都是起点，人声差异很大，按目标音色校准。读完你应当能在一段合成音里指出三件事：第一峰的位置，第二峰的移动方向，带宽是偏窄还是偏宽。

## 为什么这些判据成立

元音的能量集中在几个共振峰上：第一峰约在三百到八百赫兹，第二峰约在八百到二千五百赫兹，第三峰再往上。形式合成不模拟声带波形，而是把一串谐波送进几个窄带谐振器，峰的位置决定听到哪个元音。峰越窄越高，元音越清楚；峰太宽则像含混的哼声。前两峰最关键，因为它们的相对位置区分了大多数元音；第三峰及更高峰主要提供辨识度与个性。声码器走的是另一条路：用真实人声控制滤波器组，但两者都靠共振峰工作，所以不能把声码器当成形式合成的同义词。再补一条：谐波源提供音高与能量，谐振器只负责雕刻频谱，所以改变音高时不必重设峰位，除非你在做元音滑音。

```image
{"src":"assets/images/prod-formant-synthesis.svg","alt":"形式合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Formant Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 从锯齿波起，先不加峰，记住它只是亮，并不像在唱。
2. 加第一峰，起点放在五百赫兹附近；抬高它，听声音变喉。
3. 加第二峰，起点放在一千二百赫兹附近；前移它，听啊偏向诶。
4. 调带宽，起点用六十到一百二十赫兹；窄峰像机器念字，宽峰像捂嘴唱。
5. 加少量气声噪声，起点低于谐波电平十二分贝；太多会盖住音高。
6. 做一次元音滑音，让峰随音高移动；若中途断裂，先查峰有没有跟上。调完峰位后回到零位再听一次，确认变化确实是峰造成的，而不是电平整体提高。
7. 回到本页 audiolab：先听合唱长音，再想象只留第一峰与第二峰，同一个音会从啊滑向呜。

## 具体案例

示例一：合唱铺底的长音有一种有字但听不清的感觉；起点是把峰放在人声常见区间并给中等带宽，听感自然落在元音附近而不落在具体字上。示例二：哨音式的窄峰让高音像呜；起点是把第二峰前移并收窄带宽，听感从啊转向呜。示例三：纯锯齿没有峰，所以只是亮，不会像在唱；把前两峰加回，同一条锯齿立刻获得人声感。三例说明：判断形式合成是否起作用，不看音高变没变，而看峰位与带宽是否造成元音感。记录时把峰位写在频点上，而不是写亮一点、暗一点，下次复现才有依据。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 听起来像哼哼 | 峰太宽 | 起点：带宽收到六十到一百二十赫兹 |
| 像机器念字 | 峰太窄、太硬 | 起点：略放宽带宽，减小峰间落差 |
| 没有元音感 | 只用了锯齿没加峰 | 起点：先加第一峰与第二峰 |
| 音高被盖住 | 气声噪声过多 | 起点：噪声低于谐波十二分贝 |
| 滑音处断裂 | 峰没有随音高移动 | 起点：让峰位跟滑音同步 |
| 误把声码器当形式合成 | 混淆控制方式 | 起点：看是峰控制声音，还是人声控制滤波器 |

## 练习与验收标准

练习一：用锯齿波加两个峰做出啊与呜，写出各自的峰位起点。验收：只动第二峰就能从啊转到呜。练习二：把带宽从窄调到宽，记录听感从机器念字到哼哼的转折点。验收：能用带宽解释清晰度。练习三：听一段形式合成与一段声码器，说出控制方式的区别。验收：能指出谁控制滤波器。三项全过，你就能用峰位与带宽写出可核查的判据；三项记录齐全后，同一条音色可以在另一台合成器上复查。

## 相关条目

进一步对照：[[glossary:timbre]]、[[glossary:synthesizer]]、[[instrument:vocoder]]、[[period:contemporary]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Formant Synthesis">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Formant Synthesis</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Replace the filter with a few resonant peaks and a synth can sing vowels.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why reach for it</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Where the sound comes from</text>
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
{"src":"assets/images/prod-formant-synthesis-en.svg","alt":"形式合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Formant Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Why reach for it

A singer's pitch barely changes between an ah and an oo; the difference lies in the mouth's resonances. Can a synth make vowels from a few peaks without recording a voice?

## Where the sound comes from

Vowel energy gathers around a few formants. The first sits near 300 to 800 Hz, the second near 800 to 2500 Hz. Formant synthesis does not mimic the vocal folds; it feeds a harmonic source into narrow resonators, and peak positions decide which vowel is heard. Narrow, tall peaks make the vowel clear; broad peaks turn it into a vague hum. A vocoder uses a real voice to control a filter bank, but both depend on formants.

## Knobs and ears

Lifting the first peak makes the tone throatier; moving the second forward pulls an ah toward an eh. Peak bandwidth sets intelligibility: narrow reads as a machine speaking, wide as singing behind a hand. A little breath noise adds humanity, but too much masks the pitch. When a glide moves between vowels, the peaks must travel too or the sound breaks.

## What the ear should catch

Hear a choir pad and notice that it seems to hold words without saying them. Then hear a whistle-like tone, where a narrow peak makes the top sound like oo. Finally compare a plain sawtooth; it has no peaks, so it is only bright and never seems to sing.

```audiolab
{"type": "instrument", "gm": "Choir Aahs", "synth": "vocal", "phrase": ["A3", "E4", "A4", "E5"], "label": "Vowels built from formant peaks", "label_en": "Vowels built from formant peaks", "hint": "先听合唱长音，再想象只留下第一峰与第二峰；峰位一改，同一个音会从「啊」滑向「呜」", "hint_en": "Hear the choir tone, then imagine keeping only the first two peaks; moving them slides the same note from an ah toward an oo"}
```

## Easy to get wrong

That formant synthesis can only imitate voices; that more peaks sound more human, when the first two matter most; that it is the same thing as a vocoder.

## Prerequisites and learning goals: what this is

You know what a harmonic is and that a filter changes a spectrum. By the end you should answer: why a few peaks are enough to sing vowels, what the first two peaks each control, and how to tell formant synthesis from a vocoder. Frequencies and bandwidths below are starting points; voices differ widely, so calibrate to the target timbre. You should finish able to point to three things in a synthesised tone: where the first peak sits, which way the second peak moves, and whether the bandwidth is narrow or wide.

## Why these criteria hold

Vowel energy gathers around a few formants. The first sits near 300 to 800 Hz, the second near 800 to 2500 Hz, and the third higher still. Formant synthesis does not mimic the vocal folds; it feeds a harmonic source into narrow resonators, and peak positions decide which vowel is heard. Narrow, tall peaks make the vowel clear; broad peaks turn it into a vague hum. The first two matter most because their relative position separates most vowels, while the third and higher peaks mainly add identity. A vocoder takes the other road: a real voice controls a filter bank, but both depend on formants, so a vocoder is not a synonym for formant synthesis. One more point: the harmonic source supplies pitch and energy while the resonators only carve the spectrum, so changing pitch need not reset the peaks unless you are gliding between vowels.

## Executable steps: how to hear it

1. Start from a sawtooth with no peaks and note that it is only bright and never seems to sing.
2. Add the first peak at 500 Hz as a starting point; raise it and hear the tone turn throatier.
3. Add the second peak at 1200 Hz as a starting point; move it forward and hear an ah pull toward an eh.
4. Set bandwidth to 60 to 120 Hz as a starting point; narrow peaks read as a machine speaking, wide ones as singing behind a hand.
5. Add a little breath noise, at 12 dB below the harmonics as a starting point; too much masks the pitch.
6. Perform one vowel glide with the peaks moving alongside the pitch; if it breaks, check whether the peaks kept up. After setting the peaks, return to zero and listen again to confirm the change came from the peaks and not from a level rise.
7. Return to the audiolab: hear the choir tone, then imagine keeping only the first two peaks; the same note slides from an ah toward an oo.

## A concrete case

Case one, a choir pad: it seems to hold words without saying them; as a starting point, put the peaks in the common vocal range with medium bandwidth and the impression lands near a vowel without landing on a word. Case two, a whistle-like tone: a narrow second peak moved forward makes the top sound like oo. Case three, a plain sawtooth: with no peaks it is only bright and never sings; bring the first two peaks back and the same sawtooth gains a vocal character at once. All three show that formant synthesis is judged by peak position and bandwidth, not by whether the pitch changed. Record peak positions as frequencies rather than as brighter or darker, so the setting can be reproduced.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Sounds like humming | Peaks too wide | Starting point: narrow bandwidth to 60 to 120 Hz |
| Machine-speaking quality | Peaks too narrow and hard | Starting point: widen slightly and reduce the peak difference |
| No vowel character | Sawtooth with no peaks | Starting point: add the first and second peaks |
| Pitch masked | Too much breath noise | Starting point: keep noise 12 dB below the harmonics |
| Glide breaks | Peaks did not follow the pitch | Starting point: move peaks in sync with the glide |
| Vocoder confused with formants | Control method mixed up | Starting point: ask whether peaks control sound or a voice controls filters |

## Exercises and acceptance criteria

Exercise one: make ah and oo from a sawtooth plus two peaks and write the peak starting points for each. Pass: moving only the second peak turns ah into oo. Exercise two: sweep bandwidth from narrow to wide and note where machine speech becomes humming. Pass: you explain it through bandwidth. Exercise three: hear a formant passage and a vocoder passage and state the control difference. Pass: you can say which side controls the filters. Pass all three and you can write formants as checkable peak and bandwidth values; with all three recorded, the same tone can be rechecked on another synthesizer.

## Related entries

See also: [[glossary:timbre]], [[glossary:synthesizer]], [[instrument:vocoder]], [[period:contemporary]].
:::
