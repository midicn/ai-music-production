---
id: recording-chain
site: prod
cat: A4
title: 录音链导论
title_en: The Recording Chain
summary: 从声源到文件，录音链的每一环都在改变声音，先看懂顺序再动手
summary_en: Every stage from source to file changes the sound. Learn the order before you touch a knob.
level: standard
tags: [录音, 信号链, 入门]
tags_en: [recording, signal chain, basics]
alias: [录音链, 录音流程, 信号流程, recording chain, signal chain]
links:
  - "[[glossary:gain-staging]]"
  - "[[glossary:microphone]]"
  - "[[instrument:piano]]"
instances:
  - atepp-003869 | 钢琴独奏动态范围大，最容易听出链上哪一环先失真
  - openscore-000008 | 人声与钢琴同录，可对照两种声源在同一条链上的电平差
  - mutopia-000497 | 管弦乐强奏段多，适合检查整条链的余量
sources:
  - Ballou, Handbook for Sound Engineers, 5th ed., signal flow and recording chapters
  - AES recommended practice for professional audio, level and interconnection terminology
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题

录音里最难改的不是音色，而是空间与噪声。同一支话筒，在沙发上录和在空房间里录，结果像两支不同的话筒。原因往往不在某一个设备，而在整条链的每一环都在给声音加东西。

## 信号链

声音先经过房间，再被话筒换成电压，电压经话筒线送到话放，抬到线路电平，最后由模数转换器变成样本写进硬盘。顺序不能颠倒。话筒输出只有几毫伏，话放要把它放大几十倍，前面任何噪声都会一起被放大。录音前先确认每一环都通，再谈音色。

## 摆位与参数

