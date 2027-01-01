---
id: control-change
site: prod
cat: B1
title: 控制变化（CC）
title_en: Control Change
summary: CC 是连续控制的通道，7 号音量与 64 号延音踏板都走这条通道。
summary_en: Control Change carries continuous gestures such as volume and sustain, one controller number at a time.
level: standard
tags: [MIDI, CC, 控制器, 表情]
tags_en: [MIDI, CC, controller, expression]
alias: [控制变化, 控制器消息, CC, Control Change]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:velocity]]"
  - "[[instrument:violin]]"
instances:
  - musicnet-000265 | 钢琴四重奏，弦乐通道有 4798 条 CC11，表情随乐句起伏
  - musicnet-000073 | 钢琴奏鸣曲，两个通道各 28 条 CC64，踏板起落清楚
  - oga-000089 | 游戏配乐，通道 0 有 147 条 CC11，另有 RPN 设置弯音范围
sources:
  - MIDI 1.0 规范的控制器编号表，对照 MMA 公开规范整理。
  - CC 与 RPN 的实际用法（合成器文档）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能打开 DAW 的事件列表，看到每条消息的状态字节、控制器号与数值，也知道通道号写在状态字节里。不需要先会写 SysEx 或 RPN 的完整实现，但至少要能区分音符力度与控制器值。读完你应该能回答四个问题：CC 消息由哪三部分组成；常用编号各自约定了什么；表情与音量为什么要分开；RPN 为什么必须先选参数再写值。更重要的是，你要能在事件列表里定位一条 CC 的通道、编号与数值，并用回放确认它作用在哪个声部。

## 问题

音符只说明按了哪个键、用了多大力；音量、踏板与滤波的明暗，都走控制变化。

回放时没有踏板、弦乐没有起伏、推子动了音量却不变，多半是 CC 号或通道写错。CC 是通道消息，对象错了，整条曲线都落在别处。库里的钢琴奏鸣曲在两个通道上各有 28 条 CC64，如果通道写错，踏板的起落就会跑到另一个声部上。

## 协议或消息

CC 的状态字节是 0xBn，后跟控制器号与数值，各取 0 到 127。7 号音量、10 号声像、11 号表情、1 号调制、64 号延音、71 号共鸣、74 号截止、91 号混响。100 与 101 号用来选择 RPN，再由 6 号与 38 号写入。14 位控制器用 0 到 31 号与 32 到 63 号成对。121 号重置所有控制器，123 号关闭所有音。

状态字节里的 n 就是通道号，所以同一条 CC 曲线只作用在一个通道上。数值 0 到 127 是控制器约定范围，不是所有音源都会把它映射到同一参数：74 号的标准名称是亮度，实际是否改滤波截止要看接收端。核查一条 CC 时，三件事要同时读：状态字节里的通道、控制器号、以及数值随时间的走向。

## 参数与做法

表情与音量分开用，表情留给乐句，音量留给平衡。踏板 0 到 63 为关，64 到 127 为开。RPN 要先选参数再写值，顺序反了不生效。曲线控制点不必太密，耳朵听的是走向。

实操上，先在事件列表里确认 CC 落在哪个通道，再确认编号是否对应目标参数。用 CC11 做乐句起伏时，让 CC7 保持整体平衡；用 CC64 时，检查数值是否跨过 64 这个开关分界。写 RPN 时必须先发 100 与 101 选参数，再发 6 与 38 写值，顺序颠倒不会报错但也不会生效。控制点少一些没关系，走向对了耳朵就能听出来。

## 听什么

弦乐长音上的 CC11 起伏像呼吸；钢琴的 CC64 让和弦叠成一片；CC7 改变整体响度，却不改变音色。

对照时把三种消息分别单独发送：只推 CC11，听乐句内部是否有起伏；只发 CC64，听和弦是否延音叠加；只推 CC7，听响度变化而音色不变。若推了某个推子却没反应，先回到事件列表看通道与编号，不要先怀疑音源坏了。

## 常见误解

CC 不等于自动化曲线，曲线只是编辑界面。CC7 不是力度。同一个 CC 在不同音源上可能完全不同。

