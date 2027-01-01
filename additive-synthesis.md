---
id: additive-synthesis
site: prod
cat: B3
title: 加法合成
title_en: Additive Synthesis
summary: 把正弦一层层叠起来，直接写出谐波结构。
summary_en: Stack sine waves one by one and write the harmonic structure directly.
level: standard
tags: [合成, 加法, 泛音, 风琴]
tags_en: [synthesis, additive, partials, organ]
alias: [加法合成, 泛音合成, 拉杆风琴, additive synthesis, additive]
links:
  - "[[glossary:timbre]]"
  - "[[glossary:eq]]"
  - "[[instrument:organ]]"
  - "[[period:modern]]"
instances:
  - oga-000143 | 拉杆风琴由各次谐波推子叠加，推子组合改变音色厚度
  - oga-000309 | 铃音与空灵铺底叠置，高频分音一层层加上去
  - oga-000233 | 教堂管风琴以整倍数泛音叠加，低音区厚、高音区亮
sources:
  - Curtis Roads, The Computer Music Tutorial.
  - Jean-Baptiste Fourier, Théorie analytique de la chaleur.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="加法合成">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">加法合成</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">把正弦一层层叠起来，直接写出谐波结构。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">要解决的事</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">它怎么工作</text>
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

既然任何音色都能拆成正弦波，为什么不直接叠起来，而要绕道滤波器和 FM？加法合成给的正是这条直路。

## 它怎么工作

一个周期波可以写成基频与各次谐波的叠加。每个分音有自己的频率、幅度与相位；放在整数倍上得到有音高的音色，放在非整数倍上得到钟与金属。拉杆风琴最直观，每根拉杆对应一组谐波，推子位置就是各分音的幅度。加法重合成先分析声音的分音，再用振荡器把它重建出来。分音越多，谱越细，计算也越重。

## 旋钮与耳朵

各分音的电平决定明暗与厚薄，奇次分音突出时有空洞的木管感，偶次分音补进来会更饱满。高次分音衰减快，音头亮而尾巴暗；分音一起长鸣，音色就像风琴。轻微失谐会让分音拍频，声音变宽。相位会改变瞬态形状，但对稳定段音色影响较小。

## 耳朵要抓的点

先听拉杆风琴，注意音色厚度随分音组合变化，而不是靠滤波扫出来的。再听铃音，高次分音多而衰减快，所以一击之后迅速变暗。最后听教堂管风琴，低音区分音密，高音区反而更透。

```audiolab
{"type":"instrument","gm":"Drawbar Organ","synth":"blown","phrase":["C4","E4","G4","C5"],"label":"拉杆风琴的泛音叠加","label_en":"Partials stacked into a drawbar organ","hint":"先听整体的厚，再想象只留下奇次分音，音色会立刻变空；加法就是在这组推子上做加减","hint_en":"Hear the full body, then imagine keeping only odd partials; the tone turns hollow at once, and additive synthesis is that set of drawbars"}
```

## 容易弄错的

以为加法只能做风琴，它也能做钟与金属；以为分音越多越好，过多的高次分音会刺耳；以为相位完全无所谓，相位会改变起音的形状。

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道正弦波有频率、幅度、相位三个量，也知道一个音的基频决定音高。学完应该能回答三件事：加法合成是什么，为什么它能直接写出谐波结构，怎么从一张分音表推出听到的音色。它不要求你会写代码，但要求你愿意把音色拆成一行行的频率与电平，而不是只记住亮、暗这类形容词。把下面的数值都当作起点：真正的音色要靠耳朵逐项校准，表上的数只是让第一次试听不至于从零开始。本节之后的所有判据都围绕这三条：频率落在哪里、电平给多少、衰减有多快。

## 为什么这些判据成立

傅里叶的结论是：任何周期波都能写成基频加整数倍谐波的和。既然如此，滤波器与 FM 只是绕路，它们用较少的旋钮间接造出一片频谱，而加法合成直接控制每一个分音。这条直路的代价是参数多：每增加一条分音，就多一组频率、幅度、相位与包络，复音数乘以分音数就是振荡器总量。分音放在整数倍上，听觉会把它们熔成一个有音高的音色；放在非整数倍上，熔合失败，于是听到钟、金属与铃。判断一个音色是不是加法合成，不能看它像不像风琴，而要看改一个分音的电平时，音色是否按那一行的频率发生局部变化。相位主要改变瞬态形状，对稳定段影响较小，所以排查顺序应当先频率、再电平、最后相位。

