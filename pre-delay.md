---
id: pre-delay
site: prod
cat: A7
title: 预延迟
title_en: Pre-Delay
summary: 直达声与混响之间那段等待，如何改变距离感与字音清晰度。
summary_en: The wait between direct sound and reverb, and how it changes distance and the clarity of words.
level: standard
tags: [效果器, 混响, 时间, 听感]
tags_en: [effects, reverb, timing, listening]
alias: [预延迟, 预延时, pre-delay, predelay]
links:
  - "[[glossary:reverb]]"
  - "[[glossary:delay]]"
  - "[[instrument:voice]]"
instances:
  - pdmx-000070 | 弦乐长音没有辅音遮挡，预延迟改变时空间远近最明显
  - pdmx-000450 | 合唱与乐队层次多，预延迟太短会让歌词与尾音糊在一起
  - mutopia-001411 | 萨蒂《裸体歌舞》第一首音符稀疏，能听清直达声与反射的分界
sources:
  - Välimäki, Parker and Savioja, Fifty Years of Artificial Reverberation, IEEE TASLP 2012.
  - Huber and Runstein, Modern Recording Techniques, reverberation chapter.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能在混响插件里找到预延迟旋钮，也能在同一句人声上做旁通对照、听出尾音相对干声是早还是晚。不需要先学心理声学，但要知道耳朵会把时间间隔很短的两个声音融合成一个，把间隔较长的声音听成先后两件事。读完你应该能说明：为什么随手设二十毫秒常常让字音变糊；二十毫秒以内与三十到六十毫秒以上分别发生什么；以及在一条人声和一次军鼓上，靠什么对照判断辅音是否还清楚、房间是否从贴身移到了身后。

## 难在哪

预延迟常被当成"混响开始前的一点空隙"，于是随手设 20 ms。它其实决定了直达声与空间是否被听成同一件事，也决定了人声还清不清楚。

难点在于这个旋钮几乎没有视觉反馈：混响的衰减、湿声电平都能在界面上看到形状，预延迟只是一个数字。人们于是用一个默认值替代判断，而默认值恰好落在最容易出问题的区间——太短，反射与直达声融合成一层厚度，辅音被尾音糊住；太长，反射被听成独立的第二次声音，像回声而不是房间。它不改变混响的衰减时间，却强烈改变空间被感知的方式，这种"参数小、影响大"的特性使它被低估。

## 背后的机制

预延迟是混响开始输出前的等待。20 ms 以内，延迟声与直达声在听觉上融合，只增加响度与厚度；30–60 ms 之后，耳朵开始把两者分开，空间显得更大，字音也不再被尾音糊住。它不改变混响的衰减，只改变时间关系。

这套机制来自听觉的时间整合窗口：落在窗口内的声音被当成一个事件，超过窗口就被读成两个事件。二十毫秒以内，反射与直达声融合，人声变厚但辅音的起音被尾音覆盖；三十到六十毫秒之后，两者分开，空间变大、字音变清楚。关键点是它只改时间关系，不改尾音有多长——衰减仍由混响的衰减参数决定。所以"空间更大"在这里指的是距离感更远，而不是尾巴更长；把预延迟拉得过长，得到的不是大厅，而是脱离房间的一次独立反射。

## 数值怎么变成声音

人声常用 10–30 ms，既保住辅音又拉开距离；给鼓加 40–80 ms 会让房间明显变大，太短却会与直达声产生梳状滤波，太长则像两个独立的声音。按歌曲速度换算成音符时值，还能得到有节奏的反射。

这些区间是起点示例，不是固定答案。人声用十到三十毫秒，是在辅音清楚与距离拉开之间取平衡；鼓用四十到八十毫秒，是因为没有辅音需要保护，可以更早把反射听成空间。太短之所以危险，是因为反射与直达声近乎重合时会形成梳状滤波，某些频率被抵消；太长则会听成拍回声。把预延迟按歌曲速度换算成音符时值，反射会落在节拍上，形成有节奏的反射——这已经从"模拟房间"转向"节奏设计"，是否合适取决于风格。

