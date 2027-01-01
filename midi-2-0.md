---
id: midi-2-0
site: prod
cat: B1
title: MIDI 2.0
title_en: MIDI 2.0
summary: UMP 把消息装进 32 位字，力度与控制器升到 16 位和 32 位。
summary_en: UMP packs messages into 32-bit words, raising velocity to 16 bits and controllers to 32.
level: standard
tags: [MIDI, MIDI 2.0, UMP, 协商]
tags_en: [MIDI, MIDI 2.0, UMP, negotiation]
alias: [MIDI2, MIDI 2.0, UMP, 通用 MIDI 包]
links:
  - "[[glossary:midi-protocol]]"
  - "[[instrument:midi-controller]]"
  - "[[glossary:latency]]"
instances:
  - oga-000087 | 11637 条弯音挤在 14 位范围里，控制器仍只有 0 到 127
  - pdmx-002317 | 55564 条 CC2 只有 0 到 127 的取值，16 个通道全满
  - musicnet-000303 | 15222 条 CC11 挤在 7 位范围里，渐强靠事件密度补足
sources:
  - MIDI 2.0 规范对 UMP、能力询问与协议协商的定义，参考 MMA 公开规范。
  - MIDI 2.0 与 MIDI 1.0 的兼容层设计；公开技术说明是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
七位数值只有 128 级，长滑音听得出台阶，精细的滤波扫描也画不细。MIDI 2.0 先解决分辨率，再解决设备之间怎么谈。它并没有把 MIDI 1.0 推翻，而是在同一条链路上多说一种更细的语言，并约定双方怎么从旧语言切到新语言。

## 读者前提与学习目标：是什么与为什么

读者需要知道 MIDI 1.0 的状态字节、数据字节与 0 到 127 的取值范围，理解 14 位弯音是怎么拼出来的，见过控制器号的概念即可。这里说的「是什么」有两层：一是 UMP 这种把消息装进 32 位字的封装方式，二是力度升到 16 位、控制器升到 32 位之后数值能细到什么程度。「为什么」要单独讲，是因为分辨率不足造成的台阶感常被误听成音源不够好，协商失败造成的静音又常被误听成线没插好。读完应当能回答：消息是什么、为什么需要协商、怎么听出来分辨率提升、哪里容易错。四条都答得出，才算理解这次升级解决的是什么问题。

## 问题

弯音虽然拼成 14 位，控制器却仍停在 0 到 127。通道只有 16 个，开 MPE 就紧张。新旧设备混在一起时，谁来降级、谁来协商，也需要约定。分辨率不足有具体的听感：慢速滑音在每个台阶上停一下，弱奏的力度只剩几档，滤波器扫频画不出细线。有人会把 7 位值左移凑成 16 位，看似数字变细，实际信息量没变，只是把台阶搬了个位置。真正的问题不是位数少，而是发送端和接收端对「这条消息说什么」没有共同约定，于是细数据也传不过去。

## 协议或消息

MIDI 2.0 在 2020 年发布，核心是 UMP，每条消息占一个或多个 32 位字。通道语音消息的力度升到 16 位，控制器升到 32 位，弯音也加宽。它保留 MIDI 1.0 消息作为兼容层，双方先做能力询问与协议协商，再决定说哪一种。属性交换用 JSON 描述设备能力，配置用 Profile 声明。把判据落到字段上：UMP 的第一个字的高四位是消息类型，通道语音消息的类型值对应 0x2，后面跟着状态与两组数值；32 位控制器常以成对字的形式出现，前一段给出控制器号与粗值，后一段给出细值，两段合起来才是完整分辨率。能力询问发生在连接建立阶段，双方各自声明能读懂哪一类消息；协商失败时回落到 MIDI 1.0，而不是一端坚持发新格式。Profile 用来声明一组预设行为，让不同厂商的设备在角色上对齐。

## 参数与做法

