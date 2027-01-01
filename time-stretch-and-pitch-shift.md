---
id: time-stretch-and-pitch-shift
site: prod
cat: B4
title: 时间拉伸与变调
title_en: Time Stretching and Pitch Shifting
summary: 拉伸改时长不改音高，变调改音高不改时长，两者都会留痕。
summary_en: Stretching changes duration, shifting changes pitch, and both leave traces on the material.
level: standard
tags: [时间拉伸, 变调, 算法]
tags_en: [time stretch, pitch shift, algorithm]
alias: [时间拉伸, 音高变换, time stretch, pitch shift]
links:
  - "[[glossary:pitch]]"
  - "[[glossary:octave]]"
  - "[[glossary:timbre]]"
instances:
  - pdmx-002097 | 《野蜂飞舞》的快速音群被拉伸后会露出颗粒与重复
  - giantmidi-003263 | 萨蒂《玄秘曲》速度慢，变调后共振峰的移动很容易听出
  - mutopia-000546 | 布拉姆斯艺术歌曲有人声与钢琴，变调时共振峰是否保留一听便知
sources:
  - Curtis Roads, The Computer Music Tutorial — 用于核对相位声码器与颗粒合成的说明。
  - Jean Laroche, Mark Dolson, Improved Phase Vocoder Time-Scale Modification — 用于核对瞬态处理的结论。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 起点：一个问题

把一段录音放慢，为什么音高不变，但鼓点会变得黏糊？

## 读者前提与学习目标

先分清两个动作：拉伸改时长，变调改音高。它们看起来像同一件事，走的路径却不同。读完应做到四件事：说清拉伸与变调各自保持什么、改变什么；判断一段处理后的痕迹来自瞬态被抹开还是共振峰被移动；按起点式的比例与半音数做一次处理并验收；知道哪些素材不适合大幅拉伸。文中的正负 15% 与五个半音都是起点和示例，用来设边界，不是通用上限。

## 声音是怎么来的

时间拉伸改变时长而保持音高，音高变换改变音高而保持时长。常见算法有相位声码器、颗粒合成与瞬态保留。相位声码器把信号切成短帧，在频域移动相位，适合持续音，但对瞬态不友好，鼓点会被抹开。颗粒合成把声音切成小片重新排列，拉伸比例大时会出现重复与金属味。音高变换可以靠重采样加快慢，也可以改共振峰。保留共振峰的变调更像同一个人换音高，不保留则像加速录音。

## 旋钮与做法

拉伸比例控制在正负 15% 以内，超过就换录音或重奏。鼓与贝斯优先用瞬态保留模式，人声优先保留共振峰。大幅拉伸时先切片对齐瞬态，再对小片做拉伸。变调超过五个半音时，检查齿音与呼吸是否自然。处理前后对齐响度，避免把变响误当成变好。

