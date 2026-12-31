---
id: dynamic-eq
site: prod
cat: A7
title: 动态 EQ
title_en: Dynamic EQ
summary: 只在超过阈值时动某个频段，比静态 EQ 更少误伤。
summary_en: A band that moves only above a threshold, doing less collateral damage than a static EQ.
level: core
tags: [效果器, 均衡, 动态, 共鸣]
tags_en: [effects, equalization, dynamics, resonance]
alias: [动态 EQ, 动态均衡, 动态均衡器, dynamic eq, dynamic equalizer]
links:
  - "[[glossary:eq]]"
  - "[[glossary:compressor]]"
  - "[[instrument:voice]]"
instances:
  - mutopia-000546 | 女声与钢琴同段，强句时 3 kHz 附近的突起只在那一刻需要压
  - groove-000002 | 灵魂乐鼓循环的底鼓有固定共鸣，弱击时不该被一起切掉
  - giantmidi-000000 | 夜曲低音区的轰鸣只在大声和弦出现，动态 EQ 可只处理强奏
sources:
  - Udo Zölzer, DAFX.
  - Bristow-Johnson, Cookbook Formulae for Audio EQ Biquad Filter Coefficients.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能用静态 EQ 找到需要处理的频率，也知道压缩器的阈值、比率、启动与释放分别做什么；能在同一段音频上旁通插件并匹配电平。不需要先记住滤波器公式，但要能区分一个窄带突起和整体电平偏高。读完你应该能回答四件事：动态 EQ 为什么比静态切更不容易误伤弱奏；带通检测器与增益级怎样配合；为什么它适合处理共鸣而不是整体动态；什么时候侧链触发比自检测更合适。更重要的是，你要能在女声强句或钢琴强奏上做出"只有那一刻被压"的可核查对照，而不是看过几个预设就算会用。文中的 Q、range 与时间值是起点，最终按素材调整。

## 起点：一个问题

静态 EQ 一旦切下去，安静段和响亮段都被切。动态 EQ 只在电平超过阈值时改变某个频段，像一位只在需要时伸手的助手。

这个区别在弱奏尾巴上最明显：静态切掉 3 dB，弱奏时也跟着少 3 dB，原本的气息与房间感一起消失；动态 EQ 把阈值放在正常演唱之上，弱奏时完全不动，只有强句冲过阈值才伸手。判断该用哪一个，先问问题是不是一直存在：如果某个轰鸣从头到尾都在，静态 EQ 更直接；如果它只在强奏或特定音高出现，动态处理才有用。把两者当成同一件事的不同名字，会导致弱奏段被反复削薄。

## 背后的机制

动态 EQ 把带通检测器与增益级结合，检测到设定频段超过阈值后，按比率压低或提升该频段。它可以只对某一个钟形滤波生效，也可以由侧链信号触发。与多段压缩相比，它的频段更窄、形状更接近 EQ，适合处理共鸣而不是控制整体动态。阈值、启动、释放决定它多快介入、多久退出。

把它想成"只对一小块频谱工作的压缩器"，许多设置就顺了。检测器只听你选中的那个频段，因此整体电平高但目标频段安静时，它不会动作；增益级也只改那一段，其他频率不动。band 的形状由频率与 Q 决定，range 决定最多动多少。多段压缩的频带宽、目标是整体动态平衡；动态 EQ 的频带窄、目标是某个会时有时无的共振。侧链触发则是另一种用法：让另一条轨道的信号决定这段什么时候动，比如让底鼓触发贝斯上的窄带衰减。阈值决定何时介入，启动决定能不能抓住瞬态，释放决定它多久退回，三者要按句子或击打的节奏来调。

## 旋钮与耳朵

频率选在问题最集中的位置，Q 取 1–3，range 先设 −3 dB。启动 1–10 ms 抓住瞬态，释放 50–200 ms 跟随句子。用来压箱声时，阈值要高于正常演唱，只在强音时动作；用来提存在感时，方向反过来。

数值只是起点。先用静态 EQ 扫到问题频率，记下它最集中的位置，再把动态段放在那里；Q 从 1–3 起步，太窄会只咬住一个音高，太宽会动到相邻频段。range 从 −3 dB 起步，这是可听但不过分的幅度；启动从毫秒级起步，若瞬态从指缝里漏过去就缩短，若咬掉音头就延长。释放要跟着句子走：太短会让增益一上一下产生喘动，太长会在该退出时还压着。压箱声时阈值放在正常演唱之上，让弱句完全不触发；提存在感时把方向反过来，让只在声音变弱时才补那一点。每次只改一个参数，并在旁通与处理之间做电平匹配。

## 耳朵要抓的点

在钢琴独奏上找到低音区的轰鸣，让动态 EQ 只在强奏时衰减 3 dB，弱奏应保持原样。换到人声，把 3 kHz 的阈值调到只在喊句时触发，听齿音与喊声是否分开。

