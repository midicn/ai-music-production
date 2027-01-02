---
id: sidechain-compression
site: prod
cat: A6
title: 侧链压缩
title_en: Sidechain Compression
summary: 让一条声部在另一条出现时自动后退，关键在于时机与幅度。
summary_en: One part steps back when another appears, and timing plus amount matter more than the ratio.
level: standard
tags: [混音, 侧链, 压缩, 律动]
tags_en: [mixing, sidechain, compression, groove]
alias: [侧链, 侧链压缩, 泵感, sidechain, pumping]
links:
  - "[[glossary:sidechain]]"
  - "[[glossary:compressor]]"
  - "[[glossary:bus]]"
  - "[[instrument:drum-kit]]"
instances:
  - groove-001103 | 规律底鼓可用作外部触发；需另设被压轨道并接好侧链路由 | Regular kicks can trigger a sidechain; supply a separate processed track and verify routing
  - oga-000002 | 可将鼓与贝斯分轨渲染，在 DAW 中接外部侧链，比较有无让位 | Render drums and bass separately, route an external sidechain in a DAW and compare ducking on and off
  - groove-000006 | 密集鼓点可测试侧链释放是否及时恢复，需查看增益衰减并听合奏 | Dense hits test recovery between triggers; watch gain reduction and listen in the mix
sources:
  - Giannoulis, Massberg and Reiss, Digital Dynamic Range Compressor Design, JAES 2012.
  - Bobby Owsinski, The Mixing Engineer's Handbook, sidechain section.
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
侧链压缩的价值不在泵感，而在于让一条声部在另一条出现时按可控的时机后退。这一篇把检测路径、触发与恢复写成可核查的步骤，并用真实素材说明什么时候该改用动态均衡或自动化。

## 问题

侧链是处理器用来判断何时动作的检测路径。检测信号可来自被处理声音本身，也可来自另一条轨道；它不一定直接混入可听输出。外部底鼓触发贝斯衰减，是其中一种用途。把侧链只当成舞曲效果，会漏掉它更常见的用途：在关键信息出现时让背景短时后退，例如人声触发伴奏让位。理解检测路径是关键——压缩器听的是侧链输入，压的是音频输入，两者可以来自不同的声部。若路由没接好，调任何阈值都不会产生预期动作，问题出在结构而不是参数。

## 目标与判断

先确定谁触发、谁让位及让位的时间段。底鼓可触发贝斯衰减，人声也可触发伴奏让位。所需持续时间依音符长度与编曲而变；观察增益衰减曲线，听释放是否衔接下一音。过快动作可能引入调制失真，长释放也可能是有意的包络设计。让位的量应服务于可懂度：贝斯在点击之后回来得太晚，律动会断；回来得太早，掩蔽又没解决。判断时不要只看读数，读数告诉你压缩器动了没有，耳朵才告诉你动得对不对。若冲突只发生在一个频带，让整条声部下降往往是过大的动作。

## 做法

先把贝斯送入压缩器的音频输入，把底鼓送入其侧链输入，并确认路由和检测监听。调阈值让目标击打触发，再设置最大需要的让位量。听贝斯是否在下一音前恢复，按节奏调整释放；如果只有某一频带冲突，可比较动态EQ或自动化，不必让整条贝斯都下降。比例决定动作的上限，阈值决定何时开始，释放决定何时结束；先定后两者，再回头看比例。检测监听能让你听到触发信号本身，确认它确实来自预期的轨道。每一步都以整段为准，因为侧链的价值要在合奏里才听得出来。

