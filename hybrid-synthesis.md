---
id: hybrid-synthesis
site: prod
cat: B3
title: 混合合成
title_en: Hybrid Synthesis
summary: 采样与合成各取一半，既要有真实感，也要能变形。
summary_en: Take half a sample and half a synth, keeping the realism while gaining the ability to morph.
level: standard
tags: [合成, 混合, 采样, 数字]
tags_en: [synthesis, hybrid, sampling, digital]
alias: [混合合成, 采样加合成, 混合音源, hybrid synthesis]
links:
  - "[[glossary:synthesizer]]"
  - "[[glossary:sampler]]"
  - "[[instrument:dx7-fm]]"
  - "[[period:contemporary]]"
instances:
  - oga-000270 | 采样吉他、方波主音与暖铺底同场，两种音源互相补位
  - oga-000327 | 失真吉他、弦乐与锯齿主音叠置，采样与合成共用一个编曲
  - oga-000319 | 方波、锯齿与合成弦乐并置，电子音色里仍有钢琴与贝斯
sources:
  - Curtis Roads, The Computer Music Tutorial.
  - Udo Zölzer, DAFX.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="混合合成">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">混合合成</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">采样与合成各取一半，既要有真实感，也要能变形。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">这件事难在哪</text>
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
## 这件事难在哪

采样像照片，真实但不便变形；合成像素描，可改但缺细节。混合合成把两者放进同一台乐器，问题是它们怎样分工才不互相打架。

## 声音是怎么来的

常见做法有三种：采样过合成器的滤波器与包络，让录音获得新的动态；合成层叠在采样上，补足低频或高频；用采样触发合成，例如用真实音头带动合成尾音。数字合成器时代，采样与 FM、波表共用一套键盘与调制。分工的关键在频段与时间：采样负责音头与噪声，合成负责持续段与变形，或者反过来。

## 旋钮与耳朵

两层同时起音会显得厚，但相位与音量稍有不齐就会糊。采样层做音头、合成层做尾巴时，衔接点的音量要平滑，否则听见「换了一个音」。滤波与包络同时作用于两层时，参数翻倍，调试要一层一层来。失谐会让两层拍频，适度变宽，过度则音高不稳。

## 耳朵要抓的点

先听钢琴与合成铺底的叠加，注意真实音头与合成尾巴的接缝。再听失真吉他配锯齿主音，判断哪一层在提供中频。最后听电子曲里的贝斯，是采样贝斯还是合成贝斯，往往靠音头与尾音判断。

```audiolab
{"type":"instrument","gm":"Electric Piano 1","synth":"struck","phrase":["C4","E4","G4","B4"],"label":"采样层与合成层的分工","label_en":"A sample layer and a synth layer dividing the work","hint":"先按真实音色听采样层，再按合成近似听合成层；混合时让采样管音头、合成管尾音，接缝才不突兀","hint_en":"Play the real timbre for the sample layer, then the synth approximation; let the sample own the attack and the synth the tail so the seam stays smooth"}
```

## 容易弄错的

以为混合就是简单叠两层；以为采样层一定更真实；忽略相位、音量与包络的衔接。

## 读者前提与学习目标：这是什么

前提：你知道采样是录音片段，合成是振荡器加包络，也知道滤波器与包络的作用。学完要能回答：混合合成怎样分工才不打架，音头与尾音的接缝怎么调，什么时候该用采样、什么时候该用合成。下面的电平、音分与频率都是起点，按素材重校。读完你应当能在一段混合音色里指出三件事：哪一层提供音头，哪一层提供持续段，接缝在哪个时间点。

## 为什么这些判据成立

采样像照片，真实但不便变形；合成像素描，可改但缺细节。混合合成把两者放进同一台乐器，分工的关键在频段与时间：采样负责音头与噪声，合成负责持续段与变形，或者反过来。两层同时起音会显得厚，但相位与音量稍有不齐就会糊；采样层做音头、合成层做尾巴时，衔接点的音量要平滑，否则听见换了一个音。滤波与包络同时作用于两层时参数翻倍，调试要一层一层来。失谐会让两层拍频，适度变宽，过度则音高不稳。判断先后的起点是把两层分别静音，只听其中一层的音头与尾音；如果两层都像音头，说明分工没写清。

