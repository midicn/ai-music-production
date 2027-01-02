---
id: synthesis-introduction
site: prod
cat: B3
title: 合成导论
title_en: Introduction to Synthesis
summary: 从振荡器到滤波器，先弄清声音是怎样被造出来的。
summary_en: Before choosing a method, learn how oscillators, filters and envelopes turn electricity into a playable timbre.
level: standard
tags: [合成, 导论, 振荡器, 包络]
tags_en: [synthesis, introduction, oscillator, envelope]
alias: [合成导论, 合成器原理, synthesis introduction, synthesis basics]
links:
  - "[[glossary:timbre]]"
  - "[[glossary:synthesizer]]"
  - "[[instrument:minimoog]]"
  - "[[period:modern]]"
instances:
  - oga-000163 | 锯齿主音、扫频铺底与陶笛同曲，三种造音路线可当场对照
  - oga-000143 | 拉杆风琴、管钟与哨音分层，谐波叠加与金属泛音的差别清楚
  - oga-000286 | 锯齿主音配合成贝斯，电子音色的骨架由振荡器与滤波器撑起
sources:
  - Gordon Reid, Sound On Sound Synth Secrets.
  - Curtis Roads, The Computer Music Tutorial.
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 为什么会用到它

合成器既不采样，也没有琴弦与音管，为什么能模仿铜管、人声和钟？合成导论先给出一张地图：哪些部件造出声音，改动时耳朵听到什么。

## 工作方式

最短的信号链是振荡器、滤波器与放大器，三者各由一个包络或 LFO 推动。振荡器给出周期波，决定基础的谐波排列；滤波器削掉或强调某段频率；包络规定声音随时间的形状；LFO 提供缓慢起伏。加法、FM、波表与粒子只是换了产生谐波和塑形的算法；采样回放直接播放录音。所有路线最后都落到同样的维度：频谱、包络、空间与调制。

## 数值怎么变成声音

先动波形与音高，听谐波是齐整还是空心；再动截止，听高频退去的速度；最后动起音与释放，听它像弓弦、像拨片还是像气吹。轻微失谐会让声音变宽，音量包络过短会让低音失去重量。参数会互相抵消，一次只改一个。

```image
{"src":"assets/images/prod-synthesis-introduction.svg","alt":"合成导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Introduction to Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 打开一个最简预设，把振荡器、滤波器、放大器与两个调制源找出来，确认各自在界面上的位置。
2. 只改波形，在锯齿、方波、三角与正弦之间切换，听谐波是齐整还是空心。
3. 波形回到起点，只动截止，从高到低扫一次，听高频退去的速度。
4. 截止回到起点，只动起音与释放，把同一波形分别从快起音改成慢起音，听它像弓弦、拨片还是气吹。
5. 加一点失谐，听声音有没有变宽；再减回去，确认宽度变化确实来自失谐。
6. 把音量包络缩短，听低音有没有失去重量，再把它恢复作对照。
7. 在一段电子曲里分别只听主音、低音、铺底三层，记下每层主要落在哪一个维度上。
8. 最后只改一个参数重做一遍，确认能把听感变化归因到那一个改动上。

## 耳朵要抓的点

播一首电子曲，先只判断主音是亮还是闷，再把注意力移到低音是圆还是硬，最后听铺底有没有缓慢起伏。能把这三层分开，就已经在按合成器的维度听音乐。

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"bowed","phrase":["A3","C4","E4","A4","C5"],"label":"一条信号链的三种声音","label_en":"Three sounds from one signal chain","hint":"先听锯齿主音，再想象关小截止、拉长起音；同一波形会从亮弓弦变成闷铺底","hint_en":"Hear the saw lead, then imagine closing the cutoff and lengthening the attack; one wave turns from bright bow to dull pad"}
```

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 改了参数却听不出差别 | 同时改了多个，互相抵消 | 一次只改一个，从起点重来 |
| 主音听着像默认电子琴音色 | 只看了波形，没管包络与滤波 | 把截止与起音也记进对照表 |
| 低音失去重量 | 音量包络过短 | 拉长包络再听一次 |
| 声音不够宽 | 没有失谐或声像重叠 | 加一点失谐再对照 |
| 铺底听不出起伏 | 没有 LFO，或调制深度太低 | 找出调制源，提高深度再听 |
| 三层糊成一片 | 没按频谱、包络、空间分开听 | 单独听每一层，再叠回去 |
| 以为方法越高深越好 | 把复杂度当成了质量 | 回到减法与采样路线做对照 |
| 换音源后听感全变 | 同一参数在不同音源里实现不同 | 以耳朵对照为准，重记一套参数 |

