---
id: midi-controller-types
site: prod
cat: B1
title: MIDI 控制器类型
title_en: MIDI Controller Types
summary: CC 按用途分连续、开关、库选择与参数四类，编号决定含义。
summary_en: CC falls into continuous, switch, bank and parameter families, and the number fixes the meaning.
level: core
tags: [MIDI, CC, 控制器, RPN]
tags_en: [MIDI, CC, controller, RPN]
alias: [控制器类型, CC 类型, 连续控制器, 开关控制器]
links:
  - "[[glossary:midi-protocol]]"
  - "[[instrument:midi-controller]]"
  - "[[glossary:velocity]]"
instances:
  - musicnet-000301 | 含 19 种 CC，其中 CC11 有 8444 条，另有库选择与 CC121 控制器复位 | Contains 19 CC types including 8444 CC11 events, plus bank selection and CC121 controller reset
  - oga-000003 | 含 11 种 CC，CC101、100、6、38 用于 RPN 参数设置 | Contains 11 CC types; CC101, 100, 6 and 38 provide RPN parameter setting
  - groove-000507 | 含 14133 条 CC4 踏板事件，以及 CC16、17、18 控制数据；实际映射依音源而定 | Contains 14133 CC4 pedal events plus CC16, 17 and 18 data; their effect depends on the receiver
sources:
  - "https://midi.org/midi-1-0-control-change-messages"
  - MIDI 1.0 规范的控制器编号与 RPN、NRPN 机制，参考 MMA 公开规范。
  - 高分辨率控制器的高低字节配对规则；通用 MIDI 规范是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能打开事件列表，看到 CC 消息的状态字节、控制器号与数值，也知道状态字节里的通道号。不需要先读完设备的 MIDI 实现表，但至少要能区分 7 位数值与 14 位配对值。读完你应该能回答四个问题：连续、开关、库选择与参数四类 CC 各做什么；高低字节怎样拼成 14 位值；为什么库选择必须在 Program Change 之前；为什么同一编号在不同音源上含义不同。更重要的是，你要能在事件列表里核查编号、通道与数值，并用目标音源验证映射。

## 问题

同一个推子，在有的音源上是音量，在别处却是滤波。CC 号不是第几个旋钮，而是有约定的地址。

把 CC 当万能旋钮，会让踏板的开关值被误当连续量，也会让库选择与音色切换抢同一条通道。编号记错，整条曲线就落到别的参数上。库里有的文件含 19 种 CC 与 CC121 控制器复位，有的用 CC101、100、6、38 设置 RPN，这些用法各有明确顺序，不能互换。

## 协议或消息

CC0–31 是高 7 位（MSB），CC32–63 是对应的低 7 位（LSB）；接收端支持时，配对值为 MSB × 128 + LSB。常用编号有 CC7 音量、CC10 声像、CC11 表情和 CC1 调制。CC74 的标准名称是亮度，不保证每个音源都把它映射到滤波截止。CC0/32 选择音色库，随后才发 Program Change；RPN/NRPN 先选参数，再由 Data Entry 写入值。

这四类消息分别是连续控制（如 CC7、CC11）、开关控制（如 CC64）、库选择（CC0/32 配合 Program Change）与参数控制（RPN/NRPN 配合 Data Entry）。核查时先读控制器号，再读数值；若看到 CC0 到 31 与 CC32 到 63 成对出现，试算 MSB × 128 + LSB 是否得到合理的高分辨率值。消息的顺序同样重要：库选择在音色切换之前，参数选择在写值之前，顺序错了不会报错但不会生效。CC121 重置所有控制器，CC123 关闭所有音。

## 参数与做法

延音踏板 CC64 的开关约定是 0–63 关、64–127 开；半踏板需要音源另行支持。把表情用于乐句起伏、通道音量用于平衡，先在目标音源上验证。高分辨率 CC 是否支持、两半消息如何处理，以及 RPN 是否生效，都要查设备的 MIDI 实现表。

实操时，先在事件列表里确认 CC 落在哪个通道、编号是多少。用 CC11 做乐句起伏时保持 CC7 稳定；用 CC64 时检查数值是否跨过 64。若音源声明支持 14 位控制，确认它接收的是成对消息而不是拆成两个独立控制器。若要用 RPN，先发 100 与 101 选参数，再用 6 与 38 写值。最后在目标音源上逐条试听，不要只看文档。

