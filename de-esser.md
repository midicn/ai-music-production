---
id: de-esser
site: prod
cat: A7
title: 去齿音器
title_en: The De-esser
summary: 只盯住齿音频段，压掉刺耳的 s 而不压扁整个字。
summary_en: Watching only the sibilant band, so a sharp s softens without flattening the whole word.
level: standard
tags: [效果器, 动态, 齿音, 人声]
tags_en: [effects, dynamics, sibilance, vocal]
alias: [去齿音器, 消齿音, 齿音控制, de-esser, desser]
links:
  - "[[glossary:eq]]"
  - "[[glossary:compressor]]"
  - "[[instrument:popular-voice]]"
instances:
  - mutopia-000546 | 艺术歌曲旋律的MIDI参照，不含德语辅音的实际演唱 | Art-song MIDI melody without actual sung German consonants
  - mutopia-000004 | 英语歌曲的音符参照，不能直接检验齿音压制 | English-song notes that do not directly test de-essing
  - mutopia-000038 | 合唱声部叠置参照，不包含真实声部的齿音累积 | Layered choral parts without recorded accumulation of sibilance
sources:
  - "https://www.fabfilter.com/help/pro-ds/using/advancedcontrols"
  - Udo Zölzer, DAFX.
  - Huber and Runstein, Modern Recording Techniques, vocal processing chapter.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
去齿音器看着简单，实际很容易用过头：本想柔化几下刺耳的擦音，结果整句歌词变得含混，好像隔着一层布。问题不在工具本身，而在于没有先分清哪几下真的过量，以及检测器听到的频段和被衰减的频段是否一致。

## 读者前提与学习目标

读这一条前，应已知道压缩器是按阈值对超过部分的信号做衰减，也明白擦音是短促而集中的高频能量。不必记住某个固定频率区间，但要能用检测监听定位实际擦音。读完应能做到：说清目标频带为什么随声音、语言、话筒和处理链变化；在整句歌词上判断处理是否过度；区分宽带、分频和动态 EQ 三种处理方式。相关术语可回查 [[glossary:eq]] 与 [[glossary:compressor]]，人声音色背景可回查 [[instrument:popular-voice]]。

## 要解决的事

去齿音器对短促、过强的擦音进行动态衰减。目标频带随声音、语言、话筒和处理链变化，不只限于某个固定的5–10 kHz区间。需要控制的是相对句子过于突出的部分，而非消除正常辅音。

5–10 kHz 是常见的起点区间，不是边界：不同语言、不同发声方式和不同话筒会把擦音能量搬到别处。判断的标准不是某个频段有没有能量，而是那几下擦音是否相对整句过于突出。正常辅音承载词义，必须留下；只有过量的部分才该被压。把目标定成消除擦音，等于把歌词一起抹掉。

## 背后的机制

检测器先判断何时需要衰减，实际处理可作用于全频信号、分频后的高频带，或特定动态EQ频段。检测频率不一定等于被衰减频带。宽带模式在单人声上也可能自然，分频模式也可能损伤高频细节，两者都应结合原素材比较。

检测器相当于一只盯着特定频段的耳朵，它决定何时动手；处理路径则决定动哪里。两者可以不同：检测一个频段、衰减另一个频段是常见设计。宽带模式在触发时压住整个信号，单人声上未必不自然；分频模式只压高频带，但也可能损伤空气感和高频细节。哪一种更好没有通用答案，要在原素材上做旁通比较，并匹配响度。

