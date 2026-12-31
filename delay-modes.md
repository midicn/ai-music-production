---
id: delay-modes
site: prod
cat: A7
title: 延迟的三种走法
title_en: Three Delay Modes
summary: 单声道、立体声与乒乓如何摆放回声，反馈与滤波又改变了什么。
summary_en: How mono, stereo and ping-pong delays place repeats, and what feedback and loop filters do to them.
level: core
tags: [效果器, 延迟, 空间, 听感]
tags_en: [effects, delay, space, listening]
alias: [延迟, 回声, 乒乓延迟, 单声道延迟, 立体声延迟, delay, ping-pong]
links:
  - "[[glossary:delay]]"
  - "[[glossary:reverb]]"
  - "[[glossary:automation]]"
instances:
  - oga-000002 | 短乐句的音符素材，尚未施加乒乓延迟 | Short-phrase notes without ping-pong delay processing
  - oga-000011 | 重复织体参照，可另送延迟器检查反馈叠加 | Repeated texture that can be separately sent to a delay to check feedback
  - mutopia-001411 | 分解和弦的节拍参照，未添加附点八分回声 | Arpeggiated beat reference without added dotted-eighth echoes
sources:
  - Udo Zölzer, DAFX.
  - Sound On Sound, delay effects explained.
  - "https://en.wikipedia.org/wiki/Special:Search?search=Three%20Delay%20Modes · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
延迟不只是加个回声。单声道、立体声和乒乓把回声放在不同位置，决定它是填满中间还是把两侧推开。先想清楚要回声待在哪里，再选走法，比逐个模式试听更有效。

## 读者前提与学习目标

读这一条前，应已知道延迟时间可以用音符时值表示，也明白反馈让重复一次次衰减。不必推导延时公式，但要能听出回声在中间的拥挤感与左右跳动的区别。读完应能做到：按速度换算常用时值；在低反馈下听清第一遍重复；把处理后信号折成单声道检查抵消或过响。相关术语可回查 [[glossary:delay]] 与 [[glossary:reverb]]，自动化背景可回查 [[glossary:automation]]。

## 难在哪

延迟不只是「加个回声」。单声道、立体声与乒乓把回声放在不同位置，决定了它是填满中间，还是把两侧推开。

难点在于位置改变的不只是空间感，还有与主唱的冲突关系。单声道回声堆在中央，最容易和人声抢位置；立体声把回声分到两侧，中间让出来了，但折叠单声道时可能抵消；乒乓让回声左右交替，个性最强，用多了整首歌都在摇摆。选模式其实是选回声和主体的关系。

## 背后的机制

单声道只有一条延迟线，回声落在中央，最容易与主唱抢位置；立体声用两条时间略有差异的线，回声分居两侧；乒乓让反馈在左右之间交替，每次重复换边。反馈量决定重复次数，环路里的滤波让每次重复更暗。

单声道一条线，直观但拥挤；立体声两条时间略有差异的线，把回声分居两侧，也带来单声道兼容问题；乒乓把反馈在左右之间交替，每次重复换边，听感最有辨识度。反馈量决定重复能存活几次，环路里的滤波让每次重复更暗、更像远处的回声。理解这几条，就能按想要的回声位置选模式，而不是随机试。

