---
id: gs-and-xg
site: prod
cat: B1
title: GS 与 XG 扩展
title_en: GS and XG Extensions
summary: GS 与 XG 在 GM 之上扩展音色库、鼓组与效果，复位方式各不相同。
summary_en: GS and XG extend GM with banks, drum kits and effects, each with its own reset.
level: standard
tags: [MIDI, GS, XG, 音色库]
tags_en: [MIDI, GS, XG, sound bank]
alias: [GS, XG, Roland GS, Yamaha XG, 扩展音色]
links:
  - "[[glossary:midi-protocol]]"
  - "[[instrument:digital-piano]]"
  - "[[instrument:drum-kit]]"
instances:
  - musicnet-000300 | 开头 GM System On 之后紧跟 GS 复位，弦乐分到 40 到 43 号音色
  - musicnet-000301 | 同一组复位，18 条轨只用 5 个通道，弦乐仍按 GS 分声部
  - musicnet-000302 | 复位后低音提琴通道在 43 与 45 号音色之间往返
sources:
  - Roland GS 复位与 Yamaha XG System On 的字节序列——依据来自公开规范。
  - GM System On 与库选择控制器的约定，对照通用 MIDI 规范整理。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="GS 与 XG 扩展">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">GS 与 XG 扩展</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">GS 与 XG 在 GM 之上扩展音色库、鼓组与效果，复位方式各不相同。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">问题</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">协议或消息</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">参数与做法</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">听什么</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">常见误解</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标：这是什么</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么这些判据成立</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤：怎么听出来</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查：哪里容易错</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
GM 只保证 128 个音色，编制一大就不够用。GS 与 XG 都想解决这件事，却各自修了一条路。

## 问题

同一个音色号，在 GS 设备上是弦乐，在 XG 设备上可能变成别的东西。文件没有写库号与复位，换一台音源就面目全非。

## 协议或消息

两者都先用 CC0 与 CC32 选库，再发 Program Change。GS 是 Roland 的扩展，增加声部、鼓组与效果参数，复位是 F0 41 10 42 12 40 00 7F 00 41 F7。XG 是 Yamaha 的扩展，用系统块管理音色、鼓组与效果，复位是 F0 43 10 4C 00 00 7E 00 F7。GM 复位是 F0 7E 7F 09 01 F7，三者不能混用。

## 参数与做法

文件开头先发 GM System On，再发目标扩展的复位，顺序反了音源会回到默认。选音色时先写库号，再写音色号，缺一项就会落到另一件乐器。跨设备前查清对方支持哪一级扩展，也要确认鼓组编号是否一致。不要假设 GS 的库号在 XG 上同义。

## 听什么

同一段弦乐，GS 与 XG 的默认混响与音头不同。复位发错，鼓组会落到旋律音色上，镲片变成钢琴键。

## 常见误解

GS 不是 GM 的同义词。XG 不是 GS 的升级。复位只改设置，不改文件里的音符。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","B4"],"label":"复位之后的弦乐","label_en":"Strings after a reset","hint":"听齐奏的混响，再想 GS 复位把空间与音色库改回默认","hint_en":"Hear the section reverb and imagine a GS reset returning space and bank to default"}
```

## 为什么这些判据成立

同一个音色号，在 GS 设备上是弦乐，在 XG 设备上可能变成别的东西；文件没有写库号与复位，换一台音源就面目全非。两者都先用 CC0 与 CC32 选库，再发 Program Change，所以缺一项就会落到另一件乐器。GS 是 Roland 的扩展，增加声部、鼓组与效果参数，复位是 F0 41 10 42 12 40 00 7F 00 41 F7；XG 是 Yamaha 的扩展，用系统块管理音色、鼓组与效果，复位是 F0 43 10 4C 00 00 7E 00 F7；GM 复位是 F0 7E 7F 09 01 F7。三者不能混用：复位改的是音源状态，不是文件里的音符，发错顺序音源会回到默认。

```image
{"src":"assets/images/prod-gs-and-xg.svg","alt":"GS 与 XG 扩展的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for GS and XG Extensions: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 在文件开头先发 GM System On，再发目标扩展的复位；顺序反了音源会回到默认。
2. 选音色时先写 CC0 与 CC32 的库号，再写 Program Change；两个控制器缺一项就会落到别的乐器。
3. 对照本库文件核对：开头 GM System On 之后紧跟 GS 复位，弦乐分到四十到四十三号音色。
4. 检查通道数与实际轨数的差别：十八轨文件只用五个通道时，按通道而非按轨核对库号。
5. 跨设备前确认对方支持哪一级扩展，并核对鼓组编号；不要假设 GS 的库号在 XG 上同义。
6. 回到本页 audiolab：听齐奏的混响，再想 GS 复位把空间与音色库改回默认；若复位发错，鼓组会落到旋律音色上。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 弦乐变成别的乐器 | 没写库号就发 Program Change | 起点：补 CC0 与 CC32 |
| 换设备后全变默认 | 复位序列缺失或顺序反了 | 起点：先 GM System On，再目标扩展复位 |
| 鼓组变成钢琴 | 鼓组编号未核对 | 起点：查目标设备的鼓组映射 |
| 同一轨乐器反复变 | 库选择只写了其中一项 | 起点：CC0 与 CC32 成对检查 |
| GS 与 XG 声音不同 | 把库号当成跨扩展同义 | 起点：在目标扩展上重新查表 |
| 音符没错但音色全错 | 误以为复位改音符 | 起点：复位只改状态，查消息顺序 |

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[instrument:digital-piano]]、[[instrument:drum-kit]]。
:::