对照时要专门听两处：强奏发生的瞬间，目标频段有没有被压下去；强奏过去之后，弱奏是否和旁通版完全一致。若弱奏也变了，说明阈值太低或 range 太大；若强句听不出变化，说明阈值太高或启动太慢。人声那一步要把 3 kHz 的触发点与喊句对齐，再单独听齿音：如果齿音和喊声一起被压，问题更可能出自检测器听到的是整句电平而非窄带，这时该先确认检测模式，而不是继续调 Q。下面这段钢琴提供的是强奏与弱奏的音符参照，它不会自动执行动态处理；要核查"只有强奏被压"，得用自己的音频渲染两版比较。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","C4","E4","G3","C3"],"label":"钢琴低音区的强奏","label_en":"Strong low piano notes","hint":"先听干声，再想象只有大声和弦才触发那 3 dB 衰减","hint_en":"Hear it dry, then picture 3 dB of cut triggered only by the loud chord"}
```

## 容易弄错的

以为动态 EQ 就是压缩器；以为它可以替代所有手动自动化；以为它只能衰减、不能提升。

第一条错在忽略频带：压缩器作用于全频，动态 EQ 只作用于选中的一段，检测器与增益级都带频率选择性。第二条错在把自动检测当成对所有段落都正确的判断：遇到编曲变化、音色突变或特殊强调，手动自动化仍然更准确，动态 EQ 只是减少重复劳动。第三条错在只见过衰减用法：把 range 设为正值、方向反过来，它可以在声音变弱时补上存在感。还有一个常见问题：用静态 EQ 扫频时没有匹配电平，结果把更响的音高当成问题频率；找频率时也要遵守同音量比较。

```image
{"src":"assets/images/prod-dynamic-eq.svg","alt":"动态 EQ 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Dynamic EQ: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，在旁通状态下用静态 EQ 扫出问题的中心频率与大致带宽，记下它出现在哪些段落。第二步，把动态段放在该频率，Q 从 1–3 的起点区间试，range 从约 −3 dB 的起点开始。第三步，把阈值从高往低调到只有目标段落触发，确认弱奏完全不动。第四步，调启动与释放：启动以抓住瞬态又不咬音头为准，释放以跟随句子而不喘动为准。第五步，判断检测源：若目标频段跟随自身电平，用自检测；若想让另一件乐器决定动作时机，改接侧链并试听触发点。第六步，分别录下旁通与处理两版，匹配电平后循环问题段落，确认只有强处被改变。第七步，检查相邻频段有没有被误伤，并在整段里听一次，确认退出时机自然。

## 具体案例

库里的三条都是音乐参照，不含动态 EQ 的处理对照，所以要拿它们当问题位置的线索，在自己的系统里另做处理。

第一个场景对应女声与钢琴那条：强句时 3 kHz 附近的突起只在那一刻需要压。做法是先用静态 EQ 扫到那个频率，记下它只在强句出现；然后把动态段放在那里，阈值调到平时不触发，只让强句动约 3 dB，并确认弱句与旁通一致。

第二个场景对应灵魂乐鼓循环那条：底鼓有固定共鸣，弱击时不该被一起切掉。做法是把动态段的阈值放在弱击之上，用启动与释放对齐击打间隔；若弱击仍被压，降低 range 或把阈值再抬高一点，而不是改用静态切。

第三个场景对应夜曲那条：低音区轰鸣只在大声和弦出现。做法是在强奏和弦上找到轰鸣频率，设一段窄带动态衰减，逐次确认弱奏琶音完全不变；若弱奏也变薄，先检查阈值，再检查检测频带是否过宽。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 弱奏也被削薄 | 阈值与 range | 阈值太低或衰减过深 | 抬高阈值或减小 range，重做旁通 |
| 强句听不出变化 | 阈值与启动 | 阈值太高或启动太慢 | 下调阈值或缩短启动，只动一个参数 |
| 增益一上一下喘动 | 释放时间 | 释放太短 | 延长释放，跟随句子节奏 |
| 音头被咬掉 | 启动时间 | 启动太快 | 延长启动到不伤瞬态为止 |
| 只咬住一个音高 | Q 值 | 频带过窄 | 降低 Q 到 1–3 的起点区间再试 |
| 相邻频段被误伤 | 频带宽度与检测模式 | 频带过宽或检测听全频 | 收窄频带并确认按频段检测 |
| 齿音和喊声一起被压 | 检测源 | 侧链或全频检测触发 | 改回目标频段自检测，重设触发点 |
| 弱处变厚的补尝过头 | 方向与 range | 提升方向设反或过量 | 反向并减小 range，匹配电平比较 |

排查顺序建议固定为：频率、Q、range、阈值、启动、释放、检测源、旁通对照。先用静态 EQ 找到正确频率，再让动态段只处理强处。

## 练习与验收标准

练习一：在一段女声上找到只在强句出现的突起，设一段动态衰减。验收标准是你能否指出弱句与旁通一致，并说明判断来自电平匹配后的对照。

练习二：把启动与释放各调两版，比较瞬态与喘动。验收标准是你能否说出音头被咬掉时该往哪个方向调启动，喘动时该往哪个方向调释放。

练习三：用一件乐器的信号侧链触发另一件上的窄带衰减。验收标准是你能否说明为什么要用侧链，以及触发点与自检测有什么不同。

练习四：把同一段设为提升方向，让弱处补回存在感。验收标准是你能否说明动态 EQ 不只衰减，并给出与静态提升的差别。

完成这些后，你应该能把动态 EQ 用在会时有时无的共鸣上，而不是用它替代所有静态处理。做不到时，回到静态扫频重新确认问题频率。

## 相关条目

进一步对照：[[glossary:eq]]、[[glossary:compressor]]、[[instrument:voice]]。
:::

::: en

```image
{"src":"assets/images/prod-dynamic-eq-en.svg","alt":"动态 EQ 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Dynamic EQ: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

This assumes you can locate a problem frequency with a static EQ, know what threshold, ratio, attack and release do on a compressor, and can bypass and level-match a plug-in. You do not need filter formulas first, but you should tell a narrow-band peak from a generally high level. By the end you should answer four questions: why dynamic EQ spares quiet passages better than a static cut; how a band-pass detector and gain stage work together; why it suits resonances rather than overall dynamics; and when a sidechain trigger beats self-detection. More importantly, you should make a checkable comparison on a strong vocal phrase or piano chord where only that moment is cut, rather than considering a few presets enough. The Q, range and time values here are starting points; adjust to the material.

## Starting point: a problem

A static EQ cuts the quiet passages and the loud ones alike. A dynamic EQ changes a band only when its level passes a threshold, reaching in only when needed.

The difference is clearest on a soft tail: a static cut removes 3 dB from the quiet passage too, taking breath and room with it, while a dynamic EQ sits above normal singing and does nothing until a strong phrase crosses the threshold. To choose between them, ask whether the problem is always present: a boom from start to finish favours a static cut, while one that appears only on loud notes or certain pitches favours dynamic processing. Treating the two as names for the same thing is how quiet passages get repeatedly thinned.

## The mechanism

A dynamic EQ combines a band-pass detector with a gain stage. When the chosen band exceeds the threshold, it is cut or boosted by a ratio. It can act on one bell or follow a sidechain. Its band is narrower than multiband compression and closer to an EQ shape, suiting resonance rather than overall dynamics. Threshold, attack and release set how fast it engages and leaves.

Think of it as a compressor working on one slice of spectrum and most settings follow. The detector listens only to the selected band, so a high overall level with a quiet target band causes no action, and the gain stage changes only that band. The band's shape comes from frequency and Q, while range sets the maximum move. Multiband compression has wide bands and targets overall dynamic balance; dynamic EQ has narrow bands and targets a resonance that comes and goes. Sidechain triggering is a different case: another track decides when this band moves, such as a kick triggering a narrow cut on bass. Threshold sets when it engages, attack whether it catches transients, and release how long it takes to retreat; all follow the rhythm of the phrase or hit.

## Knobs and ears

Place the frequency at the problem, set Q between 1 and 3, and start with 3 dB of range. Attack of 1 to 10 ms catches transients; release of 50 to 200 ms follows phrases. To tame boxiness, set the threshold above normal singing so it acts on loud notes only; to add presence, reverse the direction.

Those numbers are starting points. First sweep with a static EQ to find the exact frequency and note which passages contain it, then place the dynamic band there; Q from 1 to 3, where too narrow bites one pitch and too wide touches neighbours. Range starts around 3 dB, audible but not excessive; attack starts in milliseconds, shortened if transients slip through and lengthened if the attack is bitten off. Release follows the phrase: too short creates pumping, too long keeps cutting after the moment has passed. For boxiness, set the threshold above normal singing so soft phrases never trigger; for presence, reverse the direction and add a little only when the sound gets weak. Change one parameter at a time and level-match between bypass and processed.

## What the ear should catch

On piano, find the low boom and let the dynamic EQ cut 3 dB only on strong chords; quiet playing stays untouched. On a voice, set 3 kHz to trigger on shouts and hear sibilance separate from the shout.

Check two places: at the strong hit, whether the target band is actually pulled down; and after it, whether the quiet passage is identical to bypass. If quiet passages changed, the threshold is too low or the range too deep; if the strong phrase did not change, the threshold is too high or the attack too slow. For the voice, align the 3 kHz trigger with the shouted phrase and listen to sibilance separately: if both are cut together, the detector may be reading overall level instead of the narrow band, so check detector mode before touching Q again. The piano figure below is a strong-versus-soft note reference; it does not perform dynamic processing. To check that only the strong chord is cut, render two versions of your own audio.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C3", "G3", "C4", "E4", "G3", "C3"], "label": "Strong low piano notes", "label_en": "Strong low piano notes", "hint": "先听干声，再想象只有大声和弦才触发那 3 dB 衰减", "hint_en": "Hear it dry, then picture 3 dB of cut triggered only by the loud chord"}
```

## Easy to get wrong

That a dynamic EQ is just a compressor; that it replaces all manual automation; that it can only cut and never boost.

The first mistake ignores bands: a compressor acts on everything, while a dynamic EQ acts on one selected range with both detector and gain stage frequency-selective. The second treats automatic detection as correct for every passage; arrangement changes, timbral shifts and deliberate emphasis still favour manual automation, and dynamic EQ only reduces repetitive work. The third comes from seeing only cut examples: set range positive and reverse the direction, and the band adds presence when the sound weakens. Another common error is sweeping for the problem frequency without matching level, so the louder pitch gets mistaken for the problem; use the same discipline when finding frequency.

## Actionable steps

First, with the plug-in bypassed, sweep to find the problem's centre frequency and note which passages contain it. Second, place the dynamic band there, try Q in the starting range of 1 to 3 and range from about 3 dB. Third, bring the threshold down from high until only the target passages trigger, confirming quiet passages do not move. Fourth, set attack and release: attack should catch the transient without biting the attack, release should follow the phrase without pumping. Fifth, decide the detector source: self-detection when the band follows its own level, or a sidechain when another instrument should decide the timing. Sixth, record bypassed and processed versions, loop the problem passage at matched level and confirm only the loud part changed. Seventh, check neighbouring bands for collateral damage and listen through the whole passage for a natural release.

## A concrete case

The three library entries are musical references without dynamic-EQ comparisons, so use them as clues to where the problem lives and process your own renders.

For the female voice and piano entry: the 3 kHz region protrudes only on strong phrases. Sweep to find that frequency and note that it appears only there, then place the dynamic band, set the threshold above normal singing and cut about 3 dB only on strong phrases, confirming soft phrases match bypass.

For the soul drum loop: the kick has a fixed resonance and soft hits should not be cut. Set the threshold above soft hits and align attack and release with the gaps between hits; if soft hits still get cut, reduce range or raise the threshold instead of switching to a static cut.

For the nocturne: low-end boom appears only on loud chords. Find the frequency on those chords, set a narrow dynamic cut and verify that the soft arpeggios stay unchanged; if they thin out, check the threshold first and then whether the detector band is too wide.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Quiet passages thinned too | Threshold and range | Threshold too low or cut too deep | Raise threshold or reduce range and redo bypass |
| Strong phrases unchanged | Threshold and attack | Threshold too high or attack too slow | Lower threshold or shorten attack, one at a time |
| Gain pumps up and down | Release time | Release too short | Lengthen release to follow the phrase |
| Attack bitten off | Attack time | Attack too fast | Lengthen until the transient survives |
| Only one pitch gets bitten | Q value | Band too narrow | Lower Q into the 1 to 3 starting range |
| Neighbouring bands affected | Bandwidth and detector mode | Band too wide or detector reading full range | Narrow the band and confirm band-based detection |
| Sibilance and shout cut together | Detector source | Sidechain or full-range trigger | Return to band self-detection and reset the trigger |
| Weak-part boost overshoots | Direction and range | Boost reversed or too deep | Reverse and reduce range, compare at matched level |

Keep the order fixed: frequency, Q, range, threshold, attack, release, detector source, bypass comparison. Establish the right frequency with a static EQ before letting the dynamic band handle only the loud moments.

## Exercises and acceptance

Exercise one: find a protrusion that appears only on strong phrases in a vocal and set a dynamic cut. You pass when you can show that the soft phrase matches bypass and cite a level-matched comparison.

Exercise two: make two versions each of attack and release and compare transients and pumping. You pass when you can say which direction to move attack when the attack is bitten off, and which direction to move release when it pumps.

Exercise three: use one instrument's signal to trigger a narrow cut on another through a sidechain. You pass when you can explain why a sidechain was needed and how the trigger differs from self-detection.

Exercise four: set the same band to boost so weak passages gain presence. You pass when you can explain that dynamic EQ is not cut-only and give the difference from a static boost.

After these, you should use dynamic EQ on resonances that come and go rather than as a replacement for all static processing. If not, return to the static sweep and confirm the problem frequency.

## Related entries

See also: [[glossary:eq]], [[glossary:compressor]], [[instrument:voice]].
:::
