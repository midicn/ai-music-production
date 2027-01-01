---
id: spectral-synthesis
site: prod
cat: B3
title: 频谱合成
title_en: Spectral Synthesis
summary: 把声音拆成频率与时间的二维图，再逐格重建。
summary_en: Split sound into a frequency-time map, then rebuild it cell by cell.
level: standard
tags: [合成, 频谱, 分音, 数字合成]
tags_en: [synthesis, spectral, partials, digital]
alias: [频谱合成, 谱合成, 频谱重塑, spectral synthesis]
links:
  - "[[glossary:harmonics]]"
  - "[[glossary:timbre]]"
  - "[[instrument:software-synth]]"
  - "[[period:contemporary]]"
instances:
  - oga-000150 | 长音铺底与西塔琴、音效层叠置，频谱密集且持续
  - oga-000033 | 钟琴与管钟占据高音区，高频分音一层层堆叠
  - oga-000079 | 弦乐与金属音效交叠，宽带成分让频谱边界变模糊
sources:
  - Miller Puckette, The Theory and Technique of Electronic Music.
  - Udo Zölzer, DAFX.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 要解决的事

如果声音只是一张「频率随时间变化的图」，能不能直接在图上改，再把它变回声音？频谱合成把音色当成一张可编辑的图像。

## 读者前提与学习目标

读这一节只需要一个前提：看得懂频谱图。横轴是时间，纵轴是频率，亮度代表幅度；你不必先推导傅里叶变换，也不必会写数字信号处理代码，只要知道一个短帧能同时回答「有哪些频率」和「各自多强」。读完应当做到四件事：说出频谱合成与加法合成的分工差别；判断一次修改动的是幅度还是相位；用帧长、窗口与相位三个参数解释一次听感变化；听到一段没有起音的拖长音时，指出它来自哪一种频谱操作。本节的帧长、帧数与帧率都是起点和示例，用来建立尺度感，不是固定设置；换一台机器或换一段素材，数值要重新试。另外要接受一个成本前提：分析、修改、重建整条链路比减法合成重，能不能边改边听取决于机器，这不影响理解原理，但会影响工作方式。

## 工作方式

短时傅里叶变换把声音切成短帧，每帧得到一组频率与幅度。所有帧排起来就是频谱图。合成时反过来，把每帧的幅度与相位送进逆变换，重叠相加得到波形。在图上涂改，等于直接改分音：抹掉一条线就少一个泛音，拉长一条线就让某个分音持续。相位必须连贯，否则帧与帧之间会出现咔嗒。计算量比减法大，但编辑的自由度也大。

## 数值怎么变成声音

帧长决定时间与频率的分辨率：帧长则频率细、时间糊，帧短则相反。窗口形状影响旁瓣，旁瓣高会让相邻分音互相污染。改幅度最直观，改相位则常带来金属或空洞的音色。冻结一段频谱再让它慢慢演化，会得到拖长的、没有起音的声音。