## 容易弄错的

以为合成器就是电子琴音色；以为音色只由波形决定，忽略包络与滤波；以为方法越高深越好，其实多数流行音色仍出自减法合成与采样回放。

## 相关条目

进一步对照：[[glossary:timbre]]、[[glossary:synthesizer]]、[[instrument:minimoog]]、[[period:modern]]。
:::

::: en
```image
{"src":"assets/images/prod-synthesis-introduction-en.svg","alt":"合成导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Introduction to Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Why reach for it

A synthesizer has no strings or bell, yet it can sound like brass, a voice or a struck plate. Before choosing a method, map the parts that make the sound and what each change does.

## The working principle

The shortest chain is oscillator, filter and amplifier, each pushed by an envelope or an LFO. The oscillator supplies a periodic wave and harmonics. The filter removes or emphasises a band. The envelope shapes level over time, and the LFO adds slow movement. Additive, FM, wavetable and granular methods swap the harmonic source and shaping for other algorithms; sample playback plays a recording. Every route ends at the same dimensions: spectrum, envelope, space and modulation.

## From numbers to sound

Change waveform and pitch and listen for a full or hollow harmonic set. Then move the cutoff and hear how quickly the top disappears. Finally change attack and release to read bow, pick or breath. Slight detuning widens the tone, and a short envelope robs bass of weight. Parameters cancel each other, so change one at a time.

## Walkthrough

1. Open a minimal preset, find the oscillator, filter, amplifier and two modulation sources, and confirm where each sits on the interface.
2. Change the waveform alone, moving between saw, square, triangle and sine, and hear whether the harmonic set is full or hollow.
3. Return the waveform to its start, move only the cutoff from high to low, and hear how quickly the top disappears.
4. Return the cutoff to its start, change only attack and release, and turn the same wave from a fast attack into a slow one; read it as bow, pick or breath.
5. Add a little detuning and hear whether the tone widens; remove it again and confirm the width came from detuning.
6. Shorten the amplitude envelope and hear whether the bass loses weight, then restore it for comparison.
7. In an electronic track, listen to lead, bass and pad one at a time and note which dimension each mainly occupies.
8. Finally redo the chain changing only one parameter, and confirm you can attribute the change to that one edit.

## What the ear should catch

On an electronic track, decide whether the lead is bright or dull, then whether the bass is round or hard. Last, hear whether the pad moves underneath. Separating these three layers is already listening along synthesizer dimensions.

```audiolab
{"type": "instrument", "gm": "Lead 2 (sawtooth)", "synth": "bowed", "phrase": ["A3", "C4", "E4", "A4", "C5"], "label": "Three sounds from one signal chain", "label_en": "Three sounds from one signal chain", "hint": "先听锯齿主音，再想象关小截止、拉长起音；同一波形会从亮弓弦变成闷铺底", "hint_en": "Hear the saw lead, then imagine closing the cutoff and lengthening the attack; one wave turns from bright bow to dull pad"}
```

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| An edit is inaudible | Several parameters changed and cancelled | Change one at a time and start again |
| The lead sounds like a default keyboard patch | Only the waveform was considered | Add cutoff and attack to the comparison sheet |
| The bass loses weight | The amplitude envelope is too short | Lengthen the envelope and listen again |
| The tone is not wide enough | No detuning, or images overlap | Add a little detuning and compare |
| The pad does not move | No LFO, or modulation depth too low | Find the source, raise the depth and listen |
| Three layers blur into one | They were not heard by spectrum, envelope and space | Listen to each alone, then stack them |
| A more advanced method is assumed better | Complexity was mistaken for quality | Compare against subtractive and sample routes |
| The sound changes on another source | The same parameter is implemented differently | Trust the ear comparison and note a fresh set |

## Exercises and acceptance criteria

Exercise one: separate the saw lead, sweeping pad and ocarina in oga-000163. The acceptance criterion is one sentence per layer using spectrum, envelope or modulation, not just "it sounds nice".

Exercise two: compare the drawbar organ's additive harmonics with the tubular bells' metallic partials in oga-000143. The acceptance criterion is naming which layer has the denser partials and on what evidence.

Exercise three: on the saw lead and synth bass of oga-000286, run one comparison changing only the cutoff. The acceptance criterion is describing how fast the top disappears, not only saying "it got dull".

Exercise four: change each of three parameters on one signal chain, one at a time. The acceptance criterion is attributing a change in sound to a specific parameter; if you cannot, check the table above for a second simultaneous edit.

## Related entries

See also: [[glossary:timbre]], [[glossary:synthesizer]], [[instrument:minimoog]], [[period:modern]].
:::
