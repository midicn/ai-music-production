---
id: serum
site: prod
cat: C
order: 17
title: Serum（波表合成）
title_en: Serum (Wavetable Synth)
summary: 波表可画可导入，调制看得见，适合做贝斯与主奏。
summary_en: Drawable and importable wavetables with visible modulation, built for bass and lead design.
level: core
tags: [插件, 合成器, 波表, 声音设计]
tags_en: [plugin, synthesizer, wavetable, sound design]
alias: [Serum, Xfer Serum, 波表合成器, wavetable synth]
tool_kind: plugin
tool_vendor: Xfer Records
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [编曲, 声音设计, 游戏音频]
tool_verified: 2026-10-30
links:
  - "[[instrument:wavetable-synthesis]]"
  - "[[instrument:software-synth]]"
  - "[[glossary:synthesizer]]"
instances:
  - oga-000011 | 游戏 Boss 战配乐，低频与主奏都要顶住密集编配，是合成音色的现实参照（C1）。
  - oga-000004 | 战斗场景配乐，瞬态硬、层次多，适合看波表音色在满编里是否还站得住（C1）。
  - groove-000005 | 87 BPM 嘻哈鼓组循环，留出的低频空间正好试贝斯的占位（C1）。
  - m21-002846 | 《SynthaReel》，以合成音色演奏的里尔舞曲，旋律与音色互相牵扯（C1）。
sources:
  - Xfer Records 官方产品页的振荡器、波表编辑与调制说明；公开资料是主要依据。
  - 波表合成与减法合成的区别——依据来自合成惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要一个能加载插件的宿主、一对能听清低频的监听，以及一段自己弹的 C2–G2 低音动机；不需要先画波表，但要能分辨基频是否稳定、中频有没有多出一层谐波。读完应当会做四件事：说清波表位置与减法滤波各管什么；在贝斯与主奏之间按"稳低频、动中频"分工；用一个起点预设走完"改波表位置—调滤波—接调制"的验证；在表格里认出咔嗒、音高偏移与 CPU 飙高这几类失败并给出动作。下面写到的参数都是起点，不是标准值；先把这条立住，后面才不会把预设的熟悉感误当成曲子的需要。

## 它能完成什么

- 做一条能撑住整首曲子的合成贝斯，低频稳、中频有咬合。
- 做主奏与铺底，用波表位置与调制做出会变化的音色。
- 把一段采样或自己画的波形导入成波表，做成循环变化的纹理。
- 给游戏与影视做短促的音效与转场，不必另找素材库。
- 在现场或工程里复现同一音色，把预设连同调制一起带走。
- 给同一个动机做两个版本：一版靠子振荡器守低频，一版靠波表位置制造中频变化，比较哪版在满编里站得住。
- 把调制矩阵的连线当作可交付的一部分存进预设，换工程时不必重接。

适用场景的判据写在前面：当一段音乐需要"低频有人守、中频会变化"时，它是直接的选择；当需要的只是现成钢琴或鼓组时，它是多余的一层。选型不是看它能做多少种声音，而是看这些声音里有没有一首曲子真正缺的那一种。

## 它怎么工作

波表是一组按顺序排列的单周期波形，振荡器在表内扫描位置，就得到从一种谐波结构过渡到另一种的过程。Serum 让波表位置、失谐、滤波与包络都成为调制目标，调制矩阵把 LFO、包络与 MIDI 控件连过去，界面上能直接看到连线与运动。波表振荡器之外还有噪声与子振荡器，滤波后进入效果段。波表可以手绘、用公式生成，或从音频里截取单周期导入。子振荡器只跟基频、不跟波表，低频的稳定主要靠它。声音的骨架仍是减法合成：波形先定谐波，滤波器再削。