还有一种误解是把 CC 当成音量旋钮的通用替代品。CC7 改的是通道音量，力度写在音符里，两者在音源里走不同路径；把力度写成 CC7，动态会变成整轨音量变化，听起来完全不是一回事。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G4","A4","B4","D5"],"label":"表情推子留下的呼吸","label_en":"A breath left by expression","hint":"听长音中间的起伏，想象 CC11 在音符内部推移","hint_en":"Hear the swell inside the long notes and picture CC11 moving during them"}
```

这个音源只提供固定音符的小提琴参照，不会发送 CC11，也不会显示事件列表。它能帮你记住表情应该像呼吸；真正的 CC 核查要在支持事件检查的音序器里做。

```image
{"src":"assets/images/prod-control-change.svg","alt":"控制变化（CC）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Control Change: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条素材，打开事件列表，先找出所有带 0xBn 状态字节的消息。
2. 逐条读通道号、控制器号与数值，确认目标 CC 落在正确通道。
3. 只发送 CC11，回放确认弦乐长音是否出现乐句起伏。
4. 只发送 CC64，检查数值是否跨过 64 的分界，并听和弦是否叠成一片。
5. 只发送 CC7，确认整体响度变化而音色不变。
6. 若使用 RPN，先发 100 与 101 选参数，再发 6 与 38 写值，并在回放后复查参数是否生效。
7. 保存事件列表记录，作为交付时核查 CC 通道与编号的依据。

## 具体案例

设想钢琴回放时没有踏板。可核查的做法是：在事件列表里找 CC64，看它的通道号是否与钢琴音符一致、数值是否从低于 64 跨到高于 64；若通道不对，改到钢琴所在通道再回放。判断依据是事件列表里的三元组，不是耳朵猜。

第二个场景是弦乐没有起伏。做法是查 CC11 是否存在，以及它落在哪个通道；库里的钢琴四重奏在弦乐通道上有大量 CC11，若你的文件里它们落在钢琴通道，表情就走错了对象。

第三个场景是推子动了但音量不变。做法是先确认你推的是 CC7 还是别的控制器，再看它是否和音符在同一通道；若推的是 DAW 的自动化曲线而不是 MIDI CC，事件列表里不会出现对应消息。

## 失败案例与排查

| 现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 踏板没反应 | CC64 的通道与数值 | 通道错，或数值未跨过 64 | 改通道，确认数值从 0–63 到 64–127 |
| 弦乐没有起伏 | CC11 是否存在与落点 | 落在别的通道 | 改到弦乐通道，单独推 CC11 验证 |
| 推子动了音量不变 | 消息类型与通道 | 推的是自动化而非 MIDI CC | 在事件列表里确认有无 0xBn 消息 |
| 音色变化与预期不符 | 接收端映射 | 同一 CC 在不同音源含义不同 | 查该音源的 MIDI 实现表 |
| RPN 设置无效 | 发送顺序 | 先写值后选参数 | 按 100/101 再 6/38 的顺序重发 |
| 整轨忽大忽小 | CC7 与力度混淆 | 把力度写成 CC7 | 把动态写回音符力度，CC7 只管平衡 |
| 曲线太密难编辑 | 控制点数量 | 点太多 | 减少控制点，只保留走向 |

排查顺序建议固定为：通道、控制器号、数值范围、发送顺序、接收端映射。先确认消息存在且落点正确，再谈音色。

## 练习与验收标准

练习一：在一条素材里找出一条 CC11，写出它的通道号、控制器号与数值范围。验收标准是你能从事件列表里读出 0xBn 状态字节对应的通道，而不是从轨道名猜。

练习二：只发送 CC64 并回放，确认踏板开关的分界在 64。验收标准是你能在事件列表里指出数值跨过 64 的位置，并听到和弦叠起。

练习三：用 100、101、6、38 写一个 RPN，再改成先写值后选参数，比较两次结果。验收标准是你能说明为什么顺序颠倒不生效。

完成这三步后，你应该能用通道、编号、数值三元组定位一条 CC，并解释它在回放里的作用。做不到时，回到排查表按顺序重来。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:velocity]]、[[instrument:violin]]。
:::

::: en