::: en
```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="GS and XG Extensions">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">GS and XG Extensions</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">GS and XG extend GM with banks, drum kits and effects, each with its own reset.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">The problem</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Protocol or message</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Settings and practice</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What to listen for</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Common misunderstandings</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Prerequisites and learning goals: what this is</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why these criteria hold</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps: how to hear it</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting: where it goes wrong</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
GM guarantees 128 sounds, thin for a large arrangement. GS and XG both attack the limit, each along its own road.

```image
{"src":"assets/images/prod-gs-and-xg-en.svg","alt":"GS 与 XG 扩展的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for GS and XG Extensions: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

The same program can be strings on GS and something else on XG. Without bank numbers and a reset in the file, changing the sound source changes everything.

## Protocol or message

Both select a bank with CC0 and CC32 before Program Change. GS is Roland's extension, adding parts, drum kits and effect parameters, reset by F0 41 10 42 12 40 00 7F 00 41 F7. XG is Yamaha's, managing voices, kits and effects through system blocks, reset by F0 43 10 4C 00 00 7E 00 F7. The GM reset is F0 7E 7F 09 01 F7, and the three do not interchange.

## Settings and practice

Send GM System On at the top of a file, then the reset of the target extension. Write the bank before the program number. Check which extension a device supports before exchange. Never assume a GS bank means the same on XG.

## What to listen for

The same string passage has a different default reverb and attack under GS and XG. A wrong reset drops the drum kit onto a melodic program, turning cymbals into piano keys.

## Common misunderstandings

GS is not a synonym for GM. XG is not an upgrade of GS. A reset changes settings, not the notes in the file.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C4", "E4", "G4", "B4"], "label": "Strings after a reset", "label_en": "Strings after a reset", "hint": "听齐奏的混响，再想 GS 复位把空间与音色库改回默认", "hint_en": "Hear the section reverb and imagine a GS reset returning space and bank to default"}
```

## Walkthrough

1. Send GM System On at the top of the file, then the reset of the target extension; the reverse order returns the instrument to default.
2. Write CC0 and CC32 bank numbers before Program Change; a missing controller lands on another instrument.
3. Check against the library file: GM System On is followed by the GS reset and strings are split into programs 40 to 43.
4. Check the difference between channel count and track count: in an eighteen-track file using five channels, verify banks by channel, not by track.
5. Confirm which extension the destination supports and compare drum kit numbers; never assume a GS bank means the same on XG.
6. Return to the audiolab: hear the section reverb, then imagine a GS reset returning space and bank to default; with a wrong reset the drum kit lands on a melodic program.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| Strings become another instrument | Program Change without bank number | Starting point: add CC0 and CC32 |
| Everything resets on another device | Reset missing or in the wrong order | Starting point: GM System On first, then the target reset |
| Drum kit becomes piano | Drum kit number not checked | Starting point: check the destination kit map |
| One track keeps changing instruments | Only one bank controller written | Starting point: check CC0 and CC32 as a pair |
| GS and XG sound different | Bank numbers treated as interchangeable | Starting point: look the bank up again in the target extension |
| Notes right, all timbres wrong | Reset mistaken for changing notes | Starting point: a reset changes state only, check message order |

## Exercises and acceptance criteria

Exercise one: write the byte sequences of the GM, GS and XG resets and say which maker each belongs to. Pass: the three are not interchanged. Exercise two: add bank selection to a file containing Program Change so strings fall in the required range. Pass: CC0 and CC32 appear as a pair. Exercise three: migrate a passage between two devices and list the first three checks. Pass: reset, bank number and kit number are all present. Pass all three and you can read an extension file as a checkable message sequence.

## Related entries

See also: [[glossary:midi-protocol]], [[instrument:digital-piano]], [[instrument:drum-kit]].
:::