## 耳朵要抓的点

同一句人声，分别用 0、30、60 ms 的预延迟，注意"s"与"t"是否还被尾音盖住。在军鼓上拉长预延迟，房间会从贴身移到身后。

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"vocal","phrase":["C4","E4","G4"],"label":"合唱长音","label_en":"Sustained choir","hint":"先听干声，再用 0 与 40 ms 预延迟对比","hint_en":"Hear it dry, then compare 0 and 40 ms of pre-delay"}
```

这段合唱长音只提供素材，没有加载混响。要核查预延迟，必须在 DAW 里给同一干声挂混响，只改预延迟做 0、30、60 毫秒三版，匹配湿声电平后逐版听"s""t"这类辅音是否还清楚、尾音相对干声是贴着还是离开。不匹配湿声电平的对照会把响度差误认成空间差。

## 容易弄错的

把预延迟当成延迟效果器；以为越长空间越大；认为混响应当紧贴直达声开始。

预延迟与延迟效果器做的是两件事：前者让混响的反射晚一点进入，仍属于同一次空间事件；后者产生可辨认的重复声音。以为越长空间越大，忽略了过长的反射会被读成独立事件，反而脱离房间。认为混响应当紧贴直达声开始，则恰好落在融合窗口内，辅音被尾音盖住。还有一种常见误判：把预延迟当成解决所有空间问题的旋钮——它管的是直达与反射的时间关系，管不了尾音长度、密度和音色，那些要回到衰减与湿声电平。

```image
{"src":"assets/images/prod-pre-delay.svg","alt":"预延迟的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pre-Delay: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条带辅音的人声，保留干声旁通，混响的衰减与湿声电平先设好不再动。
2. 把预延迟归零做一版，再分别设三十、六十毫秒各做一版，三版匹配响度。
3. 逐版听"s""t"等辅音是否清楚，判断反射是与干声融合还是分开。
4. 在军鼓上重复同样的对照，听房间是否从贴身移到身后，并留意过短时的梳状滤波。
5. 把预延迟按歌曲速度换算成音符时值试一次，确认反射落在节拍上是否符合风格。
6. 选定点后换另一段人声复核，确认辅音仍清楚；只在一条素材上成立的数值不算通用答案。

## 具体案例

场景一：一句人声的"s"音被尾音盖住。可核查的做法是只把预延迟从零提到三十毫秒，匹配响度后对比辅音；若仍不清楚，再提到六十毫秒，而不是去改衰减长度。

场景二：军鼓的房间听起来贴在鼓上。把预延迟从十毫秒提到五十毫秒做对照，听房间是否移到身后；若出现金属般的梳状滤波感，回到中间值重听。

场景三：想让反射有节奏感。按歌曲速度把预延迟换算成音符时值设一次，听反射是否落在节拍上；若与节奏冲突，退回毫秒设定。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 辅音被尾音盖住 | 预延迟是否过短 | 反射落在融合窗口内 | 提到三十到六十毫秒，匹配响度重听 |
| 出现金属般的染色 | 短预延迟的梳状滤波 | 反射与直达声近乎重合 | 离开极短值，重新对照 |
| 听到像回声的第二次声音 | 预延迟是否过长 | 反射被读成独立事件 | 缩短预延迟，回到空间感而非回声 |
| 换素材后空间感不一致 | 数值是否只适合一条素材 | 把起点示例当通用答案 | 在另一段素材上重做对照 |
| 空间和尾巴都不对 | 是否混改了多个旋钮 | 同时改了衰减和湿声电平 | 只改预延迟，固定其他参数 |

排查顺序建议为：先固定衰减与湿声电平，再只改预延迟，然后确认辅音与回声的边界，最后才讨论是否换算成音符时值。其他参数没固定时，关于预延迟的结论都不可靠。

## 练习与验收标准

练习一：在同一句人声上做 0、30、60 毫秒三版，匹配响度后盲听。验收标准是你能指出哪一版辅音最清楚、哪一版被尾音盖住，并说明判断来自哪一次对照。

练习二：只改预延迟，在军鼓上做贴身与身后两版。验收标准是你能说出预延迟改变的是反射进入的时机，而不是尾音长度。

练习三：按歌曲速度换算一次音符时值，再退回毫秒设定。验收标准是你能说明节奏化反射是否适合当前风格，而不是默认它一定更好。

完成这三步后，面对新素材你应该先把衰减和湿声电平固定，再单独调预延迟。如果第一反应是随手填二十毫秒，回到排查表从固定其他参数重新走一遍。

## 相关条目

进一步对照：[[glossary:reverb]]、[[glossary:delay]]、[[instrument:voice]]。
:::

::: en

```image
{"src":"assets/images/prod-pre-delay-en.svg","alt":"预延迟的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pre-Delay: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can find the pre-delay control on a reverb plug-in, compare a vocal line with bypass, and hear whether a tail sits before or after the dry sound. You do not need psychoacoustics, but you should know that the ear fuses two sounds arriving close together and hears two separate events when the gap is longer. By the end you should explain why a reflexive twenty milliseconds often smears consonants, what happens below twenty milliseconds and above thirty to sixty, and what comparison tells you on a vocal and a snare whether consonants stay clear and the room moves from close to behind.

## Where it gets hard

Pre-delay is often treated as a small gap before the reverb starts, so 20 ms gets dialled in without thought. It actually decides whether direct sound and space are heard as one event, and whether a vocal stays clear.

The difficulty is that this control has almost no visual feedback: decay and wet level show a shape on the interface, while pre-delay is just a number. People substitute a default for judgement, and the default lands exactly in the risky zone — too short, reflections fuse with the direct sound into a layer of thickness and consonants are smeared; too long, reflections are heard as a second event, like an echo rather than a room. It does not change the reverb's decay, yet it strongly changes how the space is perceived. This combination of a small parameter and a large effect is why it is underestimated.

## The mechanism

Pre-delay is the wait before a reverb begins to output. Within about 20 ms the reflection fuses with the direct sound, adding loudness and body. From roughly 30 to 60 ms the ear starts to separate them, the space seems larger and consonants stop being smeared by the tail. It does not change decay, only the timing relationship.

The mechanism is the ear's time-integration window: sounds inside the window are one event, sounds beyond it are two. Under twenty milliseconds reflections fuse with the direct sound — the voice thickens but consonant onsets are covered by the tail. Past thirty to sixty milliseconds they separate, the space grows and consonants clear. The key point is that only timing changes, not how long the tail runs; decay is still set by the reverb's decay control. So "bigger space" here means greater perceived distance, not a longer tail. Pull pre-delay too long and you get not a hall but an independent reflection detached from the room.

## From numbers to sound

Vocals often take 10 to 30 ms, keeping consonants while adding distance. On drums, 40 to 80 ms makes a room noticeably larger, but too short causes comb filtering with the direct sound and too long sounds like a separate event. Converting the value to a note length can produce rhythmic reflections.

These ranges are starting examples, not fixed answers. Ten to thirty milliseconds on a vocal balances clear consonants against a sense of distance. Forty to eighty on drums works because there are no consonants to protect, so reflections can be heard as space sooner. Too short is risky because a near-coincident reflection produces comb filtering and cancels some frequencies; too long reads as a slap echo. Converting pre-delay to a note value makes reflections land on the beat, turning the effect from room simulation into rhythmic design — whether that fits depends on the style.

## What the ear should catch

Take one vocal line with pre-delay at 0, 30 and 60 ms and hear whether the s and t sounds are still covered by the tail. Stretch pre-delay on a snare and the room moves from close to behind.

```audiolab
{"type": "instrument", "gm": "Choir Aahs", "synth": "vocal", "phrase": ["C4", "E4", "G4"], "label": "Sustained choir", "label_en": "Sustained choir", "hint": "先听干声，再用 0 与 40 ms 预延迟对比", "hint_en": "Hear it dry, then compare 0 and 40 ms of pre-delay"}
```

This sustained choir supplies material only; no reverb is loaded. To check pre-delay, put a reverb on the same dry source in the DAW, change only pre-delay for 0, 30 and 60 ms versions, match wet level and listen version by version: whether consonants such as s and t stay clear and whether the tail sits against or apart from the dry sound. An unmatched comparison turns a loudness difference into a supposed space difference.

## Easy to get wrong

That pre-delay is a delay effect; that longer always means bigger; that reverb should begin right against the direct sound.

Pre-delay and a delay effect do different jobs: the first makes reverb reflections enter later while remaining one space event; the second produces a recognisable repeat. The idea that longer always means bigger ignores the fact that overly long reflections are heard as a separate event and detach from the room. Believing reverb should start right against the direct sound lands exactly inside the fusion window, where consonants are covered. Another common misjudgement is treating pre-delay as a fix for every space problem — it governs the timing between direct sound and reflections, not tail length, density or tone, which belong to decay and wet level.

## Actionable steps

1. Pin one vocal line with consonants, keep a bypassed dry version, and set the reverb's decay and wet level first and leave them fixed.
2. Make one version at zero pre-delay, then versions at thirty and sixty milliseconds, matching loudness across all three.
3. Listen to each for whether consonants such as s and t stay clear, and whether reflections fuse with or separate from the dry sound.
4. Repeat the comparison on a snare, hearing whether the room moves from close to behind, and watch for comb colouring at very short values.
5. Try converting pre-delay to a note value at the song's tempo and check whether reflections land on the beat in a way that suits the style.
6. Try the chosen point on a second vocal line and confirm consonants stay clear; a figure that works on one passage only is not a general answer.

## A concrete case

Case one: the s in a vocal line is covered by the tail. A checkable approach is to raise only pre-delay from zero to thirty milliseconds, match loudness and compare the consonant; if it is still unclear, go to sixty rather than changing decay length.

Case two: a snare's room feels glued to the hit. Compare ten against fifty milliseconds and hear whether the room moves behind; if a metallic comb colour appears, return to a middle value.

Case three: you want rhythmic reflections. Set pre-delay from a note value at the song's tempo and hear whether reflections land on the beat; if they clash with the rhythm, go back to a millisecond setting.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Consonants are covered by the tail | Whether pre-delay is too short | Reflections fall inside the fusion window | Raise to thirty to sixty milliseconds and listen at matched loudness |
| A metallic colour appears | Short pre-delay comb filtering | Reflection nearly coincides with direct sound | Move away from the very short value and compare again |
| A distinct second hit is heard | Whether pre-delay is too long | Reflections read as an independent event | Shorten pre-delay, back toward space rather than echo |
| Space feels inconsistent on new material | Whether the figure was only right for one passage | Treating a starting example as universal | Redo the comparison on another passage |
| Neither space nor tail is right | Whether several controls were changed together | Decay and wet level changed as well | Change only pre-delay and hold the rest fixed |

Fix decay and wet level first, then change only pre-delay, then settle the boundary between clear consonants and echo, and only then consider a note value. With other controls moving, no conclusion about pre-delay is reliable.

## Exercises and acceptance

Exercise one: from one vocal line, make 0, 30 and 60 ms versions and listen blind at matched loudness. You pass when you can say which keeps consonants clearest, which smears them, and name the comparison behind the judgement.

Exercise two: change only pre-delay on a snare to make close and behind versions. You pass when you can say that pre-delay changes when reflections enter, not tail length.

Exercise three: convert to a note value once, then return to a millisecond setting. You pass when you can say whether rhythmic reflections suit the style rather than assuming they are always better.

With these done, a new passage should first prompt fixed decay and wet level, then a single adjustment of pre-delay. If your first move is to dial in twenty milliseconds, go back to the check table and start by fixing the other controls.

## Related entries

See also: [[glossary:reverb]], [[glossary:delay]], [[instrument:voice]].
:::
