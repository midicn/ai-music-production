---
id: compressor-parameters
site: prod
cat: A7
title: 压缩器的五个参数
title_en: Five Compressor Settings
summary: 阈值、比率、启动、释放与拐点各自改变什么，怎么听出来。
summary_en: What threshold, ratio, attack, release and knee each change, and how to hear the difference on one loop.
level: standard
tags: [效果器, 动态, 压缩, 听感]
tags_en: [effects, dynamics, compression, listening]
alias: [压缩器, 压缩参数, 阈值, 比率, 启动, 释放, compressor, threshold, ratio]
links:
  - "[[glossary:compressor]]"
  - "[[glossary:sidechain]]"
  - "[[glossary:bus]]"
  - "[[instrument:drum-kit]]"
instances:
  - groove-000000 | 鼓组音头的源素材；启动时间差别须另做压缩渲染 | Drum attacks as source material; attack-time differences need separately compressed renders
  - groove-000011 | 节奏与声部交替参照，不包含释放时间的处理对照 | Alternating rhythmic parts, without a release-time processing comparison
  - pdmx-000450 | 强弱层次的谱面参照，不证明压缩器保留了动态 | A reference for scored dynamics, not evidence of compressor behaviour
sources:
  - Giannoulis, Massberg and Reiss, Digital Dynamic Range Compressor Design, JAES 2012.
  - Huber and Runstein, Modern Recording Techniques, dynamics chapter.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你已经能把一条轨道推到合适的音量，也知道增益衰减表读的是检测器认为超过阈值的部分，而不是输出音量。不需要先学完整个信号链，但至少要能在 DAW 里找到压缩器的五个旋钮、旁通按钮和增益衰减读数。读完你应该能回答四个问题：阈值该跟着什么走；比率改变的是哪一段斜率；启动与释放各自控制增益变化的哪个阶段；拐点为什么会让同一条曲线听起来像两种处理。更重要的是，你要能在同一条音频上做出可重复的旁通对照，而不是靠换一首歌来判断设置好坏。

## 这件事难在哪

「压一下」这句话里至少藏着五个参数。只动阈值，声音会忽然变扁；把启动与释放配好，压缩才像在托住演奏，而不是把它按平。

难点还在于五个参数互相牵动：同一个阈值，配上不同的比率和拐点，增益衰减量会完全不同；同一段衰减量，配上不同的启动和释放，音头的形状也完全不同。只盯着其中一个数字，很容易把问题归错对象。

## 它怎么工作

检测器读输入电平，超过阈值后按比率缩小增益。2:1 表示超出 10 dB 只留下 5 dB；拐点决定压缩是突然开始还是渐变；启动与释放是增益变化的速度，不是声音的快慢。补偿增益把整体抬回，否则只会觉得变小。

把这五个参数分两层看会更清楚：阈值、比率、拐点决定稳态曲线长什么样，属于压多少；启动、释放决定从这一点走到那一点要多久，属于什么时候压。补偿增益不属于检测环节，它只是在输出端把电平抬回来，所以增益衰减表仍然显示检测器看到的数值。

## 旋钮与耳朵

阈值必须跟随输入电平，不能把某个 dB 数字当成人声通用处方。可先用 3:1、较慢启动和中等释放作为起点，调阈值让目标强句出现约几 dB 衰减，再听弱句是否仍完整。例如输入高于阈值 9 dB，在硬拐点的静态 3:1 曲线上只超出 3 dB，即衰减约 6 dB；真实启动阶段还受检测与时间常数影响。

这个 9 dB 的例子只是静态曲线的算术，不是任何素材的承诺值：真实压缩器的检测方式、时间常数和节目材料都会让读数不同。把比率往上推，只让稳态斜率更陡，不会自动让声音更响；把启动收得极短，可能连音头一起压掉，反而不如慢一点安全。

## 耳朵要抓的点

放鼓组循环，先听军鼓的敲击边缘，再把启动从 30 ms 收到 1 ms。然后让贝斯与鼓同时出现，听整体是否随低音一压一放。

```audiolab
{"type":"instrument","gm":"Electric Bass (finger)","synth":"plucked","phrase":["E2","E2","G2","A2"],"label":"贝斯短句参照","label_en":"Bass phrase reference","hint":"听每个音的起音与持续部分。此演示不改变压缩器启动时间，快慢启动须在同一音频上做处理对照。","hint_en":"Hear each note’s onset and body. This block does not vary compressor attack; compare attack settings on the same audio."}
```

注意这个音源只提供贝斯短句，没有加载压缩器，也不会替你改变启动时间。能验证启动差别的方法只有一种：在同一段音频上做两次处理渲染，一次快启动一次慢启动，再匹配输出电平比较。

## 容易弄错的

把压缩当音量旋钮；以为比率越高越响；认为启动越快越安全。

这三种错误有共同来源：把增益衰减表的读数当成响度，或者把某个数字当成跨素材通用的处方。拐点也一样容易被忽略——软拐点先轻后重，硬拐点在阈值处直接换斜率，两者在阈值附近的实际听感差别，往往比再调 1 dB 阈值更大。