## 听什么

在同一音源中分别改变 CC7、CC11 和 CC1，记录声音与电平如何变化。若 CC1 改的是滤波或层间渐变，而不是颤音，这是该音源的映射，不是消息发送错误。

对照时一次只动一个编号：CC7 应改变整体电平而音色不变；CC11 应带来乐句内部的起伏；CC1 的后果取决于接收端。库里有的文件包含大量 CC4 踏板事件与 CC16、17、18 控制数据，它们的作用同样要看音源实现，不能凭编号推断音色。

## 常见误解

CC 不是自动化曲线。CC 号不是厂商音色参数。所有 CC 都只到 127，14 位要两条消息拼。

还有一种误解是把 CC74 的名字当效果保证。它的标准名称是亮度，但某台设备可能把它接到滤波截止，另一台接到层间混合；要以目标音源的实际映射为准，并在交付说明里写清你验证过哪台设备。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G4","A4","B4","D5"],"label":"弦乐短句","label_en":"String phrase","hint":"这是固定音符的音色参照，没有独立发送音量、表情或踏板控制器。CC 对照应在支持事件检查的音序器中完成。","hint_en":"This fixed-note phrase is a timbre reference, not separate volume, expression or pedal-controller tests. Compare CC events in a sequencer that exposes them."}
```

这个音源只提供固定音符的小提琴参照，没有独立发送音量、表情或踏板控制器。能核查 CC 的地方是支持事件检查的音序器与目标音源，而不是这段试听。

```image
{"src":"assets/images/prod-midi-controller-types.svg","alt":"MIDI 控制器类型的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI Controller Types: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条素材，打开事件列表，逐条读 CC 的状态字节、通道号、控制器号与数值。
2. 把消息按用途分组：连续控制、开关控制、库选择、参数控制。
3. 检查 CC64 数值是否跨过 64 的分界，并单发一次确认踏板开关行为。
4. 若出现 CC0 到 31 与 CC32 到 63 的配对，试算 MSB × 128 + LSB，确认目标音源支持 14 位接收。
5. 核查 CC0/32 是否出现在 Program Change 之前，RPN 选择是否出现在 Data Entry 之前。
6. 在同一音源上分别改变 CC7、CC11、CC1，记录电平与音色的变化。
7. 查目标设备的 MIDI 实现表，确认高分辨率 CC 与 RPN 支持，并把验证结果写进交付说明。

## 具体案例

设想一段钢琴回放没有延音。可核查的做法是：在事件列表里找 CC64，看数值是否从 0–63 跨到 64–127，并确认它与钢琴音符在同一通道；若不跨过 64，踏板不会开。判断依据是数值分界与回放，不是音源坏了。

第二个场景是表情曲线没有效果。做法是查 CC11 是否存在、落在哪个通道，再单独推它验证；库里的钢琴四重奏在弦乐通道上有大量 CC11，若你的文件里它们落在别的通道，表情就走错了对象。

第三个场景是推子只能调出粗台阶。做法是查是否有 CC0 到 31 与 CC32 到 63 的配对消息，试算 MSB × 128 + LSB，并确认接收端支持 14 位；若音源只认 7 位，配对消息会变成两个独立控制器。

## 失败案例与排查

| 现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 延音不起作用 | CC64 数值分界与通道 | 数值未跨过 64，或通道错 | 确认 0–63 到 64–127 的变化并改通道 |
| 表情曲线无效 | CC11 是否存在与落点 | 落在别的通道或编号错 | 改到目标通道，单独推 CC11 验证 |
| 音色切换没有换库 | CC0/32 顺序 | 库选择在 Program Change 之后 | 把库选择移到音色切换之前 |
| RPN 设置无效 | 选择与写值顺序 | 先写值后选参数 | 按 100/101 再 6/38 重发 |
| 控制有台阶感 | 高低字节配对 | 音源不支持 14 位 | 查实现表，确认配对值是否被接收 |
| CC74 效果不符预期 | 接收端映射 | 标准名称不等于具体路由 | 在目标音源上试听并写明映射 |
| 把曲线当 CC | 消息类型 | 只动了 DAW 自动化 | 在事件列表里找 0xBn 消息 |

排查顺序建议固定为：编号、通道、数值范围、消息顺序、接收端映射。先确认消息存在且格式正确，再谈音色。

## 练习与验收标准

练习一：在一条素材里找出一条 14 位控制，写出 MSB、LSB 与配对后的值。验收标准是你能用 MSB × 128 + LSB 算出结果，并说明接收端为何必须支持配对。

练习二：核查一份文件的库选择与 Program Change 顺序，以及 RPN 选择与 Data Entry 顺序。验收标准是你能指出两类顺序各在事件列表的哪个位置，并解释顺序颠倒为何不生效。

练习三：在同一音源上分别改变 CC7、CC11、CC1，记录电平与音色变化。验收标准是你能否认出 CC1 在本音源上的实际映射，而不是套用颤音的通用说法。

完成这三步后，你应该能用编号、通道、数值与顺序四类判据定位 CC，并在目标音源上验证映射。做不到时，回到排查表按顺序重来。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[instrument:midi-controller]]、[[glossary:velocity]]。
:::

