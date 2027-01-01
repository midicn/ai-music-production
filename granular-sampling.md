---
id: granular-sampling
site: prod
cat: B4
title: 粒子采样
title_en: Granular Sampling
summary: 把采样切成毫秒级颗粒再重组，能拉长、冻结，也能做出云雾般的质感。
summary_en: Chop a sample into millisecond grains and reassemble them to stretch, freeze or cloud the sound.
level: standard
tags: [粒子采样, 时间拉伸, 声音设计, 采样]
tags_en: [granular sampling, time stretch, sound design, sampling]
alias: [粒子采样, 颗粒合成, granular, 粒子]
links:
  - "[[glossary:sampler]]"
  - "[[glossary:sample-rate]]"
  - "[[glossary:timbre]]"
instances:
  - atepp-005388 | 拉威尔《绞刑架》的钢琴尾音，粒子处理能把余韵拉成持续音（C1）
  - cyberhymnal-000000 | 管风琴赞美诗的长音，颗粒化后变成缓慢起伏的声云（C1）
  - groove-000003 | 80 BPM 灵魂乐鼓循环，粒子处理可以把瞬态打散成节奏纹理（C1）
sources:
  - 粒子合成的窗函数与重叠原理——依据来自声音设计公开资料。
  - 颗粒长度与音色变化的关系，对照数字音频惯例整理。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="粒子采样">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">粒子采样</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">把采样切成毫秒级颗粒再重组，能拉长、冻结，也能做出云雾般的质感。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么会用到</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">它怎么工作</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">参数与做法</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">耳朵要抓的点</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">是什么：先划清边界</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么：机制与取舍</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">怎么听出来：逐项核查</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## 为什么会用到

想把一段录音拉长十倍又不改变音高，或想把一个和弦冻结成永不消失的云，常规的时间拉伸做不到，或者做出来满是金属味。粒子采样换了一个思路：不处理整段波形，而是把它切成无数短颗粒，再按新的时间与音高重新排布。

## 它怎么工作

每个颗粒只有几毫秒到一百多毫秒，带窗函数，避免切口产生咔嗒。颗粒按重叠方式排列，重叠越多越平滑，越少越有颗粒感。播放位置可以扫描、随机或冻结，扫描速度决定是拉长还是压缩。颗粒长度影响音色：太短会失去低频，太长会听出原来的音高片段。多个颗粒叠加时相位不一致，会产生梳状滤波与随机干涉。

## 参数与做法

先选颗粒长度，再从短到长试。重叠比例决定平滑度，声云用高重叠，节奏纹理用低重叠。扫描速度为零就是冻结，慢速正向扫描是拉长。加随机偏移可以打散金属感，但过多会失去音高感。用滤波与包络塑形，别指望粒子本身给出清晰的低频。处理后的素材适合做铺底、过渡与音效，不一定适合做主旋律。

## 耳朵要抓的点

