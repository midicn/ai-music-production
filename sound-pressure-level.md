---
id: sound-pressure-level
site: prod
cat: A5
title: 声压级与 dB
title_en: Sound Pressure Level and dB
summary: 分贝是对数刻度，声压级把电压、距离与听感连在一起。
summary_en: The decibel is a logarithmic ratio; sound pressure level connects voltage, distance and perceived loudness.
level: standard
tags: [声压级, 分贝, 监听校准, 响度, 动态]
tags_en: [sound pressure level, decibel, monitor calibration, loudness, dynamics]
alias: [分贝, 声压, 响度, dB, SPL, sound pressure level]
links:
  - "[[glossary:lufs]]"
  - "[[glossary:true-peak]]"
  - "[[glossary:headroom]]"
  - "[[glossary:monitoring]]"
instances:
  - mutopia-000497 | 贝多芬第五交响曲，动态跨度大，适合在固定声压级下检查弱奏是否清楚（C1）
  - pdmx-000450 | 勃拉姆斯《德意志安魂曲》，合唱与钢琴层次多，用来比较不同监听声压下的平衡（C1）
  - cyberhymnal-000785 | 赞美诗《All for Jesus》，持续音稳定，适合用声压计校准单只音箱（C1）
sources:
  - Everest, F. Alton，Master Handbook of Acoustics（McGraw-Hill）— 声压级与心理声学章节核对，未引用
  - Ballou, Glen，Handbook for Sound Engineers（Focal Press）— 监听与测量章节核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题
同样旋钮位置，白天与深夜听起来不同；两段音乐电平表一样，响度却差很多。要把「响」说清，必须区分声压级、电平与听感。

## 物理或房间
声压级是声压与 20 微帕之比的常用对数乘二十。每增加 6 dB 声压翻倍，每增加 10 dB 中频听感约翻倍。自由场距离每翻倍衰减约 6 dB，房间内还受反射与模式影响。dBFS 是数字满刻度，dB SPL 是空气压强，不能直接换算。

## 做法与判断
用 C 计权、慢档声压计，在听音位测单声道粉红噪声，把每只音箱调到约 83 dB SPL，作为混音参考。日常留 6 dB 以上余量。对比时先匹配响度，再判断音色，否则更响的一方总显得更清楚。

## 听什么
同一段混音分别放在 70、80、90 dB 听。小音量下低频与高频先消失，中频反而突出；大音量时低频与齿音同时变多。再听动态大的管弦乐，确认弱奏没有被房间噪声淹没。

## 常见误解
分贝不是绝对单位，它永远是比值。功率翻倍是 3 dB，不是响度翻倍。0 dB SPL 接近听阈，不是没有声音。手机声压计只能作粗略比较。

```audiolab
{"type":"instrument","gm":"Timpani","synth":"struck","phrase":["D2","A2","D3","A3"],"label":"同一力度，低音与高音","label_en":"Same force, low and high","hint":"播放电平相同，但低频与高频的响度感不同；把音量降到很小，再听一次。","hint_en":"The playback level is fixed, yet low and high notes feel different in loudness. Lower the volume and listen again."}
```

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道音量旋钮改变的是电平，而耳朵听到的是声压，两者不是一件事；不必先学对数运算。你要先分清三件事：dB SPL 描述空气中的压强，dBFS 描述数字系统里的满刻度，响度是耳朵对声压的主观反应。学完应该能回答三个问题：为什么同样电平的两段音乐会听起来不一样；怎样用声压计在听音位建立可重复的参考；以及怎样在小音量与大音量之间判断一段混音的平衡。下面的 6 dB、10 dB、83 dB SPL 与 70 至 90 dB 都是起点和示例，用来建立尺度感，不是固定设置；真正的判断要回到你自己的回听。所有判据都围绕三条线：比值与绝对值有没有分开、比较前有没有匹配响度、弱奏有没有被房间噪声淹没。

## 为什么这些判据成立
声压级是声压与 20 微帕之比的常用对数乘二十，所以分贝永远是比值而不是绝对单位；把 dB 当成旋钮刻度，就会把 6 dB 与 10 dB 的差别误读成线性的音量差。每增加 6 dB 声压翻倍，每增加 10 dB 中频听感约翻倍，这两条规律分别属于物理与心理声学，混用就会在配对监听时得出错误结论。功率翻倍是 3 dB 而不是响度翻倍，0 dB SPL 接近听阈而不是没有声音，这两点决定了余量与静音的判断不能凭直觉。自由场距离每翻倍衰减约 6 dB，房间内还受反射与模式影响，所以用声压计在听音位测单声道粉红噪声并把每只音箱调到约 83 dB SPL，得到的是一个可以复现的参考点，而不是唯一正确的数字。dBFS 是数字满刻度、dB SPL 是空气压强，两者不能直接换算，混淆会让数字峰值与监听响度之间的沟通失效。比较前先匹配响度，是因为更响的一方总会显得更清楚；小音量下低频与高频先消失、大音量时低频与齿音同时变多，这是听觉的等响特性在起作用，不是混音本身变了。日常留 6 dB 以上余量，是为了给瞬态和后续链路的峰值留出空间。