```image
{"src":"assets/images/prod-de-esser.svg","alt":"去齿音器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The De-esser: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 循环一句有问题的真实人声，确认它含有实际擦音，而不是只有音符数据。
2. 用检测监听定位擦音出现的位置，记下它们相对整句是否真的过量。
3. 设置阈值与最大衰减，起点宁可保守，先让少量衰减发生。
4. 回到整句，确认正常辅音、元音和气息仍然连贯。
5. 分别试宽带、分频和动态 EQ 模式，在匹配响度下比较。
6. 若只有个别极端音节有问题，考虑用片段增益单独处理，而不是全局压低。

## 旋钮与耳朵

先循环一句有问题的真实人声，使用检测监听定位擦音，再调阈值与最大衰减。回到整句确认正常辅音、元音和气息仍连贯。需要的启动、释放和衰减量依算法与素材而定，过强处理会使发音含混；先用片段增益处理个别极端音节也是可选方法。

阈值越低，触发越频繁，但并不因此更安全：把正常辅音也压下去，歌词就会发糊。最大衰减决定一次能压多少，过强会让 s 消失而不只是变软。启动和释放因算法而异，要结合素材试。片段增益适合处理孤立的极端音节，它只动那一下的能量，不影响整句的动态；全局去齿音则应保留给确实反复出现的问题。把两种手段分开，能避免过度处理。

## 具体案例

mutopia-000546 是艺术歌曲旋律的 MIDI 参照，不含德语辅音的实际演唱，因此不能直接用来调去齿音器；它的用途是作为音高和歌词的参照，真正需要的是另找一段带擦音的演唱录音，可按 ID 检索核对。

mutopia-000004 是英语歌曲的音符参照，不能直接检验齿音压制；mutopia-000038 是合唱声部叠置参照，不包含真实声部的齿音累积。三条素材都在提醒同一件事：音符数据没有辅音发音。把它们当测试材料会得出错误结论，正确的做法是取得带擦音的真实或合成人声音频，并在处理前后做旁通比较。

## 耳朵要抓的点

在女高音与钢琴的段落里先关掉去齿音器，记住 s 刺耳的位置，再打开并逐渐加深。齿音应该变软，但字头仍要清楚。换到合唱，注意不要把所有高频都压暗。

判断时盯住字的起头：s 变软而字头清楚，说明处理到位；字头发糊或整体变暗，说明过了。下面这段合唱音色参照并不发出真实歌词辅音，齿音判断须用带擦音的真实或实际合成人声音频，并检查处理旁通。

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"vocal","phrase":["A3","E4","A4","E4","A3"],"label":"合唱音色参照","label_en":"Choir-timbre reference","hint":"合成合唱不发出真实歌词辅音。齿音判断须用带擦音的真实或实际合成人声音频，并检查处理旁通。","hint_en":"A choir preset does not pronounce real lyric consonants. Evaluate sibilance with actual recorded or synthesized vocal audio and compare bypass."}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 以为阈值越低越安全 | 正常辅音是否也被压下 | 提高阈值，只让过量部分触发 |
| 歌词发糊、字头含混 | 衰减量是否过大 | 降低最大衰减，回到整句重听 |
| 整体高频变暗 | 是否误把去齿音当切高频 | 缩小频段，检查分频模式设置 |
| 以为能修掉所有刺耳感 | 刺耳来源是否真的是擦音 | 分别排查擦音、均衡与失真 |
| 检测频段与衰减频段混淆 | 两者设置是否不同 | 按处理器说明核对两条路径 |
| 比较时响度不一致 | 是否匹配电平 | 匹配后再判断软硬 |

## 容易弄错的

以为去齿音器只对人声有用；以为阈值越低越安全；以为它能把所有刺耳感都修掉。齿音控制确实常用于人声，但任何带擦音的素材都可能用到；刺耳也可能来自均衡或失真，去齿音器不是万能修音工具。

## 练习与验收标准

做三个练习。第一，取一句带擦音的真实演唱，先用检测监听标出刺耳位置，再以保守阈值加入处理，记录 s 变软而字头仍清楚的起点。第二，逐步加大衰减，找出歌词开始发糊的临界点，确认这就是过量的边界。第三，分别用宽带、分频和动态 EQ 处理同一句，在匹配响度下比较，写出各自对高频细节的影响。

验收标准是：能说清目标频带为何不能写死；能用检测监听区分过量擦音和正常辅音；能在处理后确认字头仍可辨。做到这三点，去齿音器就从凭感觉降高频变成了有明确边界的动态工具。
:::

::: en
A de-esser looks simple and is easy to overdo: you mean to soften a few harsh fricatives and the whole lyric turns muddy, as if behind cloth. The fault is not in the tool but in failing to decide which hits are truly excessive and whether the detector's band matches the band being attenuated.

```image
{"src":"assets/images/prod-de-esser-en.svg","alt":"去齿音器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The De-esser: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that a compressor attenuates signal above a threshold, and that sibilance is brief, concentrated high-frequency energy. You need not memorise a fixed frequency range, but you should locate real sibilance with detector audition. By the end you should be able to: explain why the target band varies with voice, language, microphone and chain; judge on a full phrase whether processing went too far; and distinguish wide-band, split-band and dynamic-EQ approaches. Revisit [[glossary:eq]] and [[glossary:compressor]] for terminology, and [[instrument:popular-voice]] for vocal background.

## The problem to solve

A de-esser dynamically attenuates brief, excessive sibilance. The relevant band depends on voice, language, microphone and processing rather than one fixed 5–10 kHz range. Control what protrudes from the phrase without removing normal consonants.

The 5 to 10 kHz range is a common starting point, not a boundary: language, phonation and microphone can move fricative energy elsewhere. The test is not whether a band contains energy but whether those few hits protrude from the phrase. Normal consonants carry meaning and must survive; only the excessive part should be pressed down. Making the goal eliminate sibilance amounts to erasing the lyric with it.

## The mechanism

A detector decides when attenuation is needed; processing may affect the full signal, a split high band or a dynamic-EQ band. The detection band need not be the attenuated band. Wide-band processing can sound natural on a single vocal, while split-band processing can still harm high-frequency detail; compare both on the source.

The detector is an ear watching a band, deciding when to act; the processing path decides where to act. The two can differ — detecting one band and attenuating another is a common design. Wide-band mode presses the whole signal when triggered and may not sound unnatural on one voice; split-band mode presses only highs but can damage air and top detail. Neither is universally better, so compare on the source with matched loudness.

## Actionable steps

1. Loop a problematic vocal phrase and confirm it contains real sibilance, not just note data.
2. Use detector audition to locate sibilance and note whether it truly protrudes from the phrase.
3. Set threshold and maximum reduction, starting conservatively so only a little attenuation occurs.
4. Return to the full phrase and check that consonants, vowels and breaths stay connected.
5. Try wide-band, split-band and dynamic-EQ modes, comparing at matched loudness.
6. If only isolated extreme syllables are at fault, consider clip gain on those syllables instead of global reduction.

## Knobs and ears

Loop a problematic vocal phrase, use detector audition to locate sibilance, then set threshold and maximum reduction. Return to the full phrase and check consonants, vowels and breaths. Timing and reduction depend on algorithm and source; excessive treatment obscures pronunciation. Clip gain is also an option for isolated extreme syllables.

A lower threshold triggers more often but is not automatically safer: pressing normal consonants down makes the lyric mushy. Maximum reduction sets how far one hit can be pushed; too much makes an s vanish rather than soften. Attack and release vary by algorithm and must be tried with the material. Clip gain suits isolated extreme syllables because it changes only that moment's energy without touching the phrase's dynamics; global de-essing should be reserved for problems that recur. Keeping the two separate prevents over-processing.

## Concrete cases

mutopia-000546 is an art-song MIDI melody without actual sung German consonants, so it cannot be used to tune a de-esser; its use is as a pitch and lyric reference, and what you need is a separate recording with real fricatives. It can be checked by ID.

mutopia-000004 is English-song notes that cannot directly test de-essing, and mutopia-000038 is layered choral parts without recorded accumulation of sibilance. All three carry the same reminder: note data has no consonant pronunciation. Using them as test material yields wrong conclusions; the right move is to obtain real or synthesized vocal audio with fricatives and compare bypass against processed.

## What the ear should catch

On a soprano with piano, bypass the de-esser and remember where the s bites, then engage it and deepen gradually. The s should soften while the word stays clear. On a choir, take care not to dull the whole top end.

Watch the start of the word: a softened s with a clear attack means the setting is right; a mushy onset or an overall darker sound means it went too far. The choir preset below does not pronounce real lyric consonants, so evaluate sibilance with actual recorded or synthesized vocal audio and compare bypass.

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"vocal","phrase":["A3","E4","A4","E4","A3"],"label":"Choir-timbre reference","label_en":"Choir-timbre reference","hint":"A choir preset does not pronounce real lyric consonants. Evaluate sibilance with actual recorded or synthesized vocal audio and compare bypass.","hint_en":"A choir preset does not pronounce real lyric consonants. Evaluate sibilance with actual recorded or synthesized vocal audio and compare bypass."}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Lower threshold assumed safer | Whether normal consonants are also pressed | Raise threshold so only excess triggers |
| Lyric mushy, word attacks unclear | Reduction too large | Lower maximum reduction, recheck the phrase |
| Overall top end darkened | De-essing mistaken for a high cut | Narrow the band, check split-band settings |
| Assumed to fix all harshness | Whether harshness is really sibilance | Check sibilance, EQ and distortion separately |
| Detection and attenuation bands confused | Whether the two settings differ | Check both paths per the processor's manual |
| Loudness differs between comparisons | Levels matched? | Match levels before judging softness |

## Easy to get wrong

That a de-esser is only for vocals; that a lower threshold is always safer; that it can remove every harsh sound. Sibilance control is common on vocals, but any fricative-bearing source may need it; harshness can also come from EQ or distortion, and a de-esser is not a universal fix.

## Exercises and acceptance criteria

Run three exercises. First, take a sung phrase with fricatives, mark the stinging spots with detector audition, then add processing at a conservative threshold and note the starting point where s softens but attacks remain clear. Second, raise reduction until the lyric starts to mush, confirming the boundary of excess. Third, treat the same phrase with wide-band, split-band and dynamic EQ, compare at matched loudness and note each one's effect on top detail.

The acceptance criteria are these: you can explain why the target band cannot be fixed; you can distinguish excessive sibilance from normal consonants with detector audition; and you can confirm after processing that word attacks remain intelligible. Reach that point and the de-esser turns from a guessy high-cut into a dynamic tool with clear limits.
:::