这里有一处可以直接核查的因果关系：把波表位置推到最亮的一端时，子振荡器守着的低频地基不动，变的是中频以上的谐波量。调制矩阵连线可见，意味着可以逐条断开再听差别，而不是凭整体印象判断。把一层主波表加一层低八度子振荡当作起点，先确认基频稳，再动滤波截止与共振，最后才考虑效果段。效果段随预设走，混音时若想换成外部效果，要在这一层就决定是留是拆，否则到了母带阶段再改会牵动整条链。

```image
{"src":"assets/images/prod-serum.svg","alt":"Serum（波表合成）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Serum (Wavetable Synth): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，建一条只放 C2、G2、C2 的贝斯轨，关掉所有效果，把波表位置放在中间起点，听基频是否稳。第二步，把波表位置从起点慢慢推向亮端，每次只动这一个参数，记下中频从哪一刻开始多出"咬"的感觉；这一步是参数到听感的直接对应。第三步，把子振荡器开到低八度作为起点，再重复第二步，确认低频没有被波表位置带走。第四步，接一条 LFO 到波表位置，速率从慢起点试起，听音色变化是否落在节奏上而不是随机游走。第五步，加入滤波，把截止频率作为起点上下扫，只保留让主奏清楚的那一段。第六步，把这条轨放进 groove-000005 那种留出低频空间的鼓组里，看贝斯是否还占位；再放进 oga-000011 那种密集编配里，看中频是否被吃掉。第七步，冻结不用的轨，确认复音与效果同时上去时 CPU 是否还稳。每一步只改一个变量，改完做一次 A/B 再往下走。

## 具体案例

库里的四条都能听，但都不是 Serum 的工程文件，不能拿来听"某个预设"。oga-000011 是游戏 Boss 战配乐，低频与主奏都要顶住密集编配：把自制的贝斯动机叠进去，起点用子振荡器守 C2 基频，再推波表位置，听中频能否在满编里露出来；露不出来要回头看滤波，不是继续加失谐。oga-000004 是瞬态硬、层次多的战斗场景：用它检查调制速率——如果 LFO 的起伏与鼓点不同步，听感会从"有变化"变成"乱"。groove-000005 是 87 BPM 的嘻哈鼓组循环，留出的低频空间适合试贝斯占位：把低音轨单放，再把鼓组加回来，比较同一条音色的占位有没有被鼓底抢走。m21-002846《SynthaReel》以合成音色演奏里尔舞曲，旋律与音色互相牵扯：用它测波表位置的跨度——位置动得太多，旋律轮廓会被音色变化盖住。这些曲目只提供可听的参照，不能替你验证自己的监听或 CPU。

## 怎么听出来

把"参数—听感"拆成三段来听。第一段听地基：只放子振荡器与一条主波表，反复按同一个 C2，听低频是否在每次触发时都落在同一个位置；如果每次音头都往下坠，先查波表循环点而不是加效果。第二段听变化：把波表位置从起点推到亮端，只注意中频有没有从"平"变成"有颗粒"，一旦描述变成"更响"而不是"更亮"，说明动到的是音量不是谐波。第三段听节奏：接上 LFO 后，把速率起点设在每个小节一次，听音色变化是贴着拍子走还是自己游走；贴拍子的变化能成为编曲的一部分，游走的变化只会让段落显得脏。三段都听清了，再回到整曲判断这条音色是要守低频还是要动中频。

## 边界与坑

- 它不是采样器，也不能把一段和弦拆成各声部；导入音频只是取波形，不是重合成。
- 复音数、失谐层数与效果一起上去时 CPU 涨得很快，编曲时先冻结不用的轨。
- 预设生态很大，直接翻预设容易做出听起来熟、但和曲子无关的音色。
- 只有插件版，没有独立运行；现场要带的是工程、授权与同一版本。
- 波表导入对单周期长度与循环点敏感，截得不准会有咔嗒与音高偏移。
- 效果段在合成器内部，随预设一起走，混音时不容易换成外部效果。
- 把预设当起点而不是终点：先清空调制矩阵再试，能更快听出每个参数自己的作用。
- 导入波表前先看单周期长度与循环点，截不准的代价在试听的第一秒就出现。

## 失败案例与排查

下面几种情形在波表合成里最常见。左列是听到的现象，中列是被忽略的环节，右列是可执行的核查动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 低频随波表位置一起变薄 | 子振荡器没开或没落在低八度 | 单独听子振荡器，确认基频稳定后再推波表位置 |
| 每个音头都有一声咔嗒 | 导入波表的循环点没对准 | 回到波形编辑，重设单周期起点再听 |
| 音高听起来偏低或飘 | 单周期长度截得不准 | 用零交叉点重新截取，再对一次音高 |
| 中频变化被听成 louder | 把音量和谐波混为一谈 | 固定音量，只推波表位置做 A/B |
| 调制让段落显得乱 | LFO 速率与节拍不同步 | 把速率起点设到每小节一次，再逐步加快 |
| CPU 突然飙高、声音断续 | 复音、失谐层数与效果叠加 | 冻结不用的轨，先减失谐层数再减效果 |
| 预设听着熟但和曲子无关 | 直接翻预设库 | 从空预设起步，只加曲子缺的那种声音 |
| 混音时换不掉预设里的效果 | 效果段随预设走 | 在音色阶段就决定留还是拆，别留到母带 |

## 替代与搭配

Vital 免费且调制方式接近；Pigments 的合成引擎更多；Massive X 偏重低音与质感。取舍判据：预算为零且只要类似的调制可见性，先试 Vital；要多种引擎在同一界面里切换，看 Pigments；要更重的低音质感起点，看 Massive X；要的是可画可导入的波表与直观连线，才留在 Serum。它常与鼓采样器搭配：Serum 管低频与主奏，鼓组交给采样器，两边都不抢 CPU。

## 上手路径

先学波表位置与滤波的配合，再学调制矩阵的连线，最后学失谐与效果段的取舍。配合「波表合成」「软件合成器」「合成器」三篇读。把这一顺序当成验证顺序：每学一层，就在上面那条 C2–G2 动机上做一次 A/B，能把差别说出来才进入下一层。

## 练习与验收标准

验收看动作，不看说法。第一，能说清波表位置与滤波各改的是什么。第二，能只动一个参数做出一次可听出的中频变化。第三，能说明子振荡器为什么能守住低频。第四，能接一条 LFO 并说出它落在节奏的哪个位置。第五，能在两条参照曲目里指出同一音色占位成功与失败的各一次。第六，能在表格八种症状里认出至少三种并给出动作。六项里独立做到五项，就可以把 Serum 用进自己的编曲；做不到的回到对应那一节。

```audiolab
{"type":"instrument","gm":"Synth Bass 1","synth":"bowed","phrase":["C2","G2","C2","E2","G2","C2"],"label":"合成贝斯的目标音色","label_en":"A target tone for a synth bass","hint":"先听基频的稳定，再想波表位置移动时中频会多出什么","hint_en":"Hear the steady fundamental first, then imagine what moves into the midrange as the wavetable position shifts"}
```

## 相关条目

进一步对照：[[instrument:wavetable-synthesis]]、[[instrument:software-synth]]、[[glossary:synthesizer]]。
:::

::: en

```image
{"src":"assets/images/prod-serum-en.svg","alt":"Serum（波表合成）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Serum (Wavetable Synth): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a host that loads plug-ins, a pair of monitors that reveal the low end, and a bass motif of your own around C2 to G2; you do not need to draw a wavetable first, but you must be able to tell whether the fundamental stays put and whether new harmonics appear in the mids. By the end you should be able to say what wavetable position and subtractive filtering each control; divide a bass and a lead by "hold the low end, move the mids"; take one starting preset through a position-filter-modulation check; and recognise clicks, pitch offset and CPU spikes in the table and name an action for each. Every number below is a starting point, not a standard value. Fix that idea first or the familiarity of a preset will keep being mistaken for what the song needs.

## What it lets you finish

- Build a synth bass that carries a track, with a stable low end and grip in the mids.
- Make leads and pads whose timbre changes over time through wavetable position and modulation.
- Import a sample or a hand-drawn shape as a wavetable and turn it into a moving texture.
- Produce short effects and transitions for games and film without another sample library.
- Reproduce the sound on stage or in another session, presets and modulation included.
- Make two versions of one motif: one where a sub holds the low end, one where wavetable position moves the mids, and hear which one stands up in a dense arrangement.
- Save the modulation routes as part of the deliverable so a new session needs no rewiring.

State the selection criterion up front: when a piece needs "someone holding the low end while the mids move", this is the direct choice; when it only needs a ready piano or drum kit, it is one layer too many. Selection is not about how many sounds it can make, but whether among them sits the one sound the piece is missing.

## How it works

A wavetable is an ordered set of single-cycle waveforms; as the oscillator scans the table, the harmonic structure moves from one shape to another. Serum makes wavetable position, detune, filtering and envelopes available as modulation destinations, and a matrix connects LFOs, envelopes and MIDI controls, with the routes drawn on screen. Beyond the wavetable oscillators there is noise and a sub, and the signal then passes through filters and an effects section. Tables can be drawn, generated by formula, or cut from audio as a single cycle. The sub tracks the fundamental rather than the wavetable, and that is what keeps the low end steady. The model is still subtractive: the waveform sets the harmonics, the filter removes them.

There is one causal link you can check directly: push the wavetable position to its brightest end and the low end held by the sub does not move — what changes is the amount of harmonic material above the mids. Because the modulation routes are drawn, you can disconnect them one at a time and listen, rather than judging by overall impression. Take one wavetable layer plus a sub an octave down as a starting point, confirm the fundamental is steady, then move filter cutoff and resonance, and only then consider the effects section. Effects travel with the preset, so decide at sound-design stage whether to keep or remove them; changing that at mastering drags the whole chain with it.

## Executable steps

First, build a bass track holding only C2, G2, C2, switch off all effects and put the wavetable position at its midpoint as a starting point; hear whether the fundamental is steady. Second, move the position slowly towards the bright end, changing only that one parameter, and note the moment the mids gain "grip"; this is the direct mapping from parameter to sound. Third, bring in the sub an octave down as a starting point and repeat the second step, confirming the wavetable position does not carry the low end with it. Fourth, connect one LFO to wavetable position, start at a slow rate, and hear whether the change lands on the beat or wanders. Fifth, add the filter and sweep cutoff from a starting point, keeping only the range that leaves the lead clear. Sixth, place the track under a drum loop like groove-000005 that leaves low-end space and check whether the bass still holds its place; then place it in a dense cue like oga-000011 and see whether the mids get eaten. Seventh, freeze unused tracks and confirm CPU stays stable when polyphony and effects rise together. Change one variable at a time and run an A/B before moving on.

## Concrete cases

All four references in the library are listenable, but none is a Serum project, so none lets you hear "a particular preset". oga-000011 is a game boss cue where low end and lead must both survive dense scoring: lay your own bass motif in, use the sub to hold C2 as a starting point, then push wavetable position and hear whether the mids emerge; if they do not, go back to the filter rather than adding more detune. oga-000004 has hard transients and many layers: use it to check modulation rate — if the LFO swell does not line up with the drums, the result turns from "changing" into "messy". groove-000005 is an 87 BPM hip-hop drum loop whose open low end suits a bass-placement test: play the bass alone, add the drums back, and compare whether the same tone keeps its place. m21-002846, SynthaReel, is a reel played on synth sounds where melody and timbre pull at each other: use it to test the span of wavetable position — move too far and the melodic outline is buried under timbral change. These tracks provide playable references; they cannot verify your monitors or your CPU.

## What to listen for

Break the parameter-to-sound map into three listens. First the foundation: play the same C2 repeatedly with only the sub and one wavetable layer, and hear whether the low end lands in the same place each time; if every attack sags, check the wavetable loop point before adding effects. Second the change: push position from its starting point to the bright end and notice only whether the mids go from flat to grainy; once the description becomes "louder" instead of "brighter", you have moved level rather than harmonics. Third the rhythm: with the LFO connected, start its rate at once per bar and hear whether the change follows the beat or wanders; a change that follows the beat can become part of the arrangement, a wandering one just dirties the passage. Once all three are clear, return to the full mix and decide whether this tone is meant to hold the low end or move the mids.

## Limits and traps

- It cannot split a chord; importing audio takes a waveform, not a resynthesis.
- Polyphony, unison and effects raise CPU quickly, so freeze unused tracks while arranging.
- The preset library is large, and browsing tends to produce familiar sounds unrelated to the song.
- There is no standalone version; a show needs the session, the licence and the same build.
- Wavetable import is sensitive to cycle length and loop point; a poor cut brings clicks and pitch offset.
- Effects live inside the synth and travel with the preset, so they are awkward to replace with outboard processing at mixdown.
- Treat presets as starting points rather than endings: clearing the modulation matrix first makes each parameter's own effect easier to hear.
- Check cycle length and loop point before import; the cost of a bad cut is audible in the first second of playback.

## Failure cases and troubleshooting

These are the detours most common in wavetable synthesis. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Low end thins out with wavetable position | Sub is off or not an octave down | Solo the sub, confirm a steady fundamental, then move position |
| A click on every attack | Imported wavetable loop point is off | Return to waveform editing and reset the cycle start |
| Pitch sounds flat or drifts | Single cycle cut at the wrong length | Recut at zero crossings and check pitch again |
| Midrange change is heard as loudness | Level and harmonics were confused | Hold level fixed and A/B the position alone |
| Modulation makes a passage messy | LFO rate is not synced to the beat | Start the rate at once per bar, then increase slowly |
| CPU spikes and audio stutters | Polyphony, unison and effects stacked | Freeze unused tracks, reduce unison before effects |
| A preset sounds familiar but irrelevant to the song | Presets were browsed directly | Start from an empty patch and add only the missing sound |
| Preset effects cannot be swapped at mixdown | Effects travel with the preset | Decide to keep or remove at sound-design stage, not at mastering |

## Alternatives and pairings

Vital is free and modulates in a similar way. Pigments offers more synthesis engines. Massive X leans toward bass and texture. The trade-off: if the budget is zero and you want similar visible modulation, try Vital first; if you want several engines in one window, look at Pigments; if you want a heavier low-end starting point, look at Massive X; stay with Serum when you want drawable and importable wavetables with legible routing. Serum pairs naturally with a drum sampler: Serum owns the low end and the lead, the sampler owns the kit, and neither takes the other's CPU.

## First three things to learn

Learn wavetable position against filtering, then how modulation routes are made, then the trade-offs of unison and effects. Read the pages on wavetable synthesis, software synths and the synthesizer alongside it. Treat that order as a verification order: at each layer, run one A/B on the C2–G2 motif above and only move on once you can say what changed.

## Practice and acceptance criteria

Judge actions, not claims. One: say what wavetable position and filtering each change. Two: produce one audible midrange change by moving a single parameter. Three: explain why the sub can hold the low end. Four: connect an LFO and say where it falls in the beat. Five: point to one successful and one failed placement of the same tone across two references. Six: recognise at least three of the eight symptoms in the table and give an action for each. Manage five of the six independently and the sound is ready for your own arranging; revisit the relevant section for the rest.

```audiolab
{"type":"instrument","gm":"Synth Bass 1","synth":"bowed","phrase":["C2","G2","C2","E2","G2","C2"],"label":"合成贝斯的目标音色","label_en":"A target tone for a synth bass","hint":"先听基频的稳定，再想波表位置移动时中频会多出什么","hint_en":"Hear the steady fundamental first, then imagine what moves into the midrange as the wavetable position shifts"}
```

## Related entries

See also: [[instrument:wavetable-synthesis]], [[instrument:software-synth]], [[glossary:synthesizer]].
:::