先定距离，它决定直达声与房间声的比例；再定高度与角度，避开话筒轴向最亮的高频和地面反射；最后定增益，让演奏最强处落在 -12 至 -6 dBFS。48V 只给需要它的电容话筒，铝带话筒先查说明书。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","C4","E4"],"label":"同一条链上的钢琴","label_en":"A piano at the start of the chain","hint":"先听合成近似，再听 GM 采样，注意音头与尾音","hint_en":"Compare the synthetic approximation with the GM sample, listening to attack and tail"}
```

## 听什么

录一段说话或拍手，回放时听三件事：尾巴是否干净、齿音是否刺、底噪是否随增益一起变大。再把话筒移动十厘米重录，比较低频厚度与声像稳定度。

## 常见误解

- 换一支贵话筒就能救房间 → 房间的反射与驻波仍会进话筒，先处理房间。
- 增益越大越专业 → 增益只解决电平，不解决噪声与失真。
- 链上每一环都要加处理 → 录音阶段的目标是干净，不是完成混音。

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道声音会从声源传到话筒，也会在房间里反弹后再到话筒，不必先学电路。你要先分清三件事：房间给声音染色、话筒把声压变成电压、话放把微弱电压抬到可用电平。学完应该能回答三个问题：录音链的顺序为什么不能颠倒，增益和距离该怎么定，以及怎样从一段试录里听出是哪一环先出问题。下面的毫伏、分贝和厘米数只是起点和示例，用来建立尺度感，不是固定配方；真正的判断要回到你自己的试录。本节之后的所有判据都围绕三条线：噪声有没有被提前放大、直达声与房间声的比例是否合适、峰值是否落在安全余量内。把"换设备"换成"先看顺序"，是这一节最重要的转变。

## 为什么这些判据成立

话筒输出只有几毫伏，话放要把它放大几十倍，这意味着话筒线感应到的干扰和话放自身的噪声会被同等放大；噪声一旦在前端进入，后端任何处理都无法把它和有用信号分开，所以顺序不能颠倒。距离决定直达声与房间声的比例，距离变化会让直达声相对变弱、房间声的相对份额上升；高度与角度则决定你避开的是轴向高频还是地面反射，两者都作用在被放大之前。增益放在最后定，是因为电平必须在信号已经成形之后才谈；把峰值留在 -12 至 -6 dBFS，是给后续的瞬态留出余量，而不是越大越好。48V 只给需要它的电容话筒，铝带话筒要先查说明书，因为错误的幻象电源会损坏某些铝带。三段判断之所以能成立，是因为录音阶段的目标是把干净的原始信号写进文件，而不是在当下完成混音；任何在这一步加进去的处理，都会限制后面对声音的调整空间。

```image
{"src":"assets/images/prod-recording-chain.svg","alt":"录音链导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Recording Chain: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 按房间、话筒、话放、转换器的顺序检查每一环是否通，起点是先录一段说话或拍手，确认每一段都有信号，再谈音色。
2. 先定距离，起点是让直达声明显强于房间声的位置，移动十厘米重录一次，比较低频厚度与声像稳定度。
3. 再定高度与角度，起点是避开话筒轴向最亮的高频和地面反射，听齿音是否变柔、低频是否变干净。
4. 最后定增益，起点是让演奏最强处峰值落在 -12 至 -6 dBFS，确认底噪没有随增益一起变大。
5. 48V 只给需要它的电容话筒；铝带话筒先查说明书，不凭习惯打开幻象电源。
6. 回到本页 audiolab，先听合成近似，再听 GM 采样，注意音头与尾音的差别；若你能说出是哪一环节改变了听感，这套判据已经可用。

## 具体案例

示例一：atepp-003869 的钢琴独奏动态范围大，最容易听出链上哪一环先失真；用 audiolab 的钢琴短句代替实拍，先记住它在峰值附近是否出现破音，再把增益退回几 dB 重听，比较尾巴是否变干净。示例二：openscore-000008 是人声与钢琴同录，可对照两种声源在同一条链上的电平差；重点听人声齿音出现时，钢琴是否已经被推到需要压制的电平，这说明增益分配而不是话筒型号出了问题。示例三：mutopia-000497 的管弦乐强奏段多，适合检查整条链的余量；若强奏时峰值贴顶而弱奏时底噪明显，先检查增益设置与距离，而不是先换话筒。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，分贝与厘米都只是起点，结论必须来自你自己的试录。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 尾巴不干净、齿音刺 | 距离太近或轴向对着反射面 | 先移远十厘米并改角度，不要先加处理 |
| 底噪随增益一起变大 | 前端噪声被话放放大 | 检查话筒线与连接，降低增益后再靠近声源 |
| 强奏时破音 | 峰值余量不足 | 把增益退回，让最强处落在 -12 至 -6 dBFS |
| 低频发浑、定位飘 | 地面反射进入话筒 | 调整高度与角度，而不是换更贵的话筒 |
| 铝带话筒无声或异常 | 幻象电源使用不当 | 先查说明书，再决定是否加 48V |
| 录音阶段就想完成混音 | 把处理当成录音的一部分 | 保持链路干净，把均衡与压缩留到混音阶段 |

## 练习与验收标准

练习一：录一段说话并回放，写出尾巴、齿音、底噪三项的听感，再移动话筒十厘米重录。验收：能说清移动前后低频厚度与声像稳定度的变化，而不是只写变好。练习二：用同一段钢琴，在三个增益设置下各录一次，找出峰值落在 -12 至 -6 dBFS 的那一次。验收：能听出底噪是否随增益变大，并说明为什么增益要最后定。练习三：对照一条人声与钢琴同录的片段，判断电平差来自声源还是增益分配。验收：能给出先动距离、再动高度角度、最后动增益的调整顺序。三项全过，才说明你能把录音链当成一个按序排查的流程，而不是一堆设备的清单。

## 相关条目

进一步对照：[[glossary:gain-staging]]、[[glossary:microphone]]、[[instrument:piano]]。
:::

::: en

```image
{"src":"assets/images/prod-recording-chain-en.svg","alt":"录音链导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Recording Chain: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

What is hardest to fix is rarely timbre but space and noise. The same microphone on a sofa and in an empty room can sound like two different models. Every stage of the chain adds something.

## Signal chain

Sound passes through the room; the microphone turns pressure into a tiny voltage; the preamp raises it to line level; the converter writes samples to disk. A microphone output is only a few millivolts, so the preamp amplifies any noise in front of it. Check that every stage passes signal before chasing tone.

## Placement and settings

Set distance first, because it fixes the direct-to-room ratio. Then set height and angle to avoid the brightest on-axis high end and the floor reflection. Set gain last so the loudest passage peaks between -12 and -6 dBFS. Apply 48 V only to condenser microphones that need it, and check the manual before using it on a ribbon.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C3", "G3", "C4", "E4"], "label": "A piano at the start of the chain", "label_en": "A piano at the start of the chain", "hint": "先听合成近似，再听 GM 采样，注意音头与尾音", "hint_en": "Compare the synthetic approximation with the GM sample, listening to attack and tail"}
```

## What to listen for

Record speech or hand claps and listen for a clean tail, harsh sibilance, and hiss that rises with gain. Move the microphone ten centimetres and record again, comparing low-end weight and image stability.

## Common misconceptions

- A more expensive microphone fixes a bad room → reflections and standing waves still reach the capsule, so treat the room first.
- More gain sounds more professional → gain solves level, not noise or distortion.
- Every stage needs processing → the goal of tracking is a clean capture, not a finished mix.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that sound travels from a source to the microphone and also bounces around the room before arriving again; no circuit theory is required. Separate three things first: the room colours the sound, the microphone turns pressure into voltage, and the preamp raises a tiny voltage to a usable level. By the end you should answer three questions: why the order of the chain cannot be reversed, how to set distance and gain, and how to tell from a test recording which stage failed first. The millivolts, decibels and centimetres below are starting points and examples for a sense of scale, not fixed recipes; real judgement returns to your own test take. Every criterion that follows turns on three lines: whether noise was amplified early, whether the direct-to-room ratio is right, and whether the peak sits in a safe margin. Replacing "change the gear" with "check the order first" is the most important shift in this section.

## Why these criteria hold

A microphone outputs only a few millivolts and the preamp multiplies it many times, so interference picked up by the cable and the preamp's own noise are amplified just as much; once noise enters at the front, nothing downstream can separate it from the signal, so the order cannot be reversed. Distance sets the direct-to-room ratio: moving back makes the direct sound relatively weaker and raises the room's share, while height and angle decide whether you avoid on-axis brightness or the floor reflection, both acting before amplification. Gain is set last because level only makes sense once the signal has taken shape; leaving the peak between -12 and -6 dBFS reserves headroom for transients rather than chasing volume. Apply 48 V only to condensers that need it, and check the manual before a ribbon, because a wrong phantom supply can damage one. The three judgements hold because the goal of tracking is a clean original written to file, not a finished mix; any processing added here narrows what you can do with the sound later.

## Executable steps: how to hear it

1. Check each stage in order — room, microphone, preamp, converter — by recording a short spoken or clapped passage first and confirming every stage passes signal before chasing tone.
2. Set distance first, starting where the direct sound clearly dominates the room, then move ten centimetres and re-record, comparing low-end weight and image stability.
3. Set height and angle next, starting by avoiding the brightest on-axis treble and the floor reflection; hear whether sibilance softens and the low end cleans up.
4. Set gain last, starting with the loudest peak between -12 and -6 dBFS, and confirm that hiss does not rise with gain.
5. Apply 48 V only to condensers that need it; check the ribbon manual before engaging phantom power rather than following habit.
6. Return to the audiolab on this page, hear the synthetic approximation then the GM sample, and note the difference in attack and tail. If you can say which stage changed the sound, the criteria are working.

## A concrete case

Case one, atepp-003869: this solo piano has a wide dynamic range and shows which stage distorts first. Use the audiolab phrase in place of a live take; memorise whether it breaks up near the peak, then pull the gain back a few dB and listen again to see whether the tail cleans up. Case two, openscore-000008: voice and piano together reveal the level difference between two sources on one chain; listen at the moment sibilance appears and check whether the piano is already at a level that would need control, which points to gain allocation rather than the microphone model. Case three, mutopia-000497: its many orchestral climaxes suit checking the chain's headroom; if peaks hit the ceiling at climaxes while hiss is obvious in quiet parts, check gain and distance before replacing the microphone. All three are in this page's instance list and can be re-listened to in the library; no measurement beyond what can be heard is given, decibels and centimetres are starting points only, and the conclusion must come from your own test take.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Dirty tail, sharp sibilance | Too close, or axis aimed at a reflective surface | Move back ten centimetres and change angle before adding processing |
| Hiss rises with gain | Front-end noise amplified by the preamp | Check cable and connections, lower gain, then move closer to the source |
| Break-up at climaxes | Insufficient peak headroom | Pull gain back so the loudest peak sits between -12 and -6 dBFS |
| Muddy bass, drifting image | Floor reflection entering the microphone | Adjust height and angle instead of buying a pricier microphone |
| Ribbon silent or behaving oddly | Phantom power misused | Check the manual first, then decide whether to apply 48 V |
| Trying to finish the mix while tracking | Treating processing as part of recording | Keep the chain clean and leave EQ and compression for mixing |

## Exercises and acceptance criteria

Exercise one: record a spoken passage, write down the tail, sibilance and hiss you hear, then move the microphone ten centimetres and record again. Pass: you can state how low-end weight and image stability changed, rather than only writing "better". Exercise two: record the same piano at three gain settings and find the one where the peak sits between -12 and -6 dBFS. Pass: you can hear whether hiss rises with gain and explain why gain is set last. Exercise three: compare a voice-and-piano take and decide whether the level gap comes from the sources or from gain allocation. Pass: you can give the order — distance first, then height and angle, gain last. Pass all three and you can treat the recording chain as an ordered checklist rather than a pile of equipment.

## Related entries

See also: [[glossary:gain-staging]], [[glossary:microphone]], [[instrument:piano]].
:::