```image
{"src":"assets/images/prod-control-change-en.svg","alt":"控制变化（CC）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Control Change: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can open a DAW event list and see each message's status byte, controller number and value, and that you know the channel number lives in the status byte. You do not need to write SyEx or a full RPN implementation first, but you should tell note velocity from controller value. By the end you should answer four questions: what three parts a CC message has; what the common numbers are agreed to mean; why expression and volume are kept separate; and why an RPN must select the parameter before writing its value. More importantly, you should be able to locate a CC's channel, number and value in an event list and confirm by playback which part it affects.

## The problem

Notes say which key was pressed and how hard. Volume, pedals and filter brightness travel as Control Change.

No pedal on playback, flat strings, or a fader that moves without effect usually means a wrong CC number or channel. A CC is a channel message, so the wrong channel puts the whole curve on another part. A piano sonata in the library carries 28 CC64 events on each of two channels; written to the wrong channel, the pedal movement lands on the other part.

## Protocol or message

CC uses 0xBn, then a controller number and a value, both 0 to 127. 7 is volume, 10 pan, 11 expression, 1 modulation, 64 sustain, 71 resonance, 74 cutoff and 91 reverb. Controllers 100 and 101 select an RPN, which 6 and 38 then write. 14-bit controllers pair 0 to 31 with 32 to 63. 121 resets all controllers and 123 stops all notes.

The n in the status byte is the channel number, so one CC curve acts on one channel only. The 0 to 127 range is the agreed controller range, not a guarantee that every sound source maps it to the same parameter: number 74 is named Brightness, and whether it changes filter cutoff depends on the receiver. To check a CC, read three things at once: the channel in the status byte, the controller number, and how the value moves over time.

## Settings and practice

Keep expression and volume separate, expression for phrasing and volume for balance. Sustain is off from 0 to 63 and on from 64 to 127. Select an RPN before writing its value, or the order fails. Curves need fewer points than expected; the ear hears the direction.

In practice, first confirm in the event list which channel the CC lands on, then whether the number matches the intended parameter. Use CC11 for phrase shape while CC7 holds the overall balance. With CC64, check that the value crosses the 64 boundary. For an RPN, send 100 and 101 to select the parameter, then 6 and 38 to write the value; reversing the order produces no error but no effect either. Few control points are fine as long as the direction is right.

## What to listen for

CC11 on a long string note sounds like breathing. CC64 on piano stacks chords into one surface. CC7 changes overall loudness without changing timbre.

Send each message on its own while comparing: push CC11 alone and listen for the swell inside the phrase; send CC64 alone and hear whether chords sustain and stack; push CC7 alone and hear the level change with the timbre unchanged. If a fader does nothing, return to the event list for channel and number before suspecting the sound source.

## Common misunderstandings

CC is not the same as an automation curve, which is only an editing view. CC7 is not velocity. The same CC can behave differently on another instrument.

A related mistake is treating CC as a universal replacement for a volume knob. CC7 changes channel volume while velocity lives in the note, and the two take different paths in the sound source. Writing dynamics into CC7 turns them into whole-track level movement, which does not sound the same at all.

```audiolab
{"type": "instrument", "gm": "Violin", "synth": "bowed", "phrase": ["G4", "A4", "B4", "D5"], "label": "A breath left by expression", "label_en": "A breath left by expression", "hint": "听长音中间的起伏，想象 CC11 在音符内部推移", "hint_en": "Hear the swell inside the long notes and picture CC11 moving during them"}
```

This source only plays a fixed violin phrase. It will not send CC11 and will not show an event list. It reminds you that expression should breathe; a real CC check belongs in a sequencer that exposes events.

## Actionable steps

1. Pin one passage, open the event list and find every message with a 0xBn status byte.
2. Read channel, controller number and value for each, confirming the target CC is on the right channel.
3. Send CC11 alone and check whether the string notes show a phrase swell.
4. Send CC64 alone, check that values cross the 64 boundary and hear whether chords stack.
5. Send CC7 alone and confirm level changes with timbre unchanged.
6. For an RPN, send 100 and 101 to select, then 6 and 38 to write, and re-check that the parameter took effect.
7. Keep an event-list record as delivery evidence for CC channels and numbers.

## A concrete case

Take a piano that plays back with no pedal. A checkable approach: find CC64 in the event list, read its channel and see whether its value crosses from below 64 to above 64. If the channel is wrong, move it to the piano's channel and play back. The basis is the triple in the event list, not a guess by ear.

A second case is strings with no movement. Check whether CC11 exists and where it landed. The piano quartet in the library carries many CC11 events on its string channel; if yours sit on the piano channel, expression went to the wrong part.

A third case is a fader that moves with no level change. First confirm whether you are moving CC7 or another controller, then whether it shares a channel with the notes. If you moved a DAW automation curve rather than a MIDI CC, no matching 0xBn message will appear in the event list.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| No pedal response | CC64 channel and value | Wrong channel, or value never crosses 64 | Correct the channel and confirm 0–63 to 64–127 movement |
| Strings do not swell | Whether CC11 exists and where | It landed on another channel | Move to the string channel and push CC11 alone |
| Fader moves, level does not | Message type and channel | Automation rather than MIDI CC | Confirm a 0xBn message exists in the event list |
| Timbre change differs from expectation | Receiver mapping | Same CC means different things per source | Check that instrument's MIDI implementation chart |
| RPN setting has no effect | Send order | Value written before selection | Resend as 100/101 then 6/38 |
| Whole track swells and drops | CC7 confused with velocity | Dynamics written as CC7 | Put dynamics back in note velocity, keep CC7 for balance |
| Curve too dense to edit | Number of control points | Too many points | Reduce points and keep the direction |

Keep the checking order fixed: channel, controller number, value range, send order, receiver mapping. Confirm the message exists and lands correctly before discussing timbre.

## Exercises and acceptance

Exercise one: find a CC11 in one passage and write down its channel, controller number and value range. You pass when you can read the channel from the 0xBn status byte rather than from a track name.

Exercise two: send CC64 alone and confirm the sustain boundary is at 64. You pass when you can point to the value crossing 64 in the event list and hear the chords stack.

Exercise three: write an RPN with 100, 101, 6 and 38, then write one with the value before the selection and compare. You pass when you can explain why the reversed order has no effect.

After these three, you should locate any CC by its channel, number and value triple and explain its effect in playback. If you cannot, go back to the check table in order.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:velocity]], [[instrument:violin]].
:::
