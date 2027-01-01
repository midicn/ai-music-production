---
id: loudness-standards
site: prod
cat: A8
title: 响度标准与真峰值
title_en: Loudness Standards and True Peak
summary: 用 LUFS 与真峰值衡量响度，让作品既够响又不削波。
summary_en: Measuring loudness with LUFS and true peak so a master can be loud enough without clipping after encoding.
level: standard
tags: [母带, 响度, LUFS, 真峰值]
tags_en: [mastering, loudness, LUFS, true peak]
alias: [LUFS, 真峰值, 响度标准, loudness standards]
links:
  - "[[glossary:lufs]]"
  - "[[glossary:true-peak-limiter]]"
  - "[[glossary:loudness-normalization]]"
  - "[[glossary:limiter]]"
instances:
  - pdmx-000585 | 贝多芬第七的节奏重音密，适合检查限制器是否把峰值压成一堵墙
  - mutopia-000037 | 阿莱格里的《求主怜悯》篇幅长而安静，适合测整首的积分响度
  - pdmx-001017 | 莫扎特第四十的交响织体，适合对照短时响度与真峰值
sources:
  - ITU-R BS.1770 与 EBU R128 的响度与真峰值定义（公开标准文本）。
  - 有损编码前留真峰值余量的做法，参考母带交付惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能把一首歌从头听到尾，并在 DAW 或母带插件里找到响度表与真峰值表。不需要先精通限制器，但至少要能区分 dBFS、LUFS 与 dBTP 三种读数，知道旁通对照怎么做。读完你应该能回答四个问题：为什么满波形不等于响；integrated、short-term 与 LRA 分别回答什么；为什么真峰值要看采样点之间；为什么数字目标只是起点。更重要的是，你要能在同一条混音上做出可重复的处理前后对照，并导出有损版本验证，而不是把某个目标数字当成通过标准。

## 问题

响度不是峰值。一个波形看起来很满的母带，听感可能并不响；一个峰值不高的母带，整首却更有压迫感。把两者分开看，母带才有判断依据。

只用峰值表做母带，容易把每一首推到接近 0 dBFS，转成 MP3 或 AAC 后却出现削波。也有人按 RMS 比较，结果安静段落被忽略，整首的响度仍然忽大忽小。不同平台回放时，音量一跳，作品就吃亏。

峰值表只看单个采样点的最大值，RMS 只看能量平均，两者都不描述耳朵感知的响度。把峰值推满只保证波形在数字域里不越界，不保证转码后的样点间峰值安全，也不保证段落之间听感连续。响度表、真峰值表与耳朵三者要一起用。

## 目标与标准

用 integrated LUFS 测整首，用 short-term LUFS 看段落，用 LRA 看动态跨度，再用 true peak 表看采样点之间的峰值。以常见的单曲流媒体发行为例，-14 到 -9 LUFS 是行业里常见的目标区间，真峰值不超过 -1 dBTP；广播按 EBU R128 常以 -23 LUFS 为准。数字是起点，不是奖杯：不同平台、不同风格、不同播放环境各有取舍，交付前应按接收方要求确认。

integrated 回答整首平均有多响，short-term 回答某一段有多响，LRA 回答最响与最静段落差多少。三者缺一都会让判断偏向一边：只看 integrated 会忽略段落落差，只看 short-term 会丢掉整首的整体关系，LRA 大也不自动等于听感好。

## 做法

先测未处理混音的整首响度，找出最响与最静段落。限制器 ceiling 设在 -1.0 dBTP，逐步加增益，每次只动 1 dB 左右。处理后再测一遍，并导出有损版本试听。若真峰值超限，先降 ceiling 或减少限制量，不要只把输出拉低。

这里的 ceiling 与步进都是可核查的起点：以 16 位、有损编码发行为例，-1 dBTP 留出转码余量；若交付方明确要求别的真峰值上限，以交付规范为准。加增益时每次只动 1 dB，是为了把响度变化和音头变化分开归因；一次推很多，就无法判断变坏的是哪一步。

## 听什么

