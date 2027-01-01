---
id: musicxml-and-exchange
site: prod
cat: B6
title: 乐谱交换格式
title_en: Score Exchange Formats
summary: MusicXML 保布局、MIDI 保时值，跨软件交付要先想清楚丢掉什么。
summary_en: MusicXML keeps layout and MIDI keeps timing; before moving a score between programs, decide what may be lost.
level: standard
tags: [MusicXML, 交换格式, 记谱软件, 互操作]
tags_en: [MusicXML, exchange format, notation software, interoperability]
alias: [MusicXML, 乐谱交换, 格式转换, score exchange]
links:
  - "[[glossary:daw]]"
  - "[[glossary:tempo]]"
  - "[[glossary:timbre]]"
instances:
  - thesession-015842 | 爱尔兰传统曲调的单声部旋律，最考验交换格式是否保住装饰音（C1）
  - musicnet-000068 | 贝多芬弦乐四重奏的多声部织体，跨软件交换时看声部是否错位（C1）
  - atepp-007103 | 莫扎特回旋曲的钢琴织体，看交换后连音线与力度是否还在（C1）
sources:
  - MusicXML 的设计目标与常见丢失项，对照公开格式文档整理。
  - 记谱软件与 DAW 之间的往返流程（软件公开说明）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 常见卡点

作曲、编曲、排版、录音常在不同软件里完成。把一份谱子从记谱软件送到 DAW，或从 DAW 送回记谱软件，需要一种双方都能读的格式。选错格式，结果可能是一堆没有连音线的音符，或者完全错位的声部。

## 读者前提与学习目标

开始前只要能分清两件事：谱面上的记号与音频里的时间事件不是同一种信息。不需要先学格式规范，知道连音线是画在纸上的、而 MIDI 里只有一个个音就够。读完应做到四件事：说出 MusicXML 与 MIDI 各自保存什么；解释为什么 MIDI 往返会丢连音而 MusicXML 往返会丢自由速度；导出前列出要检查的记号清单；交付时说明为什么 PDF 要与源文件一起给。文中提到的版本与封装选择都是起点和示例，用来建立尺度感，不是固定做法。下面的可执行步骤、具体案例、失败排查与练习验收，是通向这些目标的具体路径。

## 为什么会这样

MusicXML 用结构化标签描述音符、休止、连音、力度、歌词与版面，目标是把记谱信息完整搬过去，包括换行与小节分配。MIDI 文件只描述演奏事件：音高、时值、力度、通道，不描述谱面。所以 MIDI 往返会丢掉连音、装饰音写法、分句与版面，而 MusicXML 往返能保住谱面，但演奏细节（如摇摆、自由速度）表达不出来。压缩的 MusicXML 只是换了封装，内容一样。部分软件还支持自己的原生格式，互通性最差。

两种格式的分工来自它们要解决的问题不同：MusicXML 要让另一台机器把谱面画出来，所以必须记下符号与坐标；MIDI 要让另一台机器把声音放出来，所以必须记下事件与时间。符号无法完整翻译成时间事件，时间事件也无法反推出符号，这就是往返必然有损的根源。压缩格式不改变内容，因此跨版本时优先用未压缩文件，减少兼容问题的变量。

## 怎么绕过去

谱面交付优先用 MusicXML，演奏交付优先用 MIDI。导出前检查连音、装饰音、力度与歌词是否都在。导入 DAW 后量化要谨慎，别把装饰音抹平。从 DAW 回记谱软件时，先整理声部与拍号，再交给排版。跨版本时用未压缩格式，减少兼容问题。交付包里同时附 PDF 与源文件，接收方才有选择。

