---
id: phase-and-delay
site: prod
cat: A5
title: 相位与延迟
title_en: Phase and Delay
summary: 相位差与延迟造成梳状滤波，改变音色与声像。
summary_en: Phase differences and delay cause comb filtering, changing timbre and stereo image.
level: standard
tags: [相位, 延迟, 梳状滤波, 极性, 单声道]
tags_en: [phase, delay, comb filtering, polarity, mono]
alias: [相位, 延迟, 极性, 梳状滤波, phase, delay, comb filtering]
links:
  - "[[glossary:phase]]"
  - "[[glossary:comb-filtering]]"
  - "[[glossary:delay]]"
  - "[[glossary:monitoring]]"
instances:
  - pdmx-000237 | 可渲染后复制同一音频，比较等增益求和与加入延迟后的频谱 | Render and duplicate one audio source to compare equal-gain summation with and without delay
  - essen-000517 | 单声部素材便于制作极性反转与延迟的独立对照，需在 DAW 中处理 | A single line supports separate polarity and delay comparisons made in a DAW
  - mutopia-000497 | 可观察配器层次；检查延迟造成的宽度时应固定渲染音色与声部设置 | Inspect orchestral layers; keep timbres and part settings fixed when testing delay-based width
sources:
  - Everest, F. Alton，Master Handbook of Acoustics（McGraw-Hill）— 相位与梳状滤波章节核对，未引用
  - Howard, David M. & Angus, Jamie，Acoustics and Psychoacoustics（Focal Press）— 延迟与听觉章节核对，未引用
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题

两支话筒录同一声源，推子一合，低频少了、声音变薄；单声道检查时，宽大的合成器突然塌到中间。相位与延迟在求和时改变了频谱。

## 物理或房间

相位描述周期中的位置，延迟是时间移动。两个等幅相同信号相隔 τ 秒相加时，抵消频率为(2k+1)/(2τ)，增强间隔为1/τ；例如1 ms延迟的第一处抵消在500 Hz，后续梳齿相隔1000 Hz。实际录音若幅度、指向和反射不同，抵消不会都同样深。空气中传播每米约需2.9 ms，仍受温度影响。

## 做法与判断

先用正确的左右求和做单声道检查，再定位相关的多话筒、并行或延迟路径。极性开关、移动话筒和样点延迟解决的是不同问题。需要空间感的近远拾音或立体声阵列，不一定应移动到完全对齐；把测量、路由与目标音色一起考虑。

## 听什么

按单声道按钮，听低频与中央人声是否变薄；再切换一支话筒的极性，比较哪一种更实。播短促鼓点，听两路合并后音头是否变软。用延迟时，听梳状滤波是想要的颜色，还是意外的空洞。

## 常见误解

