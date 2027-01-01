---
id: mono-and-poly
site: prod
cat: B3
title: 单音与复音
title_en: Mono and Poly
summary: 一次只响一个音还是同时响多个，决定了演奏与编曲的写法。
summary_en: One voice at a time or many at once; the choice changes both playing and arranging.
level: standard
tags: [合成, 单音, 复音, 声部]
tags_en: [synthesis, monophonic, polyphonic, voices]
alias: [单音与复音, 单音合成, 复音合成, mono and poly, monophonic polyphonic]
links:
  - "[[glossary:portamento]]"
  - "[[instrument:minimoog]]"
  - "[[instrument:polysynth]]"
  - "[[period:modern]]"
instances:
  - oga-000269 | 单通道主奏几乎不叠音，句子始终是一条单线
  - oga-000143 | 风琴同时按出六个音，厚和弦靠复音堆起来
  - oga-000330 | 钢琴、电钢琴与贝斯各自成声部，复音数被分给多层
sources:
  - Gordon Reid, Sound On Sound Synth Secrets.
  - Curtis Roads, The Computer Music Tutorial.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
为什么有些合成器一按新键，上一个音就断了；有些却能同时按住六个音？单音与复音不只是规格，它决定了句子怎么写，也决定长尾音会不会被突然截断。

## 读者前提与学习目标：是什么与为什么

读者需要知道声部是合成器里能独立发声的一个单元，理解按键会占用声部、松键后会释放声部，见过合成器的声部数设置即可。这里的「是什么」是两种发声方式：单音同时只有一个音，复音可以同时多个音；「为什么」要单独学，因为选错模式会让句子写法失效——单音上写和弦只会听到最后一个音，复音上写单线又失去滑音与连奏的控制。读完应能回答：两者是什么、为什么影响编曲、怎么听出来声部被占满、哪里容易错。四问答完，才知道该给哪一层分配声部。

## 这件事难在哪

单音合成器只有一个发声单元，后按的键会接管前一个音，于是必须选择接管时是否滑音。复音合成器有多个声部，按键时分配空闲声部，声部用尽就偷取最早或最轻的音。复音数决定同时能响几个音，也决定长释放时会不会被截断。分频式复音是另一种做法，用少量振荡器分频出多个音，但同音名不能重复。难点在于声部是有限资源：它既被同时按下的键占用，也被尚未结束的释放尾音占用，因此「八声部」不等于任何时候都能按住八个音。编曲时把声部分给多层，还会进一步减少每层的可用声部。

## 一层层看原理

单音合成器只有一个声部，新键接管旧音，滑音时间决定音高是滑过去还是跳过去；连奏模式下包络不重触发，音头只出现一次。复音合成器每按一键申请一个空闲声部，松键后声部进入释放阶段，释放结束才真正空闲；声部全部占用时，新键偷取最早或最轻的音，听感是尾巴突然消失。复音数可以用一个起点来记：四个声部适合简单和弦，八个适合常规铺底，更多则留给多层编制。分频式复音的判据是同音名不能重复，因为分频出来的音高固定，无法同时发出两个 C4。把这些机制分开看，才能解释「为什么长释放会吃掉声部」。

## 旋钮与耳朵

单音模式适合贝斯与主奏，句子要写成一条线，换音时的滑音时间决定它是「唱」还是「跳」。复音模式适合和弦与铺底，声部越多，低频越容易堆。偷音发生在释放很长时，听感是尾巴突然消失。单音加连奏时，包络不重触发，音头只出现一次。听辨时先按住一个长音不放，再连续弹六个音：单音模式下前面的音会逐个被截断，只能听到最后一条线；复音模式下六个音叠成和弦。再把释放时间拉长，重复同样的动作，注意复音模式是否开始偷音——尾巴被砍掉的位置就是声部耗尽的时刻。

## 耳朵要抓的点

先听单通道主奏，注意任意时刻只有一个音在响，换音时没有和弦。再听风琴和弦，数一数同时响几个音。最后听钢琴加贝斯，判断复音是被分给多层，还是留给了和弦。滑音的判断也放在最后：在单音线上，音高若从一音滑向另一音，说明滑音时间大于零；若直接跳变，就是零滑音。把「同时响几个音」与「换音时有没有滑音」当成两个独立问题，分别回答，就不会把单音与复音混成一句话。