::: en

```image
{"src":"assets/images/prod-midi-controller-types-en.svg","alt":"MIDI 控制器类型的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI Controller Types: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can open an event list and see a CC message's status byte, controller number and value, and that you know the channel lives in the status byte. You do not need a device's MIDI implementation chart memorised first, but you should tell a 7-bit value from a 14-bit pair. By the end you should answer four questions: what continuous, switch, bank and parameter CCs each do; how the high and low bytes form a 14-bit value; why bank select must precede Program Change; and why the same number means different things on different sound sources. More importantly, you should be able to check number, channel and value in an event list and verify the mapping on the target instrument.

## The problem

The same fader is volume on one source and cutoff on another. A CC number is an agreed address rather than the third knob.

Treating CC as a universal knob turns a pedal switch into a continuous value and lets bank select collide with program change. A wrong number puts the whole curve on another parameter. One file in the library contains 19 CC types including CC121 reset, while another uses CC101, 100, 6 and 38 for RPN setting. These uses have fixed orders and cannot be swapped.

## Protocol or message

CC0–31 carry the most significant seven bits; CC32–63 carry the corresponding least significant bits. Where supported, a paired value is MSB × 128 + LSB. Common addresses include CC7 volume, CC10 pan, CC11 expression and CC1 modulation. CC74 is named Brightness; its exact effect depends on the receiver. Bank Select CC0/32 precedes Program Change, while RPN/NRPN selection precedes Data Entry.

The four families are continuous control such as CC7 and CC11, switch control such as CC64, bank selection with CC0/32 ahead of Program Change, and parameter control with RPN/NRPN ahead of Data Entry. To check a message, read the controller number and then the value; if CC0 to 31 and CC32 to 63 appear as a pair, try MSB × 128 + LSB to see whether a sensible high-resolution value results. Order matters too: bank select comes before program change, and parameter selection before writing a value. Reversing them produces no error and no effect. CC121 resets all controllers and CC123 stops all notes.

## Settings and practice

For sustain CC64, values 0–63 mean off and 64–127 mean on; half-pedalling needs additional receiver support. Use expression for phrasing and channel volume for balance, then test the target instrument. Check its MIDI implementation chart for high-resolution CC and RPN support.

In practice, confirm in the event list which channel and number a CC lands on. Hold CC7 steady while CC11 shapes the phrase, and check that CC64 crosses 64. If the source claims 14-bit support, confirm it receives paired messages rather than two separate controllers. For an RPN, send 100 and 101 to select the parameter, then 6 and 38 to write the value. Finally try each message on the target instrument instead of relying only on documentation.

## What to listen for

Change CC7, CC11 and CC1 separately on one instrument and note the sound and level. If CC1 changes a filter or crossfades layers rather than adding vibrato, that is the instrument mapping, not necessarily a transmission fault.

Change one number at a time. CC7 should move overall level with timbre unchanged; CC11 should shape the phrase from inside; CC1's consequence depends on the receiver. One file in the library carries many CC4 pedal events plus CC16, 17 and 18 data; their effect also depends on the sound source and cannot be inferred from the number.

## Common misunderstandings

CC is not an automation curve. A CC number is not a vendor parameter. Every CC stops at 127, so 14 bits need two messages.

Another mistake is treating the name of CC74 as a guarantee of behaviour. Its standard name is Brightness, but one device may route it to filter cutoff and another to layer crossfade. Trust the target instrument's actual mapping and state in the delivery note which device you verified.

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G4","A4","B4","D5"],"label":"String phrase","label_en":"String phrase","hint":"This fixed-note phrase is a timbre reference, not separate volume, expression or pedal-controller tests. Compare CC events in a sequencer that exposes them.","hint_en":"This fixed-note phrase is a timbre reference, not separate volume, expression or pedal-controller tests. Compare CC events in a sequencer that exposes them."}
```

