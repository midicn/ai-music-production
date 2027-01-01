---
id: filter-and-resonance
site: prod
cat: B3
title: 滤波器与共振
title_en: Filters and Resonance
summary: 截止决定明暗，共振决定截止点附近谁先被听见。
summary_en: Cutoff sets brightness; resonance decides which band around the cutoff speaks first.
level: standard
tags: [合成, 滤波器, 共振, 截止]
tags_en: [synthesis, filter, resonance, cutoff]
alias: [滤波器与共振, 截止频率, 滤波器共振, resonance, filter cutoff]
links:
  - "[[glossary:timbre]]"
  - "[[instrument:minimoog]]"
  - "[[instrument:moog-modular]]"
  - "[[period:modern]]"
instances:
  - oga-000163 | 锯齿主音持续音多，推高截止时谐波会一层层露出
  - oga-000286 | 锯齿主音与两种合成贝斯同场，低频共振的突出感容易比较
  - oga-000111 | 锯齿低音与音乐盒高音对照，截止高低造成的明暗差别明显
sources:
  - Gordon Reid, Sound On Sound Synth Secrets.
  - Udo Zölzer, DAFX.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 起点：一个问题

同样一条锯齿波，截止调低像蒙住，调高又刺耳；共振一加，某个音突然跳到前面。滤波器到底在做什么，为什么这两个旋钮总是一起动？

## 读者前提与学习目标

先接受一个事实：波形不是只能整体变响或变轻，它的各个频段可以分别被削弱。知道这一点就够入门。读完应做到四件事：说清低通允许哪部分频率通过、哪部分被滚降；区分截止的位置与共振的峰高；预判扫截止时哪一类频率先消失；在安装或调试预设时按固定顺序排查亮度问题。文中的 12 dB、24 dB 与毫秒数都是起点和示例，用来对照听感，不是永久承诺。

## 工作方式

低通让截止以下的频率通过，以上的按固定斜率滚降，常见每倍频程 12 或 24 dB。截止不是一刀切，拐点附近仍有过渡。共振在截止处制造一个峰，把该频段抬高；峰越窄越高，听感越像「哇」或「哨」。高通、带通与陷波只是把通过区换到别处。滤波器还会改变相位，叠层时可能对不齐。数字滤波器在高截止、高共振时容易自激，音量会突然变大。

## 旋钮与耳朵

截止下移，先失去齿音与空气感，再失去中频细节，最后只剩低频。共振适中时音色有咬字感，过高会盖住基频，甚至自己发声。包络量决定音头比持续段开多少，键盘跟踪让高音区自动开大截止。斜率越陡，扫动越像开关；越缓，过渡越自然。

```image
{"src":"assets/images/prod-filter-and-resonance.svg","alt":"滤波器与共振的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Filters and Resonance: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 用一条持续的锯齿波做素材，先听干净的原样。
2. 接低通，把截止放在高位作为起点，共振归零。
3. 把截止从高往低慢慢扫，记下空气感、齿音、中频各自消失的顺序。
4. 把截止回到起点，再把共振从零推高，确认抬高的是截止附近而不是整体响度。
5. 分别切到 12 dB 与 24 dB 斜率，比较扫动是柔和还是像开关。
6. 给截止接一条包络，用小量做出音头亮于持续段。
7. 打开键盘跟踪，确认高音区不再越弹越暗。
8. 叠一层相同素材，检查两层是否因相位而改变对齐。

## 耳朵要抓的点

播一段持续锯齿音，把截止从高往低扫，注意音量变化不大而亮度先退。再把共振从零慢慢推高，听某个音是否开始突出，低频是否变得有鼻音。最后比较 12 dB 与 24 dB，前者扫动柔和，后者更像硬切。

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"bowed","phrase":["A3","C4","E4","A4"],"label":"截止与共振的两次扫动","label_en":"Two sweeps of cutoff and resonance","hint":"先听原始的亮，再想象截止降到 400 Hz；共振推高时注意某个音先跳出来，而不是整体变响","hint_en":"Hear the bright source, then imagine the cutoff at 400 Hz; as resonance rises one note jumps forward rather than the whole sound getting louder"}
```

## 具体案例

用 oga-000163 做扫动验证：锯齿主音持续音多，推高截止时谐波会一层层露出，适合听消失顺序。接着听 oga-000286，锯齿主音与两种合成贝斯同场，把共振从低位推高，比较低频共振的突出感。最后用 oga-000111，锯齿低音与音乐盒高音对照，分别改截止，确认明暗差别确实来自截止位置而不是音区本身。这三首都来自本页实例列表，可以在库里核查；这里不给任何超出听感的范围数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 扫截止时音量也跟着掉 | 把截止当音量用 | 回听确认亮度先退、响度后变，再单独调音量 |
| 共振一推就啸叫 | 峰过高或接近自激 | 降低共振，检查高截止组合 |
| 某个音被挖空 | 共振峰压在该音附近 | 移动截止位置避开该音 |
| 叠层后声音变薄 | 滤波器相位造成抵消 | 统一两层的斜率与截止再对齐 |
| 高音区发闷 | 键盘跟踪没开 | 打开键盘跟踪，让截止随音高上移 |

## 容易弄错的

以为截止就是音量旋钮；以为共振只是「更亮」；忽略滤波器有斜率与相位，叠两层时明暗与时间对齐会一起变。

## 练习与验收标准

练习一：用一条锯齿波分别设在低、中、高三个截止位置，写出每个位置先失去哪类频率。验收标准是能说出空气感与中频细节的消失顺序，而不是只写「变暗」。

练习二：在 oga-000286 上把共振从零推到过高，记录某个音开始突出的时刻。验收标准是能区分「某个频带突出」与「整体变响」。