判断顺序是先问这次交换的目的是什么：给印刷用、给继续编辑用，还是给播放用。目的决定格式，格式决定要检查什么。量化要谨慎，因为装饰音在 MIDI 里只是更短的音符，一刀切会把它们贴成同样的长度。从 DAW 回来时先整理声部与拍号，否则排版阶段会不断遇到错位。PDF 加源文件的组合给接收方留下选择，而不是替他决定要哪一种。

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["D4","E4","F#4","G4","A4","G4","F#4","E4"],"label":"装饰音的位置","label_en":"Where the ornaments sit","hint":"装饰音在谱面上是记号，在 MIDI 里只是更短的音符，交换时最容易变形","hint_en":"Ornaments are marks on the page but short notes in MIDI, the first thing to deform in exchange"}
```

```image
{"src":"assets/images/prod-musicxml-and-exchange.svg","alt":"乐谱交换格式的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Score Exchange Formats: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确定这次交换的目的：印刷、继续编辑还是只播放，据此选 MusicXML 或 MIDI。
2. 导出前列一张检查清单：连音线、装饰音、力度、歌词、拍号与换行。
3. 从记谱软件导出 MusicXML，用未压缩格式跨版本传递。
4. 导入 DAW 后先核对小节数、声部数与首尾音，再决定量化强度。
5. 量化时保留一点余量，确认装饰音没有被贴成同样的长度。
6. 从 DAW 回到记谱软件前，先整理声部与拍号，避免排版阶段反复错位。
7. 回谱后再核对一遍连音、力度与歌词，确认往返没有丢记号。
8. 交付时同时附 PDF 与可编辑源文件，并写明交换目的与所用格式。

## 听这几处

在传统曲调里听装饰音是否还在，在四重奏里听四个声部有没有错位，在钢琴回旋曲里听连音与力度是否保住。格式问题往往在打开文件的那一刻就暴露，不必等到演奏。

装饰音是最早出问题的地方：在谱面上它是记号，在 MIDI 里只是更短的音符，交换时最先变形。四个声部的错位通常一看就知道，不需要播放；但如果只看第一页，后面的声部交换可能漏掉。连音与力度在回旋曲里容易检查，因为织体清楚，一旦断掉很显耳。格式问题往往打开文件就能发现，所以先做视觉核对，再用听觉确认演奏细节。

## 具体案例

拿 thesession-015842 做第一组对照：爱尔兰传统曲调的单声部旋律最考验交换格式是否保住装饰音，照可执行步骤第 5 步检查量化是否把它们抹平。第二组用 musicnet-000068，贝多芬弦乐四重奏的多声部织体适合看跨软件交换后声部有没有错位，重点核对小节数与声部数。第三组用 atepp-007103，莫扎特回旋曲的钢琴织体适合看连音线与力度是否保住。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 打开后没有连音线 | 用了 MIDI 而不是 MusicXML 做谱面交换 | 改用 MusicXML 重新导出，再核对连音 |
| 装饰音听起来一样长 | 导入后量化把短音符贴平 | 降低量化强度，确认装饰音长度有差别 |
| 四个声部错位 | 从 DAW 回谱前没有整理声部与拍号 | 先在 DAW 里理顺声部，再导出回谱 |
| 某台机器打不开文件 | 跨版本用了压缩格式或原生格式 | 换未压缩 MusicXML 再试一次 |
| 自由速度听起来被拉直 | 用 MIDI 承载演奏细节 | 改用 MusicXML 或接受自由速度无法表达 |
| 接收方无法继续编辑 | 只交了 PDF | 同时附上 MusicXML 或可编辑源文件 |

## 常见误解

压缩的 MusicXML 与原文件是同一份内容，只是换了封装，不是另一种格式。MIDI 也不是乐谱的轻量版，它根本不描述谱面。格式开放不等于到哪都一样，跨版本仍需先试一遍再交付。

## 练习与验收标准

练习一：对同一段谱分别导出 MusicXML 与 MIDI，列出各自丢掉的信息。验收标准是能说出为什么谱面交付用前者、演奏交付用后者，并能举出至少两项 MIDI 无法保留的记号。

练习二：在 thesession-015842 上做一次带量化的导入，比较装饰音处理前后的长度。验收标准是能指出量化把哪一类音符抹平，并说明怎样保留余量。

练习三：在 musicnet-000068 上做一次往返，核对小节数、声部数与首尾音。验收标准是能说明为什么整理声部与拍号要放在回谱之前。

练习四：为一段谱准备交付包。验收标准是同时给出 PDF 与源文件，并写明交换目的与所用格式，让接收方有选择。

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:tempo]]、[[glossary:timbre]]。
:::

::: en
## Common snags

Writing, arranging, engraving and recording often happen in different programs. Sending a score from notation software to a DAW, or back again, needs a format both sides can read. Choose badly and you get notes without slurs, or parts in the wrong place.

## Prerequisites and learning goals

Before starting, it is enough to tell apart two kinds of information: the marks on a page and the time events in audio. You do not need format specifications first; knowing that a slur is drawn while MIDI holds individual notes is enough. By the end you should be able to do four things: say what MusicXML and MIDI each store; explain why a MIDI round trip loses slurs while a MusicXML round trip loses free timing; list the markings to check before export; and say why a PDF should travel with the source file. The version and wrapper choices mentioned are starting points and examples for getting a sense of scale, not fixed practice. The executable steps, concrete case, troubleshooting and exercises below are the route to those goals.

## Why it happens

MusicXML describes notes, rests, slurs, dynamics, lyrics and layout with structured tags, aiming to carry notation information intact, including line and bar breaks. A MIDI file describes performance events only: pitch, duration, velocity, channel, not the page. So a MIDI round trip loses slurs, ornament spelling, phrasing and layout, while a MusicXML round trip keeps the page but cannot express swing or free timing. Compressed MusicXML is the same content in a different wrapper. Some programs also offer native formats with the poorest interoperability.

