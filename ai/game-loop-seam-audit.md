---
id: "game-loop-seam-audit"
site: "ai"
cat: "F"
title: "游戏循环接缝审计"
title_en: "Game Loop Seam Audit"
summary: "以单变量协议审计循环接缝，定位尾音、节奏与电平断点。"
summary_en: "Audit loop seams with a one-variable protocol to locate tail, rhythm and level breaks."
level: standard
tags: ["游戏音频", "循环", "接缝", "单变量", "审计"]
tags_en: ["game audio", "loop", "seam", "one variable", "audit"]
alias: ["循环接缝", "接缝审计", "loop seam audit"]
order: 288
links: []
example_mode: "references"
instances: []
example_basis: "本页是流程实测条目，不用曲目试听或浏览器合成音冒充模型能力证据，改用固定循环点、单变量对照、逐遍记录与自绘游戏音频流程图支撑结论。"
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.audiokinetic.com/
  - https://www.fmod.com/docs/2.04/studio/glossary.html
updated: 2027-01-02
reviewed_on: 2026-11-29
next_review: 2027-05-28
freshness: current
source_level: B
content_type: article
---

::: zh
## 接缝审计的对象与原则

审计对象是循环点前后的一小段音频，以及引擎在这个点上的行为。它不是评价整段音乐好不好听，而是回答三个问题：循环点能否被准确识别；接缝处是否有可听断点；断点经过多次重复是否稳定出现。

原则有两条。第一，同输入一次只改一个变量：要判断是不是循环点的问题，就固定素材和播放设置，只改循环点位置；要判断是不是电平问题，就固定其他项，只改增益。第二，结论必须写成可重跑的记录，不能只写“听感有改善”。

接缝问题按来源分四类：素材本身首尾波形不匹配；循环点设在了非零点或半拍上；首尾电平或噪声底不同；引擎播放引入缓冲或采样率转换。四类问题的处理方式不同，混在一起试会越改越乱。

## 上手操作

第一步，准备对照文件。导出原始循环一份作为基线，不改动。再准备若干副本，每个副本只改一个变量：一个只移动循环点，一个只做首尾交叉淡化，一个只对齐首尾电平，一个只改导出采样率。所有副本保存哈希和改动说明。

第二步，在波形视图定位循环点。看首尾样本的振幅是否接近零，节拍网格是否对齐，尾音是否完整衰减。如果尾音在循环点前仍在衰减，直接循环必然产生断点，这属于素材问题而不是设置问题。

第三步，做单次试听。用同一播放系统、同一增益、同一设备依次听基线和各副本，记录是否听到断点以及断点类型。单次听只用于筛选明显问题，不作为最终结论。

第四步，做重复试听。对入选版本连续播放二十遍，每遍记录是否听到断点。二十遍不是 magic 数字，而是一个足够暴露偶发问题的固定次数；次数写进记录，别人才能复现。

第五步，在引擎里复测。把候选人放进引擎，用游戏内触发方式重复同样次数。展示器的结论不能直接替代引擎结论，引擎可能引入缓冲延迟和重采样。

## 单变量对照协议

协议把可变量分成四层：素材层、循环点层、电平层、播放层。每次运行只动一层的一项。

素材层包括首尾波形、尾音长度和是否需要交叉淡化。循环点层包括循环起止时间、是否落在节拍边界、是否等待小节线。电平层包括首尾增益、噪声底和是否做亮度匹配。播放层包括采样率、位深、缓冲大小、是否经过实时效果链。

建议的对照矩阵是：固定循环点、电平和播放设置，只换素材副本各听二十遍；固定素材和电平，只把循环点移动到下一个节拍边界各听二十遍；固定素材和循环点，只把首尾电平对齐各听二十遍；最后固定前三层，只在展示器与引擎之间切换各听二十遍。四轮分别回答素材、循环点、电平和播放层的问题。

任何一轮里同时改了两项，这一轮作废重做。记录里要写明每轮的冻结项，否则事后无法判断变量是否真的唯一。

