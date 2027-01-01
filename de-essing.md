---
id: de-essing
site: prod
cat: A6
title: 齿音处理
title_en: De-essing
summary: 齿音不是一律削掉，只压住过量的那几下，辅音还得留下。
summary_en: De-essing removes only the few excessive sibilants; the consonants still have to survive.
level: standard
tags: [混音, 人声, 齿音, 动态]
tags_en: [mixing, vocal, sibilance, dynamics]
alias: [去齿音, 齿音, de-esser]
links:
  - "[[glossary:de-esser]]"
  - "[[glossary:eq]]"
  - "[[instrument:voice]]"
  - "[[period:romantic]]"
instances:
  - openscore-000007 | 法语歌曲的音符参照，不包含字头与气声的录音（C1） | French-song notes without recorded consonant attacks or breath (C1)
  - openscore-000021 | 歌曲旋律参照，不含压制齿音前后的音频（C1） | Song-melody reference without before-and-after de-essing audio (C1)
  - openscore-000024 | 高音声部参照，不能把音符泛音当成真实擦音（C1） | High vocal-part notes; their harmonics are not recorded sibilants (C1)
sources:
  - "https://www.fabfilter.com/help/pro-ds/using/advancedcontrols"
  - Bobby Owsinski, The Mixing Engineer's Handbook, vocal sibilance and de-essing.
  - David Gibson, The Art of Mixing, vocal consonant preservation.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
齿音处理的目标是保住歌词，而不是消灭高频。近距离拾音与明亮话筒会把擦音放大，压缩之后更跳，但如果用均衡把这一带整体切掉，歌词会发闷、唇齿音消失，人声像隔着一层布。

## 读者前提与学习目标

读这一条前，应已知道均衡是静态地改变频段能量，而动态处理只在超过条件时才动手，也明白擦音承载部分词义。不必记住某个固定频率，但要能在整段歌词里标出刺耳位置。读完应能做到：判断问题是少数音节还是每个字；比较片段增益、宽带与分频三种做法；在匹配电平下听处理后是否伤到相邻元音。术语可回查 [[glossary:de-esser]] 与 [[glossary:eq]]，人声背景可回查 [[instrument:voice]]。

## 问题

近距离拾音与明亮麦克风会把五到八千赫兹的擦音放大，压缩之后更跳。有人用均衡把这一带整体切掉，结果歌词发闷，唇齿音消失，人声像隔着一层布。

五到八千赫兹是常见起点区间，不是硬边界。问题分两种：只有少数音节刺耳，说明是局部过量，适合动态处理；每个字都刺，说明是话筒距离、增益或声音本身的问题，继续加去齿音只会让歌词越来越糊。先判断属于哪一种，再决定动什么，比直接上工具更重要。

## 目标与判断

只压过量的那几下，不动正常的辅音。判断时连续听整段歌词，标记每次刺耳的位置；若刺耳只出现在少数音节，用动态处理；若每个字都刺，先查麦克风距离与增益，而不是继续加去齿音。压完后辅音仍要能分辨词义。

判断的关键是把刺耳点标出来，看它们的分布。集中在几个音节，是局部问题；均匀分布在整句，是系统问题。局部问题用动态处理，系统问题回到拾音环节。压完之后要做一次词义测试：遮住文字听，看辅音是否还足以分辨词义。听不清就说明处理过头，哪怕刺耳感消失了也不算成功。

