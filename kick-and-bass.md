---
id: kick-and-bass
site: prod
cat: A6
title: 底鼓与贝斯
title_en: Kick and Bass
summary: 一个管瞬态一个管持续，低频要让位而不是互相加音量。
summary_en: One owns the transient, the other sustain, so low end needs room rather than more level.
level: standard
tags: [混音, 低频, 底鼓, 贝斯]
tags_en: [mixing, low-end, kick, bass]
alias: [底鼓, 贝斯, 低频冲突, kick, bass]
links:
  - "[[glossary:eq]]"
  - "[[glossary:sidechain]]"
  - "[[glossary:compressor]]"
  - "[[instrument:drum-kit]]"
instances:
  - oga-000002 | 游戏配乐里鼓与合成贝斯同时出现，低频掩蔽最直接
  - groove-001103 | 四拍迪斯科鼓，底鼓落点稳定，适合先定基频
  - pdmx-000450 | 合唱低音声部下探很低，可与底鼓对照让位
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, low-end chapter.
  - Huber and Runstein, Modern Recording Techniques, rhythm section mixing.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
底鼓与贝斯是低频里最容易互相吃掉的一对。这一篇把处理顺序写成可核查的动作：先分清瞬态与持续各归谁，再找基频是否重叠，最后用整段回放和小音箱验证冲击力有没有回来。

## 读者前提与学习目标

你需要一段底鼓与贝斯同时出现的工程，并且能在至少两种系统上回放，其中一种最好是手机或笔记本的小喇叭。不需要先学会读出基频的精确数值，但要能在整段里分辨底鼓的点击有没有穿出来、贝斯的音高有没有跟着消失。读完应当会做三件事：说明底鼓负责瞬态、贝斯负责持续的分工；用一次窄衰减或侧链让贝斯短时后退，并说出触发与恢复的时机；在小音量下确认两者都还在。低频的表读数只能参考，判断始终要回到听感。

## 问题

底鼓与贝斯抢同一段低频，谁都不想退。结果是低频很响，却没有冲击力，音高也含糊，鼓与贝斯都失去轮廓。这种情形常被误读为低频不够多，于是继续推高两者，反而把掩蔽推得更重。问题不在于两者共享一段频谱，而在于它们在同一时刻争夺同一个位置：底鼓每一次落点都盖住贝斯，贝斯就只剩下含混的震动，听不出音高；贝斯持续占着那块能量，底鼓的点击也就失去了边缘。把响度当成冲击力的替代品，是这一节最需要先放下的假设。

## 目标与判断

底鼓负责瞬态与点击，贝斯负责持续与音高。先决定谁承担最低那一层，再谈处理。判断时先找两者的基频是否重叠；重叠不可怕，持续掩蔽才可怕。若贝斯在底鼓每次出现时都听不见，它需要让位，而不是加音量。判断动作可以很简单：把底鼓静音，贝斯的音高是否立刻清楚；再把贝斯静音，底鼓的点击是否变得孤立而单薄。两边都清楚却合不起来，说明问题在两者同时发生的那段时间，处理就应该落在这段时间上，而不是整条轨道的音量。

## 做法

先定底鼓的基频，再让贝斯在该频点做两到三分贝的窄衰减；或用侧链压缩让贝斯短时后退。底鼓尾巴过长时，先缩短包络，不要靠均衡硬切。贝斯的高频谐波要保留，帮助小音箱听见旋律。每次改完都回到整段，确认冲击力而不是只看低频表。这里的顺序是包络早于均衡、均衡早于侧链：如果底鼓本身就拖着长尾，任何在贝斯上的处理都只是在收尾，而没有解决源头。窄衰减意味着影响范围小，两到三分贝意味着可归因；一旦需要更大的量，通常说明应该回到编曲或包络上重做。

