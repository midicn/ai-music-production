---
id: audio-vs-midi-tracks
site: prod
cat: A1
title: 音频轨与 MIDI 轨
title_en: Audio and MIDI Tracks
summary: 一条存声音，一条存演奏动作，编辑自由度与音色来源都不同。
summary_en: One stores sound, the other stores performance, so editability and sound source differ in ways that shape the whole session.
level: standard
tags: [DAW, 音频轨, MIDI, 工作流]
tags_en: [DAW, audio track, MIDI, workflow]
alias: [音频轨, MIDI轨, 音频与MIDI, audio track, MIDI track]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:velocity]]"
  - "[[glossary:sample-rate]]"
instances:
  - groove-000007 | 摇滚鼓循环，既能当音频切片，也能用 MIDI 重排
  - atepp-000195 | 钢琴独奏的踏板与弱音，只在 MIDI 事件里能逐项修改
  - pdmx-000210 | 多声部协奏曲，分谱后常是 MIDI 与音频轨并存
sources:
  - 音频轨与 MIDI 轨的数据结构差异；MIDI 规范与数字音频教材是主要依据。
  - 切片、冻结与延迟补偿的做法——依据来自 DAW 文档。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
音频轨存的是声音，MIDI 轨存的是演奏动作。两者都能出声，但你能改的东西完全不同。

## 读者前提与学习目标

读这篇之前，你需要能在工程里认出一条波形轨和一条事件轨，并知道冻结与渲染会把哪一种变成哪一种。不需要会编程，但要能把同一段钢琴分别导成音频与 MIDI。读完你应该能回答四个问题：两种轨各存什么，改一个音高时各要做什么，哪些声部该保留 MIDI，以及延迟补偿为什么必须检查。选择哪一种轨，先问自己后面还要改什么。

## 要解决的事

改一个音高，音频要重录或变调，MIDI 改一个数字即可；可 MIDI 离开音源就没有声音。选择哪一种轨，先问自己后面还要改什么。

## 它怎么工作

音频轨是采样序列，编辑单位是波形，切片、淡化与时间拉伸都在采样上做。MIDI 轨是事件流，编辑单位是音符、力度与控制变化，回放时才由音源生成声音。冻结或渲染把 MIDI 变成音频，也把可改性换成稳定。

## 参数与取舍

需要改速度、移调或换音色的声部保留 MIDI；人声、吉他等以音色与演奏细节为主的内容存音频。注意延迟补偿，别让 MIDI 轨与音频轨差出几个毫秒。

## 耳朵要抓的点

同一段钢琴，音频与 MIDI 的差别常在踏板、噪声与力度细节。MIDI 回放容易过于整齐，音频则保留演奏的毛边。听的时候先找尾音，再找弱音。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4"],"label":"同一段钢琴的两种存法","label_en":"One piano phrase, two ways to store it","hint":"听力度与尾音，想象哪些还能改","hint_en":"Hear velocity and tail, then ask what can still change"}
```

## 容易弄错的

MIDI 不是声音，只是指令。音频轨也不是不能量化，切片之后同样可以对网格。

```image
{"src":"assets/images/prod-audio-vs-midi-tracks.svg","alt":"音频轨与 MIDI 轨的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audio and MIDI Tracks: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，对每个声部问一句后面还要改什么：需要改速度、移调或换音色的保留 MIDI，以音色与演奏细节为主的存音频。第二步，把人声、吉他等演奏细节放进音频轨，切片、淡化与时间拉伸都在采样上做。第三步，MIDI 轨只记音符、力度与控制变化，回放时由音源生成声音。第四步，需要稳定时冻结或渲染成音频，同时留一份 MIDI。第五步，检查延迟补偿，别让 MIDI 轨与音频轨差出几毫秒。步骤是起点示例。

## 具体案例

以 groove-000007 的摇滚鼓循环为例，它既能当音频切片，也能用 MIDI 重排，可以两种都做一遍对比：切片后改长度，重排后改节奏型。atepp-000195 的钢琴独奏里，踏板与弱音只在 MIDI 事件里能逐项修改，把事件列表打开逐条看一遍。pdmx-000210 是多声部协奏曲，分谱后常是 MIDI 与音频轨并存，适合核对哪些轨需要继续可改。三条都能直接听，差异能逐项核对。

## 失败案例与排查

第一种失败是把 MIDI 当成声音，导出后没有音源就静音，排查时确认回放链路里有音源。第二种是音频想改音高只能重录或变调，先在录入前决定用哪种轨。第三种是冻结后失去可改性，只留了音频，冻结时同时保留 MIDI。第四种是 MIDI 与音频轨差出几毫秒，打开延迟补偿再对一次。第五种是以为音频轨不能量化，切片之后同样可以对网格。

| 症状 | 先查什么 | 处理动作 |
|---|---|---|
| MIDI 轨回放静音 | 回放链路里有没有音源 | 加载音源或渲染成音频 |
| 音频想改音高很麻烦 | 录入前有没有决定轨类型 | 需要改音高的声部保留 MIDI |
| 冻结后不能再改 | 是否只留了音频 | 冻结时保留一份 MIDI |
| 两轨差几毫秒 | 延迟补偿是否开启 | 打开补偿并对齐零点 |
| 以为音频不能对齐 | 切片后是否能对网格 | 切片后同样可以量化 |

## 练习与验收标准

练习时选一段钢琴，分别存成音频与 MIDI，按五步各做一次处理，再按三条验收：在 MIDI 里改一个音高后回放正确，音频轨改同样内容需要重录或变调，两者差异能说清；冻结后同时留有音频与 MIDI，MIDI 仍能改；打开延迟补偿后，两种轨的首尾对齐，听不出错拍。三条都过，说明选轨是按后续修改需求做的。

复核时把两种轨并排放在时间线上，零点对齐后单独播放各自的开头与结尾，确认听不出错拍。在 MIDI 事件表里找出三处可改项：音高、力度与踏板，逐项改完回听，确认回放跟着变；在音频上找对应的三处，记录哪些需要重录或变调。每次只改一处，改完隔一天复听，差异仍然成立才算过。把冻结前的 MIDI 与冻结后的音频成对命名归档，名字只差一个后缀，避免下次拿错版本。另留一份延迟补偿关闭的对照，与开启版交替播放，确认补偿确实消除了错拍而不是掩盖了别的问题。把对照文件与选轨理由一起随工程交付，对方能直接看出哪些轨还可以改。选轨理由写成一句话，注明后面还要改什么，写不出来的声部先按音频处理。每次复核只改事件表里记录的那一处，改完把新旧版本并排，确认其余事件没有跟着变。若两种轨的听感同时变了，先查是不是延迟补偿被误改，再决定是否继续。归档时附上当天的对比结论，隔周回看能看出判断有没有漂移。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:velocity]]、[[glossary:sample-rate]]。
:::