```audiolab
{"type":"instrument","gm":"Lead 1 (square)","synth":"reed","phrase":["A3","C4","E4","A4"],"label":"先听单线，再想三音同响","label_en":"Hear a single line, then imagine three notes at once","hint":"先听一次只响一个音的旋律，再想象三个音同时按下；单音的滑音与断句会立刻变成和弦的厚度","hint_en":"Hear one note at a time, then imagine three keys held together; the glide and phrasing of a mono line become the thickness of a chord"}
```

## 容易弄错的

以为复音数只影响和弦；以为单音一定简单，单音线条的滑音与力度更难控制；忽略长释放会吃声部。复音数同样影响单音之后的尾音：释放时间越长，声部被占得越久，和弦来时越容易偷音。也不要以为单音模式不能表达丰富内容，恰恰因为只有一条线，滑音时间、力度与连奏的细微控制更关键。分频式复音还容易被误当成普通复音，它的同音名不能重复是一条硬约束。

```image
{"src":"assets/images/prod-mono-and-poly.svg","alt":"单音与复音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Mono and Poly: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

先设成单音模式，滑音时间从零起点慢慢加大，弹一条三音旋律，听它从跳变变成滑唱。再开连奏，重听同一条旋律，确认音头只出现一次。然后切到复音模式，设一个较小的声部数作为起点，按住和弦逐个加音，数出声部耗尽的时刻。接着把释放时间拉长，重复和弦测试，观察偷音何时出现。最后把声部分给两层，重复测试，确认每层实际可用的声部数。每一步都记下可核对的现象，例如「第六个和弦音偷掉了第一个音的尾巴」。

## 具体案例

库里的 oga-000269 是单通道主奏，几乎不叠音，句子始终是一条单线，适合练单音线条的听法。oga-000143 的风琴同时按出六个音，厚和弦靠复音堆起来，适合数同时发声的音数。oga-000330 的钢琴、电钢琴与贝斯各自成声部，复音数被分给多层，适合观察声部分配。听这些例子时只关心声部行为，不要据文件名推断具体合成结构；数值以实际解析为准。

## 失败案例与排查

按现象回查，先确认模式，再看声部占用。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 和弦只响最后一个音 | 合成器处于单音模式 | 模式设置 | 切换到复音 |
| 尾巴突然消失 | 声部耗尽后被偷取 | 声部数与释放时间 | 增加声部或缩短释放 |
| 音高滑过头 | 滑音时间过长 | 滑音参数 | 缩短滑音时间 |
| 音头重复出现 | 连奏未开启 | 连奏设置 | 开启连奏 |
| 同音名无法叠加 | 分频式复音限制 | 复音类型 | 换用普通复音模式 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从盲听开始：听三条旋律，分别处于单音、单音加滑音、复音模式，说出各是哪一个，再核对设置。第二步是声部压力测试：在固定声部数下逐音加入和弦，预测第几个音会触发偷音，再试听验证。验收标准写具体：能解释声部数为什么会被释放尾音占用，能说明滑音与连奏的区别，能说出分频式复音的同音名限制。哪里容易错，就错在把复音数当和弦上限、以为单音简单、忽略长释放吃声部；这三点说清，本条即达标。

## 相关条目

进一步对照：[[glossary:portamento]]、[[instrument:minimoog]]、[[instrument:polysynth]]、[[period:modern]]。
:::

::: en
Why does a new key cut off the previous note on some synths, while others hold six? Mono and poly are not just specifications; they decide how a line is written and whether a long tail gets cut short.

```image
{"src":"assets/images/prod-mono-and-poly-en.svg","alt":"单音与复音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Mono and Poly: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should know a voice is one independently sounding unit in a synth, that a keypress claims a voice and releasing it frees the voice, and have seen a voice-count setting. The "what" is two ways of sounding: mono allows one note at a time, poly several. The "why" matters because the wrong mode breaks how a line is written — chords in mono yield only the last note, while a single line in poly loses glide and legato control. By the end you should answer: what the two modes are, why they affect arranging, how to hear voices running out, and where mistakes hide. All four tell you where to allocate voices.

## What makes it hard

A mono synth has one voice, so a new key takes over the previous note, and the player chooses whether it glides. A poly synth has several voices; a keypress claims a free one, and when none remain it steals the oldest or quietest. Voice count sets how many notes can sound together, and whether long releases are cut short. Octave-divider polyphony is another approach, deriving several notes from a few oscillators, but the same note name cannot repeat. The difficulty is that voices are finite: they are claimed by held keys and by unfinished release tails, so "eight voices" does not mean eight keys can always be held. Spreading voices across layers reduces each layer's share further.

## Inside the mechanism

A mono synth has one voice; a new key takes over, and glide time decides whether pitch slides or jumps. In legato mode the envelope is not retriggered, so the attack appears once. A poly synth claims a free voice per keypress; on release the voice enters its release stage and is not truly free until it ends. When all voices are busy, a new key steals the oldest or quietest, heard as a tail vanishing. A useful starting scale for voice count: four suits simple chords, eight suits ordinary pads, more are for layered scoring. The criterion for octave-divider polyphony is that the same note name cannot repeat, because divided pitches are fixed and two C4s cannot sound together. Separate these mechanisms and the long-release-eats-voices behaviour is explained.

## Knobs and ears

Mono suits bass and lead lines, written as a single thread; the glide between notes decides whether it sings or jumps. Poly suits chords and pads, and more voices pile up more low end. Voice stealing appears when releases are long, and the tail vanishes. In mono legato the envelope is not retriggered, so the attack appears once. Hold a long note and then play six notes in succession: in mono the earlier notes are cut off one by one and only the last line remains; in poly the six stack into a chord. Then lengthen the release and repeat, noticing when poly starts stealing — the point where tails are chopped is where voices run out.

## What the ear should catch

Hear a single-channel lead and notice that only one note sounds at any moment, with no chord at the changes. Then hear an organ chord and count the notes sounding together. Finally hear piano plus bass and decide whether polyphony is spent on layers or saved for chords. Judge glide separately: on a mono line, pitch sliding between notes means glide time is above zero; a direct jump means zero. Treat "how many notes sound at once" and "is there glide at changes" as two independent questions, or mono and poly blur into one sentence.

```audiolab
{"type": "instrument", "gm": "Lead 1 (square)", "synth": "reed", "phrase": ["A3", "C4", "E4", "A4"], "label": "Hear a single line, then imagine three notes at once", "label_en": "Hear a single line, then imagine three notes at once", "hint": "先听一次只响一个音的旋律，再想象三个音同时按下；单音的滑音与断句会立刻变成和弦的厚度","hint_en":"Hear one note at a time, then imagine three keys held together; the glide and phrasing of a mono line become the thickness of a chord"}
```

## Easy to get wrong

That voice count only limits chords; that mono is always simpler, when glide and dynamics are harder to control on a single line; that long releases do not consume voices. Voice count also affects tails after a mono-like passage: the longer the release, the longer a voice stays occupied, and the sooner a chord steals it. Nor is mono incapable of expression — with only one line, glide time, velocity and legato details matter more. Octave-divider polyphony is also easily mistaken for ordinary poly; its no-repeat rule is a hard constraint.

## Executable steps

Set mono mode and raise glide time from a zero starting point, playing a three-note line to hear it change from jump to sung slide. Enable legato and replay, confirming the attack appears once. Switch to poly, set a small voice count as a starting point, hold a chord and add notes one by one until voices run out. Then lengthen release and repeat, observing when stealing begins. Finally split voices across two layers and repeat to learn each layer's real count. Record a checkable observation per step, such as "the sixth chord note stole the first note's tail".

## A concrete case

In the library, oga-000269 is a single-channel lead with almost no doubling, always one line — good for mono listening. oga-000143 has an organ playing six notes together, with thick chords built from polyphony, suited to counting simultaneous notes. oga-000330 has piano, electric piano and bass as separate parts, with polyphony shared across layers, useful for observing allocation. Focus on voice behaviour and do not infer synthesis structure from file names; verify figures by parsing.

## Failure cases and checks

Work by symptom: mode first, voice occupancy second.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Chord sounds only its last note | Synth in mono mode | Mode setting | Switch to poly |
| Tail vanishes abruptly | Voice stolen when exhausted | Voice count and release time | Add voices or shorten release |
| Pitch slides too far | Glide time too long | Glide parameter | Shorten glide |
| Attack appears repeatedly | Legato off | Legato setting | Enable legato |
| Same note name will not double | Octave-divider limit | Polyphony type | Switch to ordinary poly |

## Exercises and acceptance: how to hear it and where it goes wrong

Start blind: hear three lines in mono, mono with glide, and poly, name each, then check the setting. Next, stress voices: at a fixed count, add chord notes one by one and predict which note triggers stealing, then verify by listening. Acceptance is concrete: you can explain why release tails occupy voices, distinguish glide from legato, and state the no-repeat rule of octave-divider polyphony. The places to go wrong are treating voice count as a chord ceiling, assuming mono is simple, and ignoring long releases eating voices. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:portamento]], [[instrument:minimoog]], [[instrument:polysynth]], [[period:modern]].
:::
