---
id: room-calibration
site: prod
cat: A5
title: 房间校准
title_en: Room Calibration
summary: 校准让房间的偏差可听、可测、可补偿，而不是靠猜。
summary_en: Calibration makes room errors audible, measurable and correctable instead of a matter of guesswork.
level: standard
tags: [房间校准, 测量, 均衡, 驻波, 参考曲]
tags_en: [room calibration, measurement, EQ, room modes, reference tracks]
alias: [校准, 房间校正, 声学校准, calibration, room correction]
links:
  - "[[glossary:room-treatment]]"
  - "[[glossary:room-mode]]"
  - "[[glossary:reference-track]]"
  - "[[glossary:monitoring]]"
instances:
  - pdmx-002760 | 《Corcovado》钢琴与尼龙弦吉他，编制小，校准后容易判断旋律与低频（C1）
  - atepp-000369 | 格里格《夜曲》，独奏钢琴，能听出校准对中高频的副作用（C1）
  - pdmx-000801 | 低音提琴协奏曲的钢琴改编，低频连续，适合检查校准是否只压峰不填谷（C1）
  - essen-000191 | 单声部民歌，用来检查校准后人声是否变薄（C1）
sources:
  - Toole, Floyd，Sound Reproduction（Focal Press）— 房间校正与听觉章节核对，未引用
  - Everest, F. Alton，Master Handbook of Acoustics（McGraw-Hill）— 测量与均衡章节核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题

自动校准把频响拉平后，低频反而更空，声像也散了。校准不是把曲线修成直线，而是分清哪些偏差能修、哪些只能靠摆位与处理。

## 物理或房间

房间传输函数由直达声、早期反射与模态共同决定。低频模态区，某个谷往往是抵消，均衡硬提只会增加失真与邻近频率的峰；中高频的窄谷多来自反射，应优先处理反射面。测量话筒要加载校准文件，单点测量只代表一个位置。

## 做法与判断

先摆位、再做声学处理，最后才用均衡。测至少五个位置，取平均看趋势；只削峰，不填深谷。校准限制在低频，中高频交给摆位。校准后放几首熟悉的参考曲，确认人声不薄、低频不空、声像不散。

## 听什么

播扫频，听校准前后哪些峰被压下去、哪些谷仍在。放一段独奏人声，确认中频没有被过度校正。再听贝斯与底鼓，判断低频是变紧还是变轻。最后按单声道检查声像。

## 常见误解

