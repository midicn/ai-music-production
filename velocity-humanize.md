---
id: velocity-humanize
site: prod
cat: B2
title: 力度与人性化
title_en: Velocity and Humanising
summary: 力度与微小时差让程序化的声部重新有呼吸。
summary_en: Velocity and tiny timing offsets give a programmed part its breath back.
level: standard
tags: [音序, 力度, 人性化, MIDI]
tags_en: [sequencing, velocity, humanising, MIDI]
alias: [力度, 人性化, 随机微调, velocity, humanize, humanise]
links:
  - "[[glossary:velocity]]"
  - "[[glossary:midi-protocol]]"
  - "[[glossary:daw]]"
instances:
  - atepp-002442 | 戈德堡咏叹调，旋律与伴奏的轻重层次清楚
  - groove-000005 | 程序化嘻哈鼓型，每一击的力度几乎相同
  - atepp-001997 | 演奏版前奏，音与音之间有细微时差
sources:
  - MIDI 力度与音源响度、音色的映射关系，对照 MIDI 规范整理。
  - 人性化时差与力度范围的操作惯例（数字音频工作流惯例）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
力度决定一个音有多响、音色有多硬；人性化把过分工整的力度与时差重新打散。

## 卡住的地方

程序化的和弦每个音一样重，听感像一块板。真实演奏里，旋律音比伴奏音重，强拍比弱拍重，同一和弦内各音也不完全同时。

## 声音是怎么来的

MIDI 力度是 1 到 127 的整数，音源把它映射为响度与音色亮度，力度低时高频少。人性化工具在设定范围内随机改力度与音头位置；随机只解决太齐，解决不了重音逻辑。

## 旋钮与做法

先画力度曲线，让旋律音高出伴奏十到二十；强拍加三到五，弱拍减同样的量；时差控制在正负五到十五毫秒，底鼓与军鼓尽量少动；先量化再人性化，顺序反了会把微差再吸回去。

## 耳朵要抓的点

听重音是否落在该落的地方，而不是听有没有随机。同一和弦重复四次，注意每次的强弱走向是否一致。

## 容易弄错的