在钢琴尾音里听余韵如何被拉成持续音，在管风琴长音里听声云的起伏，在鼓循环里听瞬态如何被打散成纹理。粒子处理的声音往往介于乐器与噪声之间，听的是质感而不是音高。

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"blown","phrase":["C3","G3","C4","E4","G4","E4","C4","G3"],"label":"拉长的声云","label_en":"A stretched cloud","hint":"每个音都被拉成一片，听颗粒重叠带来的流动感","hint_en":"Each note becomes a sheet of sound; hear the drift from overlapping grains"}
```

## 读者前提与学习目标

这一篇面向做过采样、想把一段声音拉长或冻结的人。你不需要会写算法，但要接受一个前提：粒子采样不处理整段波形，而是把它切成短颗粒再重排。读完应能选颗粒长度、设重叠比例、判断扫描速度，并能说清为什么处理后的素材适合铺底而不一定适合主旋律。目标是把金属味当成可诊断的症状，而不是玄学。

## 是什么：先划清边界

粒子采样把采样切成几毫秒到一百多毫秒的颗粒，每颗粒带窗函数避免切口咔嗒，再按重叠方式排列。播放位置可扫描、随机或冻结，扫描速度决定拉长还是压缩。颗粒长度影响音色：太短失去低频，太长听出原来的音高片段。多个颗粒相位不一致，会产生梳状滤波与随机干涉。边界在于听感：粒子处理的声音介于乐器与噪声之间，听的是质感而不是音高，所以不要拿它去承担清晰的主旋律。

## 为什么：机制与取舍

常规时间拉伸拉长十倍又不改变音高时，要么失败，要么满是金属味，粒子采样换了一条路：重排而不是变形。重叠越多越平滑，越少越有颗粒感；扫描速度为零就是冻结，慢速正向扫描是拉长。加随机偏移可以打散金属感，但过多会失去音高感。取舍在于：用滤波与包络塑形弥补低频，别指望粒子本身给出清晰低频；处理后的素材适合铺底、过渡与音效，把主旋律留给原始乐器。

```image
{"src":"assets/images/prod-granular-sampling.svg","alt":"粒子采样的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Granular Sampling: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 选一段干净素材，先定颗粒长度，从短到长试听。
2. 设重叠比例：声云用高重叠，节奏纹理用低重叠。
3. 设扫描速度：零为冻结，慢速正向为拉长，反向为压缩。
4. 加少量随机偏移打散金属感，逐步增加直到音高感开始流失就退回。
5. 用滤波与包络塑形补低频和轮廓，不要靠粒子本身。
6. 把结果放到铺底、过渡或音效位置，做一次 A/B 确认它没抢主旋律。

## 具体案例

设想把拉威尔《绞刑架》的钢琴尾音拉成持续音：取尾音的一小段，用较短颗粒与高重叠缓慢扫描，余韵变成一片流动的声云，原来的敲击感被抹平。对照管风琴赞美诗的长音，颗粒化后成为缓慢起伏的声云，方向感变弱、厚度增加。再对照 80 BPM 灵魂乐鼓循环：用低重叠与短颗粒把瞬态打散成节奏纹理，听的是颗粒的疏密而不是原来的鼓点。演示里 Pad 2 的八个音被拉成一片，听颗粒重叠带来的流动感——若某一段开始出现金属圆环声，说明随机偏移不足或重叠太低。

## 怎么听出来：逐项核查

听粒子处理结果按四遍走。第一遍听低频：是否比原素材薄，薄了就用滤波或换更长颗粒。第二遍听金属感：有没有规律的圆环声，有就加随机偏移或提高重叠。第三遍听音高：是否还能听出原来的音高片段，若完全消失且你还需要它，就缩短颗粒。第四遍听用途：把它放进混音，确认它没有抢主旋律的位置。四遍都不满足时，不要反复调参数，先回到素材本身是否足够干净。

## 失败案例与排查

| 症状 | 可能原因 | 排查与补救 |
| --- | --- | --- |
| 拉长后满是金属味 | 重叠太低或随机偏移不足 | 提高重叠，加少量随机偏移 |
| 低频消失 | 颗粒太短 | 加长颗粒，或用滤波补偿 |
| 听出原音高片段 | 颗粒太长或扫描太慢 | 缩短颗粒，加快扫描 |
| 声云没有起伏 | 扫描速度恒定且无随机 | 给位置加缓慢随机游走 |
| 主旋律被抢 | 处理结果频带太宽 | 滤波收窄频带，退到铺底位置 |

## 练习与验收标准

取一段钢琴尾音，做出三个版本：冻结、拉长两倍的声云、打散瞬态的纹理。每个版本记录颗粒长度、重叠与扫描速度，并做一次 A/B。验收标准：三个版本在听感上可区分；声云无明显金属圆环声；纹理仍保留原循环的速度感；每个版本都能说清适合铺底还是音效。若某项失败，先改颗粒长度再改随机量。练习测的是对参数的听觉判断，不是软件操作速度。

## 相关条目

进一步对照：[[glossary:sampler]]、[[glossary:sample-rate]]、[[glossary:timbre]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Granular Sampling">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Granular Sampling</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Chop a sample into millisecond grains and reassemble them to stretch, freeze or cloud the sound.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why you reach for it</text>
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
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Who this is for and what you will learn</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What it is: drawing the boundary</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why it works: mechanism and trade-offs</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Actionable steps</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How to hear it: a checklist</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## Why you reach for it

Stretching a recording tenfold without changing pitch, or freezing a chord into a cloud that never fades, is beyond ordinary time stretching, which either fails or leaves a metallic residue. Granular sampling takes another route: instead of processing the whole waveform, it cuts the sound into countless short grains and rearranges them in new time and pitch.

## How it works

Each grain lasts from a few milliseconds to over a hundred, shaped by a window so the cuts do not click. Grains overlap, and more overlap means smoother while less means grainier. The read position can scan, randomise or freeze, and scan speed decides whether the result stretches or compresses. Grain length shapes timbre: too short loses low end, too long reveals fragments of the original pitch. Overlapping grains are not phase-aligned, so comb filtering and random interference appear.

## Settings and practice

Choose grain length first and try short before long. Overlap sets smoothness: high for clouds, low for rhythmic texture. Zero scan speed freezes; slow forward scanning stretches. Add random offset to break up the metallic edge, but not so much that pitch dissolves. Shape with filters and envelopes rather than expecting grains to supply clear bass. The result suits beds, transitions and effects more than lead melodies.

## What the ear catches

In the piano tail, how the decay stretches into a sustained tone; in the organ, the drift of the cloud; in the drum loop, how transients scatter into texture. Granular sound sits between instrument and noise, and what you listen for is texture rather than pitch.

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"blown","phrase":["C3","G3","C4","E4","G4","E4","C4","G3"],"label":"A stretched cloud","label_en":"A stretched cloud","hint":"Each note becomes a sheet of sound; hear the drift from overlapping grains","hint_en":"Each note becomes a sheet of sound; hear the drift from overlapping grains"}
```

## Who this is for and what you will learn

This is for people who have worked with samples and want to stretch or freeze a sound. You need not write algorithms, but you must accept one premise: granular sampling does not process the whole waveform — it cuts it into short grains and rearranges them. By the end you should choose grain length, set overlap, judge scan speed, and explain why the result suits beds rather than lead melodies. The aim is to treat metallic residue as a diagnosable symptom, not magic.

## What it is: drawing the boundary

Granular sampling cuts a sample into grains of a few milliseconds to over a hundred, each windowed to avoid clicks, then overlaps them. The read position can scan, randomise or freeze, and scan speed decides stretch or compression. Grain length shapes timbre: too short loses low end, too long reveals fragments of the original pitch. Overlapping grains are not phase-aligned, so comb filtering and random interference appear. The boundary is in the sound: granular material sits between instrument and noise, and what you listen for is texture, not pitch — so do not ask it to carry a clear lead.

## Why it works: mechanism and trade-offs

Ordinary time stretch either fails or leaves metallic residue when lengthening tenfold without changing pitch. Granular takes another route: rearrange rather than deform. More overlap means smoother, less means grainier; zero scan speed freezes, slow forward scanning stretches. A little random offset breaks the metallic edge, but too much dissolves pitch. The trade-off: shape with filters and envelopes rather than expecting grains to supply clean bass, and use the result for beds, transitions and effects while leaving leads to real instruments.

## Actionable steps

1. Take a clean source and set grain length first, trying short before long.
2. Set overlap: high for clouds, low for rhythmic texture.
3. Set scan speed: zero to freeze, slow forward to stretch, reverse to compress.
4. Add a small random offset, increasing until pitch starts to dissolve, then back off.
5. Shape with filters and envelopes to restore low end and contour; do not rely on grains.
6. Place the result in a bed, transition or effect and A/B it to confirm it does not take the lead's place.

## A concrete case

Take the piano tail of Ravel's Gibet and stretch it into a sustained tone: use a short excerpt with short grains and high overlap, scanning slowly, so the decay becomes a drifting cloud and the attack is smoothed away. Contrast an organ hymn's long tones, which become a slowly undulating cloud with weaker direction and more body. Contrast an 80 BPM soul drum loop: low overlap and short grains scatter transients into rhythmic texture, where you hear grain density rather than the original beat. In the demo, eight Pad 2 notes become a sheet; hear the drift from overlapping grains. If a metallic ring appears, random offset is too low or overlap too low.

```image
{"src":"assets/images/prod-granular-sampling-en.svg","alt":"粒子采样的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Granular Sampling: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: a checklist

Four passes. Pass one, low end: is it thinner than the source; if so, filter or use longer grains. Pass two, metallic ring: any regular ringing means raise overlap or add random offset. Pass three, pitch: can you still hear fragments of the original pitch; if they are gone and you need them, shorten the grains. Pass four, role: drop it into the mix and confirm it does not take the lead's place. If all four fail, go back to whether the source was clean enough before twisting more knobs.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check and fix |
| --- | --- | --- |
| Metallic residue after stretching | Overlap too low or random offset insufficient | Raise overlap, add a little random offset |
| Low end disappears | Grains too short | Lengthen grains or compensate with filtering |
| Original pitch fragments audible | Grains too long or scan too slow | Shorten grains, speed up scanning |
| Cloud has no movement | Constant scan with no randomness | Add a slow random walk to the read position |
| Lead gets masked | Processed band too wide | Narrow with filtering, move back to a bed role |

## Exercises and acceptance criteria

Take a piano tail and make three versions: frozen, a two-times-stretched cloud and a texture with transients scattered. Record grain length, overlap and scan speed for each and A/B them. Acceptance criteria: the three are audibly distinct; the cloud has no obvious metallic ring; the texture keeps the source tempo; each version has a stated role as bed or effect. If any item fails, change grain length before random amount. The exercise tests listening judgement of parameters, not software speed.

## Related entries

See also: [[glossary:sampler]], [[glossary:sample-rate]], [[glossary:timbre]].
:::