## 记录字段与通过线

每遍记录这些字段：版本号、被改变量层、改动说明、冻结项、循环点时间、播放环境、增益、遍次序号、断点是否出现、断点类型、可听强度、备注。可听强度用三档记录：明显、轻微、未听到；不要用零到十分的精细分数，那会制造不存在的精度。

断点类型固定为四类：尾音被切、节拍错位、电平跳变、噪声或底噪突变。出现时选一类写入，无法归类写未知，不要凭印象合并。

通过线按轮次写。素材轮通过条件是原始素材在最优循环点下二十遍无明显断点；循环点轮通过条件是选定循环点二十遍无明显断点；电平轮通过条件是首尾电平与噪声底无跳变；播放轮通过条件是引擎内同样二十遍无明显断点。任何一轮出现明显断点，先定位再进入下一轮。轻微断点可以记录后进入下一轮，但必须在最终结论里写明残留。

## 常见故障定位

失败一，一次改多项。表现为改完听起来好了，但说不出是哪一项起作用。排查方法是回看记录里的冻结项；正确做法是把改动拆回单变量轮次重做。

失败二，只听一两遍就下结论。表现为进游戏后偶发断点。排查方法是用固定次数重复并检查记录；正确做法是二十遍固定流程，次数写进报告。

失败三，把展示器结论当引擎结论。表现为独立播放通过而集成后失败。排查方法是比对展示器与引擎的采样率和效果链；正确做法是播放层单独成轮，在引擎里实测。

失败四，用合成示意当实测证据。表现为拿一段浏览器生成的节奏说明某循环点无断点。排查方法是指向真实导出文件与运行记录；正确做法是只用真实文件与日志，合成示意仅用于解释概念。

## 练习：完成一次接缝审计

选一段四到八小节的循环素材，按四层协议准备副本：素材层至少两个、循环点层两个、电平层两个、播放层两个。每轮固定次数二十遍，填完整记录表并写通过或不通过。

练习中至少制造一次尾音被切和一次电平跳变，确认你能通过断点类型把它们区分开。最后在引擎里复测选定版本二十遍，写一段不超过五行的结论，说明每一轮定位了什么、残留了什么、通过线是否达标。

## 验收标准

通过标准是：每轮只有一个变量被改，冻结项齐全；每遍记录包含序号、断点类型与强度；四层级分别给出通过或不通过；二十遍次数在报告中写明；明显断点全部定位并有处理；引擎内复测独立成轮；没有把合成示意或展示器印象当实测证据。达到这些，接缝审计才从凭感觉试听变成可复核流程。相关方法见[游戏状态切换表](../game-state-transition-map/)与[分轨相加核对](../lab-stem-sum-check/)。
:::

::: en
## Object and principle of the audit

The object is the short span of audio around the loop point plus the engine's behaviour at that point. This is not a judgement of whether the music is good; it answers three questions: can the loop point be located accurately, is there an audible break there, and does the break appear consistently across repetitions.

Two principles. First, same input and one variable at a time: to test the loop point, fix material and playback settings and change only the point; to test level, fix everything else and change only gain. Second, conclusions must be records another person can rerun, never just an impression that listening got better.

Seam faults fall into four sources: mismatched first and last waveforms; a loop point placed off zero-crossing or off the beat; differing end levels or noise floors; and engine buffering or sample-rate conversion. Each has a different fix, so mixing them makes the audit progressively less clear.

## Walkthrough

Step one, prepare comparison files. Export the original loop as an untouched baseline. Prepare copies that each change one variable: one moves only the loop point, one applies only a short crossfade at the ends, one aligns only end levels, one changes only export sample rate. Save hashes and a change note for every copy.

Step two, locate the loop point in a waveform view. Check whether end sample amplitudes are near zero, whether the beat grid aligns and whether the tail decays fully. If the tail is still decaying at the loop point, looping will break there; that is a material issue, not a setting issue.

