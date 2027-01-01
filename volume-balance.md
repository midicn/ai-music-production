---
id: volume-balance
site: prod
cat: A6
title: 音量平衡
title_en: Level Balance
summary: 确定声部前后关系，用可重复的对照调整静态平衡与段落变化
summary_en: Set the relationship between parts and compare static balance and section changes
level: standard
tags: [混音, 音量, 平衡, 推子]
tags_en: [mixing, level, balance, faders]
alias: [音量平衡, 推子, 静态平衡, volume balance, fader]
links:
  - "[[glossary:bus]]"
  - "[[glossary:automation]]"
  - "[[instrument:voice]]"
  - "[[instrument:drum-kit]]"
instances:
  - openscore-000008 | 舒伯特《魔王》的谱面参照，声部可在工程中另行分配 | Score reference for Schubert’s Erlkönig; parts can be assigned separately in a session
  - oga-000000 | 游戏音乐素材参照，不预设其轨道数或混音平衡 | Game-music material without an assumed track count or mix balance
  - groove-000002 | 鼓组 MIDI 参照，可在自己的鼓音源中调整各件关系 | Drum MIDI for testing relative instrument levels in your own drum source
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, fader balance chapter.
  - David Gibson, The Art of Mixing, visual mapping of level and pan.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能在 DAW 里把不同声部分到可独立调节的轨道，关闭会明显改变响度的处理，并保存两个版本的平衡做对照。不需要先学混音美学，但要知道推子只安排声部之间的关系，不负责编曲、均衡或动态处理。读完你应该能说明：为什么不存在"占混音八成"的固定比例；如何建立一版可回退的静态平衡；以及在一段完整音乐里，靠什么可重复的比较判断主线是否更清楚、其他声部有没有被压住。

## 先确定谁是前景

音量平衡安排各声部在不同段落中的相对位置。没有固定的"占混音八成"比例，也不要求每个声部始终同样清楚。先明确该段落要听见的旋律、节奏与低音，再决定哪些材料需要突出。

把平衡理解成一套固定比例，会让人去寻找不存在的数字。真正要回答的问题是"这一段要听见什么"：旋律、节奏还是低音，以及谁来承载它们。明确了前景，推子才有方向。同一个声部在主歌里可能是背景，在副歌里要成为前景；要求它始终同样清楚，反而违背了段落设计。先说出这一段的听点，再动推子——这一步不花时间，却决定了后面所有动作是否有效。

## 建立一版静态平衡

先关闭会明显改变响度的处理，降低监听音量，并为总线留出余量。选择编制较完整的一段，依次加入声部；每加入一轨，判断它承担的功能，而不是只听单轨是否好听。

随后检查较稀疏的段落和段落转换。副歌合适的平衡未必适合主歌；可以用自动化调整，而不必整首共用一个推子位置。若某个声部被遮住，分别检查音量、音区、时机、声像与音色，不以"需要提高 6 dB"作为某类问题的诊断标准。

静态平衡是后续一切调整的底座。关闭会明显改变响度的处理，是为了让推子的作用可预测；降低监听音量并给总线留余量，是为了避免耳朵在高声压下失去判断。选编制较完整的一段，依次加入声部，每加一轨都问它承担什么功能，而不是单轨独奏是否好听。之后再去稀疏段落与段落转换处复核：副歌的平衡未必适合主歌，用自动化调整即可。若某声部被遮住，要分别检查音量、音区、时机、声像与音色——"需要提高六分贝"不是任何一类问题的诊断标准，只是把一个待查现象误当成了结论。

## 一个可重复的比较

