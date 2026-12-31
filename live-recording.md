---
id: live-recording
site: prod
cat: A4
title: 现场录音
title_en: Live Recording
summary: 没有第二次机会，换来一次成形的呼吸与真实房间
summary_en: No second chance, but a single take that keeps its breath and the real room.
level: core
tags: [录音, 现场, 演出]
tags_en: [recording, live, concert]
alias: [现场, 实况录音, 现场收音, live, live session, concert recording]
links:
  - "[[glossary:room-treatment]]"
  - "[[glossary:monitoring]]"
  - "[[instrument:voice]]"
instances:
  - mutopia-001319 | 合唱音符与连句的参照，不是现场房间声录音 | Choral notes and connected phrasing, not a recording of live room sound
  - openscore-000667 | 歌声与钢琴的 MIDI 声部，不记录真实话筒串音 | Voice-and-piano MIDI parts that do not record real microphone spill
  - m21-000576 | 多声部进入与停顿的参照，不用于证明现场换气 | Multiple entries and rests as reference, not proof of live breathing
sources:
  - Bartlett and Bartlett, Practical Recording Techniques, remote recording chapters
  - AES Convention paper on live concert recording practice and audience miking
  - "https://en.wikipedia.org/wiki/Special:Search?search=Live%20Recording · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
现场录音没有第二次机会，也不能把人声拆出来重录。它换来的是一次成形的呼吸、真实的房间与观众；代价是错音、串音与无法完全掌控的平衡。开演前能做的准备，比开演后的补救重要得多。

## 读者前提与学习目标

读这一条前，应已知道话筒、话放、调音台与录音机在信号链里的位置，也知道监听与录音是两件事。不必有大型演出经验，但要能听出直达声与房间声的比例。读完应能做到：画出一条现场录音的信号链并说出参照轨与备份的作用；按视线、安全、直达/混响比例与扩声覆盖决定主话筒位置；遇到低频堆积、声像变宽或人声被盖住时，知道先查摆位与时间差而不是先换设备。相关术语可回查 [[glossary:room-treatment]] 与 [[glossary:monitoring]]。

## 问题

现场录音没有第二次机会，也不能把人声拆出来重录。它换来的是一次成形的呼吸、真实的房间与观众；代价是错音、串音与无法完全掌控的平衡。

这个代价不是随机分布的。错音与失衡多发生在演出中段，串音与相位问题多发生在话筒密集的舞台边缘，而文件层面的故障（没写盘、存储装满、时钟错位）几乎都发生在开演前后。把风险按发生时段分开，就能把有限的准备时间用在最可能出事的地方。

## 信号链

舞台话筒先经舞台接口箱，再到监听位的话放与录音机；同时取调音台主输出作为参照。观众话筒单独成轨，后期用来补空间。录音机另开一份备份录制。

参照轨的价值在于对齐：它记录了扩声后的平衡，便于与主话筒轨做时间校准，但不能替代主话筒轨，因为它没有房间。备份录制要落在不同于主录音机的存储上，否则一次写盘故障会同时毁掉两份。开演前确认实际写盘而不是只有输入电平，这一步没有任何工具能替你补做。

```image
{"src":"assets/images/prod-live-recording.svg","alt":"现场录音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Live Recording: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认主、备录音机各自使用独立存储，并格式化后试录一段，确认生成的是可读文件。
2. 画好信号链图：舞台话筒到接口箱，接口箱到监听位的话放与录音机，调音台主输出另取一路作参照。
3. 给主、备录制留出峰值余量，起点可设在峰值离顶还有若干 dB 的位置，按素材动态调整。
4. 主话筒按视线、安全、直达与混响比例、扩声覆盖确定位置，不默认放在观众席后排或耳高。
5. 观众话筒避开明显的扬声器直射，录一小段检查与舞台近讲轨的时间差。
6. 开演前做一次完整试录，回放确认写盘、通道顺序与左右一致。
7. 演出中监视电平与存储剩余空间，不做临时的大幅增益改动。

## 摆位与参数

主话筒位置应按视线、安全、直达/混响比例与扩声系统覆盖决定，不必固定在观众席后排或耳高。观众话筒要避开明显的扬声器直射，检查与舞台近讲轨混合时的时间差。用各自独立存储的主、备录音保留足够峰值余量，开演前确认实际写盘而非只有输入电平。

时间差在现场尤其容易被忽略：观众话筒离舞台远，它的信号比近讲轨晚到，混合时会产生梳状滤波。处理方向不是删掉观众轨，而是先测出延迟量并对齐，再决定混多少。峰值余量则是给不可预知的欢呼留的：观众突然鼓掌或喊叫时，余量不足就会削波，而这部分无法重录。

## 具体案例

mutopia-001319 提供合唱音符与连句的参照，不是现场房间声录音。它的用途是先在可控条件下熟悉「连句」的听感，再去现场判断呼吸是否被乐句结构带出来。openscore-000667 是歌声与钢琴的 MIDI 声部，不记录真实话筒串音，正好用来说明音符数据不能推断舞台上的串音状态。

m21-000576 是多声部进入与停顿的参照，不用于证明现场换气。它可以拿来练习听「谁先进、谁停」，但现场换气的真实质感仍须到录音里找。三条素材都在库中有真实 ID，可按 ID 检索核对；它们提供的是音乐参照，不构成对任何现场话筒摆位或房间声的证明。

## 听什么

先听掌声与房间的比例，再听人声是否被乐器盖住。对比参照轨与主话筒，注意低频是否在现场堆积、串音是否让声像变宽。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"连贯乐句","label_en":"Connected phrase","hint":"听音符如何组成乐句。这是合成示例，不是现场录音，不能据此判断舞台串音、观众声或话筒距离。","hint_en":"Hear how notes form a phrase. This is synthesis, not a live recording, and cannot establish stage spill, audience sound or microphone distance."}
```