```image
{"src":"assets/images/prod-kick-and-bass.svg","alt":"底鼓与贝斯的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Kick and Bass: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把低频处理写成固定流程。第一步，单独听底鼓，找出它最有力的落点和尾巴结束的位置；若尾巴太长，先缩短包络。第二步，单独听贝斯，找出它承担音高的那一段，并确认高频谐波是否还在。第三步，把两者合起来，标出贝斯消失的那几次底鼓落点。第四步，在贝斯上对着底鼓基频做两到三分贝的窄衰减，再听点击是否穿出来；不足以解决时，改用侧链压缩，让贝斯在每次击打时短时后退。第五步，检查侧链的恢复：贝斯必须在下一音之前回来，否则调整释放而不是阈值。第六步，在小音量与手机外放上再听一遍，确认旋律与冲击都还在。每步只改一处，改完回到整段。

## 具体案例

用工程里的真实素材可以把低频分工各核一次。游戏配乐里鼓与合成贝斯同时出现，低频掩蔽最直接：先静音合成贝斯，确认底鼓的点击，再观察贝斯是在哪些落点上被吃掉。四拍迪斯科鼓的底鼓落点稳定，适合先定基频：在这段落点上找出最有力的频点，再让贝斯避开它，比在密集节奏里试参数更容易归因。合唱低音声部下探很低，可与底鼓对照让位：把低音声部与底鼓交替播放，听两者在最低那一层是否互相顶住，再决定是让低音退一点，还是让底鼓的尾巴短一点。这些素材提供的是可回放的场景，不是可以直接套用的频点数值。

## 听什么

听底鼓的点击是否每次都穿出来；听贝斯的音高是否稳定；在小音量与手机上听两者是否还在。听起来简单，但要在整段里逐次核对：第一次落点是否清楚，第二次是否开始含混，副歌里层数增加后是否又糊回去。下面这段贝斯短句可以先单独听音高与尾巴，再与底鼓交替，比较它在两种情形下的轮廓差异。

```audiolab
{"type":"instrument","gm":"Electric Bass (finger)","synth":"plucked","phrase":["E1","E1","G1","A1"],"label":"贝斯短句","label_en":"Bass figure","hint":"先听音高与尾巴，再与底鼓交替","hint_en":"Hear the pitch and tail, then alternate with the kick"}
```

## 失败案例与排查

下面几种情形在低频处理里反复出现。左列是听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 低频很响但打不起来 | 掩蔽加重，瞬态被盖住 | 降低总量，先缩短底鼓尾巴 |
| 贝斯在小音箱上完全消失 | 高频谐波被切掉 | 保留谐波，而不是继续推低音 |
| 侧链后贝斯直到下一音才回来 | 释放过长 | 缩短释放，听两次击打之间的恢复 |
| 贝斯一让位整首就变轻 | 让位量过大或作用在全频 | 减小量，或改成只对冲突频段的动态处理 |
| 均衡衰减越多越不自然 | 衰减频点偏了或量过大 | 回到基频定位，把量退回两到三分贝 |
| 手机上冲击力还在，监听上却很薄 | 只在一套系统上判断 | 匹配响度后在两种系统上各听一次 |

## 常见误解

以为低频越多越有力量；以为侧链一定比均衡好；以为底鼓和贝斯必须完全分开。实际它们可以在同一段频谱里共存，只要不在同一时刻抢同一块。还有一种误会是把低频表当成冲击力：表读数只说明能量，不说明点击是否穿出来。侧链也不是编曲的替代品，如果贝斯的写法本身每拍都顶在底鼓上，先改写法比先设阈值更有效。把这些误会放下，低频处理才会从推推子回到分工判断。

## 练习与验收标准

验收看可复述的动作。第一，能说清底鼓与贝斯各自负责什么，并指出两者基频是否重叠。第二，能用一次静音让另一条声部重新清楚，并据此判断谁该让位。第三，能在贝斯上做两到三分贝的窄衰减，而不是去推高主角。第四，能设置一次侧链，并说明触发点与恢复时机；若恢复过晚，能说出该调释放而不是阈值。第五，能解释为什么底鼓尾巴过长要先改包络而不是靠均衡硬切。第六，能在小音量与手机上确认两者都还在。六项里独立做到五项，就可以把这套流程用到自己的工程；做不到的回到对应那一节。

## 相关条目

进一步对照：[[glossary:eq]]、[[glossary:sidechain]]、[[glossary:compressor]]、[[instrument:drum-kit]]。
:::

::: en
Kick and bass are the pair most likely to swallow each other in the low end. This page turns the treatment into checkable actions: decide which one owns the transient and which the sustain, find out whether their fundamentals overlap, then confirm in full playback and on small speakers that the impact has come back.

```image
{"src":"assets/images/prod-kick-and-bass-en.svg","alt":"底鼓与贝斯的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Kick and Bass: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a session where kick and bass sound together, and a way to play it on at least two systems, one of them a phone or laptop speaker. You do not need to read a fundamental off an analyser, but you should be able to hear in a full section whether the kick's click cuts through and whether the bass pitch disappears with it. By the end you should be able to explain the split — kick for transient, bass for sustain; make the bass step back briefly with a narrow cut or a sidechain and say when it should trigger and recover; and confirm on small speakers that both survive. The meter is a reference; the judgement stays with your ears.

## The problem

Kick and bass fight over the same low band, and neither wants to move. The result is loud low end with no impact and an unclear pitch; both lose their outline. This is often misread as a shortage of low end, so both get pushed harder and the masking gets worse. The issue is not that they share a stretch of spectrum, but that they compete for the same slot at the same moment: every kick hit covers the bass, leaving only a vague rumble with no pitch, while the bass sitting on that energy erases the kick's edge. Treating loudness as a substitute for impact is the assumption to drop first.

## Goal and judgement

The kick owns the transient and click; the bass owns sustain and pitch. Decide who carries the lowest layer before treating anything. Check whether their fundamentals overlap. Overlap is not the problem; constant masking is. If the bass disappears every time the kick hits, it needs room, not more level. The test is simple: mute the kick and see whether the bass pitch returns at once; then mute the bass and hear whether the kick becomes isolated and thin. If both are clear alone but muddy together, the fault lives in the time they share, so treatment belongs in that window rather than on the whole track's volume.

## Method

Find the kick fundamental, then cut the bass 2 to 3 dB at that point with a narrow bell. Alternatively, sidechain the bass so it steps back briefly. If the kick tail is too long, shorten its envelope instead of cutting with EQ. Keep some bass harmonics so small speakers can hear the line. Return to the full section after each change and judge impact, not just the low-frequency meter. The order matters: envelope before EQ, EQ before sidechain. If the kick itself drags a long tail, work on the bass only cleans up after the fact. A narrow bell affects little, and two or three decibels can be attributed to one move; if you need much more than that, go back to the arrangement or the envelope.

## Executable steps

Make low-end work a fixed routine. First, audition the kick alone and find its strongest hit and where the tail ends; shorten the envelope if it drags. Second, audition the bass alone, find the stretch carrying the pitch, and check that the upper harmonics are still there. Third, play them together and mark the kick hits where the bass vanishes. Fourth, cut the bass 2 to 3 dB at the kick fundamental and hear whether the click comes through; if that is not enough, sidechain the bass so it ducks at each hit. Fifth, check recovery: the bass must return before the next note, so adjust release rather than threshold. Sixth, listen again at low volume and on a phone speaker to confirm that both the line and the impact survive. Change one thing per step and return to the full section each time.

## Concrete cases

Real material in the library lets you check the low-end split. A game score with drums and synth bass together shows masking most directly: mute the synth bass to confirm the kick's click, then notice at which hits the bass gets eaten. A four-on-the-floor disco kick has a stable landing point, which makes it easier to locate the fundamental and move the bass away from it than in a dense rhythm. A choir bass part reaching very low can be compared with a kick: alternate the two and listen for whether they push against each other in the lowest layer, then decide whether the bass should give a little or the kick's tail should be shorter. These references provide playable scenarios, not frequency values to copy.

## What to listen for

Whether the kick click comes through every time; whether the bass pitch stays stable; whether both survive on a phone speaker at low volume. That sounds simple, but it has to be checked hit by hit across a section: is the first hit clear, does the second get muddy, does the chorus cloud over again as layers come in? The bass figure below can be heard alone first for its pitch and tail, then alternated with a kick to compare its outline in the two situations.

```audiolab
{"type": "instrument", "gm": "Electric Bass (finger)", "synth": "plucked", "phrase": ["E1", "E1", "G1", "A1"], "label": "Bass figure", "label_en": "Bass figure", "hint": "先听音高与尾巴，再与底鼓交替", "hint_en": "Hear the pitch and tail, then alternate with the kick"}
```

## Failure cases and troubleshooting

These situations recur in low-end work. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Loud low end with no punch | Masking worse, transient covered | Pull back the level, then shorten the kick tail |
| Bass vanishes on small speakers | Upper harmonics removed | Keep the harmonics instead of pushing more low end |
| After ducking, bass returns only at the next note | Release too long | Shorten release and hear the gap between hits |
| The whole track lightens when the bass gives way | Ducking too deep or applied full range | Reduce the amount or limit treatment to the contested band |
| Cuts sound increasingly unnatural | Wrong centre frequency or too much reduction | Re-locate the fundamental and return to two or three dB |
| Impact fine on phone, thin on monitors | Judgement from one system | Match loudness and listen on both systems |

## Common misconceptions

That more low end means more power; that sidechain always beats EQ; that kick and bass must occupy completely separate bands. They can share a stretch of spectrum as long as they do not compete at the same moment. Another trap is treating the low-frequency meter as impact: the meter shows energy, not whether the click cuts through. Sidechain is not a substitute for arrangement either — if the bass line sits on every kick by design, changing the line is more effective than setting a threshold. Set those aside and low-end work moves from pushing faders back to a decision about roles.

## Practice and acceptance criteria

Judge by actions you can repeat. One: state what the kick and bass each carry, and whether their fundamentals overlap. Two: use one mute to bring the other part back and decide who should give way. Three: make a two-to-three dB narrow cut on the bass instead of pushing the lead. Four: set one sidechain and name its trigger and recovery point; if recovery is late, say why you adjust release rather than threshold. Five: explain why a long kick tail calls for an envelope change rather than a hard EQ cut. Six: confirm on low volume and on a phone that both parts survive. Manage five of the six independently and the routine is ready for your own sessions; revisit the relevant section for the rest.

## Related entries

See also: [[glossary:eq]], [[glossary:sidechain]], [[glossary:compressor]], [[instrument:drum-kit]].
:::