听前奏、副歌与尾奏的响度差是否自然，限制器工作时低频是否抽吸，镲片是否变硬。下面这段钢琴有强弱变化，适合对照表头数字与听感。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5","G4","E4"],"label":"强弱与峰值","label_en":"Dynamics and peaks","hint":"注意渐强时是更有力，还是只剩更响","hint_en":"At the crescendo, ask whether it gains force or only volume"}
```

这个音源只提供固定音符的钢琴短句，不会有段落落差，也不会替你做有损转码。它能对照的是强弱变化里表头数字与听感的关系；真正的整首判断仍要在完整混音与编码后版本上做。

## 常见误解

LUFS 不是峰值表，读数相同不代表波形一样。-14 LUFS 也不是法律，不同平台、不同风格各有取舍。真峰值贴着 0 dBTP 并不专业，留 1 dB 余量才不会在转码后出事。

还有一种误解是把响度表当成质量评分。同一读数可以来自很不同的处理：一段动态完整但整体安静的混音，和一段被压平后推响的混音，可能得到接近的 integrated 值，但 LRA 和听感完全不同。读数要配合动态指标与耳朵。

```image
{"src":"assets/images/prod-loudness-standards.svg","alt":"响度标准与真峰值的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Loudness Standards and True Peak: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一首完整混音，先旁通处理，记录 integrated、short-term、LRA 与真峰值。
2. 标出最响与最静段落的位置，听一遍确认它们符合曲式。
3. 以 -1.0 dBTP 为起点设 ceiling，每次加约 1 dB，之后重测，直到达到交付规范内的响度。
4. 每加一次都做旁通对照，听低频是否抽吸、镲片是否变硬。
5. 导出 MP3 或 AAC 试听，并测编码后的真峰值，确认余量还在。
6. 若真峰值超限，降 ceiling 或减少限制量后重导，不要只把整体输出拉低。
7. 保存未处理与处理中版本，交付时附上测量记录。

## 具体案例

设想一首单曲在流媒体上比参考曲小一截。可核查的做法是：把两首都测 integrated LUFS，并导出有损版本对比；如果整首读数接近而听感仍偏小，问题可能在短时响度与段落落差，而不是整体数字。

第二个场景是限制器推到目标后，副歌低频开始抽吸。做法是退回上一步，保持响度不变，只改释放时间并渲染对照，判断抽吸来自释放还是来自推得过多。

第三个场景是整首读数达标但尾奏被播放端调低。做法是检查 short-term 与 LRA，看尾奏是否比主体低太多；若是，用段落增益自动化处理，而不是继续推限制器。

## 失败案例与排查

| 现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 波形满但听起来小 | 错把峰值当响度 | 只看 dBFS | 改测 integrated LUFS |
| 转码后出现削波 | 真峰值余量 | 只看采样点峰值 | ceiling 留余量并测编码后结果 |
| 副歌不突出 | 段落落差 | 只调整体增益 | 测 short-term，用段落自动化 |
| 低频随鼓抽吸 | 限制器释放 | 释放过短或推太多 | 改释放并退回 1 dB 步进 |
| 镲片变硬 | 高频过载 | 限制量过量 | 减少限制量，回听高频 |
| 两首读数相同但听感不同 | LRA 与动态 | 只看 integrated | 加测 LRA 并做盲听 |
| 平台音量被调低 | 超出发行规范 | 追求更高响度 | 按交付规范重设目标 |

排查顺序固定为：先确认交付规范，再测 integrated 与真峰值，然后看 short-term 与 LRA，最后回听音头与尾音。

## 练习与验收标准

练习一：测一首未处理混音的 integrated、short-term、LRA 与真峰值，写出四个读数各描述什么。验收标准是你能区分整首平均、段落、动态跨度与样点间峰值。

练习二：用同一混音做 1 dB 步进处理，记录每步的响度与真峰值变化。验收标准是你能在听感变坏时定位到具体那一步，而不是笼统说太响了。

练习三：导出一份有损版本并测编码后真峰值。验收标准是真峰值没有超过交付规范，且你能说明余量从哪里来。

完成这三步，你应该能在不依赖预设数字的情况下，按交付规范给出可解释的响度设置。做不到时，回到排查表按顺序重来。

## 相关条目

进一步对照：[[glossary:lufs]]、[[glossary:true-peak-limiter]]、[[glossary:loudness-normalization]]、[[glossary:limiter]]。
:::

::: en

```image
{"src":"assets/images/prod-loudness-standards-en.svg","alt":"响度标准与真峰值的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Loudness Standards and True Peak: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can listen to a song from start to finish and find a loudness meter and a true-peak meter in your DAW or mastering plug-in. You do not need to be a limiter expert first, but you should tell dBFS, LUFS and dBTP apart and know how to make a bypass comparison. By the end you should answer four questions: why a full waveform is not necessarily loud; what integrated, short-term and LRA each describe; why true peak must be read between samples; and why a numeric target is only a starting point. More importantly, you should be able to make a repeatable before-and-after comparison on one mix and verify it with a lossy encode, rather than treating a target number as a pass mark.

## The problem

Loudness is not peak level. A waveform that looks full may not sound loud, while lower peaks can feel more forceful.

Mastering with a peak meter alone pushes every track toward 0 dBFS, only for MP3 or AAC encoding to clip. Comparing RMS can ignore quiet passages while the overall level still jumps. When playback volume changes between platforms, the track loses out.

A peak meter reads the largest single sample and RMS reads average energy; neither describes perceived loudness. Filling the peak meter only guarantees the waveform stays inside the digital range. It says nothing about inter-sample peaks after encoding or about continuity between sections. Loudness, true peak and the ear have to be used together.

## Goals and standards

Measure integrated LUFS for the whole track, short-term LUFS for sections, LRA for dynamic span, and true peak between samples. For a typical streaming single, -14 to -9 LUFS is a commonly used target range, with true peak no higher than -1 dBTP; broadcast under EBU R128 often uses -23 LUFS. These numbers are starting points, not trophies: platforms, genres and playback contexts all differ, so confirm the receiving party's requirement before delivery.

Integrated answers how loud the whole track averages, short-term how loud a section is, and LRA how far the loud and quiet sections sit apart. Miss one and the judgement leans to one side: integrated alone hides section differences, short-term alone loses the overall picture, and a large LRA does not automatically sound better.

## Practice

Measure the unprocessed mix and find its loudest and quietest sections. Set the limiter ceiling to -1.0 dBTP and add gain in steps of about 1 dB. Measure again and audition a lossy encode. If true peak exceeds the limit, lower the ceiling or limit less; do not just pull the output down.

The ceiling and the step size are checkable starting points. For a 16-bit, lossy-encoded release, -1 dBTP leaves room for transcoding; if the distributor specifies a different true-peak ceiling, follow that specification. Moving in 1 dB steps separates loudness change from attack change, so you can say which move caused a problem instead of pushing everything at once.

## What to listen for

Hear whether intro, chorus and outro relate naturally, whether the low end pumps when the limiter works, and whether cymbals harden. The piano phrase below has dynamic contrast.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5", "G4", "E4"], "label": "Dynamics and peaks", "label_en": "Dynamics and peaks", "hint": "注意渐强时是更有力，还是只剩更响", "hint_en": "At the crescendo, ask whether it gains force or only volume"}
```

This source only plays a fixed piano phrase. It has no section differences and will not make a lossy encode for you. It can show how meter numbers relate to heard dynamics inside a phrase; whole-track judgement still needs the full mix and an encoded version.

## Common misunderstandings

LUFS is not a peak meter; equal readings do not mean equal waveforms. Nor is -14 LUFS a law, since platforms and genres differ. Sitting at 0 dBTP is not professional either; about 1 dB of margin keeps encoding clean.

A related mistake is treating the loudness meter as a quality score. The same reading can come from very different processing: a dynamically intact but generally quiet mix and a flattened, pushed mix may show similar integrated values while their LRA and sound differ completely. Read the number alongside dynamic measures and the ear.

## Actionable steps

1. Pin one complete mix. Bypass processing and record integrated, short-term, LRA and true peak.
2. Mark the loudest and quietest sections and listen once to confirm they fit the form of the piece.
3. Set the ceiling from -1.0 dBTP as a starting point, add about 1 dB at a time and re-measure until the loudness is inside the delivery specification.
4. Make a bypass comparison after each step and listen for low-end pumping and hardened cymbals.
5. Export MP3 or AAC, audition it and measure the encoded true peak to confirm the margin survived.
6. If true peak exceeds the limit, lower the ceiling or limit less and re-export; do not simply pull the whole output down.
7. Keep the unprocessed and in-progress versions, and attach the measurement record at delivery.

## A concrete case

Take a streaming single that sounds quieter than its reference. A checkable approach: measure integrated LUFS on both and compare lossy exports. If the overall readings are close but the track still feels small, the issue may be short-term loudness and section contrast rather than the integrated number.

A second case is low-end pumping in the chorus after reaching the target. Step back, hold loudness fixed, change only the release time and render a comparison to decide whether the pumping comes from release or from pushing too far.

A third case is a track whose outro gets turned down on playback although the integrated reading passes. Check short-term and LRA to see whether the outro sits far below the main body. If it does, use section gain automation instead of pushing the limiter harder.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Full waveform, quiet sound | Peak mistaken for loudness | Only dBFS was read | Measure integrated LUFS |
| Clipping after encoding | True-peak margin | Only sample peaks were checked | Leave ceiling margin and measure the encoded result |
| Chorus does not stand out | Section contrast | Only overall gain was moved | Measure short-term and use section automation |
| Low end pumps with the kick | Limiter release | Release too short, or too much pushed | Change release and step back to 1 dB moves |
| Cymbals harden | Excess high-frequency limiting | Too much reduction | Limit less and re-listen to the highs |
| Equal readings, different sound | LRA and dynamics | Only integrated was read | Add LRA and a blind listen |
| Playback level gets turned down | Outside delivery spec | Chasing extra loudness | Reset the target to the delivery specification |

Keep the checking order fixed: confirm the delivery spec, then integrated and true peak, then short-term and LRA, and finally listen to attacks and endings.

## Exercises and acceptance

Exercise one: measure integrated, short-term, LRA and true peak on one unprocessed mix and write down what each reading describes. You pass when you can distinguish whole-track average, section, dynamic span and inter-sample peak.

Exercise two: process the same mix in 1 dB steps and record the loudness and true peak at each step. You pass when you can point to the exact step where the sound turned bad instead of saying it is simply too loud.

Exercise three: export a lossy version and measure its encoded true peak. You pass when the true peak stays inside the delivery specification and you can explain where the margin came from.

After these three, you should reach an explainable loudness setting from the delivery specification without relying on a preset number. If you cannot, go back to the check table in order.

## Related entries

See also: [[glossary:lufs]], [[glossary:true-peak-limiter]], [[glossary:loudness-normalization]], [[glossary:limiter]].
:::