听音符如何组成乐句。这是合成示例，不是现场录音，不能据此判断舞台串音、观众声或话筒距离。它练的是对「连贯」的耳朵，真正的现场问题仍要用现场素材检验。听的时候把参照轨与主话筒轨反复对切，先听比例，再听时间差。

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 回放时发现没有文件 | 实际写盘状态、存储是否独立、剩余空间 | 开演前试录并回放确认，主备分存储 |
| 低频在现场堆积 | 主话筒位置、观众话筒与扩声的关系 | 调整摆位，必要时在后期局部处理 |
| 人声被乐器盖住 | 主话筒指向、扩声平衡 | 先改摆位与指向，不指望后期重录 |
| 声像异常变宽 | 串音是否进入观众轨、两轨时间差 | 对齐时间差，控制串音轨比例 |
| 切换两轨出现梳状滤波 | 观众轨与近讲轨的延迟 | 测出延迟量并对齐后再混合 |
| 峰值处削波 | 峰值余量是否不足、观众是否突然欢呼 | 留足余量，削波段无法靠后期恢复 |

## 常见误解

- 调音台直录就是现场录音 → 那只是参照，缺了空间。
- 话筒越多越好 → 串音与相位更难收拾。
- 现场不能后期 → 可以修，但不能重录。

这三条误解的共同点是高估了后期能力。直录缺的是房间，后期可以补混响却补不回真实的空间响应；话筒越多，串音与相位问题越难收拾，减少轨数常常比增加轨数更有效；现场当然可以修，但修的是电平、相位与比例，不是把错音换成另一个音。

## 练习与验收标准

做三个练习。第一，在排练时画一条完整信号链，标出参照轨与备份存储，请第二人按图核对设备，看能否独立复述。第二，录一段带观众席话筒的片段，故意不对齐时间差，听梳状滤波，再测出延迟量对齐重听。第三，把主话筒从观众席后排换到按视线与扩声覆盖确定的位置，比较直达与混响比例的变化。

验收标准是：能说出参照轨与备份各自解决什么问题；能按视线、安全、直达/混响比例与扩声覆盖四项解释主话筒位置；遇到低频堆积、声像变宽或人声被盖住，能分别定位到摆位、时间差与扩声平衡中的某一处。做到这三点，现场录音就从「碰运气的一次过」变成了可提前布置的工序。
:::

::: en
A live recording has no second chance and no way to redo a part. What it gives back is a single take with real breath, a real room and an audience; what it costs is wrong notes, bleed and a balance you cannot control. Preparation before the doors open matters far more than rescue afterwards.