练习三：找两层叠起来变薄的预设，只改斜率与截止去修正。验收标准是能说明相位抵消与单纯音色调别的区别，并给出修正后的一句听感对比。

练习四：固定截止位置不动，只把共振从零推到你能接受的最高点，写下某个音开始突出的位置。验收标准是能说明共振抬的是截止附近而不是整个频谱，并给出一句回听方法。

## 相关条目

进一步对照：[[glossary:timbre]]、[[instrument:minimoog]]、[[instrument:moog-modular]]、[[period:modern]]。
:::

::: en

```image
{"src":"assets/images/prod-filter-and-resonance-en.svg","alt":"滤波器与共振的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Filters and Resonance: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Starting point: a problem

The same sawtooth sounds muffled with the cutoff low and harsh with it high; add resonance and one note steps forward. Why do these two controls move together?

## Prerequisites and learning goals

Start from one fact: a waveform need not only get louder or softer as a whole — its frequency bands can be reduced separately. That is enough to begin. By the end you should be able to do four things: say which frequencies a low-pass passes and which it rolls off; distinguish the position of the cutoff from the height of the resonant peak; predict which kind of frequency disappears first as the cutoff sweeps; and troubleshoot brightness problems in a fixed order when installing or editing a preset. The 12 dB and 24 dB figures and the millisecond values here are starting points and examples for comparison, not permanent promises.

## The working principle

A low-pass lets everything below the cutoff through and rolls off the rest at a fixed slope, often 12 or 24 dB per octave. The cutoff is no brick wall. Resonance creates a peak at the cutoff and lifts that band; a narrow, tall peak reads as a howl or whistle. High-pass, band-pass and notch move the passing region elsewhere. The filter also shifts phase, so stacked layers may lose alignment. At high cutoff and strong resonance a digital filter can self-oscillate.

## Knobs and ears

As the cutoff falls, sibilance and air go first, then midrange detail, until only lows remain. Moderate resonance gives a vocal edge; too much masks the fundamental. Envelope amount sets how much brighter the attack is, and key tracking opens the cutoff up high. A steep slope sweeps like a switch; a gentle one stays natural.

## Executable steps

1. Use a sustained sawtooth as the source and hear it dry first.
2. Insert a low-pass, put the cutoff high as a starting point, and set resonance to zero.
3. Sweep the cutoff slowly downward and note the order in which air, sibilance and midrange detail disappear.
4. Return the cutoff to its starting point, then raise resonance from zero and confirm that the lifted region sits around the cutoff rather than across the whole sound.
5. Switch between 12 dB and 24 dB slopes and compare whether the sweep is gentle or switch-like.
6. Route one envelope to cutoff with a small amount so the attack is brighter than the sustain.
7. Enable key tracking and confirm high notes no longer go dull.
8. Layer a second copy of the same material and check whether phase changes the alignment.

## What the ear should catch

Play a sustained sawtooth and sweep the cutoff down. The level barely changes while the top disappears. Raise resonance and hear whether one note stands out or the low end turns nasal. Compare 12 dB and 24 dB; the first sweeps softly, the second cuts harder.

```audiolab
{"type": "instrument", "gm": "Lead 2 (sawtooth)", "synth": "bowed", "phrase": ["A3", "C4", "E4", "A4"], "label": "Two sweeps of cutoff and resonance", "label_en": "Two sweeps of cutoff and resonance", "hint": "先听原始的亮，再想象截止降到 400 Hz；共振推高时注意某个音先跳出来，而不是整体变响", "hint_en": "Hear the bright source, then imagine the cutoff at 400 Hz; as resonance rises one note jumps forward rather than the whole sound getting louder"}
```

## A concrete case

Use oga-000163 for the sweep check: the sawtooth lead holds long notes, so raising the cutoff reveals harmonics layer by layer, which makes the order of disappearance easy to hear. Next hear oga-000286, where a sawtooth lead sits with two synth basses; raise resonance from low and compare how the low end steps forward. Finally use oga-000111, which sets a sawtooth bass against a music-box treble; change the cutoff on each and confirm the brightness difference comes from cutoff position rather than from the register itself. All three are in this page's instance list and can be checked in the library; no range figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The level drops along with the cutoff sweep | Cutoff used as a volume control | Re-listen for top-first, level-second, then set volume separately |
| Resonance whistles as soon as it rises | Peak too high or near self-oscillation | Lower resonance and check the high-cutoff combination |
| One note gets scooped out | The resonant peak sits on that note | Move the cutoff away from the note |
| Layered sound thins out | Filter phase causes cancellation | Match slope and cutoff across layers, then re-align |
| High notes sound dull | Key tracking is off | Enable key tracking so cutoff follows pitch |

## Easy to get wrong

That cutoff is volume; that resonance means brighter; that a filter changes tone only, when slope and phase alter blend and timing.

## Exercises and acceptance criteria

Exercise one: set one sawtooth at low, medium and high cutoff positions and write down which kind of frequency goes first at each. The acceptance criterion is naming the order of air and midrange detail rather than just writing "it got darker".

Exercise two: on oga-000286 raise resonance from zero to too high and note the moment one note starts to stand out. The acceptance criterion is telling "one band steps forward" apart from "the whole sound gets louder".

Exercise three: find a preset whose layers thin out and fix it by changing slope and cutoff only. The acceptance criterion is explaining phase cancellation versus plain tone colour, plus one sentence of comparison after the fix.

Exercise four: hold the cutoff fixed and raise resonance from zero only as far as you can accept, noting where one note starts to stand out. The acceptance criterion is saying that resonance lifts the region near the cutoff rather than the whole spectrum, plus one way to re-listen.

## Related entries

See also: [[glossary:timbre]], [[instrument:minimoog]], [[instrument:moog-modular]], [[period:modern]].
:::
