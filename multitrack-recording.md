---
id: multitrack-recording
site: prod
cat: A4
title: 多轨录音
title_en: Multitrack Recording
summary: 分轨录音把乐队拆成可独立调整的轨道，隔离与余量比轨数更重要
summary_en: Multitrack recording gives every sound its own track. Isolation and headroom matter more than track count.
level: standard
tags: [录音, 多轨, 工作流]
tags_en: [recording, multitrack, workflow]
alias: [多轨录音, 分轨录音, 叠录, 多轨, multitrack, tracking]
links:
  - "[[glossary:gain-staging]]"
  - "[[glossary:headroom]]"
  - "[[instrument:drum-kit]]"
instances:
  - mutopia-000497 | 管弦乐声部多，适合对照分轨后的层次与掩蔽
  - groove-000010 | 鼓组节奏骨架，适合作为分轨录音的第一层
  - musicnet-000067 | 四重奏声部独立，适合听单轨串音与合奏平衡
sources:
  - Bartlett, Practical Recording Techniques, multitrack and overdub chapters
  - Ballou, Handbook for Sound Engineers, 5th ed., tracking and monitoring chapters
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题

分轨录音不是把乐队拆散，而是把每个声音放进独立轨道，让后期还能改。轨数多不等于好录，隔离与余量才是关键。录之前先想清楚哪些声音必须分开。

## 读者前提与学习目标

开始前只要分清两件事：一路声音从话筒到文件经过了什么，以及在监听里听到的混音和真正录进轨道的信号不是同一回事。不需要先掌握复杂混音，知道增益推子与音量推子不是同一个东西就够。读完应做到四件事：说出一条轨从话筒到文件的完整链路；解释为什么峰值要留在 -12 到 -6 dBFS 这个区间；按节奏骨架到细节的顺序列出叠录次序；用单轨与合听两种方式判断串音和律动。文中的电平、余量与延时数值都是起点和示例，用来建立尺度感，不是固定设置。下面的可执行步骤、具体案例、失败排查与练习验收，是通向这些目标的具体路径。

## 信号链

每支话筒 → 话放 → 转换器 → 独立轨道。监听混音与录音链分开，所有设备共用同一时钟。先录节奏骨架，再叠加和声与主唱，最后补细节。叠录时保留原始 take，不要覆盖。

这条链上每一环都能改变结果：话放的增益决定信噪比，转换器的电平决定余量，时钟决定多路之间会不会漂移。把监听混音与录音链分开，是为了让乐手听到舒服的平衡，而不等于把那个平衡写进文件。所有设备共用一个时钟，否则几小时后各轨之间会出现无法对齐的偏移。因此录音前的检查顺序是先看时钟，再看增益，最后才看监听。

## 摆位与参数

每轨峰值控制在 -12 至 -6 dBFS，给后期留 3 dB 余量。耳机混音里加一点混响，让乐手有空间感。串音大的乐器分开录，或用指向性更窄的话筒。需要同步时先确认时钟与延迟补偿。

峰值区间是起点：过低会把底噪推上来，过高会在乐手突然加大力度时削顶。3 dB 余量也是示例，真正的判断依据是这段演奏里最响的一下有没有被截掉。耳机里的混响只服务于演奏，不要录进轨道。对串音大的乐器，先拉开摆位，再考虑换指向性更窄的话筒；顺序反了会花更多时间。延迟补偿要在录入之前确认，事后靠拖动对齐往往会牺牲律动。

```audiolab
{"type":"instrument","drum":"38","synth":"perc","phrase":["36","38","42","38"],"label":"先录节奏骨架","label_en":"Lay the rhythmic foundation first","hint":"先听合成近似，再听 GM 打击采样，注意每一下的间隔","hint_en":"Compare synth and GM drum sample, listening to the spacing of the hits"}
```