```image
{"src":"assets/images/prod-sidechain-compression.svg","alt":"侧链压缩的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sidechain Compression: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

把侧链设置写成固定流程。第一步，把被压声部接到压缩器的音频输入，把触发声部接到侧链输入，并用检测监听确认信号来源。第二步，将阈值设到只有目标击打才触发的位置，观察增益衰减是否每次落点都动。第三步，设定需要的最小让位量，宁可先小一点，再按需要增加。第四步，听被压声部是否在下一音之前恢复；恢复太晚就缩短释放，太早导致掩蔽就适当延长。第五步，在整段里比较侧链开关两种状态，匹配总体响度后再判断，避免把更响当成更好。第六步，如果只有某个频带冲突，改用动态均衡或自动化，只处理那一块。每步只改一个设置，改完回到整段。

## 听什么

保持同一段鼓与贝斯，比较侧链关闭与开启，记录触发位置和恢复时间，再匹配总体响度判断让位是否有效。若没有实际外部触发路由，单独播放一个音色并不能展示侧链动作。下面这段贝斯短句可以作为被压素材：在宿主里录下它，另用底鼓送入压缩器外部侧链；观察每次触发的衰减与两次触发间的恢复。听的时候先抓触发是否准确，再抓恢复是否自然，最后才评价整体的起伏是否服务于律动。

```audiolab
{"type":"instrument","gm":"Synth Bass 1","synth":"plucked","phrase":["E1","E1","G1","E1"],"label":"侧链练习的贝斯短句","label_en":"Bass material for sidechain practice","hint":"在 DAW 录下贝斯，另用底鼓送入压缩器外部侧链；观察每次触发的衰减与两次触发间的恢复。","hint_en":"Record the bass in a DAW and feed a separate kick into the compressor’s external sidechain. Observe reduction per trigger and recovery between triggers."}
```

## 常见故障定位

下面几种情形在侧链里反复出现。左列是听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 压缩器完全不动 | 侧链输入没有路由到触发信号 | 用检测监听确认来源，再重接路由 |
| 每次击打都触发，但贝斯直到下一音才回来 | 释放过长 | 缩短释放，听两次触发之间的恢复 |
| 贝斯边缘出现抖动或调制感 | 启动或释放过快 | 放慢动作，检查是否引入调制失真 |
| 让位后整首变轻，掩蔽却没解决 | 让位量过大或作用在全频 | 减小量，或改为只处理冲突频带的动态均衡 |
| 开与关听不出区别 | 比较时响度不一致 | 匹配总体响度后再判断 |
| 人声触发时伴奏一起起伏 | 触发信号送到了总线上 | 检查侧链来源，改为只触发需要让位的声部 |

## 常见误解

以为侧链只属于舞曲；以为释放越短越紧；以为侧链能替代编曲上的让位。实际上人声触发伴奏让位同样常见，释放长短要看音符长度与律动，短释放也可能导致调制失真。侧链处理的是信号出现时的音量关系，编曲上让两个声部错开时间，往往更根本。还有一种误会是把增益衰减读数当成效果保证：读数只说明压缩器动作了，触发点是否正确、恢复是否自然，仍要靠耳朵在整段里确认。把这几条误会放下，侧链才会从预设参数回到时机判断。

## 相关条目

进一步对照：[[glossary:sidechain]]、[[glossary:compressor]]、[[glossary:bus]]、[[instrument:drum-kit]]。
:::

::: en
The value of sidechain compression is not the pump; it is making one part step back at a controllable moment when another appears. This page turns the detector path, the trigger and the recovery into checkable steps, and uses real material to show when dynamic EQ or automation fits better.

```image
{"src":"assets/images/prod-sidechain-compression-en.svg","alt":"侧链压缩的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sidechain Compression: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

A sidechain is the detector path that decides when a processor acts. It can use the processed signal or another track and need not be audible in the output. Ducking bass from an external kick is one application. Treating it as a dance-only effect misses a more common use: letting the backing step back when key information arrives, as a vocal ducks accompaniment. The detector path is the crux — the compressor listens to the sidechain input and acts on the audio input, and the two can come from different parts. If the routing is wrong, no threshold will produce the intended movement; the fault is structural, not a setting.

## Goal and judgement

Choose the trigger, the reduced part and the intended ducking interval. A kick may duck bass, or a vocal may duck accompaniment. Duration depends on notes and arrangement; observe gain reduction and listen through recovery into the next note. Very fast action can introduce modulation distortion, while long release can be an intentional envelope choice. The amount should serve intelligibility: bass returning too late after the click breaks the groove, returning too early leaves the masking in place. Do not judge from readings alone — they tell you whether the compressor moved; your ears tell you whether it moved correctly. If only one band conflicts, ducking the whole part is usually too broad an action.

## Method

Feed bass to the audio input and kick to the sidechain, verifying routing and detector audition. Set threshold for intended hits, then choose the required ducking. Adjust release so bass recovers at the needed point. If only one band conflicts, compare dynamic EQ or automation rather than ducking the whole bass. Ratio sets the ceiling of the movement, threshold decides when it starts and release decides when it ends; set the latter two first, then revisit ratio. Detector audition lets you hear the trigger itself and confirm it comes from the expected track. Judge everything in the full section, because the point of the sidechain only shows up in combination.

## Walkthrough

Make sidechain setup a fixed routine. First, route the part to be processed to the audio input and the trigger to the sidechain input, then confirm the source with detector audition. Second, set the threshold so only the intended hits trigger, and check that gain reduction moves on every hit. Third, choose the smallest ducking that works; start low and increase only if needed. Fourth, hear whether the processed part returns before the next note — shorten release if it is late, lengthen it slightly if early return leaves masking. Fifth, compare sidechain off and on across the full section and match overall loudness before judging, so louder is not mistaken for better. Sixth, if only one band conflicts, switch to dynamic EQ or automation and treat that band alone. Change one setting per step and return to the full section each time.

## What to listen for

Keep the same kick-and-bass passage, compare sidechain off and on, and note triggering and recovery before matching overall loudness. A single preset sound without the external-trigger route does not demonstrate sidechain behaviour. The bass figure below can serve as material to be processed: record it in a DAW and feed a separate kick into the compressor’s external sidechain. Observe reduction per trigger and recovery between triggers. Listen first for trigger accuracy, then for natural recovery, and only then judge whether the overall movement serves the groove.

```audiolab
{"type":"instrument","gm":"Synth Bass 1","synth":"plucked","phrase":["E1","E1","G1","E1"],"label":"Bass material for sidechain practice","label_en":"Bass material for sidechain practice","hint":"Record the bass in a DAW and feed a separate kick into the compressor’s external sidechain. Observe reduction per trigger and recovery between triggers.","hint_en":"Record the bass in a DAW and feed a separate kick into the compressor’s external sidechain. Observe reduction per trigger and recovery between triggers."}
```

## Troubleshooting

These situations recur in sidechain work. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| The compressor never moves | Sidechain input not routed to the trigger | Confirm the source with detector audition, then re-route |
| Every hit triggers but bass returns only at the next note | Release too long | Shorten release and hear the gap between triggers |
| Edges of the bass flutter or sound modulated | Attack or release too fast | Slow the movement and check for modulation distortion |
| The track lightens but masking remains | Ducking too deep or full range | Reduce the amount or treat only the contested band with dynamic EQ |
| Off and on sound the same | Loudness not matched during comparison | Match overall loudness before judging |
| The whole backing dips when the vocal triggers | Trigger sent to the master bus | Check the sidechain source and target only the part that should yield |

## Common misconceptions

That sidechain belongs only to dance music; that a shorter release is tighter; that sidechain replaces arrangement. A vocal ducking the backing is just as common, release length depends on note length and groove, and very short release can cause modulation distortion. A sidechain manages level relationships when a signal appears; writing the parts so they avoid each other in time is often more fundamental. Another trap is treating gain-reduction readings as a guarantee: they show the compressor moved, but whether the trigger lands correctly and recovery sounds natural still has to be heard in the full section. Drop those assumptions and sidechain work moves from preset values back to timing decisions.

## Related entries

See also: [[glossary:sidechain]], [[glossary:compressor]], [[glossary:bus]], [[instrument:drum-kit]].
:::