The division comes from the problems the formats solve: MusicXML must let another machine draw the page, so it records symbols and coordinates; MIDI must let another machine play the sound, so it records events and time. Symbols cannot be fully translated into time events, and time events cannot be reverse-engineered into symbols — that is why round trips are always lossy. Compression does not change content, so use uncompressed files across versions to reduce variables.

```image
{"src":"assets/images/prod-musicxml-and-exchange-en.svg","alt":"乐谱交换格式的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Score Exchange Formats: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to get around it

Deliver notation as MusicXML and performance as MIDI. Before exporting, check that slurs, ornaments, dynamics and lyrics survive. Quantise cautiously after import so ornaments are not flattened. When returning from a DAW to notation, tidy voices and time signatures first, then hand it to engraving. Use uncompressed files across versions to reduce compatibility trouble. Ship a PDF alongside the source file so the recipient has a fallback.

Ask first what the exchange is for: print, further editing, or playback only. The purpose decides the format, and the format decides what to check. Quantise cautiously because an ornament in MIDI is just a shorter note, and a blunt pass makes them all the same length. On the way back from a DAW, tidy voices and time signatures first or the engraving stage will keep meeting misalignment. PDF plus source gives the recipient a choice instead of deciding for them.

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["D4","E4","F#4","G4","A4","G4","F#4","E4"],"label":"Where the ornaments sit","label_en":"Where the ornaments sit","hint":"Ornaments are marks on the page but short notes in MIDI, the first thing to deform in exchange","hint_en":"Ornaments are marks on the page but short notes in MIDI, the first thing to deform in exchange"}
```

## Executable steps

1. Decide the purpose of the exchange — print, further editing or playback only — and choose MusicXML or MIDI accordingly.
2. Before exporting, write a checklist: slurs, ornaments, dynamics, lyrics, time signatures and line breaks.
3. Export MusicXML from the notation program, using an uncompressed file across versions.
4. After importing into the DAW, check bar count, voice count and first and last notes before deciding quantise strength.
5. Leave some quantise strength in reserve and confirm ornaments have not been snapped to equal lengths.
6. Before returning from the DAW, tidy voices and time signatures to avoid repeated misalignment at engraving.
7. Back in notation, recheck slurs, dynamics and lyrics to confirm the round trip lost no markings.
8. Deliver a PDF together with the editable source and state the purpose and format used.

## Listen to these

On the traditional tune, whether ornaments survive; on the quartet, whether four parts stay aligned; on the piano rondo, whether slurs and dynamics remain. Format problems usually show the moment the file opens, long before anyone plays it.

Ornaments fail first: on the page they are marks, in MIDI just shorter notes, and they deform earliest in an exchange. Misalignment of four parts is usually visible without playback, but checking only page one can miss a later swap. Slurs and dynamics are easy to check in a rondo because the texture is clear and a break is obvious to the ear. Format problems often appear the moment the file opens, so do a visual check first and use listening to confirm performance details.

## A concrete case

Use thesession-015842 for the first comparison: an Irish traditional tune is the hardest test of whether an exchange keeps ornaments, so follow step 5 and check whether quantisation flattened them. The second pair is musicnet-000068, whose Beethoven quartet texture shows whether parts stay aligned after an exchange, with bar and voice counts as the first check. The third is atepp-007103, whose Mozart rondo texture shows whether slurs and dynamics survive. All three are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| No slurs after opening | MIDI used for a notation exchange | Re-export as MusicXML and check slurs again |
| Ornaments all sound the same length | Quantisation snapped shorter notes flat | Lower quantise strength and confirm lengths differ |
| Four parts misaligned | Voices and time signatures not tidied before returning | Sort voices in the DAW before exporting back to notation |
| A machine cannot open the file | A compressed or native format used across versions | Try uncompressed MusicXML instead |
| Free timing sounds straightened | MIDI used to carry performance detail | Use MusicXML or accept that free timing cannot be expressed |
| Recipient cannot keep editing | PDF delivered alone | Include MusicXML or an editable source alongside it |

## Common misunderstandings

Compressed MusicXML is the same content in a different wrapper, not another format. MIDI is not a lightweight score; it does not describe the page at all. An open format does not behave identically everywhere, so test across versions before delivery.

## Exercises and acceptance criteria

Exercise one: export the same passage as MusicXML and as MIDI, then list what each loses. The acceptance criterion is explaining why notation delivery uses the former and performance the latter, with at least two markings MIDI cannot retain.

Exercise two: import thesession-015842 with quantisation and compare ornament lengths before and after. The acceptance criterion is naming which class of notes was flattened and how to leave reserve.

Exercise three: do one round trip on musicnet-000068 and check bar count, voice count and first and last notes. The acceptance criterion is explaining why voices and time signatures are tidied before returning to notation.

Exercise four: prepare a delivery package for a passage. The acceptance criterion is providing both a PDF and a source file, with the purpose and format stated so the recipient has a choice.

## Related entries

See also: [[glossary:daw]], [[glossary:tempo]], [[glossary:timbre]].
:::