```image
{"src":"assets/images/prod-spectral-synthesis.svg","alt":"频谱合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Spectral Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 取一段已知的长音，先看它的频谱图，标出两条最亮的线各自所在的频率，作为后面对照的锚点。
2. 选一个帧长作为起点，短帧看时间、长帧看频率，各看同一段声音一次，记下两种分辨率的差别。
3. 只改一条分音的幅度，把它抹掉，重建后回听，确认那一层泛音确实消失，而不是整体变小。
4. 保持幅度不动，只翻转某一帧的相位，回听有没有金属感或空洞感，把两种改动分开记。
5. 换一种窗口形状，看旁瓣高度的变化，再听两条相近的分音是否变得彼此独立。
6. 冻结若干帧再让它缓慢演化，回听起音是否消失，确认这是频谱操作的结果而不是播放故障。
7. 逐帧检查相邻帧的相位是否连贯，找出有咔嗒的接缝，对齐后再听一次。
8. 做一次完整的分析、修改、重建闭环，把结果与原声交替播放，并记录计算量与延迟的代价。

## 耳朵要抓的点

先听持续的长音铺底，注意它的高频不是慢慢衰减，而是一直挂着。再听钟琴，每个分音像一条独立的线。最后听音效层，宽带噪声在频谱上是一片雾，而不是一条线。

```audiolab
{"type":"instrument","gm":"Pad 6 (metallic)","synth":"metal","phrase":["C4","G4","C5","G5"],"label":"分音被当作可编辑的线","label_en":"Partials treated as editable lines","hint":"先听金属铺底，再想象只留下几条分音线；线越少，声音越像被冻结的钟，而不是完整的铺底","hint_en":"Hear the metallic pad, then imagine keeping only a few partial lines; fewer lines make it read as a frozen bell rather than a full pad"}
```

## 具体案例

拿 oga-000150 做第一组对照：它的长音铺底与西塔琴、音效层叠置，频谱密集且持续，高频一直挂着；挑高频区最亮的一条线抹掉再回听，听铺底有没有变暗，西塔琴的线条有没有露出来。第二组用 oga-000033，钟琴与管钟占据高音区，高频分音一层层堆叠，每条都像独立的线；只改其中两条的幅度，听金属感怎样随留下的线的数量变化。第三组用 oga-000079，弦乐与金属音效交叠让频谱边界变模糊；把那片宽带的雾压低，听弦乐的轮廓有没有回来。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 帧与帧之间听到咔嗒 | 相邻帧相位不连贯 | 逐帧对齐相位，再回听接缝 |
| 图上改了却听不出变化 | 改的分音能量太低或被别的分音掩蔽 | 换一条最亮的线重做一次 |
| 声音变金属或空洞 | 相位被改动，而不只是幅度 | 只保留幅度改动，相位原样再听 |
| 时间糊成一片 | 帧长作为起点就偏大 | 缩短帧长，重新看同一段声音 |
| 两条相近频率分不清 | 帧长过短，频率分辨率不够 | 加长帧长，再看这两条线 |
| 相邻分音互相污染 | 窗口旁瓣高 | 换窗形，再听分音是否独立 |
| 拖长音没有起音 | 冻结频谱时把起音段也冻结了 | 保留原始起音段，只冻结后面的帧 |
| 实时播放卡顿 | 分析与重建的计算量大 | 降低帧率或先离线渲染，再评估延迟 |

## 容易弄错的

以为频谱合成等于加法合成；以为图上改了什么就一定能听见，相位与窗口也会改变结果；忽略计算与延迟成本。

## 练习与验收标准

练习一：在 oga-000150 的铺底上抹掉一条高频分音线，改前改后各播一次。验收标准是能指出消失的是哪一层泛音，而不是只说「变暗了」。

练习二：对 oga-000033 的钟琴，同一帧分别只改幅度、只改相位，写出两种改动的听感差别。验收标准是能判断哪一次出现金属感，并说明相位没有保持连贯。

练习三：把一段两秒的声音分别用长帧与短帧分析，比较时间细节与频率细节。验收标准是能用耳朵说出「帧长则频率细、时间糊」落在哪一侧，而不是背定义。

练习四：对 oga-000079 做一次完整的分析、修改、重建，把结果与原声交替播放。验收标准是接缝无咔嗒，且改动能被听出来；若听不出，按上表逐行排查后再交。

## 相关条目

进一步对照：[[glossary:harmonics]]、[[glossary:timbre]]、[[instrument:software-synth]]、[[period:contemporary]]。
:::

::: en

```image
{"src":"assets/images/prod-spectral-synthesis-en.svg","alt":"频谱合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Spectral Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

If a sound is a map of frequency against time, could you edit the map and turn it back into audio? Spectral synthesis treats timbre as a redrawable image.

## Prerequisites and learning goals

The only prerequisite is being able to read a spectrogram. Time runs along the horizontal axis, frequency up the vertical axis, and brightness stands for magnitude. You do not need to derive the Fourier transform or write DSP code; knowing that one short frame answers both "which frequencies are present" and "how strong each one is" is enough. By the end you should be able to do four things: explain how spectral synthesis differs in purpose from additive synthesis; tell whether an edit changed magnitude or phase; account for a change in sound with frame length, window shape and phase; and recognise a stretched tone with no attack as the result of a specific spectral operation. The frame lengths, frame counts and frame rates below are starting points and examples for scale, not fixed settings; retry them on another machine or another source. Accept one cost up front: the analyse-edit-rebuild chain is heavier than subtractive synthesis, and whether you can work in real time depends on the machine. That does not change the principle, but it changes the workflow.

## The working principle

A short-time Fourier transform cuts the sound into frames, each yielding frequencies and magnitudes. Stacking the frames produces a spectrogram. Synthesis runs the reverse: magnitudes and phases go through an inverse transform, and frames overlap-add into a waveform. Painting the map edits partials directly; erase a line and a harmonic disappears, stretch one and it rings longer. Phase must stay coherent, or clicks appear between frames. Computation is heavier than subtractive synthesis, but the editing freedom is greater.

## From numbers to sound

Frame length trades time against frequency resolution: long frames give fine frequency detail but smear time; short frames do the opposite. Window shape controls sidelobes, and strong ones let neighbouring partials contaminate each other. Changing magnitude is intuitive; changing phase often adds a metallic or hollow colour. Freeze a spectrum and let it evolve and the result is stretched, with no real attack.

## Executable steps

1. Take a known sustained tone, look at its spectrogram, and mark the frequencies of the two brightest lines as anchors for later comparison.
2. Choose one frame length as a starting point. View the same passage once with short frames and once with long frames, and note the difference in resolution.
3. Change the magnitude of one partial only, erase it, rebuild, and listen back to confirm that the layer disappeared rather than the whole sound getting quieter.
4. Leave magnitude untouched, flip the phase of a single frame, and listen for a metallic or hollow colour; record the two kinds of edit separately.
5. Switch the window shape, observe the change in sidelobe height, and hear whether two close partials become more independent.
6. Freeze a few frames and then let them evolve slowly; check whether the attack has disappeared and confirm it is the spectral operation, not a playback fault.
7. Check phase coherence frame by frame, find any seam that clicks, align it, and listen again.
8. Run one full analyse-edit-rebuild loop, alternate the result with the original, and note the cost in computation and latency.

## What the ear should catch

Hear a pad and notice that its highs do not decay but hang in place. Then hear a glockenspiel, where each partial reads as a separate line. Finally hear an effects layer, where broadband noise looks like fog rather than a line.

```audiolab
{"type": "instrument", "gm": "Pad 6 (metallic)", "synth": "metal", "phrase": ["C4", "G4", "C5", "G5"], "label": "Partials treated as editable lines", "label_en": "Partials treated as editable lines", "hint": "先听金属铺底，再想象只留下几条分音线；线越少，声音越像被冻结的钟，而不是完整的铺底", "hint_en": "Hear the metallic pad, then imagine keeping only a few partial lines; fewer lines make it read as a frozen bell rather than a full pad"}
```

## A concrete case

Use oga-000150 for the first comparison: its sustained pad sits with sitar and effects, the spectrum is dense and continuous, and the highs hang in place. Erase the brightest line in the high region and listen back; hear whether the pad darkens and whether the sitar line comes forward. Next, oga-000033, with glockenspiel and tubular bells in the upper register and high partials stacked one on another, each like a separate line; change the magnitude of just two of them and hear how the metallic character shifts with the number of lines left. Third, oga-000079, where strings and metal effects overlap and blur the spectral boundary; lower the broadband fog and hear whether the string outline returns. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| A click between frames | Phase incoherent between adjacent frames | Align phase frame by frame and re-listen to the seam |
| An edit is inaudible | The partial was weak or masked by another | Pick the brightest line and try again |
| The tone turns metallic or hollow | Phase changed, not only magnitude | Keep magnitude edits only and listen again |
| Time smeared into a blur | Frame length is too long as a starting point | Shorten the frame length and view the same passage |
| Two close frequencies cannot be separated | Frame length too short for frequency resolution | Lengthen the frame and look at the two lines again |
| Neighbouring partials contaminate each other | Window sidelobes are high | Change the window shape and hear whether they separate |
| The stretched tone has no attack | The attack section was frozen with the rest | Keep the original attack and freeze only later frames |
| Real-time playback stutters | Analysis and rebuild are compute-heavy | Lower the frame rate or render offline, then assess latency |

## Easy to get wrong

That spectral synthesis is just additive synthesis; that any map edit must be audible, when phase and windowing shape the result; that computing and latency costs can be ignored.

## Exercises and acceptance criteria

Exercise one: erase one high partial line on the pad of oga-000150 and play before and after. The acceptance criterion is naming which harmonic layer disappeared, not just saying "it got darker".

Exercise two: on the glockenspiel of oga-000033, change magnitude only and phase only on the same frame, and write down the difference. The acceptance criterion is identifying which pass introduced the metallic colour and explaining that phase was not kept coherent.

Exercise three: analyse the same two-second passage with a long frame and a short frame, and compare time detail against frequency detail. The acceptance criterion is saying by ear which side of "long frames give fine frequency but smear time" you are on, rather than reciting the definition.

Exercise four: run a full analyse-edit-rebuild on oga-000079 and alternate it with the original. The acceptance criterion is a click-free seam and an audible edit; if the edit cannot be heard, work down the table above before handing it in.

## Related entries

See also: [[glossary:harmonics]], [[glossary:timbre]], [[instrument:software-synth]], [[period:contemporary]].
:::