自动校准不能替代声学处理。频响平直不等于好听，时域行为同样重要。测量话筒不加载校准文件，读数不可信。一次测量不足以代表整个听音区。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","E3","G3","C4","G4"],"label":"校准前后，同一段参考","label_en":"The same reference, before and after calibration","hint":"校准前后播同一段，先匹配响度，再听人声与低频是否更稳。","hint_en":"Play this before and after calibration, match loudness first, then judge whether voice and bass are steadier."}
```

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道扬声器与房间会改变你听到的频响，也知道均衡可以提升或衰减某些频段，不必先学数字信号处理。你要先分清三件事：房间传输函数由直达声、早期反射与模态共同决定，校准不是把曲线修成直线，摆位与声学处理先于均衡。学完应该能回答三个问题：为什么自动校准后低频反而更空，哪些偏差能修、哪些只能靠摆位与处理，以及怎样用参考曲确认校准没有副作用。下面的赫兹、位置数与分贝数只是起点和示例，用来建立尺度感，不是固定配方；真正的判断要回到你自己的房间。本节之后的所有判据都围绕三条线：谷是抵消还是反射、修正是否限制在低频、校准后人声与声像是否仍然自然。把曲线平直换成听感是否可信，是这一节最重要的转变。

## 为什么这些判据成立

房间传输函数由直达声、早期反射与模态共同决定，所以单点测量只代表一个位置，测至少五个位置取平均才看得到趋势。低频模态区，某个谷往往是抵消，均衡硬提只会增加失真与邻近频率的峰，所以只削峰、不填深谷；中高频的窄谷多来自反射，应优先处理反射面，而不是用均衡去补。校准限制在低频，是因为中高频的偏差更多来自摆位与反射，硬拉会让人声变薄、声像变散；频响平直不等于好听，因为时域行为同样重要。测量话筒要加载校准文件，否则读数不可信，高频误差可以到几个分贝。自动校准不能替代声学处理，因为它只能改电信号，改不了房间的能量分布；先摆位、再做声学处理、最后才用均衡，是因为前两步解决的是问题的根源，均衡只是收尾。校准后放熟悉的参考曲，确认人声不薄、低频不空、声像不散，是把测量闭环回听感；按单声道检查声像，是因为校准可能破坏两声道之间的相位关系。这些判据之所以成立，是因为它们把校准当成有先后、有边界的流程，而不是把曲线拉平的按钮。

```image
{"src":"assets/images/prod-room-calibration.svg","alt":"房间校准的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Room Calibration: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先摆位，起点是移动音箱与听音位，确认直达声与反射的比例合理，再谈均衡。
2. 再做声学处理，起点是反射面与低频问题区域，确认换来的改善不是用吸音过厚把声音吸死。
3. 测量话筒加载校准文件，起点是确认型号对应的文件已加载，否则不读数据。
4. 测至少五个位置取平均看趋势，起点是听音区内的多个点，不用单点下结论。
5. 只削峰、不填深谷，起点是把均衡限制在低频，中高频交给摆位与处理。
6. 回到本页 audiolab，校准前后播同一段，先匹配响度，再听人声与低频是否更稳；若你能说出哪一项没被修好，这套判据已经可用。

## 具体案例

示例一：pdmx-002760 是《Corcovado》钢琴与尼龙弦吉他，编制小，校准后容易判断旋律与低频；用 audiolab 的钢琴短句先记住人声区的厚度，切到这首曲子比较校准是否让人声变薄。示例二：atepp-000369 是格里格《夜曲》，独奏钢琴，能听出校准对中高频的副作用；重点听高频是否被过度校正而失去光泽。示例三：pdmx-000801 是低音提琴协奏曲的钢琴改编，低频连续，适合检查校准是否只压峰不填谷；听低频是变紧还是变轻。示例四：essen-000191 是单声部民歌，用来检查校准后人声是否变薄；素材干净，最适合听中频是否被过度校正。四首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，赫兹与分贝都只是起点，结论必须来自你自己的房间。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 校准后低频更空 | 把抵消的谷当成可修的峰 | 不填深谷，回到摆位与处理 |
| 人声变薄 | 中高频被过度校正 | 把修正限制在低频，中高频交给摆位 |
| 声像散了 | 单点测量或相位被破坏 | 测多个位置，按单声道检查 |
| 自动校准没用 | 没做摆位与声学处理 | 先摆位、再处理、最后均衡 |
| 测量读数不可信 | 测量麦没加载校准文件 | 加载对应文件后再测 |
| 曲线平直但不好听 | 只看频响、忽略时域 | 用参考曲核对听感，不只信曲线 |

## 练习与验收标准

练习一：测五个位置并取平均，标出一个峰与一个谷，判断哪个能修。验收：能说明谷多为抵消、不应硬提。练习二：校准前后播同一段并匹配响度，比较人声与低频。验收：能说出人声是否变薄、低频是否变空。练习三：用单声道检查校准后的声像。验收：能判断声像是否变散，并给出回到摆位的理由。三项全过，才说明你能把房间校准当成有边界的流程，而不是把曲线拉平的按钮。

## 相关条目

进一步对照：[[glossary:room-treatment]]、[[glossary:room-mode]]、[[glossary:reference-track]]、[[glossary:monitoring]]。
:::

::: en

```image
{"src":"assets/images/prod-room-calibration-en.svg","alt":"房间校准的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Room Calibration: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Auto-calibration flattens the response, then the bass feels hollow and the image drifts. Calibration is not a straight line; it is knowing which errors can be corrected.

## Physics or room

The room transfer function combines direct sound, early reflections and modes. In the modal region a dip is often cancellation, and boosting it adds distortion and neighbouring peaks; narrow dips come from reflections, so treat the surface. Measurement mics need their calibration file, and one point represents one seat.

## Practice and judgement

Place speakers, treat the room, then equalise. Measure at least five positions and average the trend; cut peaks, leave deep nulls alone. Limit correction to the bass and let placement handle the rest. Finish on familiar references, checking vocal body, bass weight and image.

## What to listen for

Sweep and hear which peaks fall and which nulls remain. On a solo voice, check that the midrange is not over-corrected. On bass and kick, decide whether the low end got tighter or merely quieter. Check mono.

## Common misunderstandings

Auto-calibration cannot replace treatment. A flat response is not the same as good sound; time behaviour matters too. A measurement mic without its calibration file is unreliable. One measurement cannot represent the whole area.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","E3","G3","C4","G4"],"label":"The same reference, before and after calibration","label_en":"The same reference, before and after calibration","hint":"Play this before and after calibration, match loudness first, then judge whether voice and bass are steadier.","hint_en":"Play this before and after calibration, match loudness first, then judge whether voice and bass are steadier."}
```

## Prerequisites and learning goals: what this is

Before reading, you only need to know that speakers and the room change the frequency response you hear, and that EQ can raise or lower bands; no digital signal processing is required. Separate three things first: the room transfer function combines direct sound, early reflections and modes, calibration is not making the curve straight, and placement and treatment come before EQ. By the end you should answer three questions: why the bass feels hollower after auto-calibration, which errors can be corrected and which only placement and treatment can fix, and how to use reference tracks to confirm calibration had no side effects. The hertz, position counts and decibels below are starting points and examples for a sense of scale, not fixed recipes; real judgement returns to your own room. Every criterion that follows turns on three lines: whether a dip is cancellation or reflection, whether correction is limited to the bass, and whether the voice and image still sound natural afterwards. Replacing "a flat curve" with "a trustworthy sound" is the most important shift in this section.

## Why these criteria hold

The room transfer function combines direct sound, early reflections and modes, so one point represents one seat and averaging at least five positions reveals the trend. In the modal region a dip is often cancellation, and boosting it adds distortion and neighbouring peaks, so cut peaks and do not fill deep nulls; narrow mid and high dips come from reflections, so treat the surface rather than using EQ. Correction is limited to the bass because mid and high errors come more from placement and reflections, and forcing them makes the voice thin and the image drift; a flat response is not the same as good sound because time behaviour matters too. The measurement mic needs its calibration file or the reading is unreliable, with errors of several decibels at the top. Auto-calibration cannot replace treatment because it only changes the electrical signal, not the room's energy distribution; place speakers, treat the room, then equalise, because the first two steps address the root and EQ is only the finish. Playing familiar references after calibration, checking that the voice is not thin, the bass not hollow and the image not drifting, closes the loop from measurement back to listening; checking mono matters because calibration can disturb the phase relation between channels. These criteria hold because they treat calibration as a process with order and limits, not a button that straightens a curve.

## Executable steps: how to hear it

1. Place the speakers first, starting by moving speakers and listening position until the direct-to-reflected balance is sensible, before talking about EQ.
2. Treat the room next, starting at reflection surfaces and low-frequency trouble spots, and confirm the gain did not come from absorbing the life out of the sound.
3. Load the measurement mic's calibration file, starting by confirming the file for that model is active; do not read data without it.
4. Measure at least five positions and average the trend, starting with several points across the listening area rather than concluding from one.
5. Cut peaks and do not fill deep nulls, starting by limiting EQ to the bass and leaving mids and highs to placement and treatment.
6. Return to the audiolab on this page, play the same passage before and after calibration, match loudness first and hear whether voice and bass are steadier. If you can say which item was not fixed, the criteria are working.

## A concrete case

Case one, pdmx-002760: "Corcovado" for piano and nylon guitar, a small ensemble where melody and bass are easy to judge after calibration. Memorise the vocal-range weight with the audiolab piano phrase, then switch to this track and compare whether calibration thinned the voice. Case two, atepp-000369: Grieg's "Nocturne" for solo piano shows calibration's side effects on mids and highs; listen for whether the top was over-corrected and lost its sheen. Case three, pdmx-000801: a piano transcription of a double-bass concerto with continuous bass, ideal for checking whether calibration only cut peaks and left nulls alone; hear whether the low end got tighter or merely quieter. Case four, essen-000191: a single-voice folk song used to check whether the voice thinned after calibration; its clean source makes midrange over-correction easy to hear. All four are in this page's instance list and can be re-listened to in the library; no figures beyond what can be heard are given, hertz and decibels are starting points only, and the conclusion must come from your own room.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Bass hollower after calibration | A cancellation dip treated as a correctable peak | Do not fill deep nulls; return to placement and treatment |
| Voice thinned | Mids and highs over-corrected | Limit correction to the bass and leave the rest to placement |
| Image drifting | Single-point measurement or disturbed phase | Measure several positions and check in mono |
| Auto-calibration did nothing | No placement or treatment was done | Place speakers, treat the room, then equalise |
| Measurement reading unreliable | Calibration file not loaded on the mic | Load the matching file before measuring |
| Flat curve but poor sound | Only the response, not the time behaviour, was considered | Check by ear with references, not by the curve alone |

## Exercises and acceptance criteria

Exercise one: measure five positions, average them, mark one peak and one null and decide which can be fixed. Pass: you can explain that nulls are usually cancellation and must not be boosted. Exercise two: play the same passage before and after calibration at matched loudness and compare voice and bass. Pass: you can say whether the voice thinned or the bass hollowed. Exercise three: check the calibrated image in mono. Pass: you can tell whether the image drifted and give a reason to return to placement. Pass all three and you can treat room calibration as a process with boundaries, not a button that straightens a curve.

## Related entries

See also: [[glossary:room-treatment]], [[glossary:room-mode]], [[glossary:reference-track]], [[glossary:monitoring]].
:::