```image
{"src":"assets/images/prod-de-essing.svg","alt":"齿音处理的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for De-essing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 取一段实际人声音频，确认它含有歌词发音与擦音。
2. 连续听整段歌词，标出每次刺耳的位置，统计是少数还是普遍。
3. 用检测监听定位实际擦音，避免把音符泛音当成辅音。
4. 比较片段增益、宽带模式与分频模式三种做法。
5. 选择能让整句发音自然的方式，限制最大衰减，起点宁可保守。
6. 在匹配电平下听整句，确认没有为一个 s 损伤相邻元音。

## 做法

先用检测监听定位实际擦音，再比较片段增益、宽带或分频模式。选择能让整句发音自然的方式，并限制最大衰减。不要仅凭人声性别预设频率，也不要把宽带模式限定为极端情况；算法和输入差异会改变结果。处理后在匹配电平下听整句，防止为了消除一个s音而损伤相邻元音。

按性别预设频率是常见捷径，但声音差异和话筒差异会改变擦音位置，预设只能当起点。宽带模式不必只留给极端情况，它在某些单人声上反而自然；分频模式也不是默认更安全，它可能损伤高频细节。哪种都要试。最大衰减的作用是设上限，防止一次压得过狠。匹配电平的比较尤其重要，否则变轻的版本会被误判为更干净。

## 具体案例

openscore-000007 是法语歌曲的音符参照，不包含字头与气声的录音，因此无法直接检验齿音处理；它的用途是作为旋律参照，真正的判断要用带擦音的演唱录音，可按 ID 检索核对。

openscore-000021 是歌曲旋律参照，不含压制齿音前后的音频，所以不能拿它宣称某次处理有效；适合当作测试材料，自己另做前后对照。openscore-000024 是高音声部参照，不能把音符泛音当成真实擦音——高音音符的频率高，不等于存在语言擦音。三条素材都真实存在，都属于音符数据，都不构成齿音处理的证据。

## 听什么

在同一段实际人声音频中，比较旁通与处理后的s、sh及相邻元音，检查是否含混或过暗。高音音符的频率高，不等于存在语言擦音；判断应针对实际发音而不是音符音区。

比较时盯住 s、sh 和它们相邻的元音：擦音变软而元音不受影响，才是成功；元音被一起压暗，说明处理伤到了词义。下面这段高音区旋律参照没有歌词发音，也没有去齿音处理，它提醒我们音符与擦音是两种现象。

```audiolab
{"type":"instrument","gm":"Voice Oohs","synth":"vocal","phrase":["A4","E5","A5"],"label":"高音区旋律参照","label_en":"High-register melody reference","hint":"高音区音符与歌词擦音是不同现象。本段没有歌词发音，也没有去齿音处理。","hint_en":"High notes and sibilant consonants are different phenomena. This block contains neither lyric pronunciation nor de-essing."}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 以为去齿音等于切高频 | 是否用了静态均衡整体切 | 改用动态处理，只压过量部分 |
| 以为所有齿音都必须消掉 | 正常辅音是否也被处理 | 保留辅音，只压过量的几下 |
| 以为压得越多越安全 | 歌词是否发糊 | 降低最大衰减，回到整句重听 |
| 只凭性别预设频率 | 实际擦音位置是否吻合 | 用检测监听重新定位 |
| 把宽带模式限定为极端情况 | 是否没试过宽带 | 在素材上实际比较三种模式 |
| 把高音泛音当擦音 | 是否有真实歌词发音 | 换用带擦音的实际演唱音频 |

## 常见误解

以为去齿音等于切高频；以为所有齿音都必须消掉；以为压得越多越安全。把动态问题当静态频段问题处理，就会丢掉承载词义的辅音；把安全性等同于处理量，则会让歌词越来越含混。

还有一种误解认为高音区天然多擦音，于是对高音声部一律加重处理。高音音符的泛音和语言擦音是不同现象，前者是音色，后者是辅音，必须针对实际发音判断。

## 练习与验收标准

做三个练习。第一，取一句带擦音的演唱，连续听并标出刺耳位置，判断是少数音节还是每个字。第二，分别用片段增益、宽带和分频模式处理同一句，在匹配电平下比较，记录哪种最自然。第三，故意把宽带模式的最大衰减推高，找出歌词开始发糊的临界点。

验收标准是：能说清去齿音与切高频的区别；能在处理后确认辅音仍可辨；能判断某个刺耳问题该回到拾音环节还是用动态处理。做到这三点，齿音处理就从固定套路变成了按素材判断的工作。
:::

::: en
The goal of de-essing is to preserve the lyric, not to erase high frequencies. Close miking and a bright microphone lift fricatives, and compression makes them jump further. But cutting the whole region with EQ leaves the lyric muffled, the consonants gone, and the voice sounding as if it sits behind cloth.