```image
{"src":"assets/images/prod-live-recording-en.svg","alt":"现场录音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Live Recording: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know where microphones, preamps, the console and the recorder sit in a signal chain, and that monitoring and recording are separate jobs. You need not have worked a large concert, but you should be able to hear the ratio of direct to room sound. By the end you should be able to: draw a live signal chain and say what the reference track and the backup are for; place the main array by sight lines, safety, direct/reverberant balance and PA coverage; and, faced with low-end build-up, a widened image or a buried voice, check placement and timing before changing gear. Revisit [[glossary:room-treatment]] and [[glossary:monitoring]] for terminology.

## The problem

A live recording has no second chance and no way to redo a part. What it gives back is a single take with real breath, a real room and an audience; what it costs is wrong notes, bleed and a balance you cannot control.

Those costs are not randomly distributed. Wrong notes and imbalance cluster in the middle of the set, bleed and phase problems at the edges of a densely miked stage, and file-level failures — nothing written to disk, a full drive, a clock slip — almost always happen just before or after the show. Separating risks by when they occur lets you spend limited preparation time where failure is most likely.

## Signal chain

Stage microphones run through a stage box to the preamps and recorder, while the console's main output is captured as a reference. Audience microphones get their own tracks for room, and a second recorder runs as backup.

The reference track is worth having for alignment: it records the amplified balance and lets you time-align the main pair, but it cannot replace the mains because it has no room. The backup must land on storage separate from the main recorder, or one disk failure destroys both. Confirming actual recorded files before the show cannot be delegated to any tool afterwards.

## Actionable steps

1. Confirm the main and backup recorders use independent storage; format and record a test passage to confirm readable files are produced.
2. Draw the signal chain: stage microphones to the stage box, box to preamps and recorder at the monitoring position, and a separate feed from the console output as reference.
3. Leave peak headroom on both main and backup, starting a few dB below the ceiling at the loudest moment and adjusting for the material.
4. Place the main array for sight lines, safety, direct/reverberant balance and PA coverage, not automatically at the rear or ear height.
5. Keep audience microphones away from strong direct loudspeaker spill and record a short passage to check timing against close stage tracks.
6. Run a full soundcheck recording and play it back to confirm files, channel order and stereo consistency.
7. During the show watch levels and remaining storage; avoid large, sudden gain changes.

## Placement and settings

Place the main array for sight lines, safety, direct/reverberant balance and PA coverage, not automatically at the rear or ear height. Keep audience microphones away from strong direct loudspeaker spill and check their timing against close stage tracks. Main and backup recorders should use independent storage with suitable peak headroom; confirm actual recorded files before the show.

Timing is especially easy to overlook on a live stage: an audience microphone is far from the stage, so its signal arrives later than a close track and the two comb-filter when mixed. The fix is not to delete the audience track but to measure the offset, align it, then decide how much to blend. Headroom is there for the unpredictable cheer: when the crowd suddenly applauds, insufficient margin clips, and that cannot be re-recorded.

## Concrete cases

mutopia-001319 supplies choral notes and connected phrasing as a reference, not a recording of live room sound. Its use is to learn what "connected" sounds like under controlled conditions before judging whether real breath follows the phrase on site. openscore-000667 holds voice-and-piano MIDI parts that record no real microphone spill, a clean illustration that note data cannot tell you anything about stage bleed.

m21-000576 is a reference for multiple entries and rests, not proof of live breathing. It can train the ear for "who enters first, who stops", but the real texture of a live breath must be found in an actual recording. All three have real library IDs and can be checked by ID; they supply musical references, not evidence about any microphone placement or room sound.

## What to listen for

Start with the ratio of applause to room, then hear whether the voice is covered by the band. Compare the reference with the main pair and notice whether the low end piles up and whether bleed widens the image.

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"Connected phrase","label_en":"Connected phrase","hint":"Hear how notes form a phrase. This is synthesis, not a live recording, and cannot establish stage spill, audience sound or microphone distance.","hint_en":"Hear how notes form a phrase. This is synthesis, not a live recording, and cannot establish stage spill, audience sound or microphone distance."}
```

Hear how notes form a phrase. This is synthesis, not a live recording, and cannot establish stage spill, audience sound or microphone distance. It trains the ear for continuity; real live problems still need live material. When listening, cut repeatedly between the reference and the mains, judging ratio first and timing second.

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| No file on playback | Actual write status, separate storage, free space | Test-record and play back before the show; split main and backup storage |
| Low end piles up in the room | Main array position, audience mics versus PA | Adjust placement; treat locally in post if needed |
| Voice covered by the band | Main microphone aim, PA balance | Fix placement and aim; do not expect a retake |
| Image widens abnormally | Bleed into audience tracks, timing offset | Align timing and control the blend of bleed tracks |
| Comb filtering when switching tracks | Delay between audience and close tracks | Measure the offset and align before blending |
| Clipping at peaks | Headroom insufficient, sudden applause | Leave enough margin; clipped peaks cannot be recovered |

## Common misconceptions

- A board feed is a live recording → it is a reference without the room.
- More microphones is better → bleed and phase get harder to manage.
- Live means no post-production → you can fix things, but you cannot retake them.

All three overestimate what post can do. A board feed lacks the room, and adding reverb later does not recover a real spatial response. More microphones mean more bleed and phase problems, so reducing the count often helps more than increasing it. Live takes can certainly be fixed — in level, phase and balance — but a wrong note cannot be swapped for another.

## Exercises and acceptance criteria

Run three exercises. First, during soundcheck draw the full signal chain, mark the reference track and the backup storage, and ask a second person to verify the gear against the diagram by restating it independently. Second, record a passage with an audience microphone, deliberately leave it unaligned, hear the comb filtering, then measure the offset and listen again after alignment. Third, move the main array from the rear of the hall to a position set by sight lines and PA coverage, and compare the direct/reverberant ratio.

The acceptance criteria are these: you can say what the reference track and the backup each solve; you can explain main-array placement using sight lines, safety, direct/reverberant balance and PA coverage; and you can locate low-end build-up, a widened image and a buried voice respectively in placement, timing and PA balance. Reach that point and a live recording stops being a one-shot gamble and becomes a stage you can prepare.
:::