新旧设备混用时让系统自动协商，不要手动强制。导出仍以 MIDI 1.0 为底线，接收端不认 2.0 时自动降级。高分辨率控制器要有真实数据，别把 7 位值左移充数。做法上可以先确认链路两端的固件都支持 UMP，再让人力只做选择而不是改写消息。需要精细扫频时，先确认控制器在两端都被声明为 32 位，否则写进去的细值会被截断。导出给不明设备的文件保留 1.0 版本作为兜底，这比赌对方支持 2.0 更稳。调试时把协商结果记下来，比反复插拔更容易定位问题。数值都要看实际协商后的结果，示例中的位数只说明上限。

## 听什么

慢速滑音更平滑，弱奏的层次更细，滤波器扫频少了阶梯感。差异在小幅变化里最明显，大幅动作反而听不出。听辨时选一段很慢的音量渐强：7 位下能数出一级一级的跳变，32 位下则像连续推动。再听弱奏，力度层级多出来之后，最轻的几档不再合并成同一个音量。滤波器扫频也一样，截止频率在小范围内缓慢移动时，台阶感最容易被耳朵抓住。反过来，如果只是一个大幅度的开关动作，两种分辨率听起来几乎一样，拿它做对比会得出错误结论。

## 常见误解

MIDI 2.0 不是新接口，DIN 与 USB 都能承载。它不是音频协议。UMP 不是文件格式，SMF 仍是另一套容器。还有一种误解是以为 32 位控制器一定比 7 位听感更响或更宽：位数改变的是可控层级，不是音量上限。也不要以为开启 2.0 后所有参数自动变细，只有被明确声明为高分辨率的那些控制器才用到新位数。把协商当成一次性开关也不对，链路重建后需要重新确认能力，否则一端以为还在说新语言，另一端已经回到旧语言。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["A4","B4","C5","D5"],"label":"七位分辨率的天花板","label_en":"The ceiling of seven bits","hint":"听长音的音高，再想 32 位控制器能画出多细的曲线","hint_en":"Hear the held pitch and imagine how finely a 32-bit controller could draw the curve"}
```

```image
{"src":"assets/images/prod-midi-2-0.svg","alt":"MIDI 2.0 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI 2.0: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

先列清楚链路上的每一台设备，标出各自支持的协议版本。再在连接建立后读取协商结果，确认最终运行的是 2.0 还是回落的 1.0，把这一条写进记录。然后挑一个控制器做小范围扫描，先在 1.0 下听一次，再在 2.0 下听一次，比较台阶感而不是比较音量。接着检查高分辨率控制器的两段数据是否都被写入，只写粗值而留空细值等于没升级。最后导出一份 1.0 兜底文件，确认接收端能正常播放。每一步都记下可核对的结果，例如「协商为回落模式」或「细值段为空」，别用「好像更顺」代替结论。

## 具体案例

库里的 oga-000087 有 11637 条弯音挤在 14 位范围里，控制器仍只有 0 到 127，适合看分辨率不足时事件密度怎样补位。pdmx-002317 有 55564 条 CC2，取值只有 0 到 127，16 个通道全满，可以对照「控制器数量多」与「单个控制器分辨率细」是两回事。musicnet-000303 的 15222 条 CC11 同样挤在 7 位范围里，渐强靠事件密度补足，说明低分辨率下人们会用更多事件去逼近连续变化。听这些例子时把重点放在小幅变化的 smoothness 上，并记住具体数值以实际解析为准，这里的条目只用来示范观察角度。

## 失败案例与排查

把故障按现象列表，先确认协商状态，再谈分辨率，顺序不能颠倒。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 新设备完全无响应 | 协商失败后两端状态不一致 | 协商结果与连接重建记录 | 重连并重新读取能力 |
| 细值写进去没变化 | 高分辨率控制器只写了粗值段 | 成对字的细值段是否存在 | 补写细值或确认声明 |
| 扫频仍有台阶 | 接收端按 7 位截断 | 两端控制器位宽声明 | 统一位宽或回落 1.0 |
| 导出后对方打不开 | 只导出了 2.0 格式 | 是否有 1.0 兜底文件 | 补一份 1.0 导出 |
| 听感没差别 | 对比用了大幅度动作 | 是否选了小幅连续变化 | 换小范围渐强再听 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从对比听开始：选一段很慢的渐强，先听 1.0 导出的版本，再听 2.0 版本，说出台阶感是在哪一段消失的；说不出就换更小的变化幅度再来一次。第二步是查协商：把链路重建一次，重新读取结果，确认自己能在播放前判断两端最终说的哪种语言。验收标准写具体：能说出 UMP 的 32 位字与 SMF 容器不是一回事，能解释为什么 16 位力度不等于更响，能指出 32 位控制器的两段数据缺一不可。哪里容易错，就错在把位数当成音量、把新协议当成新接口、把协商当成永久有效；这三点说清，本条即达标。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[instrument:midi-controller]]、[[glossary:latency]]。
:::