相位与极性不是一回事，180 度反转只是特例。反转极性不一定更好，要看话筒距离与声源。延迟不总是敌人，立体声加宽与回声都要用它。

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (steel)","synth":"plucked","phrase":["C4","G4","C4","G4"],"label":"延迟实验的短句素材","label_en":"A short phrase for a delay experiment","hint":"先录下单一音色，等增益复制一路；分别测试零延迟、1毫秒延迟和极性反转，并保持监听音量。","hint_en":"Record one timbre and duplicate it at equal gain. Compare zero delay, 1 ms delay and polarity inversion at a stable monitoring level."}
```

## 为什么这些判据成立

两个等幅相同信号相隔 τ 秒相加时，抵消频率为(2k+1)/(2τ)，增强间隔为1/τ，这就是梳状滤波的数学来源；1 毫秒延迟的第一处抵消在 500 赫兹、后续梳齿相隔 1000 赫兹，正是这组公式的结果。实际录音若幅度、指向和反射不同，抵消不会都同样深，所以公式只能给出位置，不能给出深度。空气中传播每米约需 2.9 毫秒且受温度影响，意味着移动话筒几厘米就足以改变抵消位置，这就是"移动一点音色突然变空"的原因。先用正确的左右求和做单声道检查，是因为只有左右相加后才会暴露相关信号在求和时的损失；错误的求和会给出误导性结论。极性开关、移动话筒和样点延迟解决的是不同问题：极性翻转对全频段乘以负一，移动话筒改变时间与反射，样点延迟只改时间。需要空间感的近远拾音或立体声阵列不一定应移动到完全对齐，是因为完全对齐会同时抹掉想要保留的空间线索；把测量、路由与目标音色一起考虑，才能分清哪些抵消要修、哪些是代价。

```image
{"src":"assets/images/prod-phase-and-delay.svg","alt":"相位与延迟的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Phase and Delay: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先确认哪几路信号相关：起点是多话筒同一声源、并行处理与延迟效果这几类，只有相关信号才会在求和时产生梳状滤波。
2. 用正确的左右求和做单声道检查，起点是按单声道按钮听低频与中央人声是否变薄，不要用错误的求和方式。
3. 定位路径，起点是逐条旁路相关的并行或延迟链，听哪一路加入后音色开始变空。
4. 区分三种处理：起点是先试极性开关，再试移动话筒，最后试样点延迟；三者解决的是不同问题，不要混用。
5. 播短促鼓点，起点是听两路合并后音头是否变软；音头变软说明相关路径的时间差落在了瞬态上。
6. 做延迟实验：起点是录下单一音色、等增益复制一路，分别测试零延迟、1 毫秒延迟和极性反转，并保持监听音量不变。
7. 用公式估算位置：起点是把 1 毫秒对应的第一处抵消 500 赫兹与梳齿间距 1000 赫兹作为参照，再去听实际素材里对应的频段。
8. 判断去留：起点是问自己梳状滤波是想要的颜色还是意外的空洞；需要空间感的近远拾音或立体声阵列可以不对齐，但要知道代价是什么。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 单声道里低频变薄 | 相关信号求和抵消 | 起点是逐条旁路并行或延迟路径 |
| 鼓点音头变软 | 时间差落在瞬态上 | 起点是移动话筒或调整样点延迟，先听音头是否恢复 |
| 移动几厘米音色突然变空 | 传播时间改变抵消位置 | 起点是用每米约 2.9 毫秒估算变化量，再微调话筒 |
| 极性反转后没有改善 | 问题来自时间差而不是极性 | 起点是改试样点延迟，不要把极性当通用解 |
| 宽度在单声道里消失 | 延迟造成的宽度依赖两路差异 | 起点是判断这是目标空间还是意外抵消 |
| 梳齿位置与公式不符 | 幅度、指向或反射不同 | 起点是检查两路电平与反射，不要改公式 |

## 相关条目

进一步对照：[[glossary:phase]]、[[glossary:comb-filtering]]、[[glossary:delay]]、[[glossary:monitoring]]。
:::

::: en
```image
{"src":"assets/images/prod-phase-and-delay-en.svg","alt":"相位与延迟的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Phase and Delay: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Two mics on one source sum and the bass disappears; a wide synth collapses in mono. Phase and delay have changed the spectrum.

## Physics or room

Phase describes position in a cycle; delay shifts time. Summing identical equal-level signals separated by τ seconds gives nulls at (2k+1)/(2τ), spaced by 1/τ. At 1 ms the first null is 500 Hz and subsequent teeth are 1000 Hz apart. Real recordings differ in level, directivity and reflections, so null depths vary. Sound travel is roughly 2.9 ms per metre, depending on temperature.

## Practice and judgement

Use correct left/right summing for mono checks, then locate related multi-mic, parallel or delayed paths. Polarity inversion, microphone movement and sample delay address different issues. Close/room captures or stereo arrays intended to convey space need not be fully aligned; consider measurement, routing and the target sound together.

## What to listen for

Press mono and hear whether bass and vocal thin out; flip one mic's polarity. On a drum hit, hear if the attack softens. With delay, decide whether the comb is colour or a hole.

## Common misunderstandings

Phase and polarity differ; a 180-degree flip is a special case. Inverting is not always better; it depends on distance and source. Delay is not always the enemy; widening and echo rely on it.

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (steel)","synth":"plucked","phrase":["C4","G4","C4","G4"],"label":"A short phrase for a delay experiment","label_en":"A short phrase for a delay experiment","hint":"Record one timbre and duplicate it at equal gain. Compare zero delay, 1 ms delay and polarity inversion at a stable monitoring level.","hint_en":"Record one timbre and duplicate it at equal gain. Compare zero delay, 1 ms delay and polarity inversion at a stable monitoring level."}
```

## Walkthrough

1. Confirm which paths are related, starting with multiple mics on one source, parallel processing and delay effects; only related signals comb when summed.
2. Use correct left/right summing for a mono check, starting with the mono button and hearing whether bass and centre vocal thin out, not with a wrong sum.
3. Locate the path, starting by bypassing each related parallel or delayed chain and hearing which one makes the tone hollow when added.
4. Separate the three treatments, starting with polarity inversion, then microphone movement, then sample delay; they solve different problems, so do not mix them.
5. Play a short drum hit, starting by hearing whether the attack softens when the two paths are summed; a softened attack means the time difference fell on the transient.
6. Run the delay experiment: start by recording one timbre, duplicating it at equal gain, then testing zero delay, 1 ms delay and polarity inversion separately at a stable monitoring level.
7. Estimate the position with the formula, starting with 1 ms giving a first null at 500 Hz and teeth 1000 Hz apart, then listening for the corresponding bands in the actual material.
8. Decide what to keep: start by asking whether the comb is wanted colour or an accidental hole. Close/room captures and stereo arrays may stay unaligned, but you should know the cost.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| Bass thins in mono | Related signals cancel when summed | Start by bypassing parallel or delayed paths one at a time |
| Drum attack softens | Time difference falls on the transient | Start by moving a mic or adjusting sample delay, then hear whether the attack returns |
| Tone hollows after a few centimetres | Travel time shifts the null | Start with the roughly 2.9 ms per metre figure, then nudge the mic |
| Inversion does not help | The problem is time, not polarity | Start by trying sample delay rather than treating inversion as universal |
| Width disappears in mono | Delay-based width depends on path difference | Start by deciding whether this is intended space or an accidental cancellation |
| Teeth do not match the formula | Level, directivity or reflections differ | Start by checking the two levels and reflections rather than changing the formula |

## Exercises and acceptance criteria

Exercise one: sum pdmx-000237 at equal gain with zero delay and with 1 ms delay. Pass: you can say the first null sits near 500 Hz with teeth 1000 Hz apart and explain that this comes from the formula. Exercise two: make separate polarity and delay comparisons on essen-000517. Pass: you can say inversion multiplies by minus one while delay is frequency-dependent phase, and that the two are not interchangeable. Exercise three: move one mic a few centimetres and hear whether the tone hollows. Pass: you can explain the change with roughly 2.9 ms per metre rather than just saying the position changed. Exercise four: on mutopia-000497, fix timbre and parts and change only one path's delay. Pass: you can tell intended space from an accidental hole and explain why measurement, routing and target sound must be considered together. Pass all four and you can treat phase and delay as a checkable judgement.

## Related entries

See also: [[glossary:phase]], [[glossary:comb-filtering]], [[glossary:delay]], [[glossary:monitoring]].
:::