保留当前平衡作为版本 A，只改变一个关系，例如主旋律相对伴奏提高一点，保存为版本 B。尽量匹配两版的整体响度，交替听相同位置，记录主线是否更清楚，以及其他声部是否被压住。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","E3","G3","C4","G3","E3"],"label":"短句参照","label_en":"Short-phrase reference","hint":"听音符的强弱与连接；声部平衡要在可独立调节的工程轨道中比较。","hint_en":"Hear dynamics and connections; compare balance using separately adjustable session parts."}
```

这个短句只播放一个音色，没有独立的旋律/伴奏推子。要做平衡实验，应在工程里准备可独立调节的声部，再进行上述对照。

可重复的比较是这一节的核心：只改一个关系，尽量匹配整体响度，交替听相同位置，同时记录主线是否更清楚和其他声部是否被压住。只改一个关系，才能把结果归因到那个动作；匹配响度，才能避免把"更响"当成"更清楚"。两句提醒必须记住：短句演示只有一个音色，没有独立的旋律与伴奏推子，它只能帮您听强弱与连接，不能代替真正的平衡实验。

## 判断结果

在整段音乐中检查句头、持续音和句尾，注意低音是否掩盖节奏、人声空隙是否让伴奏突然突出。换一档合理的监听音量复核，但不要只把总线衰减某个固定值就认定完成了响度匹配。

音量平衡不能代替编曲、均衡或动态处理；这些手段也不应代替先把声部关系听清楚。

判断要在整段音乐里做，而不是盯着某一个瞬间的波形：检查句头、持续音与句尾，注意低音有没有掩盖节奏、人声空隙有没有让伴奏突然突出。换一档合理的监听音量复核，是因为不同声压会改变听感；但只把总线衰减某个固定值，不等于完成了响度匹配。最后要记住这条边界：平衡不能代替编曲、均衡或动态处理，这些手段也不应代替先把声部关系听清楚。

```image
{"src":"assets/images/prod-volume-balance.svg","alt":"音量平衡的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Level Balance: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 关闭会明显改变响度的处理，降低监听音量，为总线留出余量。
2. 选定编制较完整的一段，依次加入声部，每加一轨都说明它承担的功能。
3. 保存当前平衡为版本 A，只改一个关系（如主旋律相对伴奏提高一点）保存为版本 B。
4. 匹配两版整体响度，交替听相同位置，记录主线是否更清楚、其他声部是否被压住。
5. 检查稀疏段落与段落转换，用自动化调整，而不是整首共用一个推子位置。
6. 换一档合理监听音量复核，并在整段里检查句头、持续音与句尾。

## 具体案例

场景一：主旋律在伴奏里不够突出。可核查的做法是保存当前平衡为 A，只把旋律相对伴奏提高一点做成 B，匹配响度后交替听相同位置。判断依据是 B 是否更清楚，且其他声部没有被压住。

场景二：人声空隙里伴奏突然突出。检查该段落的平衡是否只适合满编段落，用自动化在空隙处稍作调整；不要靠整体降低伴奏来回避问题。

场景三：某声部被遮住。分别检查音量、音区、时机、声像与音色，逐项做对照；不要直接认定"需要提高六分贝"。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 主线仍不清楚 | 版本 A 与 B 是否匹配响度 | 把更响当成更清楚 | 匹配响度后重听对照 |
| 其他声部被压住 | 只改了一个关系还是多个 | 同时改动多项无法归因 | 退回只改一个关系 |
| 稀疏段落失衡 | 是否共用同一推子位置 | 用满编段落的平衡套所有段落 | 用自动化按段落调整 |
| 低音掩盖节奏 | 音区与时机是否冲突 | 把掩蔽误诊为音量不足 | 分别检查音区、时机与声像 |
| 换音量后判断反转 | 监听音量是否变化过大 | 不同声压改变听感 | 换一档合理音量复核，不固定衰减总线 |

排查顺序建议为：先确认对照条件，再确认段落差异，然后确认掩蔽来源，最后才讨论是否需要均衡或动态处理。对照条件不成立时，任何"更清楚"的结论都不成立。

## 练习与验收标准

练习一：为一段完整音乐建立静态平衡，并写出每个声部承担的功能。验收标准是你能说明为什么某声部在主歌与副歌需要不同位置，而不是给所有段落一个推子值。

练习二：做一版 A 与只改一个关系的 B，匹配响度后盲听。验收标准是你能指出主线是否更清楚、其他声部是否被压住，并说明判断来自哪一次对照。

练习三：在稀疏段落与转换处用自动化调整。验收标准是你能说明为什么满编段落的平衡不能直接套用，并指出调整落在哪个声部。

完成这三步后，面对新素材你应该先确定前景，再建立静态平衡，然后做可重复的对照。如果第一反应是去找"占混音八成"的数字，回到排查表从确定前景重新走一遍。

## 相关条目

进一步对照：[[glossary:bus]]、[[glossary:automation]]、[[instrument:voice]]、[[instrument:drum-kit]]。
:::

::: en

```image
{"src":"assets/images/prod-volume-balance-en.svg","alt":"音量平衡的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Level Balance: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can route parts to separately adjustable tracks in your DAW, switch off processing that substantially changes loudness, and save two balance versions for comparison. You do not need mixing aesthetics, but you should know that faders arrange relationships between parts and do not substitute for arrangement, EQ or dynamics. By the end you should explain why no fixed "eighty percent of the mix" ratio exists, how to build a reversible static balance, and what repeatable comparison in a full passage tells you about whether the main line is clearer and whether other parts were pushed under.

## Establish the foreground

Level balance sets the relative position of parts across a piece. No fixed percentage of mixing is achieved by faders alone, and every part need not remain equally prominent. Identify the melody, rhythm and bass that matter in the section before deciding what should lead.

Treating balance as a fixed ratio sends you looking for numbers that do not exist. The real question is "what should be heard in this section" — melody, rhythm or bass — and which material carries it. Once the foreground is clear, the faders have a direction. A part may be background in a verse and foreground in a chorus; demanding it stay equally clear throughout works against the section design. Name the listening point of the section before touching a fader — a step that costs little and decides whether everything after it works.

## Building a static balance

Begin without processing that substantially changes loudness, use a moderate monitoring level and leave bus headroom. Choose a fuller section and add parts in turn, judging each function in the ensemble rather than its solo sound alone.

Check sparser sections and transitions afterwards. A chorus balance may not suit a verse; automation can change it instead of retaining one fader setting throughout. For masking, examine level, register, timing, pan and timbre separately. A need for 6 dB more gain is not a universal diagnosis.

A static balance is the base for every later adjustment. Turning off loudness-changing processing makes the faders predictable; a moderate monitoring level and bus headroom keep your judgement from dulling under high pressure. Choose a fuller section, add parts in turn, and ask what each contributes rather than whether it sounds good solo. Then check sparse sections and transitions: a chorus balance may not suit a verse, and automation can handle that. If a part is masked, examine level, register, timing, pan and timbre separately — "it needs 6 dB more" is not a diagnosis of any class of problem, just a phenomenon mistaken for a conclusion.

## A repeatable comparison

Save the current balance as A. Change one relationship, such as a small increase of melody relative to accompaniment, and save B. Match overall loudness as closely as practical, alternate the same passage, and note both improved clarity and any newly obscured parts.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C3", "E3", "G3", "C4", "G3", "E3"], "label": "Short-phrase reference", "label_en": "Short-phrase reference", "hint": "听音符的强弱与连接；声部平衡要在可独立调节的工程轨道中比较。", "hint_en": "Hear dynamics and connections; compare balance using separately adjustable session parts."}
```

This phrase uses one timbre and provides no independent melody and accompaniment faders. A balance experiment requires separately adjustable parts in a production session.

A repeatable comparison is the core of this section: change only one relationship, match overall loudness as closely as practical, alternate the same passage, and record both whether the main line clarifies and whether other parts were pushed under. One change at a time lets you attribute the result; matched loudness stops "louder" from being read as "clearer". Two reminders matter: the short demo plays one timbre with no independent melody and accompaniment faders, so it can help you hear dynamics and connections but cannot replace a real balance experiment.

## Judging the result

Check phrase onsets, sustained notes and endings in context. Notice whether bass masks rhythmic detail or accompaniment jumps forward between vocal phrases. Recheck at another reasonable monitoring level; a fixed reduction of the master is not by itself loudness matching.

Balance does not replace arrangement, EQ or dynamics processing. Those tools likewise do not replace listening to the basic relationships between parts.

Judge across a full passage rather than a single waveform instant: check onsets, sustained notes and endings, and whether bass masks rhythm or accompaniment jumps forward in vocal gaps. Recheck at another reasonable monitoring level, because different pressure changes perception — but a fixed cut of the master is not loudness matching. Keep the boundary in mind: balance cannot replace arrangement, EQ or dynamics, and those tools cannot replace first hearing the relationships between parts.

## Actionable steps

1. Turn off processing that substantially changes loudness, lower the monitoring level and leave bus headroom.
2. Choose a fuller section, add parts in turn, and state the function each one carries.
3. Save the current balance as A, change one relationship only — a small rise of melody relative to accompaniment — and save B.
4. Match overall loudness, alternate the same passage, and note whether the main line clarifies and whether other parts were obscured.
5. Check sparse sections and transitions, using automation instead of one fader position for the whole song.
6. Recheck at another reasonable monitoring level and examine onsets, sustained notes and endings across the passage.

## A concrete case

Case one: the main melody is not prominent under the accompaniment. A checkable approach is to save the current balance as A, raise the melody slightly relative to accompaniment as B, match loudness and alternate the same passage. The evidence is whether B is clearer without pushing other parts under.

Case two: accompaniment jumps forward in a vocal gap. Check whether that section's balance was copied from a fuller passage and use automation to adjust the gap, rather than lowering the accompaniment everywhere.

Case three: a part is masked. Examine level, register, timing, pan and timbre one by one with comparisons; do not start from "it needs 6 dB more".

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| The main line is still unclear | Whether A and B are loudness-matched | Louder mistaken for clearer | Match loudness and listen again |
| Other parts are pushed under | Whether one or several relationships changed | Several changes at once prevent attribution | Return to changing one relationship |
| A sparse section is out of balance | Whether one fader position was reused | A full arrangement's balance applied everywhere | Use automation per section |
| Bass masks rhythm | Whether register and timing conflict | Masking misdiagnosed as low level | Check register, timing and pan separately |
| Judgement reverses at another level | Whether monitoring level changed too much | Different pressure changes perception | Recheck at a reasonable level, no fixed bus cut |

Check the comparison conditions first, then section differences, then the source of masking, and only then whether EQ or dynamics are needed. When the comparison is not valid, no claim of clarity holds.

## Exercises and acceptance

Exercise one: build a static balance for a full passage and write the function of each part. You pass when you can say why one part needs different positions in verse and chorus rather than one fader value throughout.

Exercise two: make A and a B that changes only one relationship, then listen blind at matched loudness. You pass when you can say whether the main line clarifies and whether other parts were obscured, naming the comparison behind the judgement.

Exercise three: use automation on sparse sections and transitions. You pass when you can say why a full-arrangement balance cannot be copied and name the part you adjusted.

With these done, new material should first prompt a foreground decision, then a static balance, then a repeatable comparison. If your first move is to search for an "eighty percent of the mix" number, go back to the check table and start from the foreground.

## Related entries

See also: [[glossary:bus]], [[glossary:automation]], [[instrument:voice]], [[instrument:drum-kit]].
:::