Step three, do a single listening pass. Using the same playback system, gain and device, listen to baseline and each copy in turn and note whether a break occurs and its type. A single pass screens obvious faults only; it is not the final conclusion.

Step four, repeat. Play the selected candidates twenty times, recording on each pass whether a break was heard. Twenty is not a magic number but a fixed count long enough to reveal intermittent faults; write the count into the record so others can reproduce it.

Step five, retest in engine. Place the candidate in engine and repeat the same count using the in-game trigger. Preview conclusions cannot replace engine conclusions because the engine may add buffering delay and resampling.

## One-variable comparison protocol

Split changeable items into four layers: material, loop point, level and playback. Each run changes one item in one layer.

The material layer covers end waveforms, tail length and whether crossfading is needed. The loop-point layer covers start and end times, beat alignment and whether to wait for a bar line. The level layer covers end gains, noise floor and brightness matching. The playback layer covers sample rate, bit depth, buffer size and whether a real-time effect chain is active.

The suggested matrix is: fixed loop point, level and playback, change only the material copy for twenty passes; fixed material and level, move only the loop point to the next beat boundary for twenty passes; fixed material and loop point, align only end levels for twenty passes; finally fix the first three layers and switch only between preview and engine for twenty passes. The four rounds answer questions about material, loop point, level and playback respectively.

If two items change in one round, discard and redo it. The record must list frozen items for each round, or later review cannot verify that the variable was truly unique.

## Record fields and pass line

Record these fields per pass: version, changed layer, change note, frozen items, loop-point time, playback environment, gain, pass number, break present, break type, perceived strength and notes. Use three levels for strength: obvious, slight, not heard. Do not use a fine zero-to-ten scale; it invents precision that does not exist.

Fix four break types: cut tail, beat slip, level jump and noise or floor shift. When one occurs choose one type and write it; if it cannot be classified, write unknown rather than merging by impression.

State the pass line per round. Material round passes when the original material shows no obvious break over twenty passes at the best loop point; loop-point round passes when the chosen point shows none over twenty; level round passes when end levels and noise floor show no jump; playback round passes when the engine shows no obvious break over the same twenty. If a round shows an obvious break, locate it before starting the next. Slight breaks may proceed but must be written into the final conclusion as residual.

## Troubleshooting

Failure one, changing several items at once. Symptom: it sounds better but nobody can say which change worked. Check frozen items in the record; the fix is to split the change back into single-variable rounds.

Failure two, concluding after one or two passes. Symptom: an intermittent break appears in game. Check whether a fixed count was used and recorded; the fix is the twenty-pass procedure with the count written into the report.

Failure three, treating preview conclusions as engine conclusions. Symptom: standalone playback passes but integration fails. Check sample rate and effect chain in preview versus engine; the fix is a separate playback round measured in engine.

Failure four, using a synthesized illustration as measured evidence. Symptom: browser-generated rhythm is offered to prove a loop point is clean. Check that evidence points to real exported files and run records; the fix is to use only real files and logs, with synthesis reserved for explaining concepts.

## Exercise: complete a seam audit

Choose a four-to-eight-bar loop and prepare copies across four layers: at least two material, two loop-point, two level and two playback. Run twenty passes per round and fill the full record with pass or fail for each.

During the exercise deliberately create one cut tail and one level jump and confirm you can distinguish them by break type. Finally retest the chosen version in engine for twenty passes and write a conclusion of no more than five lines stating what each round located, what remains and whether the pass line was met.

## Acceptance criteria

Pass when each round changes a single variable with complete frozen items; every pass record includes number, break type and strength; all four layers have a pass or fail result; the twenty-pass count is written in the report; obvious breaks are located and treated; the engine retest stands as its own round; and no synthetic illustration or preview impression is used as measured evidence. At that point a seam audit moves from subjective listening to a reviewable procedure. See [game state transition map](../game-state-transition-map/) and [stem sum check](../lab-stem-sum-check/).
:::