```image
{"src":"assets/images/prod-multitrack-recording.svg","alt":"多轨录音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Multitrack Recording: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在纸上列出这次必须分开的声音，把鼓、贝斯、主唱这类不可合并的声部先定为独立轨。
2. 把所有设备接到同一时钟源，确认从属设备没有自己跑另一套时钟。
3. 逐轨试音，把峰值调到 -12 至 -6 dBFS 这个起点区间，再留 3 dB 给不可预料的强音。
4. 给乐手做一副耳机混音，加少量混响，确认能听清自己和同伴，而不是把成品混音搬过来。
5. 先录节奏骨架，让鼓与贝斯建立时间基准，回放确认整体律动稳定再往下走。
6. 叠录和声与主唱，每次都保留原始 take，用新轨而不是覆盖旧轨。
7. 单轨回放听串音与底噪，发现某一轨漏进邻接乐器时，先改摆位或指向，再决定重录。
8. 合起来听低频是否打架、节奏是否松，确认为了对齐而做的微调没有牺牲呼吸。

## 听什么

单轨回放听串音与底噪，合起来听低频是否打架、节奏是否松。叠录后再听一次整体，确认没有为了对齐牺牲律动。

单轨时把注意力放在两件事上：这条轨里有没有别的乐器，以及安静段落的底噪是否随增益一起抬高。合听时先听低频，多个声部挤在同一区间会让整体变浑；再听节拍的松紧，尤其是叠录进来的部分是否比骨架更僵硬。如果为了对齐把每一下都推到网格上，节奏会失去呼吸，这时宁可留一点偏差。

## 具体案例

拿 mutopia-000497 做第一组对照：管弦乐声部多，分轨后能逐层听出木管、铜管与弦乐的先后与掩蔽，适合检验哪些声部真的需要独立轨。第二组用 groove-000010，鼓组节奏骨架本身就是分轨录音的第一层，照可执行步骤第 5 步先把它录稳，再往上叠。第三组用 musicnet-000067，四重奏声部彼此独立，适合在单轨回放时听串音，在合听时听合奏平衡。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 单轨里听到邻接乐器 | 摆位太近或话筒指向过宽 | 拉开乐手距离，或换更窄的指向再试一次 |
| 强音处出现削顶 | 峰值留得太满 | 把该轨增益降下来，重新留 3 dB 左右的余量 |
| 几小时后各轨对不齐 | 设备没有共用同一时钟 | 统一时钟源后重录，不要靠事后拖动补救 |
| 叠录后节奏变僵硬 | 为了对齐过度量化或逐下拖动 | 回到原始 take，只调整整体位置而不逐音贴网格 |
| 耳机里空间感很好，成品却很干 | 把耳机混音的混响当成了录音结果 | 确认混响只送进监听，不进入记录轨道 |
| 安静段落底噪明显 | 话放增益过高，把自噪声一起放大 | 降低增益并在后期补回电平，或改用噪声更低的环节 |

## 常见误解

- 轨数越多越好 → 轨数增加的是选择，不是质量。
- 叠录必须完全对齐 → 过度对齐会让节奏失去呼吸。
- 耳机混音就是成品 → 它只服务于演奏，不等于混音结果。

## 练习与验收标准

练习一：列出一段三分钟乐队录音的分轨方案，写明哪些声音必须独立、哪些可以合并。验收标准是能说明每一条独立轨的理由是隔离或后期可改，而不是轨数越多越好。

练习二：按可执行步骤走一遍从时钟到增益的录入准备，记录每轨的峰值区间。验收标准是能解释为什么峰值留在起点区间、3 dB 余量给的是什么，以及耳机混响为什么不能进入记录轨。

练习三：在叠录后做单轨与合听两轮检查，写出串音与律动各出现了什么问题。验收标准是能分别用两种听法定位问题，并给出先改摆位还是先重录的判断依据。

练习四：在 groove-000010 或 musicnet-000067 上重做一次叠录，比较过度对齐与保留呼吸两种版本。验收标准是能指出对齐到什么程度开始失去律动，并用听感而非拖动距离作为判断依据。

## 相关条目

进一步对照：[[glossary:gain-staging]]、[[glossary:headroom]]、[[instrument:drum-kit]]。
:::

::: en

```image
{"src":"assets/images/prod-multitrack-recording-en.svg","alt":"多轨录音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Multitrack Recording: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Multitrack recording does not break up the band. It gives each sound its own track so the mix can still change later. More tracks do not make a better recording; isolation and headroom do. Decide before the session which sounds must stay separate.

## Prerequisites and learning goals

Before starting, separate two things: what a signal passes through from microphone to file, and the fact that the mix you hear in the headphones is not the signal actually written to a track. You do not need advanced mixing first; knowing that a gain knob and a volume fader are not the same thing is enough. By the end you should be able to do four things: state the full chain from microphone to file; explain why peaks sit in the -12 to -6 dBFS range; list the overdub order from rhythmic foundation to detail; and judge bleed and groove using both solo and full playback. The level, headroom and delay figures here are starting points and examples for getting a sense of scale, not fixed settings. The executable steps, concrete case, troubleshooting and exercises below are the route to those goals.

## Signal chain

Each microphone → preamp → converter → its own track. Keep the monitor mix separate from the recording chain, and clock every device from one source. Record the rhythmic foundation first, then add harmony and lead vocals, then details. Keep the original take when overdubbing rather than recording over it.

Every link in that chain changes the result: preamp gain sets the signal-to-noise ratio, converter level sets headroom, and the clock decides whether tracks drift apart. Separating the monitor mix from the recording chain lets players hear a comfortable balance without writing that balance into the file. Clock every device from one source or the tracks will shift irreconcilably after a few hours. The order of checks before recording is therefore clock first, then gain, then monitoring.

## Placement and settings

Keep each track peaking between -12 and -6 dBFS, leaving 3 dB for later. Add a little reverb to the headphone mix so players hear space. Record loud, leaky instruments separately or use a narrower pattern. When synchronising, confirm clocking and delay compensation first.

The peak range is a starting point: too low lifts the noise floor, too high clips when a player suddenly pushes harder. The 3 dB is also an example; the real test is whether the loudest hit in the passage was cut off. Reverb in the headphones serves the performance only and must not be recorded. For leaky instruments, change placement before changing pattern; reversing that order costs more time. Confirm delay compensation before recording, because dragging to align afterwards tends to cost the groove.

```audiolab
{"type": "instrument", "drum": "38", "synth": "perc", "phrase": ["36", "38", "42", "38"], "label": "Lay the rhythmic foundation first", "label_en": "Lay the rhythmic foundation first", "hint": "先听合成近似，再听 GM 打击采样，注意每一下的间隔", "hint_en": "Compare synth and GM drum sample, listening to the spacing of the hits"}
```

## Executable steps

1. List the sounds that must stay separate, marking drums, bass and lead vocal as independent tracks first.
2. Connect every device to one clock source and confirm slaves are not running their own.
3. Sound-check each track, set peaks in the -12 to -6 dBFS starting range, then leave 3 dB for unpredictable hits.
4. Build a headphone mix with a little reverb and confirm players can hear themselves and each other, rather than copying the finished mix.
5. Record the rhythmic foundation first, let drums and bass set the time base, and check the groove before moving on.
6. Overdub harmony and lead vocals, keeping the original take and recording to a new track each time.
7. Solo tracks for bleed and noise; when a neighbour leaks in, fix placement or pattern before deciding to re-record.
8. Listen to the whole for low-end collisions and a loose pulse, and check that alignment work has not cost the breath.

## What to listen for

Solo a track for bleed and noise, then hear the whole thing for low-end collisions and a loose pulse. After overdubbing, listen again and check that alignment has not cost you the groove.

On a solo track, listen for two things: whether another instrument is present, and whether the noise floor in quiet passages rises with gain. In full playback, listen to the low end first, where several parts in the same range make the whole muddy, then to the pulse, especially whether overdubbed parts feel stiffer than the foundation. If aligning has pushed every hit onto the grid, the rhythm has lost its breath; a little deviation is preferable.

## A concrete case

Use mutopia-000497 for the first comparison: with many orchestral parts, splitting into tracks lets you hear the order and masking of winds, brass and strings layer by layer, which tests which parts truly need their own track. The second pair is groove-000010, where the drum groove is itself the first layer of a multitrack session; record it steady following step 5 before adding anything. The third is musicnet-000067, whose four independent parts suit solo checks for bleed and full checks for ensemble balance. All three are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| A neighbouring instrument appears on a solo track | Placement too close or pattern too wide | Move players apart or try a narrower pattern |
| A loud hit clips | Peaks set too full | Lower that track's gain and restore about 3 dB of headroom |
| Tracks drift apart after hours | Devices not sharing one clock | Re-record with a single clock source instead of dragging later |
| The groove stiffens after overdubbing | Over-quantising or dragging hit by hit | Return to the original take and nudge the whole region rather than each note |
| Headphones sound spacious but the result is dry | Headphone reverb mistaken for the recording | Confirm reverb reaches monitoring only, not the recorded track |
| Noise is obvious in quiet passages | Preamp gain too high, lifting self-noise | Lower gain and restore level later, or use a quieter stage |

## Common misconceptions

- More tracks are always better → tracks add options, not quality.
- Overdubs must line up perfectly → over-alignment removes the breath from a rhythm.
- The headphone mix is the finished mix → it serves the performance, not the final result.

## Exercises and acceptance criteria

Exercise one: write a track plan for a three-minute band recording, stating which sounds must stay separate and which may share. The acceptance criterion is justifying each independent track by isolation or later editability, not by track count.

Exercise two: run through the setup from clock to gain following the executable steps and log each track's peak range. The acceptance criterion is explaining why peaks sit in the starting range, what the 3 dB is for, and why headphone reverb must stay out of the recorded track.

Exercise three: after overdubbing, do a solo pass and a full pass and write down the bleed and groove problems found. The acceptance criterion is locating each problem with the right listening mode and deciding whether to change placement or re-record.

Exercise four: re-record one overdub on groove-000010 or musicnet-000067 and compare an over-aligned version with one that keeps the breath. The acceptance criterion is naming where alignment begins to cost the groove, using the ear rather than drag distance as evidence.

## Related entries

See also: [[glossary:gain-staging]], [[glossary:headroom]], [[instrument:drum-kit]].
:::