```image
{"src":"assets/images/prod-de-essing-en.svg","alt":"齿音处理的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for De-essing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that EQ changes a band's energy statically while dynamic processing only acts when a condition is met, and that fricatives carry part of the meaning. You need not memorise a fixed frequency, but you should mark stinging spots across a full lyric. By the end you should be able to: tell whether the problem is a few syllables or every word; compare clip gain, wide-band and split-band approaches; and check at matched level whether neighbouring vowels suffered. Terminology can be revisited via [[glossary:de-esser]] and [[glossary:eq]], vocal background via [[instrument:voice]].

## The problem

Close miking and a bright microphone lift fricatives between five and eight thousand hertz, and compression makes them jump further. Cutting that whole region with EQ leaves the lyric muffled, the consonants gone, and the voice sounding as if it sits behind cloth.

Five to eight kilohertz is a common starting range, not a hard boundary. Two cases exist: if only a few syllables sting, it is a local excess suited to dynamic control; if every word stings, the cause is microphone distance, gain or the voice itself, and more de-essing only makes the lyric mushier. Decide which case first, then choose the tool.

## Goal and judgement

Suppress only the few excessive hits and leave normal consonants intact. Listen through a full verse and mark every piercing moment. If only a few syllables sting, use dynamic control. If every word stings, check microphone distance and gain before adding more de-essing. After processing, consonants must still carry the meaning of the words.

The key is to mark the stinging points and look at their distribution. Concentrated in a few syllables is a local problem; spread evenly is a systemic one. Local problems take dynamic control; systemic ones go back to the microphone. After processing, run a meaning test: listen with the text hidden and see whether consonants still carry the words. If you cannot understand it, the processing went too far even if the harshness is gone.

## Actionable steps

1. Take a passage of real vocal audio and confirm it contains lyric pronunciation and fricatives.
2. Listen through the full lyric, mark each stinging spot and count whether it is few or widespread.
3. Locate actual sibilance with detector audition, avoiding note harmonics.
4. Compare clip gain, wide-band and split-band approaches.
5. Choose the one that keeps the phrase natural, limit maximum reduction and start conservatively.
6. Listen at matched level to confirm no s damaged a neighbouring vowel.

## Method

Locate actual sibilance with detector audition, then compare clip gain, wide-band and split-band modes. Choose natural phrase-level pronunciation and limit maximum attenuation. Do not set frequency solely from singer gender or reserve wide-band mode for extreme cases; algorithm and input matter. Loudness-match the full phrase and ensure that treating one s does not damage neighbouring vowels.

Presetting frequency from gender is a common shortcut, but voice and microphone differences move sibilance, so a preset is only a starting point. Wide-band mode need not be reserved for extremes; on some single vocals it sounds more natural. Split-band mode is not automatically safer, since it can harm top detail. Try all of them. Maximum reduction is a ceiling preventing one hit from being over-pressed. Level-matched comparison matters especially, or the quieter version will be misjudged as cleaner.

## Concrete cases

openscore-000007 is French-song notes without recorded consonant attacks or breath, so it cannot directly test de-essing; its use is as a melody reference, and real judgement requires a sung recording with fricatives. It can be checked by ID.

openscore-000021 is a song-melody reference without before-and-after de-essing audio, so it cannot support a claim that a treatment worked; use it as test material and build your own comparison. openscore-000024 is high vocal-part notes, and their harmonics must not be mistaken for real sibilance — a high note's frequency does not imply a consonantal fricative. All three are real entries of note data, none of which constitutes evidence about de-essing.

## What to listen for

Compare s, sh and neighbouring vowels in bypassed and processed versions of the same vocal audio, checking intelligibility and dulling. A high musical note does not by itself contain a sibilant consonant; judge the pronunciation rather than register.

Watch s and sh against their adjacent vowels: a softened fricative with untouched vowels is success; vowels dulled along with it means the processing hurt meaning. The high-register melody below has no lyric pronunciation and no de-essing; it is a reminder that notes and fricatives are different phenomena.

```audiolab
{"type":"instrument","gm":"Voice Oohs","synth":"vocal","phrase":["A4","E5","A5"],"label":"High-register melody reference","label_en":"High-register melody reference","hint":"High notes and sibilant consonants are different phenomena. This block contains neither lyric pronunciation nor de-essing.","hint_en":"High notes and sibilant consonants are different phenomena. This block contains neither lyric pronunciation nor de-essing."}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| De-essing mistaken for a high cut | Whether a static EQ cut the whole band | Use dynamic control on excess only |
| Every sibilant assumed removable | Whether normal consonants were treated too | Keep consonants, press only the few excess hits |
| More reduction assumed safer | Whether the lyric turned mushy | Lower maximum reduction, recheck the phrase |
| Frequency preset from gender alone | Whether real sibilance matches | Relocate with detector audition |
| Wide-band reserved for extremes | Whether wide-band was never tried | Compare all three modes on the material |
| Note harmonics mistaken for sibilance | Whether real lyric pronunciation exists | Use actual sung audio with fricatives |

## Common misconceptions

That de-essing means cutting highs; that every sibilant must disappear; that more reduction is always safer. Treating a dynamic problem as a static band problem loses consonants that carry meaning, and equating safety with amount makes the lyric mushier.

Another misconception assumes high registers naturally carry more sibilance and so applies heavier treatment to high parts. A high note's harmonics and a consonantal fricative are different phenomena — one is timbre, the other consonants — and judgement must follow actual pronunciation.

## Exercises and acceptance criteria

Run three exercises. First, take a sung phrase with fricatives, mark stinging spots across the full lyric and decide whether they are few or widespread. Second, treat the same phrase with clip gain, wide-band and split-band, compare at matched level and note which sounds most natural. Third, deliberately push wide-band reduction high and find the point where the lyric turns mushy.

The acceptance criteria are these: you can state the difference between de-essing and cutting highs; you can confirm consonants remain intelligible after processing; and you can decide whether a stinging problem belongs at the microphone or in dynamic control. Reach that point and de-essing turns from a fixed routine into material-driven work.
:::