```image
{"src":"assets/images/prod-compressor-parameters.svg","alt":"压缩器的五个参数的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Five Compressor Settings: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条素材，不要边比较边换曲。先在 DAW 里复制出两份完全相同的片段，一份做旁通参照。
2. 旁通所有压缩，记下素材本身的峰值与响度大致位置，确认没有削波。
3. 比率先放在 3:1 作为起点，拐点先放在中间位置，启动先放在几十毫秒，释放先放在中等偏慢。这里的数字都是起点，不是标准答案。
4. 只调阈值，让目标强句出现可接受的衰减读数，然后停在那个位置，不要再动其他旋钮。
5. 保持阈值不动，分别只改启动、只改释放、只改拐点，每改一次就做一次旁通对照，并记下你听到的具体变化。
6. 打开补偿增益，把处理前后的整体响度匹配到大致相同，再重新听一遍。不匹配响度的对照几乎一定会让更响的那个显得更好。

## 具体案例

设想一条军鼓与贝斯同时出现的短循环，你只怀疑军鼓的音头被压平。可核查的做法是：先把压缩完全旁通，单独听军鼓，确认音头本身的形状；然后只开压缩，把启动从几十毫秒逐步收短，每次都渲染出同一段音频的副本，按上一步匹配响度后比较。你能核查的不是某个插件面板上的数字，而是音头边缘还在不在这件可听可复现的事。

第二个场景是人声强句忽然变薄。不要先去动比率，先确认阈值是否跟着这一句的电平走：把强句位置单独循环，调阈值直到衰减读数出现，再听弱句是否仍完整保留。如果弱句消失，问题在阈值或拐点，不在比率。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 声音整体变小，动态没变 | 补偿增益 | 补偿增益没开或开得不够 | 匹配处理前后响度再判断 |
| 音头被吃掉，鼓变软 | 启动时间 | 启动过短，检测把音头当成超阈事件 | 把启动从极短逐步放长，做同素材对照 |
| 强句过去后声音一直压着 | 释放时间 | 释放太慢，增益来不及回到单位值 | 缩短释放，观察增益衰减读数是否回到零 |
| 只有某几个音被压，其他正常 | 阈值与素材电平 | 阈值没有跟随输入电平 | 针对该句重设阈值，不要套用通用 dB 值 |
| 阈值附近音色突变 | 拐点 | 硬拐点在阈值处直接换斜率 | 试软拐点，比较阈值附近的过渡 |

排查顺序建议固定为：补偿增益、启动、释放、阈值、拐点、比率。先排除电平错觉，再排除时间常数，最后才讨论稳态曲线。

## 练习与验收标准

练习一：在同一条鼓循环上做出快启动与慢启动两个渲染，匹配响度后让别人盲听，看能否指出哪个保留了音头。验收标准是你能说出判断依据来自哪一次对照，而不是来自插件名字。

练习二：固定比率与拐点，只用阈值制造强句被压、弱句完整的结果，并记录强句和弱句各自的衰减读数。验收标准是弱句读数为零或接近零，同时强句有明确衰减。

练习三：把 9 dB 静态例子自己算一遍，再说明为什么真实启动阶段的读数不会严格等于 6 dB。验收标准是你能区分静态曲线算术与实际时间响应。

完成这三步后，你应该能在不看预设的情况下，从旁通状态出发，用不超过六次调整得到可解释的设置。做不到时，回到排查表按顺序重来，不要继续叠加旋钮。

## 相关条目

进一步对照：[[glossary:compressor]]、[[glossary:sidechain]]、[[glossary:bus]]、[[instrument:drum-kit]]。
:::

::: en

```image
{"src":"assets/images/prod-compressor-parameters-en.svg","alt":"压缩器的五个参数的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Five Compressor Settings: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can already set a track at a sensible level and that you read the gain-reduction meter as what the detector sees above threshold, not as output level. You do not need the whole signal chain first, but you should be able to find the five controls, the bypass button and the reduction readout in your DAW. By the end you should answer four questions: what threshold should follow, which slope ratio changes, which stage of gain change attack and release each govern, and why the knee can make one curve behave like two different processes. More importantly, you should be able to make a repeatable bypass comparison on one audio file instead of judging settings by switching songs.

## What makes it hard

The instruction to compress it hides at least five settings. Move only the threshold and the sound turns flat; match attack and release and compression starts to hold the performance instead of pressing it down.

The difficulty is that the five controls interact. The same threshold with a different ratio and knee produces a completely different amount of reduction; the same amount of reduction with a different attack and release reshapes the transient completely. Watching one number in isolation makes it easy to blame the wrong control.

## How it works

A detector reads the input level and, above the threshold, scales gain by the ratio. At 2 to 1, 10 dB over the threshold leaves 5 dB. The knee decides whether gain reduction begins abruptly or gradually. Attack and release are speeds of gain change, not speeds of the sound. Makeup gain restores the overall level, without which compression only seems quieter.

It helps to split the five into two layers. Threshold, ratio and knee decide the shape of the steady-state curve — how much. Attack and release decide how long it takes to travel between points — when. Makeup gain is not part of detection; it simply lifts the output back up, so the reduction meter still shows what the detector saw.

## Knobs and ears

Threshold must follow input level rather than a universal vocal setting. Try 3 to 1, a slower attack and moderate release as a starting point, then set threshold for a few dB of reduction on the intended loud phrases. Check whether the quiet phrases survive. A steady signal 9 dB above a hard-knee threshold emerges 3 dB above it at 3 to 1, giving about 6 dB reduction. Detection and timing also affect the attack.

That 9 dB figure is arithmetic for a static curve, not a promise about any material. A real compressor's detector, time constants and programme all change the reading. Raising the ratio only steepens the steady slope; it does not automatically make things louder. An extremely short attack can flatten the transient along with everything else, and may be less safe than a slower one.

## What the ear should catch

Play a drum loop and listen to the edge of the snare, then pull attack from 30 ms to 1 ms. Next, with bass and drums together, hear whether the whole picture dips and recovers with every bass note.

```audiolab
{"type":"instrument","gm":"Electric Bass (finger)","synth":"plucked","phrase":["E2","E2","G2","A2"],"label":"Bass phrase reference","label_en":"Bass phrase reference","hint":"Hear each note’s onset and body. This block does not vary compressor attack; compare attack settings on the same audio.","hint_en":"Hear each note’s onset and body. This block does not vary compressor attack; compare attack settings on the same audio."}
```

This source only plays a bass phrase. It does not load a compressor and will not vary attack for you. There is one way to verify an attack difference: render the same audio twice, once with a fast attack and once with a slow one, match output level, then compare.

## Easy to get wrong

That compression is a volume knob; that a higher ratio means louder; that the fastest attack is always safest.

All three come from the same habit: reading the reduction meter as loudness, or treating one number as a prescription across material. The knee is just as easy to overlook. A soft knee eases in then tightens; a hard knee changes slope right at threshold. Around that point the two can differ more in practice than another 1 dB of threshold would.

## Actionable steps

1. Pin one piece of material. Do not change songs mid-comparison. Duplicate one passage in the DAW and keep one copy as the bypass reference.
2. Bypass everything and note roughly where the material's peak and loudness sit. Confirm there is no clipping.
3. Put ratio at 3 to 1 as a starting point, knee in the middle, attack in the tens of milliseconds and release moderate to slow. These numbers are starting points, not answers.
4. Adjust threshold alone until the intended loud phrase shows acceptable reduction, then stop. Do not touch another control.
5. Hold threshold still and change only attack, then only release, then only knee. Make a bypass comparison after each change and write down what you actually heard.
6. Enable makeup gain, match approximate loudness before and after, and listen again. An unmatched comparison will almost always make the louder version sound better.

## A concrete case

Take a short loop with snare and bass together where you suspect the snare attack has been flattened. A checkable approach: bypass compression completely, hear the snare alone and confirm the shape of its own attack; then enable compression and shorten attack in steps, rendering a copy of the same audio each time. Match loudness as in the previous step and compare. What you can verify is not a number on a plugin panel but whether the edge of the attack is still there — something you can hear and reproduce.

A second case is a loud vocal phrase that suddenly thins out. Do not reach for ratio first. Check whether threshold follows that phrase: loop the loud phrase on its own, bring threshold down until reduction appears, then see whether the quiet phrases stay intact. If they disappear, the problem is threshold or knee, not ratio.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Overall level drops, dynamics unchanged | Makeup gain | Makeup off or too low | Match loudness before judging |
| Attack eaten, drum turns soft | Attack time | Attack too short; detector treats the attack as over-threshold | Lengthen attack in steps on the same material |
| Sound stays squeezed after the loud phrase | Release time | Release too slow for gain to return to unity | Shorten release and watch reduction return to zero |
| Only a few notes compress | Threshold versus material level | Threshold not following input | Reset threshold for that phrase; avoid a universal dB value |
| Tone shifts abruptly at threshold | Knee | Hard knee changes slope at threshold | Try a soft knee and compare the transition |

Keep the checking order fixed: makeup gain, attack, release, threshold, knee, ratio. Rule out level illusion first, then timing, and only then discuss the steady curve.

## Exercises and acceptance

Exercise one: from one drum loop, render a fast-attack and a slow-attack version, match loudness and ask someone to listen blind and tell you which kept the attack. You pass when you can name which comparison the judgement came from, not which plugin was used.

Exercise two: hold ratio and knee fixed and use threshold alone to compress the loud phrase while leaving the quiet one whole. Record the reduction reading for each. You pass when the quiet phrase reads zero or near zero while the loud phrase shows clear reduction.

Exercise three: work through the 9 dB static example yourself, then explain why a real attack stage will not read exactly 6 dB. You pass when you can separate static curve arithmetic from actual time response.

After these three, you should be able to start from bypass and reach an explainable setting in no more than six moves without looking at a preset. If you cannot, go back to the check table in order instead of stacking more controls.

## Related entries

See also: [[glossary:compressor]], [[glossary:sidechain]], [[glossary:bus]], [[instrument:drum-kit]].
:::