```image
{"src":"assets/images/prod-delay-modes.svg","alt":"延迟的三种走法的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Three Delay Modes: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 按歌曲速度换算一个时值作为起点，再从低反馈开始。
2. 先在单声道模式下听清第一遍重复的位置，确认它是否与主体冲突。
3. 切换到立体声模式，听回声分居两侧后中间是否让出来。
4. 切到乒乓模式，确认重复左右交替是否服务于内容。
5. 逐步增加反馈，记录回声从清晰到堆成一片的临界点。
6. 把处理后信号折成单声道，检查是否抵消或过响，再回到立体声判断。

## 旋钮与耳朵

四分音符延迟时间为 60000/BPM 毫秒；120 BPM 时是 500 ms，八分音符为 250 ms，附点八分为 375 ms。先用低反馈听清第一遍重复，再增加回声数量，避免强回声盖住下一句。把处理后信号折成单声道，检查左右延迟叠加后是否变空或过响。

60000 除以 BPM 给出四分音符的毫秒数，这是换算的起点：120 BPM 下四分音符 500 ms、八分音符 250 ms、附点八分 375 ms。低反馈时先听清第一遍重复，再逐步增加数量，避免强回声盖住下一句。折叠单声道是必须做的一步：左右两侧略有时间差的信号叠加后可能变薄甚至抵消，也可能过响；只在立体声下判断会漏掉这个问题。时值与速度对齐是常用做法，但不是硬性规则，创意性错位也能成立。

## 具体案例

oga-000002 是短乐句的音符素材，尚未施加乒乓延迟，适合作为自己动手做对照的起点：把同一短句分别送进单声道和乒乓延迟，比较回声是堆在中间还是左右跳动，可按 ID 检索核对。

oga-000011 是重复织体参照，可另送延迟器检查反馈叠加；它本身不是带反馈处理的成品，因此不能用来宣称某种反馈量更好。mutopia-001411 是分解和弦的节拍参照，未添加附点八分回声，适合检验时值选择。三条素材都真实存在，都没有预设处理版本，比较需要自己完成。

## 耳朵要抓的点

放一段吉他短句，先听单声道回声与干声挤在中间，再切到乒乓，重复会从左跳到右。反馈加到 60% 以上，重复会堆成一片。

听模式差别时，注意力放在回声的位置：单声道在中间拥挤，乒乓左右交替。反馈推高到一定程度后，重复会堆成一片，失去节奏感；60% 只是一个常见的观察起点，具体临界点随素材变化。下面这段合成器短句注意短句之间的空隙，播放器没有乒乓延迟控件；可另将同一音频送入延迟器，检查回声是否占用这些空隙。

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"bowed","phrase":["A4","C5","E5","A5"],"label":"合成器短句","label_en":"Synthesizer phrase","hint":"注意短句之间留下的空隙。播放器没有乒乓延迟控件；可另将同一音频送入延迟器，检查回声是否占用这些空隙。","hint_en":"Notice gaps between phrases. There is no ping-pong delay control here; send the same audio to a delay separately and check where repeats fall."}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 以为乒乓一定更宽 | 折叠单声道后是否抵消或变空 | 检查兼容性，别只看立体声 |
| 认为延迟时值必须对齐速度 | 创作上是否需要错位 | 对齐是常用起点，不是硬性规则 |
| 把高反馈当混响 | 重复是否仍可数、是否堆成一片 | 降低反馈，用混响做密集空间 |
| 强回声盖住下一句 | 反馈是否过高、时值是否过长 | 降低反馈，缩短时值 |
| 中间与主唱拥挤 | 是否用了单声道延迟 | 换立体声或乒乓，让出中间 |
| 比较时响度不一致 | 是否匹配电平 | 匹配后再判断宽度和密度 |

## 容易弄错的

以为乒乓一定更宽；认为延迟时值必须与速度对齐；把高反馈当成混响。乒乓的个性来自左右交替，不是自动更宽；对齐速度是起点而非铁律，错位有时更符合创作意图；高反馈产生的是可数的重复堆积，混响是连续的密集空间，两者不能互换。

## 练习与验收标准

做三个练习。第一，以 120 BPM 为例换算四分、八分、附点八分的毫秒数，确认自己掌握 60000/BPM 的用法。第二，取同一短句分别用单声道、立体声和乒乓处理，在低反馈下听回声位置，再折叠单声道检查兼容性。第三，逐步提高反馈，记录回声从清晰到堆成一片的临界点，并说明它和混响的区别。

验收标准是：能用两句话区分三种模式摆放回声的方式；能在低反馈下听清第一遍重复；能主动折叠单声道检查延迟是否抵消或过响。做到这三点，延迟模式就从名字上的区别变成了有依据的选择。
:::

::: en
Delay is not just adding an echo. Mono, stereo and ping-pong place repeats differently, deciding whether they fill the centre or open the sides. Decide where you want the echoes to sit before auditioning modes, and the choice becomes much easier.

```image
{"src":"assets/images/prod-delay-modes-en.svg","alt":"延迟的三种走法的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Three Delay Modes: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that delay time can be expressed as a note value and that feedback makes repeats decay over successive passes. You need not derive the timing formula, but you should hear the crowding of centred echoes versus the side-to-side jump. By the end you should be able to: convert note values from tempo; hear the first repeat clearly at low feedback; and fold the result to mono to check cancellation or excessive level. Revisit [[glossary:delay]] and [[glossary:reverb]] for terminology, and [[glossary:automation]] for background.

## Where it gets hard

Delay is not just adding an echo. Mono, stereo and ping-pong place repeats differently, and that placement decides whether they fill the centre or open the sides.

The difficulty is that placement changes not only space but also the conflict with the lead. Mono echoes crowd the centre and compete with the vocal; stereo moves them to the sides, freeing the middle but risking cancellation on mono fold-down; ping-pong alternates sides with the strongest character, and overuse makes a whole song sway. Choosing a mode is really choosing the echoes' relationship to the main part.

## The mechanism

Mono uses one delay line, so repeats sit in the middle and compete with the lead. Stereo uses two lines with slightly different times, placing repeats on opposite sides. Ping-pong alternates feedback between left and right, so every repeat changes side. Feedback sets how many repeats survive, and filters in the loop make each one darker.

Mono is one line, direct but crowded; stereo uses two slightly different lines placing echoes on opposite sides and introducing mono-compatibility issues; ping-pong alternates feedback left and right, making each repeat swap sides with the most recognisable character. Feedback sets how many repeats survive, and loop filters make each darker, more like a distant echo. With these in mind, choose a mode by where you want the echoes rather than by random auditioning.

## Actionable steps

1. Convert a note value from the song tempo as a starting point, and begin at low feedback.
2. In mono mode, hear where the first repeat sits and whether it conflicts with the main part.
3. Switch to stereo and hear whether the middle opens as echoes move to the sides.
4. Switch to ping-pong and confirm whether side-alternating repeats serve the content.
5. Increase feedback gradually, noting where repeats go from clear to a wash.
6. Fold the result to mono and check for cancellation or excessive level, then return to stereo.

## Knobs and ears

A quarter-note delay lasts 60000/BPM milliseconds: at 120 BPM this is 500 ms, with an eighth at 250 ms and a dotted eighth at 375 ms. Begin with low feedback to hear the first repeat clearly, then add repeats without masking the next phrase. Fold the result to mono and check for cancellation or excessive level.

60000 divided by BPM gives the quarter note in milliseconds as a starting point: at 120 BPM, quarter is 500 ms, eighth 250 ms, dotted eighth 375 ms. At low feedback, hear the first repeat clearly before adding more, so a strong echo does not cover the next phrase. Mono fold-down is mandatory: signals with slightly different times on left and right can thin out or cancel when summed, or become too loud; judging only in stereo misses this. Aligning note value to tempo is common but not a hard rule; creative offsets can work too.

## Concrete cases

oga-000002 is short-phrase notes without ping-pong delay, a starting point for your own comparison: send the same phrase through mono and ping-pong delay and compare whether echoes crowd the centre or jump between sides. It can be checked by ID.

oga-000011 is a repeated texture that can be separately sent to a delay to check feedback build-up; it is not a finished processed product, so it cannot support a claim about one feedback amount. mutopia-001411 is an arpeggiated beat reference without dotted-eighth echoes, suited to checking note-value choice. All three are real entries without pre-made processed versions, so the comparison must be built yourself.

## What the ear should catch

Play a short guitar phrase, first with mono repeats crowding the centre, then switch to ping-pong and hear them jump left and right. Push feedback past 60 percent and the repeats pile into a wash.

When comparing modes, focus on where the echoes sit: mono is crowded in the middle, ping-pong alternates sides. Past a certain feedback level repeats pile into a wash and lose their rhythm; 60 percent is a common observation starting point, not the exact threshold for every source. The synthesizer phrase below trains you to notice gaps between phrases; there is no ping-pong delay control here, so send the same audio to a delay separately and check where repeats fall.

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"bowed","phrase":["A4","C5","E5","A5"],"label":"Synthesizer phrase","label_en":"Synthesizer phrase","hint":"Notice gaps between phrases. There is no ping-pong delay control here; send the same audio to a delay separately and check where repeats fall.","hint_en":"Notice gaps between phrases. There is no ping-pong delay control here; send the same audio to a delay separately and check where repeats fall."}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Ping-pong assumed always wider | Whether mono fold cancels or thins | Check compatibility; do not judge in stereo only |
| Note value assumed to require tempo lock | Whether creative offset is wanted | Alignment is a common start, not a hard rule |
| High feedback treated as reverb | Whether repeats are countable or a wash | Lower feedback; use reverb for dense space |
| Strong echoes cover the next phrase | Feedback too high, value too long | Lower feedback, shorten the note value |
| Centre crowded with the lead | Mono delay in use? | Switch to stereo or ping-pong to free the middle |
| Loudness differs between comparisons | Levels matched? | Match levels before judging width and density |

## Easy to get wrong

That ping-pong is always wider; that delay time must match the tempo; that high feedback is the same as reverb. Ping-pong's character comes from side alternation, not automatic width; tempo alignment is a starting point, not a rule, and offsets may suit the creative intent; high feedback produces countable repeat build-up while reverb is dense continuous space, and the two cannot substitute.

## Exercises and acceptance criteria

Run three exercises. First, at 120 BPM convert quarter, eighth and dotted eighth to milliseconds to confirm the 60000/BPM method. Second, send the same phrase through mono, stereo and ping-pong, listen to echo placement at low feedback, then fold to mono to check compatibility. Third, raise feedback gradually and note where repeats go from clear to a wash, explaining the difference from reverb.

The acceptance criteria are these: you can distinguish the three modes' echo placement in two sentences; you can hear the first repeat clearly at low feedback; and you proactively fold to mono to check cancellation or excessive level. Reach that point and delay modes turn from name-level differences into informed choices.
:::