```image
{"src":"assets/images/prod-time-stretch-and-pitch-shift.svg","alt":"时间拉伸与变调的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Time Stretching and Pitch Shifting: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认目标是改时长还是改音高，不要两个动作一起上。
2. 把拉伸比例限制在正负 15% 这个起点范围内，记录原速版本。
3. 鼓与贝斯选瞬态保留模式，人声打开共振峰保留。
4. 需要大幅拉伸时，先切片对齐瞬态，再对各片做小幅拉伸。
5. 变调从五个半音这个起点以内开始，逐半音试听。
6. 每改一次都检查齿音、呼吸与低音共鸣是否自然。
7. 处理前后对齐响度，再比较，避免把变响当成变好。
8. 最后与原版并排听一遍，写出处理留下的最明显痕迹。

## 耳朵要抓的点

听鼓循环放慢后的军鼓，瞬态会从一击变成一片。听人声降调，共振峰不保留时会像慢放磁带。听钢琴升调，低音区的共鸣整体上移，变得单薄。听持续弦乐，拉伸过度会出现周期性的颤动。

```audiolab
{"type":"instrument","gm":"Flute","synth":"blown","phrase":["C5","D5","E5","G5","A5","G5","E5","D5"],"label":"原速的气口与颤音","label_en":"Breath and vibrato at speed","hint":"先按原速听，再想放慢一半后气口会被拉长成什么形状","hint_en":"Hear it at speed, then imagine a half-speed stretch and how the breath between notes would lengthen"}
```

## 具体案例

用 pdmx-002097 做第一组：《野蜂飞舞》的快速音群被拉伸后会露出颗粒与重复，适合按可执行步骤检查瞬态是否被抹开。第二组用 giantmidi-003263，萨蒂《玄秘曲》速度慢，变调后共振峰的移动很容易听出，重点比较低音共鸣是否整体上移。第三组用 mutopia-000546，布拉姆斯艺术歌曲有人声与钢琴，变调时共振峰是否保留一听便知，适合判断人声是像换了音高还是像加速磁带。三首都来自本页实例列表，可以在库里核查；这里不给出处理比例与半音数的测量结论。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 鼓点变黏糊 | 瞬态被抹开 | 改用瞬态保留模式或先切片对齐 |
| 出现重复与金属味 | 拉伸比例过大 | 减到正负 15% 起点范围内或重录 |
| 人声像慢放磁带 | 共振峰没保留 | 打开共振峰保留再听 |
| 钢琴低音变单薄 | 共鸣随变调整体上移 | 减小变调半音数或换素材 |
| 弦乐出现周期颤动 | 拉伸过度 | 缩短拉伸比例并分段处理 |
| 处理版听起来更好 | 响度没对齐 | 先对齐响度再作判断 |

## 容易弄错的

以为拉伸与变调是同一件事；以为任何素材都能大幅拉伸；以为保留共振峰只是音色偏好。

## 练习与验收标准

练习一：对同一段素材分别做小幅拉伸与小幅变调，写出各自保留了什么、改变了什么。验收标准是能说清拉伸保持音高、变调保持时长。

练习二：在 mutopia-000546 上比较开与关共振峰保留的变调结果，写出哪一次更像同一个人换音高。验收标准是能指出共振峰移动这一依据。

练习三：找一段鼓点变黏糊的处理结果，只改瞬态模式与切片对齐去修正。验收标准是能说明瞬态被抹开与颗粒重复的区别，并给出修正前后的一句对比。

练习四：对同一段人声分别做保留共振峰与不保留共振峰的同样变调，写出哪一次更像换音高。验收标准是能说明共振峰是否跟随音高移动是判断依据。

## 相关条目

进一步对照：[[glossary:pitch]]、[[glossary:octave]]、[[glossary:timbre]]。
:::

::: en

```image
{"src":"assets/images/prod-time-stretch-and-pitch-shift-en.svg","alt":"时间拉伸与变调的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Time Stretching and Pitch Shifting: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Starting point: a problem

When a recording is slowed down, why does the pitch stay put while the drums turn mushy?

## Prerequisites and learning goals

First separate two actions: stretching changes duration, shifting changes pitch. They look like the same operation but travel different paths. By the end you should be able to do four things: say what each operation preserves and what it changes; judge whether a trace comes from smeared transients or moved formants; run one treatment within starting ratios and semitone counts and accept the result; and know which material does not tolerate large stretches. The plus or minus 15 percent and five semitones here are starting points and examples for setting boundaries, not universal limits.

## Where the sound comes from

Time stretching changes duration while holding pitch; pitch shifting changes pitch while holding duration. Common methods include the phase vocoder, granular synthesis and transient preservation. A phase vocoder cuts the signal into frames and moves phase in the frequency domain; it suits sustained tones but smears transients, so drums spread out. Granular synthesis rearranges small grains, producing repetition and a metallic edge at large ratios. Pitch shifting can resample or move formants. Keeping formants makes a transposed voice sound like the same person; dropping them sounds like a sped-up tape.

## Knobs and practice

Keep stretching within about 15 percent; beyond that, re-record or replay. Use transient-preserving modes for drums and bass, and formant preservation for voice. For large stretches, slice and align transients first, then stretch the slices. Above five semitones of shift, check sibilance and breath. Match loudness before and after, so louder is not mistaken for better.

## Executable steps

1. Decide first whether the goal is to change duration or pitch, and do not apply both at once.
2. Keep the stretch ratio within the plus or minus 15 percent starting range and save the original for comparison.
3. Choose transient-preserving mode for drums and bass, and enable formant preservation for voice.
4. For a large stretch, slice and align transients first, then stretch each small piece a little.
5. Start shifting within five semitones as a starting point and audition one semitone at a time.
6. After each change, check sibilance, breath and low-end resonance for naturalness.
7. Match loudness before and after, then compare so louder is not mistaken for better.
8. Finally listen against the original and write down the most obvious trace the treatment left.

## What the ear catches

Hear a slowed drum loop: the snare turns from a hit into a smear. Hear a voice shifted down without formant preservation and it sounds like slow tape. Hear a piano shifted up: the low resonance moves up and thins. Hear sustained strings, where heavy stretching adds periodic wobble.

```audiolab
{"type": "instrument", "gm": "Flute", "synth": "blown", "phrase": ["C5", "D5", "E5", "G5", "A5", "G5", "E5", "D5"], "label": "Breath and vibrato at speed", "label_en": "Breath and vibrato at speed", "hint": "Hear it at speed, then imagine a half-speed stretch and how the breath between notes would lengthen", "hint_en": "Hear it at speed, then imagine a half-speed stretch and how the breath between notes would lengthen"}
```

## A concrete case

Use pdmx-002097 for the first pair: the fast note groups of "Flight of the Bumblebee" reveal grains and repetition once stretched, which suits checking whether transients were smeared with the executable steps. The second is giantmidi-003263, a slow Satie Gymnopédie where formant movement after shifting is easy to hear; focus on whether the low resonance moves up as a whole. The third is mutopia-000546, a Brahms art song with voice and piano, where formant preservation is immediately audible, ideal for judging whether the voice sounds like a changed pitch or a sped-up tape. All three come from this page's instance list and can be checked in the library; no measured ratios or semitone results are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Drums turn mushy | Transients smeared | Switch to transient-preserving mode or slice and align first |
| Repetition and metallic edge appear | Stretch ratio too large | Return to the plus or minus 15 percent starting range or re-record |
| Voice sounds like slow tape | Formants not preserved | Enable formant preservation and listen again |
| Piano lows thin out | Resonance shifted up with pitch | Reduce the semitone count or change material |
| Strings show periodic wobble | Stretch too heavy | Shorten the ratio and process in sections |
| The treated version sounds better | Loudness not matched | Match loudness before judging |

## Easy to get wrong

That stretching and pitch shifting are the same operation; that any material can be stretched far; that formant preservation is only a colour preference.

## Exercises and acceptance criteria

Exercise one: apply a small stretch and a small shift to the same source and write down what each preserved and changed. The acceptance criterion is saying that stretching holds pitch and shifting holds duration.

Exercise two: compare shifting with formant preservation on and off on mutopia-000546 and write down which sounds more like the same person at a new pitch. The acceptance criterion is pointing to formant movement as evidence.

Exercise three: find a treatment whose drums turned mushy and fix it using transient mode and slice alignment only. The acceptance criterion is explaining smeared transients versus granular repetition, plus one sentence of comparison before and after.

Exercise four: apply the same pitch shift to one voice with formants preserved and with them not preserved, and write down which sounds more like a pitch change. The acceptance criterion is saying that whether formants follow the pitch is the evidence.

## Related entries

See also: [[glossary:pitch]], [[glossary:octave]], [[glossary:timbre]].
:::
