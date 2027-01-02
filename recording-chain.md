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
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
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

## 为什么这些判据成立

话筒输出只有几毫伏，话放要把它放大几十倍，这意味着话筒线感应到的干扰和话放自身的噪声会被同等放大；噪声一旦在前端进入，后端任何处理都无法把它和有用信号分开，所以顺序不能颠倒。距离决定直达声与房间声的比例，距离变化会让直达声相对变弱、房间声的相对份额上升；高度与角度则决定你避开的是轴向高频还是地面反射，两者都作用在被放大之前。增益放在最后定，是因为电平必须在信号已经成形之后才谈；把峰值留在 -12 至 -6 dBFS，是给后续的瞬态留出余量，而不是越大越好。48V 只给需要它的电容话筒，铝带话筒要先查说明书，因为错误的幻象电源会损坏某些铝带。三段判断之所以能成立，是因为录音阶段的目标是把干净的原始信号写进文件，而不是在当下完成混音；任何在这一步加进去的处理，都会限制后面对声音的调整空间。

```image
{"src":"assets/images/prod-recording-chain.svg","alt":"录音链导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Recording Chain: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 按房间、话筒、话放、转换器的顺序检查每一环是否通，起点是先录一段说话或拍手，确认每一段都有信号，再谈音色。
2. 先定距离，起点是让直达声明显强于房间声的位置，移动十厘米重录一次，比较低频厚度与声像稳定度。
3. 再定高度与角度，起点是避开话筒轴向最亮的高频和地面反射，听齿音是否变柔、低频是否变干净。
4. 最后定增益，起点是让演奏最强处峰值落在 -12 至 -6 dBFS，确认底噪没有随增益一起变大。
5. 48V 只给需要它的电容话筒；铝带话筒先查说明书，不凭习惯打开幻象电源。
6. 回到本页 audiolab，先听合成近似，再听 GM 采样，注意音头与尾音的差别；若你能说出是哪一环节改变了听感，这套判据已经可用。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 尾巴不干净、齿音刺 | 距离太近或轴向对着反射面 | 先移远十厘米并改角度，不要先加处理 |
| 底噪随增益一起变大 | 前端噪声被话放放大 | 检查话筒线与连接，降低增益后再靠近声源 |
| 强奏时破音 | 峰值余量不足 | 把增益退回，让最强处落在 -12 至 -6 dBFS |
| 低频发浑、定位飘 | 地面反射进入话筒 | 调整高度与角度，而不是换更贵的话筒 |
| 铝带话筒无声或异常 | 幻象电源使用不当 | 先查说明书，再决定是否加 48V |
| 录音阶段就想完成混音 | 把处理当成录音的一部分 | 保持链路干净，把均衡与压缩留到混音阶段 |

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

## Walkthrough

1. Check each stage in order — room, microphone, preamp, converter — by recording a short spoken or clapped passage first and confirming every stage passes signal before chasing tone.
2. Set distance first, starting where the direct sound clearly dominates the room, then move ten centimetres and re-record, comparing low-end weight and image stability.
3. Set height and angle next, starting by avoiding the brightest on-axis treble and the floor reflection; hear whether sibilance softens and the low end cleans up.
4. Set gain last, starting with the loudest peak between -12 and -6 dBFS, and confirm that hiss does not rise with gain.
5. Apply 48 V only to condensers that need it; check the ribbon manual before engaging phantom power rather than following habit.
6. Return to the audiolab on this page, hear the synthetic approximation then the GM sample, and note the difference in attack and tail. If you can say which stage changed the sound, the criteria are working.

## Troubleshooting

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