人性化不等于真实演奏，参数拉满只会得到另一种机械。力度也不只是音量，它同时改变音色。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s","bpm":96,"label":"每一步都一样重","label_en":"Every step the same weight","hint":"听这份整齐，再想哪里该有轻重","hint_en":"Hear the evenness, then ask where weight belongs"}
```

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道 MIDI 音符除了音高与时长还带一个力度数，也知道同一个音源用不同力度弹会改变响度与音色。你不必先学完音源引擎，但要分清力度曲线与随机微调：前者决定哪里该重，后者只把过分工整的时间与轻重打散。学完应能回答三件事：力度与人性化是什么，为什么随机解决不了重音逻辑，以及怎么从重音落点与四次重复的走向判断处理是否成立。本页提到的数值范围都是起点示例，用来建立第一次调整的尺度；真正的判断要来自你听到的节奏。后面所有判据都围绕三条线：轻重有没有逻辑，微差有没有越过可听边界，以及量化与人性化的顺序是否正确。

## 为什么这些判据成立

程序化的和弦每个音一样重，听感像一块板；真实演奏里旋律音比伴奏音重，强拍比弱拍重，同一和弦内各音也不完全同时。MIDI 力度是从一到一百二十七的整数，音源把它映射为响度与音色亮度，力度低时高频少，所以力度不只是音量，它同时改变音色。人性化工具在设定范围内随机改力度与音头位置，但随机只解决太齐，解决不了重音逻辑；先画曲线再随机，才有可听的层次。旋律音高出伴奏十到二十，是为了让线条从声部里浮出来；强拍加三到五、弱拍减同样的量，是为了让律动有方向。时差控制在正负五到十五毫秒，是因为超过这个范围，齐奏会散成拖沓；底鼓与军鼓尽量少动，是因为它们一旦偏移，整段的拍点参照就松了。先量化再人性化，顺序反了会把微差再吸回去；听重音是否落在该落的地方，而不是听有没有随机，是因为随机本身不是目的。同一和弦重复四次、每次强弱走向一致，恰好能暴露随机有没有盖住真正的重音设计。

```image
{"src":"assets/images/prod-velocity-humanize.svg","alt":"力度与人性化的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Velocity and Humanising: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先完整听一遍，起点是标出旋律音与强拍；此时不要动任何参数。
2. 画力度曲线，起点是让旋律音高出伴奏十到二十，再判断这个差值是否听得出来。
3. 给强拍加三到五、弱拍减同样的量，起点是让律动有方向，而不是整体一起变响。
4. 加时差，起点是控制在正负五到十五毫秒；底鼓与军鼓尽量少动，保住拍点参照。
5. 确认顺序，起点是先量化再人性化；反过来做会把微差吸回去。
6. 重复同一和弦四次，起点是听每次的强弱走向是否一致；不一致就先回到曲线而不是加随机量。
7. 回到本页 audiolab，听八步全一样的整齐，再想哪几步该有轻重；若你能指出重音该落在哪里，这套判据已经可用。
8. 最后整体复听，起点是问重音有没有落到该落的地方，而不是问随机有没有生效。

## 具体案例

示例一，戈德堡咏叹调的旋律与伴奏轻重层次清楚：起点是把旋律音抬高出伴奏，再听线条是否浮起来；力度范围只作起点，不要照抄。示例二，程序化嘻哈鼓型每一击力度几乎相同：起点是先画强弱拍曲线，再只在镲与次要击上做微差；底鼓与军鼓少动。示例三，演奏版前奏音与音之间有细微时差：起点是听时差是否让句子有呼吸，而不是把它量化掉；把同一句量化前后对照，判断哪一处不该被吸平。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，十到二十、三到五与五到十五毫秒都只是起点示例，结论要来自你自己的复听。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 重复四次的强弱走向不一致 | 随机盖住了重音设计 | 起点是回到力度曲线，先定重音再谈随机 |
| 齐奏听起来散了 | 时差超过可听边界 | 起点是收回到正负五到十五毫秒以内 |
| 底鼓与军鼓拍点松 | 核心鼓也被加了时差 | 起点是让底鼓与军鼓尽量不动 |
| 量化后微差全没了 | 人性化在量化之前做 | 起点是先量化，再人性化 |
| 旋律仍被伴奏盖住 | 力度差不够或没有画曲线 | 起点是让旋律高出伴奏十到二十，再复听 |
| 随机拉满却更像机器 | 参数拉满产生另一种机械 | 起点是减小随机范围，只保留能听出的微差 |
| 音色变亮或变薄 | 把力度当成纯音量处理 | 起点是记住力度同时改变亮度，听音源的反应 |

## 练习与验收标准

练习一：给一段程序化和弦画力度曲线，让旋律浮出。验收：不看数值也能听出旋律比伴奏重。练习二：把同一鼓型分别先量化后人性化、先人性化后量化。验收：能说出微差在哪一次被吸回去。练习三：给同一和弦做四次重复，比较强弱走向。验收：走向一致，随机没有盖住重音。练习四：把时差从起点值逐步拉大。验收：能指出从哪一刻起齐奏散掉，并把范围收回。四项全过，才说明你能把力度与人性化当成有逻辑的演奏设计，而不是一层随机噪声。

## 相关条目

进一步对照：[[glossary:velocity]]、[[glossary:midi-protocol]]、[[glossary:daw]]。
:::

::: en
Velocity sets how loud and how hard a note sounds; humanising scatters velocity and timing that have become too even.

```image
{"src":"assets/images/prod-velocity-humanize-en.svg","alt":"力度与人性化的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Velocity and Humanising: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it snags

A programmed chord hits every note with the same weight and sounds like a slab. In real playing the melody outweighs the accompaniment, strong beats outweigh weak ones, and the notes of one chord are not perfectly simultaneous.

## Where the sound comes from

MIDI velocity is an integer from 1 to 127, mapped by the instrument to loudness and brightness; low velocity carries less high frequency. Humanise tools randomise velocity and attack within a range. Randomness fixes over-tidiness, not accent logic.

## Settings and practice

Draw a velocity curve, keeping melody notes ten to twenty above the accompaniment. Add three to five on strong beats and subtract the same on weak ones. Limit timing shifts to plus or minus five to fifteen milliseconds and leave kick and snare nearly fixed. Quantise before humanising, or the offsets get pulled back.

## What the ear catches

Hear whether accents land where they should, not whether randomness exists. Repeat one chord four times and follow the weight of each pass.

## Common misunderstandings

Humanising is not a real performance; maximum settings simply create another machine. Velocity is not only volume, since it changes timbre too.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "s s s s s s s s", "bpm": 96, "label": "Every step the same weight", "label_en": "Every step the same weight", "hint": "听这份整齐，再想哪里该有轻重", "hint_en": "Hear the evenness, then ask where weight belongs"}
```

## Prerequisites and learning goals: what this is

Before reading, you only need to know that a MIDI note carries a velocity value besides pitch and duration, and that the same sound source responds to different velocities with different loudness and tone. You need no complete synthesis course, but you must separate a velocity curve from random offsets: the curve decides where weight belongs, while the offsets only scatter timing and weight that have become too even. By the end you should answer three questions: what velocity and humanising are, why randomness cannot fix accent logic, and how accent placement plus the weight of four repeats tells you the treatment works. The ranges here are starting examples for a first pass at adjusting; the real judgement must come from the groove you hear. Every criterion turns on three lines: whether weight has logic, whether offsets cross an audible boundary, and whether quantisation came before humanising.

## Why these criteria hold

A programmed chord hits every note with the same weight and sounds like a slab; in real playing the melody outweighs the accompaniment, strong beats outweigh weak ones, and chord notes are not perfectly simultaneous. MIDI velocity is an integer from one to one hundred and twenty-seven, mapped by the instrument to loudness and brightness; low velocity carries fewer highs, so velocity is not only volume but also timbre. Humanise tools randomise velocity and attack within a range, but randomness fixes over-tidiness, not accent logic, so drawing a curve first is what creates hierarchy. Melody notes set ten to twenty above the accompaniment let the line float; adding three to five on strong beats and subtracting the same on weak ones gives the groove direction. Timing limited to plus or minus five to fifteen milliseconds keeps a unison from coming apart, and leaving kick and snare nearly fixed protects the beat reference of the whole passage. Quantising before humanising matters because the reverse order pulls the offsets back in. Listening for whether accents land where they should, rather than for the presence of randomness, keeps the goal in view. Repeating one chord four times with the same weight pattern exposes whether randomness has covered the real accent design.

## Executable steps: how to hear it

1. Listen through once, starting by marking the melody notes and strong beats; change nothing yet.
2. Draw a velocity curve, starting with melody notes ten to twenty above the accompaniment, then check whether the gap is audible.
3. Add three to five on strong beats and subtract the same on weak ones, starting with direction rather than overall loudness.
4. Add timing offsets, starting within plus or minus five to fifteen milliseconds; leave kick and snare nearly fixed to keep the beat reference.
5. Confirm the order, starting with quantisation before humanising; the reverse pulls the offsets back in.
6. Repeat one chord four times, starting by following the weight of each pass; if the weights disagree, return to the curve rather than adding more randomness.
7. Return to the audiolab on this page, hear eight steps of identical weight, then decide which steps should carry weight. If you can say where an accent belongs, the criteria are working.
8. Run a final listen, starting with whether accents landed where they should rather than whether randomness took effect.

## A concrete case

Case one: the Goldberg aria has a clear hierarchy between melody and accompaniment. Start by lifting melody notes above the accompaniment and listening for the line to float; the range is a starting point, not a value to copy. Case two: a programmed hip-hop groove hits every stroke with nearly the same velocity. Start by drawing the strong and weak beat curve, then add offsets only to hats and secondary hits; leave kick and snare mostly alone. Case three: a played intro has slight offsets between notes. Start by hearing whether the offsets give the phrase breath instead of quantising them away; compare the same phrase before and after quantisation to identify what should not be flattened. All three are in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here, and ten to twenty, three to five and five to fifteen milliseconds are starting examples only. The conclusion must come from your own repeated listen.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Four repeats have different weight patterns | Randomness covered the accent design | Start with the velocity curve and set accents before touching randomness |
| A unison sounds spread out | Offsets exceed the audible boundary | Start by returning within plus or minus five to fifteen milliseconds |
| Kick and snare lose their beat | Core drums were offset too | Start by leaving kick and snare nearly fixed |
| Offsets vanished after quantisation | Humanising was done before quantising | Start by quantising first, then humanising |
| The melody is still covered | The velocity gap is too small or no curve exists | Start with melody ten to twenty above accompaniment and listen again |
| Maximum randomness sounds more mechanical | Maximum settings create another machine | Start by reducing the range to offsets you can justify by ear |
| The tone turns brighter or thinner | Velocity was treated as pure volume | Start by remembering that velocity changes brightness too and listen to the source |

## Exercises and acceptance criteria

Exercise one: draw a velocity curve on a programmed chord so the melody floats. Pass: you can hear the melody outweigh the accompaniment without looking at numbers. Exercise two: quantise then humanise one groove, and humanise then quantise another. Pass: you can say which pass pulled the offsets back in. Exercise three: repeat one chord four times and compare the weight pattern. Pass: the pattern stays consistent and randomness has not covered the accents. Exercise four: widen the offsets from the starting value step by step. Pass: you can name the point where the unison falls apart and bring the range back. Pass all four and you can treat velocity and humanising as a designed performance rather than a layer of random noise.

## Related entries

See also: [[glossary:velocity]], [[glossary:midi-protocol]], [[glossary:daw]].
:::