This source only plays a fixed violin phrase with no separate volume, expression or pedal controllers. The place to check CCs is a sequencer that exposes events and the target sound source, not this audition.

## Actionable steps

1. Pin one passage, open the event list and read each CC's status byte, channel, number and value.
2. Group the messages by family: continuous, switch, bank and parameter.
3. Check whether CC64 crosses the 64 boundary, then send it alone to confirm the pedal behaviour.
4. If CC0 to 31 and CC32 to 63 appear as pairs, try MSB × 128 + LSB and confirm the target source receives 14-bit values.
5. Check that CC0/32 sits before Program Change and that RPN selection sits before Data Entry.
6. Change CC7, CC11 and CC1 separately on one instrument and record level and timbre changes.
7. Check the device's MIDI implementation chart for high-resolution CC and RPN support and write the verification result into the delivery note.

## A concrete case

Take a piano that plays back without sustain. A checkable approach: find CC64 in the event list, see whether its value crosses from 0–63 to 64–127, and confirm it shares a channel with the piano notes. If it never crosses 64, the pedal never opens. The basis is the value boundary and playback, not a broken sound source.

A second case is an expression curve with no effect. Check whether CC11 exists, where it landed, and push it alone. The piano quartet in the library carries many CC11 events on its string channel; if yours sit elsewhere, expression reached the wrong part.

A third case is a fader with visible steps. Check whether CC0 to 31 and CC32 to 63 appear as pairs, try MSB × 128 + LSB and confirm the receiver supports 14 bits. If the source only reads 7 bits, the pair becomes two independent controllers.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Sustain does nothing | CC64 boundary and channel | Value never crosses 64, or wrong channel | Confirm 0–63 to 64–127 movement and correct the channel |
| Expression curve has no effect | Whether CC11 exists and where | Wrong channel or number | Move to the target channel and push CC11 alone |
| Program change does not change bank | CC0/32 order | Bank select after Program Change | Move bank select before the program change |
| RPN setting has no effect | Selection and write order | Value written before selection | Resend as 100/101 then 6/38 |
| Control feels stepped | High and low byte pairing | Source does not support 14 bits | Check the implementation chart and confirm paired values |
| CC74 behaves unexpectedly | Receiver mapping | Standard name is not a specific route | Try it on the target source and document the mapping |
| Curve mistaken for CC | Message type | Only DAW automation was moved | Look for a 0xBn message in the event list |

Keep the checking order fixed: number, channel, value range, message order, receiver mapping. Confirm the message exists and is well formed before discussing timbre.

## Exercises and acceptance

Exercise one: find a 14-bit control in one passage and write down the MSB, the LSB and the paired value. You pass when you can compute the result with MSB × 128 + LSB and explain why the receiver must support pairing.

Exercise two: check a file's bank select against its Program Change and its RPN selection against Data Entry. You pass when you can point to both orders in the event list and explain why reversing them has no effect.

Exercise three: change CC7, CC11 and CC1 separately on one instrument and record level and timbre. You pass when you can name what CC1 actually does on that instrument instead of repeating the generic vibrato description.

After these three, you should locate any CC by number, channel, value and order and verify its mapping on the target source. If you cannot, go back to the check table in order.

## Related entries

See also: [[glossary:midi-protocol]], [[instrument:midi-controller]], [[glossary:velocity]].
:::