::: en
Seven bits give only 128 steps, so a long slide shows stairs and a fine filter sweep cannot be drawn. MIDI 2.0 fixes resolution first, then how devices talk. It does not discard MIDI 1.0; it adds a finer language on the same link and agrees how the two sides switch over.

```image
{"src":"assets/images/prod-midi-2-0-en.svg","alt":"MIDI 2.0 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI 2.0: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should know MIDI 1.0 status and data bytes, the 0 to 127 range, how 14-bit bend is assembled, and what a controller number is. The "what" has two layers: UMP, a way of packing messages into 32-bit words, and the finer resolution that 16-bit velocity and 32-bit controllers allow. The "why" matters because staircase artefacts from low resolution are often heard as a poor sound source, while silence from a failed negotiation is heard as a loose cable. By the end you should answer: what the message is, why negotiation exists, how to hear the resolution gain, and where mistakes hide. All four mean you understand what this upgrade actually solves.

## The problem

Pitch bend uses 14 bits, yet controllers still stop at 0 to 127. Sixteen channels run short once MPE is on. Old and new gear also need rules for fallback and negotiation. Low resolution has audible consequences: a slow slide pauses at each step, soft playing collapses into a few levels, and a filter sweep cannot draw a fine line. Some people shift a 7-bit value left to fake 16 bits; the number gets wider but the information does not — the stairs merely move. The deeper issue is that sender and receiver have no shared agreement about what a message says, so fine data never arrives at all.

## Protocol or message

MIDI 2.0 arrived in 2020 around UMP, where each message occupies one or more 32-bit words. Channel Voice velocity rises to 16 bits, controllers to 32, and pitch bend widens too. MIDI 1.0 messages remain as a compatibility layer. The two sides exchange capability inquiries and negotiate a protocol. Property Exchange describes device abilities in JSON, while Profiles declare behaviour. On the fields: the high nibble of a UMP's first word is the message type, with channel voice using the type associated with 0x2, followed by status and two data slots. A 32-bit controller often arrives as a pair of words — the first carrying the controller number and coarse value, the second the fine value — and only together do they give full resolution. Inquiry happens at connection setup, where both sides declare which message classes they read. If negotiation fails, both fall back to MIDI 1.0 instead of one side insisting on the new format. A Profile declares a set of preset behaviours so devices from different vendors agree on roles.

## Settings and practice

Let the system negotiate when old and new gear meet, rather than forcing a mode. Keep MIDI 1.0 as the export floor so a receiver can fall back. Make high-resolution controllers carry real data, not padded 7-bit values. In practice, first confirm both ends support UMP, then let the human choose rather than rewrite messages. For a fine sweep, check that the controller is declared 32-bit on both ends; otherwise the fine value is truncated. Export a 1.0 fallback for unknown receivers — safer than betting on 2.0 support. Record the negotiation result while debugging; it is easier than repeated re-plugging. Treat bit depths as limits to verify against the actual negotiated state, not guaranteed outcomes.

## What to listen for

Slow slides are smoother, soft playing has finer steps, and filter sweeps lose their staircase. The gain is clearest in small movements, while large gestures hide it. Pick a very slow crescendo: at 7 bits you can count discrete jumps, at 32 bits the level moves continuously. Then listen to soft playing — with more dynamic levels, the quietest notes no longer merge into one volume. The same applies to a filter cutoff creeping through a narrow range, where steps are easiest to catch. A large on/off gesture, by contrast, sounds almost identical at both resolutions, so it makes a poor comparison.

## Common misunderstandings

MIDI 2.0 is not a new connector, since DIN and USB both carry it. It is not an audio protocol. UMP is not a file format, and SMF remains a separate container. Another mistake is assuming a 32-bit controller is louder or wider than a 7-bit one: the bit count changes available steps, not the level ceiling. Nor does enabling 2.0 make every parameter finer — only controllers explicitly declared high-resolution use the new width. Negotiation is not a permanent switch either; rebuild the link and the capability check must run again, or one side keeps speaking the new language while the other has returned to the old.

```audiolab
{"type": "instrument", "gm": "Violin", "synth": "bowed", "phrase": ["A4", "B4", "C5", "D5"], "label": "The ceiling of seven bits", "label_en": "The ceiling of seven bits", "hint": "听长音的音高，再想 32 位控制器能画出多细的曲线", "hint_en": "Hear the held pitch and imagine how finely a 32-bit controller could draw the curve"}
```

## Executable steps

List every device on the chain and mark the protocol version each supports. After connecting, read the negotiation result and record whether the link runs 2.0 or falls back to 1.0. Choose one controller and sweep a narrow range, listening first under 1.0 and then under 2.0, comparing smoothness rather than loudness. Check that both words of a high-resolution controller were written; a coarse value with an empty fine half is no upgrade. Finally export a 1.0 fallback and confirm the receiving device plays it. Keep a checkable result at each step — "negotiated fallback" or "fine half empty" — rather than "sounds smoother to me".

## A concrete case

In the library, oga-000087 has 11637 pitch-bend messages packed into a 14-bit range while controllers stay at 0 to 127, a clear case of low resolution compensated by event density. pdmx-002317 holds 55564 CC2 messages with only 0 to 127 values across all 16 channels, showing that "many controllers" and "fine resolution per controller" are different matters. musicnet-000303 has 15222 CC11 messages in the same 7-bit range, its crescendo built from sheer event count. Listen for smoothness in small movements and remember that figures should be verified by parsing; these entries only model the approach.

## Failure cases and checks

List faults by symptom and confirm negotiation before discussing resolution — the order matters.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| New device is silent | Both sides disagree after failed negotiation | Negotiation result and reconnect log | Reconnect and re-read capabilities |
| Fine values have no effect | Only the coarse half was written | Is the fine word present | Write the fine half or fix the declaration |
| Sweep still steps | Receiver truncates to 7 bits | Bit-width declarations on both ends | Align widths or fall back to 1.0 |
| Export will not open | Only 2.0 was exported | Is a 1.0 fallback present | Export a 1.0 copy |
| No audible difference | Comparison used a large gesture | Was a small continuous change used | Repeat with a narrow crescendo |

## Exercises and acceptance: how to hear it and where it goes wrong

Start with a comparison: play a very slow crescendo in the 1.0 export and then the 2.0 version, and name where the staircase disappears; if you cannot, reduce the movement and try again. Next, rebuild the link and re-read the negotiation result, so you can predict which language both ends speak before playback. Acceptance is concrete: you can say why a UMP 32-bit word is not an SMF container, why 16-bit velocity is not louder, and why both halves of a 32-bit controller are needed. The places to go wrong are treating bit depth as volume, the new protocol as a new connector, and negotiation as permanent. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:midi-protocol]], [[instrument:midi-controller]], [[glossary:latency]].
:::