```image
{"src":"assets/images/prod-sound-pressure-level.svg","alt":"声压级与 dB 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sound Pressure Level and dB: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 用 C 计权、慢档声压计，在听音位测单声道粉红噪声，把每只音箱调到约 83 dB SPL，记下两只音箱的读数。
2. 往下留 6 dB 以上余量，确认监听链路在强奏时没有贴顶。
3. 把同一段混音依次放在 70、80、90 dB 听，记录低频、中频与齿音各档的变化。
4. 比较两段音乐前先匹配响度，再判断音色，确认更清楚不是来自更响。
5. 放一段动态大的管弦乐，确认弱奏没有被房间噪声淹没。
6. 回到本页 audiolab，同一力度下听低音与高音，再把音量降到很小重听一次，把响度感的变化说清楚。

## 具体案例
示例一：mutopia-000497 是贝多芬第五交响曲，动态跨度大，适合在固定声压级下检查弱奏是否清楚；把参考声压定好后，听弱奏是否还能从房间噪声里浮出来。示例二：pdmx-000450 是勃拉姆斯《德意志安魂曲》，合唱与钢琴层次多，用来比较不同监听声压下平衡是否变化；在 70 与 90 dB 各听一次，看合唱是否总是盖过钢琴。示例三：cyberhymnal-000785 是赞美诗《All for Jesus》，持续音稳定，适合用声压计校准单只音箱；两只音箱分别测同一段粉红噪声，把读数调到一致。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，分贝数字都是起点，结论必须来自你自己的回听。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 把分贝当成绝对单位 | 忘记它永远是比值 | 先问是相对什么的比值，再读数 |
| 电平相同却听起来响度不同 | 频率分布与等响特性不同 | 比较前先匹配响度，再谈音色 |
| 功率翻倍就以为响度翻倍 | 把 3 dB 与 10 dB 混为一谈 | 分清功率比与听感比 |
| 0 dB 被当成没有声音 | 把听阈当成零 | 记住 0 dB SPL 接近听阈 |
| 手机声压计读数当准 | 设备未经校准 | 只作粗略比较，校准只用 C 计权慢档表 |
| 弱奏被环境噪声吃掉 | 房间本底太高或参考声压过低 | 降低本底，再在固定声压级下重听 |

## 练习与验收标准
练习一：在听音位用粉红噪声校准两只音箱，记录读数。验收：能说明为什么约 83 dB SPL 是参考点而不是唯一答案。练习二：把同一段混音在 70、80、90 dB 各听一次，写下三项变化。验收：能说清小音量时低频与高频先消失、大音量时齿音变多。练习三：比较两段电平表相同的音乐，先匹配响度再判断。验收：能指出不先匹配响度时更响的一方总显得更清楚。三项全过，才算把声压、电平与听感分成了可以分别处理的量。

## 相关条目

进一步对照：[[glossary:lufs]]、[[glossary:true-peak]]、[[glossary:headroom]]、[[glossary:monitoring]]。
:::

::: en

```image
{"src":"assets/images/prod-sound-pressure-level-en.svg","alt":"声压级与 dB 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sound Pressure Level and dB: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem
The same knob setting sounds different at noon and midnight, and two tracks at equal meter level can differ. Separate SPL, level and perception.

## Physics or room
Sound pressure level is twenty times the log of pressure over 20 µPa. Plus 6 dB doubles pressure; plus 10 dB roughly doubles perceived loudness at mid frequencies. In a free field level drops about 6 dB per doubling of distance; rooms add reflections and modes. dBFS is digital full scale, dB SPL is air pressure.

## Practice and judgement
With a C-weighted, slow SPL meter, play mono pink noise at the listening position and set each speaker to about 83 dB SPL. Keep 6 dB of headroom. Match loudness before comparing tone, or the louder version always sounds clearer.

## What to listen for
Play the same mix at 70, 80 and 90 dB. At low level, bass and treble fade first and mids dominate; at high level, bass and sibilance grow. On a dynamic orchestral piece, check that quiet passages are not lost in room noise.

## Common misunderstandings
Decibels are always ratios, not absolutes. Doubling power is 3 dB, not double loudness. 0 dB SPL is near the hearing threshold, not silence. Phone meters are rough.

```audiolab
{"type":"instrument","gm":"Timpani","synth":"struck","phrase":["D2","A2","D3","A3"],"label":"Same force, low and high","label_en":"Same force, low and high","hint":"The playback level is fixed, yet low and high notes feel different in loudness. Lower the volume and listen again.","hint_en":"The playback level is fixed, yet low and high notes feel different in loudness. Lower the volume and listen again."}
```

## Prerequisites and learning goals: what this is
Before reading, you only need to know that the volume knob changes electrical level while the ear hears sound pressure, and that these are not the same thing; no logarithm theory is required. Separate three things first: dB SPL describes pressure in air, dBFS describes full scale in a digital system, and loudness is the ear's subjective response to pressure. By the end you should answer three questions: why two tracks at equal meter level sound different; how to build a repeatable reference at the listening position with an SPL meter; and how to judge a mix's balance between low and high listening levels. The 6 dB, 10 dB, 83 dB SPL and 70 to 90 dB figures below are starting points and examples for a sense of scale, not fixed settings; real judgement returns to your own listening. Every criterion that follows turns on three lines: whether ratios and absolutes are separated, whether loudness is matched before comparison, and whether quiet passages are lost in room noise.

## Why these criteria hold
Sound pressure level is twenty times the log of pressure over 20 µPa, so a decibel is always a ratio and never an absolute unit; treating dB as a knob scale makes the difference between 6 dB and 10 dB read like a linear volume change. Plus 6 dB doubles pressure while plus 10 dB roughly doubles perceived loudness at mid frequencies; these two rules belong to physics and psychoacoustics respectively, and mixing them produces the wrong conclusion when matching monitors. Doubling power is 3 dB, not double loudness, and 0 dB SPL is near the hearing threshold rather than silence; these two facts mean that headroom and silence cannot be judged by intuition. In a free field level drops about 6 dB per doubling of distance, while rooms add reflections and modes, so measuring mono pink noise at the listening position and setting each speaker to about 83 dB SPL gives a repeatable reference rather than a single correct number. dBFS is digital full scale and dB SPL is air pressure, and they cannot be converted directly; confusing them breaks communication between digital peak and monitoring loudness. Loudness is matched before comparison because the louder version always sounds clearer; bass and treble fading first at low level, and bass and sibilance growing at high level, are the equal-loudness characteristics of hearing at work, not a change in the mix. Keeping more than 6 dB of headroom reserves space for transients and peaks further down the chain.

## Executable steps: how to hear it
1. With a C-weighted, slow SPL meter, play mono pink noise at the listening position, set each speaker to about 83 dB SPL, and write down both readings.
2. Leave more than 6 dB of headroom and confirm the monitoring chain does not clip on loud passages.
3. Play the same mix at 70, 80 and 90 dB in turn and record how bass, mids and sibilance change at each setting.
4. Match loudness before comparing two pieces, then judge tone, confirming that clearer does not simply mean louder.
5. Play a dynamic orchestral piece and confirm that quiet passages are not lost in room noise.
6. Return to the audiolab on this page, hear low and high notes struck with the same force, then lower the volume and listen again; state how the sense of loudness changed.

## A concrete case
Case one, mutopia-000497: Beethoven's Fifth Symphony has a wide dynamic range and suits checking whether quiet passages stay clear at a fixed SPL; set the reference first, then listen to see whether the quiet playing still rises above room noise. Case two, pdmx-000450: Brahms's German Requiem has many choral and piano layers and suits comparing whether the balance changes with monitoring level; listen at 70 and at 90 dB and see whether the chorus always covers the piano. Case three, cyberhymnal-000785: the hymn "All for Jesus" has stable sustained tones and suits calibrating a single speaker with an SPL meter; measure the same pink noise on each speaker and bring the readings together. All three are in this page's instance list and can be re-listened to in the library; no measurement beyond what can be heard is given, the decibel figures are starting points only, and the conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| A decibel read as an absolute unit | Forgetting it is always a ratio | Ask what it is a ratio to before reading the number |
| Equal meter level but different loudness | Different frequency distribution and equal-loudness curves | Match loudness before discussing tone |
| Doubling power taken as doubling loudness | Confusing 3 dB with 10 dB | Separate power ratios from perceived ratios |
| 0 dB taken as silence | Hearing threshold treated as zero | Remember that 0 dB SPL is near the threshold |
| A phone meter treated as accurate | The device is not calibrated | Use it only for rough comparison; calibrate with a C-weighted slow meter |
| Quiet passages swallowed by the room | High room noise floor or too low a reference | Lower the floor, then listen again at a fixed SPL |

## Exercises and acceptance criteria
Exercise one: calibrate both speakers with pink noise at the listening position and record the readings. Pass: you can explain why about 83 dB SPL is a reference point rather than the only answer. Exercise two: listen to the same mix at 70, 80 and 90 dB and write down three changes. Pass: you can state that bass and treble fade first at low level and sibilance grows at high level. Exercise three: compare two pieces with equal meter level, matching loudness before judging. Pass: you can point out that without matching, the louder version always sounds clearer. Pass all three and you have separated sound pressure, electrical level and perception into quantities you can handle one at a time.

## Related entries

See also: [[glossary:lufs]], [[glossary:true-peak]], [[glossary:headroom]], [[glossary:monitoring]].
:::