::: en
An audio track stores sound; a MIDI track stores performance. Both make sound, but what you can change afterwards is completely different.

```image
{"src":"assets/images/prod-audio-vs-midi-tracks-en.svg","alt":"音频轨与 MIDI 轨的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audio and MIDI Tracks: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

Before reading, you should be able to recognise a waveform track and an event track in a session and know which one freezing or rendering turns into the other. You do not need to program, but you must be able to render the same piano passage to audio and to MIDI. By the end you should answer four questions: what each track stores, what changes a pitch in each, which parts should stay as MIDI, and why delay compensation must be checked. Choose the track by asking what you still need to edit.

## The problem to solve

To change a pitch, audio must be re-recorded or shifted, while MIDI needs one number changed; yet MIDI makes no sound without an instrument. Which track to use depends on what you still need to edit.

## How it works

An audio track is a sample sequence. Editing works on the waveform, so slicing, fades and time-stretching all touch samples. A MIDI track is an event stream. Editing works on notes, velocity and controller changes, and an instrument generates sound at playback. Freezing or rendering turns MIDI into audio and trades editability for stability.

## Settings and trade-offs

Keep MIDI for parts that need tempo changes, transposition or a different sound. Keep audio for voices, guitars and anything whose character is in the performance. Watch delay compensation so MIDI and audio tracks do not drift by a few milliseconds.

## What the ear catches

On the same piano passage, audio and MIDI differ in pedal, noise and velocity detail. MIDI playback tends to sound too even; audio keeps the rough edges. Listen for the tail first, then for the quiet notes.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "D4", "E4", "G4"], "label": "One piano phrase, two ways to store it", "label_en": "One piano phrase, two ways to store it", "hint": "听力度与尾音，想象哪些还能改", "hint_en": "Hear velocity and tail, then ask what can still change"}
```

## Easy to get wrong

MIDI is not sound, only instructions. Audio tracks are not unquantisable either; after slicing, they can be aligned to a grid.

## Actionable steps

First, ask of each part what still needs changing: keep MIDI for tempo changes, transposition or a different sound, and use audio where character lies in the performance. Second, put voices and guitars on audio tracks, where slicing, fades and time-stretching work on samples. Third, let a MIDI track hold only notes, velocity and controller changes, with an instrument generating sound at playback. Fourth, freeze or render to audio when stability matters, but keep a copy of the MIDI. Fifth, check delay compensation so MIDI and audio tracks do not drift by a few milliseconds. These steps are starting examples.

## A concrete case

Take the rock drum loop groove-000007, usable as audio slices or rearranged via MIDI, and do both: change the length after slicing and change the rhythmic pattern after rearranging. In the piano solo atepp-000195, pedal and soft notes can be edited item by item only in MIDI events; open the event list and read through it. pdmx-000210 is a multi-part concerto where parts are often MIDI and audio side by side after extraction, useful for checking which tracks still need to be editable. All three are directly listenable and the differences can be checked item by item.

## Failure cases and how to troubleshoot

The first failure is treating MIDI as sound, so it falls silent without an instrument; check the playback chain. The second is audio that needs a pitch change and must be re-recorded or shifted; decide the track type before recording. The third is losing editability after freezing with only audio left; keep the MIDI when freezing. The fourth is MIDI and audio drifting by a few milliseconds; enable delay compensation and align the zero point. The fifth is assuming audio cannot be quantised; after slicing it can still be aligned to a grid.

| Symptom | Check first | Action |
|---|---|---|
| MIDI track plays back silent | Whether an instrument is in the playback chain | Load an instrument or render to audio |
| Changing a pitch in audio is awkward | Whether the track type was decided before recording | Keep MIDI for parts needing pitch edits |
| Editability lost after freezing | Whether only audio was kept | Keep a MIDI copy when freezing |
| Tracks drift by milliseconds | Whether delay compensation is on | Enable compensation and align the zero point |
| Audio assumed to be unquantisable | Whether slices can align to the grid | Quantise after slicing |

## Practice and acceptance criteria

Practise with one piano passage stored both as audio and as MIDI, process each using the five steps, then self-check against three conditions: changing a pitch in MIDI plays back correctly while the same change in audio needs a re-record or shift, and you can explain the difference; after freezing you hold both audio and MIDI with the MIDI still editable; with delay compensation on, both tracks align at the head and tail with no audible timing error. If all three hold, the track choice followed the editing need.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:velocity]], [[glossary:sample-rate]].
:::