```image
{"src":"assets/images/prod-hybrid-synthesis.svg","alt":"混合合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Hybrid Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先单独听采样层，记住它的音头与噪声；再单独听合成层，记住它的持续段。
2. 决定分工：起点让采样管音头前十到三十毫秒，合成管余下的持续段；反向分工也可以，但要写清楚。
3. 对齐两层起音时间，起点偏差不超过五毫秒；偏差一大就会听见两个音头。
4. 调接缝：在十到三十毫秒处让采样层淡出、合成层淡入，两边电平在交点相等。
5. 分别调滤波与包络，不要同时改两层；起点把合成层截止频率设在采样亮度的附近，再逐格调。
6. 失谐起点给合成层加五到十音分，只加一层；超过这个范围音高会不稳。
7. 回到本页 audiolab：先按真实音色听采样层，再按合成近似听合成层，最后听接缝是否平滑。

## 具体案例

示例一：钢琴采样叠合成铺底。音头由钢琴给出，尾音由铺底延长；起点是让铺底在钢琴音头之后二十毫秒进入，交点电平持平。示例二：失真吉他配锯齿主音。先判断哪一层提供中频，起点是让吉他占中低、锯齿占中高，避免同频叠加；若两层都在中频，轮廓会糊。示例三：电子曲里的贝斯。判断是采样贝斯还是合成贝斯，靠音头与尾音：采样贝斯音头有噪声细节，合成贝斯尾音更整齐；起点是把两层的音头错开五毫秒再听。三例说明：混合的可核查对象是时间分工、频率分工与接缝电平。记录分工时写毫秒数与频段，而不是写真实一点、亮一点。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 听见两个音头 | 两层起音时间不齐 | 起点：偏差压到五毫秒以内 |
| 接缝像换了个音 | 交点电平不相等 | 起点：在十到三十毫秒处做交叉淡变 |
| 声音发糊 | 两层同频且同相 | 起点：按频段分工，或轻微失谐 |
| 音高不稳 | 失谐过度 | 起点：只给一层加五到十音分 |
| 调试越调越乱 | 同时改两层的滤波与包络 | 起点：一层一层调 |
| 采样层并不更真实 | 采样只覆盖有限音区 | 起点：换音区素材或改用合成层 |

## 练习与验收标准

练习一：给一段采样与一段合成写分工表，标出音头层、持续层与交叉时间点。验收：交点电平相等。练习二：把两层起音错开十毫秒后听，写出听到的变化。验收：能指出两个音头出现的位置。练习三：听一段混合贝斯，判断采样层与合成层各管哪一段。验收：能用音头与尾音解释。三项全过，你就能把混合写成可核查的分工表。

## 相关条目

进一步对照：[[glossary:synthesizer]]、[[glossary:sampler]]、[[instrument:dx7-fm]]、[[period:contemporary]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Hybrid Synthesis">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Hybrid Synthesis</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Take half a sample and half a synth, keeping the realism while gaining the ability to morph.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What makes it hard</text>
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
{"src":"assets/images/prod-hybrid-synthesis-en.svg","alt":"混合合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Hybrid Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What makes it hard

A sample is a photograph, realistic but hard to reshape; a synth is a sketch, flexible but short on detail. Hybrid synthesis puts both in one instrument, and the question is the division of work.

## Where the sound comes from

A sample can pass through the synth's filter and envelope for new dynamics. A synth layer can fill missing low or high energy. A sample can trigger a synth, so a real attack leads into a synthetic tail. Samples now share one keyboard and modulation system with FM and wavetables. The division follows frequency and time: the sample owns attack and noise, the synth owns sustain and transformation, or the reverse.

## Knobs and ears

Two layers starting together sound thick, but a small phase or level mismatch muddies them. When the sample supplies the attack and the synth the tail, level must be smooth at the join or it sounds like another note. Filter and envelope on both layers double every adjustment, so tune one at a time. Detuning makes layers beat; a little widens the tone, too much makes pitch unstable.

## What the ear should catch

Hear a piano layered with a pad and listen for the seam between attack and tail. Then hear distorted guitars with a saw lead and decide which layer supplies midrange. Finally hear the bass; whether it is sampled or synthesized usually shows in attack and tail.

```audiolab
{"type": "instrument", "gm": "Electric Piano 1", "synth": "struck", "phrase": ["C4", "E4", "G4", "B4"], "label": "A sample layer and a synth layer dividing the work", "label_en": "A sample layer and a synth layer dividing the work", "hint": "先按真实音色听采样层，再按合成近似听合成层；混合时让采样管音头、合成管尾音，接缝才不突兀", "hint_en": "Play the real timbre for the sample layer, then the synth approximation; let the sample own the attack and the synth the tail so the seam stays smooth"}
```

## Easy to get wrong

That hybrid means stacking two layers; that the sampled layer is always more realistic; that phase and level joins need no attention.

## Prerequisites and learning goals: what this is

You know a sample is a recorded fragment, synthesis is oscillators plus envelopes, and what filters and envelopes do. By the end you should answer: how a hybrid divides work without fighting, how to adjust the seam between attack and tail, and when to use a sample versus a synth. Levels, cents and frequencies below are starting points to recheck against the material. You should finish able to point to three things in a hybrid tone: which layer supplies the attack, which supplies the sustain, and the time of the seam.

## Why these criteria hold

A sample is a photograph, realistic but hard to reshape; a synth is a sketch, flexible but short on detail. Hybrid synthesis puts both in one instrument, and the division follows frequency and time: the sample owns attack and noise, the synth owns sustain and transformation, or the reverse. Two layers starting together sound thick, but a small phase or level mismatch muddies them; when the sample supplies the attack and the synth the tail, level at the join must be smooth or it sounds like another note. Filter and envelope on both layers double every adjustment, so tune one at a time. Detuning makes layers beat; a little widens the tone, too much makes pitch unstable. To judge which layer owns what, mute one at a time and listen to the attack and tail of the other; if both sound like attacks, the division has not been written.

## Executable steps: how to hear it

1. Hear the sample layer alone and note its attack and noise; then hear the synth layer alone and note its sustain.
2. Decide the division: as a starting point let the sample own the first 10 to 30 milliseconds and the synth the remaining sustain; the reverse works too, but write it down.
3. Align the attacks with no more than five milliseconds of difference as a starting point; a larger gap gives two attacks.
4. Set the seam: fade the sample out and the synth in between 10 and 30 milliseconds, with equal levels at the crossing.
5. Tune filter and envelope one layer at a time; as a starting point put the synth cutoff near the sample's brightness, then adjust step by step.
6. Detune by five to ten cents on one layer only as a starting point; beyond that the pitch wobbles.
7. Return to the audiolab: play the real timbre for the sample layer, then the synth approximation, and judge whether the seam stays smooth.

## A concrete case

Case one, a piano sample layered with a pad: the piano gives the attack and the pad extends the tail; as a starting point let the pad enter 20 milliseconds after the piano attack with equal levels at the crossing. Case two, distorted guitars with a saw lead: decide which layer supplies the midrange; as a starting point put the guitar in the low mids and the saw in the upper mids so they do not stack, because two mid-heavy layers blur the contour. Case three, a bass in an electronic track: tell a sampled from a synthesised bass by attack and tail; the sampled attack has noise detail, the synth tail is tidier, and the starting point is to offset the attacks by five milliseconds and listen. All three show that the checkable objects in a hybrid are time division, frequency division and seam level. Record the division in milliseconds and frequency bands rather than as more realistic or brighter.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Two attacks heard | Attack times not aligned | Starting point: keep the difference under five milliseconds |
| Seam sounds like another note | Levels unequal at the crossing | Starting point: crossfade over 10 to 30 milliseconds |
| Sound muddies | Same frequency and same phase | Starting point: divide by frequency or detune slightly |
| Pitch unstable | Too much detune | Starting point: five to ten cents on one layer only |
| Tuning gets chaotic | Both layers' filters changed together | Starting point: tune one layer at a time |
| Sample is not more realistic | Sample covers limited registers | Starting point: change register material or use the synth layer |

## Exercises and acceptance criteria

Exercise one: write a division table for a sample and a synth with attack layer, sustain layer and crossing time. Pass: levels are equal at the crossing. Exercise two: offset the attacks by ten milliseconds and write what you hear. Pass: you can name where the two attacks appear. Exercise three: hear a hybrid bass and say which layer owns which part. Pass: you explain it through attack and tail. Pass all three and you can write a hybrid as a checkable division table.

## Related entries

See also: [[glossary:synthesizer]], [[glossary:sampler]], [[instrument:dx7-fm]], [[period:contemporary]].
:::