```image
{"src":"assets/images/prod-additive-synthesis.svg","alt":"加法合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Additive Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先把所有分音关掉，只留基频，记住这个正弦波有多单薄。
2. 以基频幅度为 1.0 的起点，按 1/n 加第二、第三、第四次谐波；每加一次都单独听，不要连续扫参数。
3. 只留奇次分音听一次，再把偶次分音逐个补回；注意空洞感是不是随偶次进入而消失。
4. 给高次分音设置更短的衰减起点：低次分音保持长音，高次分音先退场，听音头与尾色的分离。
5. 轻微失谐会让分音拍频、声音变宽；起点只给最高两条分音各加几音分，不要全体失谐。
6. 返回本页 audiolab，先听整体，再把推子想象成只留奇次的组合；若你能预测音色变化的方向，说明这套判据已经可用。

## 具体案例

示例一：拉杆风琴。把一个八度内的推子从全推（起点：前八根都给 8）改成只推基频与八度，音色会从厚变空；再补回三次与五次谐波，木管感回来了，但亮度提高。这里每次只动一根推子，才听得出是哪一行在起作用。示例二：铃音。把分音放在 1、2.8、5.4 倍这类非整数比上作为起点，高次分音的衰减起点设在基频的三分之一以下；一击之后迅速变暗，这是整数倍叠加做不到的。示例三：重合成。先分析一个真实音的分音表，再逐行重建；若重建后仍不像，优先检查高次分音的衰减，而不是继续加行。三条案例共享同一张表：频率倍数决定音色类别，幅度起点决定明暗，衰减起点决定时间形状。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 高频刺耳 | 高次分音幅度过大或衰减太慢 | 起点：高次幅度减半，衰减缩到基频的一半 |
| 音色空洞 | 只剩奇次分音 | 补入二次与四次分音，从低电平起 |
| 没有音高，像金属 | 分音落在非整数倍 | 先把分音拉回整数倍，再决定是否保留偏离 |
| 音头不对，稳态却对 | 相位设置不同 | 不要为此改幅度，相位主要改变瞬态 |
| 播放卡顿 | 分音数乘以复音数过大 | 起点：减到八条分音，再逐条加回 |
| 声音变宽却音高不稳 | 全体失谐 | 起点：只给最高两条各加几音分 |

## 练习与验收标准

练习一：写出一张五行分音表，标明每行的频率倍数、幅度起点与衰减起点，并说明改哪一行会让音色变空。验收：能指出奇次分音与空洞感的对应。练习二：只听两个版本，奇次与奇次加偶次，说出哪个更像木管，并说出依据的分音行。验收：判断与表一致。练习三：把一条八小节旋律分别用全部分音长鸣和高次先退两种设置播放。验收：能指出哪一版像风琴、哪一版像拨奏，并解释是哪一行的包络造成的。三项全过，才说明你能把音色当作一张可核查的表来读。

## 相关条目

进一步对照：[[glossary:timbre]]、[[glossary:eq]]、[[instrument:organ]]、[[period:modern]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Additive Synthesis">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Additive Synthesis</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Stack sine waves one by one and write the harmonic structure directly.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">The problem to solve</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it works</text>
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
{"src":"assets/images/prod-additive-synthesis-en.svg","alt":"加法合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Additive Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

If every timbre splits into sines, why not stack them instead of filtering or FM? Additive synthesis is that direct route.

## How it works

A periodic wave can be written as a fundamental plus its harmonics. Each partial has its own frequency, amplitude and phase. Place partials on integer multiples and the result has pitch; place them between multiples and it reads as a bell or metal. The drawbar organ is clearest, where each drawbar sets one harmonic group. Additive resynthesis analyses a sound into partials and rebuilds it. More partials mean a finer spectrum and more computation.

## Knobs and ears

Partial levels set brightness and weight. Strong odd partials give a hollow, woody tone; adding even partials fills it out. High partials that decay fast make a bright head, dark tail; partials that ring together sound like an organ. Slight detuning makes partials beat and widens the tone. Phase shapes the transient but matters less when steady.

## What the ear should catch

Hear the drawbar organ and notice that thickness comes from the partial mix, not from a filter sweep. Then hear the bell, where many high partials decay quickly and the strike darkens at once. Finally hear the church organ, dense in the low register and clearer up top.

```audiolab
{"type":"instrument","gm":"Drawbar Organ","synth":"blown","phrase":["C4","E4","G4","C5"],"label":"Partials stacked into a drawbar organ","label_en":"Partials stacked into a drawbar organ","hint":"Hear the full body, then imagine keeping only odd partials; the tone turns hollow at once, and additive synthesis is that set of drawbars","hint_en":"Hear the full body, then imagine keeping only odd partials; the tone turns hollow at once, and additive synthesis is that set of drawbars"}
```

## Easy to get wrong

That additive only makes organs, when it also makes bells and metal; that more partials are better, when too many turn harsh; that phase does not matter, when it shapes the attack.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that a sine wave has frequency, amplitude and phase, and that a fundamental sets pitch. By the end you should answer three questions: what additive synthesis is, why it writes a harmonic structure directly, and how to predict a timbre from a partial table. No code is required, but you must be willing to describe a tone as rows of frequency and level instead of adjectives like bright and dark. Treat every number below as a starting point: the real tone is calibrated by ear, and the numbers only keep the first trial from starting at zero. Every criterion that follows turns on three questions: where the frequencies sit, how much level each gets, and how fast each decays.

## Why these criteria hold

Fourier's result says any periodic wave is a fundamental plus integer-multiple harmonics. If so, filters and FM are detours: they shape a spectrum indirectly with few knobs, while additive synthesis controls every partial directly. The price is parameter count: each added partial adds frequency, amplitude, phase and envelope, and the oscillator total is polyphony times partials. Partials on integer multiples fuse into a pitched tone; partials between multiples refuse to fuse, and the ear hears bells, metal and chimes. To judge whether a sound is additive, do not ask whether it resembles an organ; change one partial level and see whether the tone changes locally at that frequency. Phase mainly shapes the transient and matters less in the steady state, so the order of investigation is frequency, then level, then phase.

## Executable steps: how to hear it

1. Turn every partial off but the fundamental and memorise how lean that sine sounds.
2. With the fundamental at 1.0 as a starting point, add the second, third and fourth harmonics at 1/n; listen after each addition, not while sweeping.
3. Listen once with odd partials only, then bring even partials back one at a time; note whether the hollowness disappears as they enter.
4. Give higher partials shorter decay as a starting point: let low partials sustain, let high ones leave first, and hear the attack separate from the tail.
5. Slight detuning makes partials beat and widens the tone; as a starting point, add only a few cents to the top two partials, never to all of them.
6. Return to the audiolab on this page: hear the whole, then imagine keeping only the odd drawbars. If you can predict the direction of the change, the criteria are working.

## A concrete case

Case one, the drawbar organ: starting with the first eight drawbars all at 8, move to fundamental and octave only and the thick tone turns hollow; restore the third and fifth harmonics and the woodwind character returns, brighter. Move one drawbar at a time or you cannot tell which row is acting. Case two, a bell: place partials at 1, 2.8 and 5.4 times the fundamental as a starting point, with higher partials decaying in less than a third of the fundamental time; the strike darkens at once, which integer stacks cannot do. Case three, resynthesis: analyse a real note into a partial table, rebuild it row by row, and if it still does not match, check the decay of the upper rows before adding more. All three cases share one table: frequency ratio sets the class of tone, level starting point sets brightness, and decay starting point sets its shape over time.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Harsh highs | Upper partials too loud or decaying too slowly | Starting point: halve their levels, shorten decay to half the fundamental |
| Hollow tone | Only odd partials remain | Bring in the second and fourth quietly |
| No pitch, metallic | Partials not on integer multiples | Pull them back to integers, then decide whether to keep the deviation |
| Attack wrong, sustain right | Different phase settings | Do not change levels for this; phase mainly shapes the transient |
| Playback stutters | Too many partials times polyphony | Starting point: cut to eight partials, then add back |
| Wider but unstable pitch | Everything detuned | Starting point: add a few cents to the top two only |

## Exercises and acceptance criteria

Exercise one: write a five-row partial table with frequency ratio, level starting point and decay starting point for each, and say which row makes the tone hollow. Pass: you can tie odd partials to hollowness. Exercise two: hear two versions (odd only, odd plus even), name the woodlier one and cite the responsible row. Pass: your answer matches the table. Exercise three: play an eight-bar line with all partials sustained and with high partials leaving early. Pass: you can say which sounds like an organ and which like a pluck, and which envelope caused it. Pass all three and you can read a timbre as a checkable table.

## Related entries

See also: [[glossary:timbre]], [[glossary:eq]], [[instrument:organ]], [[period:modern]].
:::
