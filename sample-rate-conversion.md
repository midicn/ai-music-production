---
id: sample-rate-conversion
site: prod
cat: B5
title: 采样率转换
title_en: Sample-Rate Conversion
summary: 44.1 与 48 kHz 互转不是改个数字，滤波器决定转完还剩多少细节。
summary_en: Converting between 44.1 and 48 kHz is not a renumbering exercise; the filter decides how much detail survives.
level: standard
tags: [采样率, 重采样, 滤波, 混叠]
tags_en: [sample rate, resampling, filtering, aliasing]
alias: [重采样, 采样率转换, SRC, sample rate conversion, resampling]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:bit-depth]]"
  - "[[glossary:latency]]"
instances:
  - groove-000000 | 鼓组音符素材，可另渲染为受控重采样实验的源音频（C1） | Drum notes that can be separately rendered as source audio for a controlled resampling test (C1)
  - atepp-001115 | 钢琴音符与衰减素材，不包含转换前后的音频版本（C1） | Piano notes and decays without before-and-after resampling files (C1)
  - cyberhymnal-008729 | 持续和声的 MIDI 参照，不能验证转换器的振铃（C1） | Sustained-harmony MIDI reference that does not test converter ringing (C1)
sources:
  - "https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.resample_poly.html"
  - 采样定理与重建滤波的表述，参考数字音频惯例教材。
  - 常见采样率之间的整数与非整数比关系；公开技术资料是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能在 DAW 里查看与设置工程采样率，也能导出两份设置不同的音频文件并做盲听对照。不需要先学数字信号处理，但要知道改文件头上的数字与真正重采样是两件事：前者改变播放速度与音高，后者重新计算样点。读完你应该能说明：为什么 44.1 转 48 不能只改标签；滤波器而不是转换比例决定音质；以及在一段高音区素材上，靠什么可核查的对照判断转换有没有损失细节——并且知道这里的 MIDI 演示为什么不能充当证据。

## 阻碍在哪

素材来自 44.1 kHz 的唱片、48 kHz 的视频工程、96 kHz 的现场录音，最后要汇到一个工程里。直接把采样率标签改掉会改变播放速度与音高，必须重采样。转得好不好，听的是高频还剩多少、瞬态有没有糊。

阻碍的核心是"标签"与"数据"的错位：文件头上的采样率数字告诉播放器以多快的速度读取样点，改这个数字而不动数据，播放速度与音高一起改变。要真正改变采样率而不改变音高，必须重新计算样点，也就是重采样。转换质量的落点在高频细节与瞬态：滤波器设计不佳会让高频衰减、让瞬态变糊，或者在降采样时把超出新奈奎斯特频率的能量折回来变成混叠。

## 为什么会这样

数字重采样可看作插值、低通滤波与重新取样，不必先真实转换成连续模拟波形。以 44.1 转 48 kHz 为例，比例可约成 160/147，实际实现常用多相滤波避免计算后来会丢掉的样点。滤波器的通带、阻带衰减、相位响应和计算预算共同影响结果；不能只凭转换比例是否为整数判断音质。降采样需要限制新奈奎斯特频率以上的能量，避免混叠。

把重采样想成"先把数字变成模拟、再重新采样"是常见但不必要的想象。数字域里可以直接插值、低通滤波、在新时间网格上取样，不必真的走一遍模拟波形。44.1 转 48 的比例约成 160/147，多相实现只计算最终保留的样点，省掉无用运算。音质由通带、阻带衰减、相位响应与计算预算共同决定——整数比不该被自动认为更好。降采样尤其要在滤波前限制新奈奎斯特频率以上的能量，否则那些能量会折回可听频段，成为混叠。

## 怎么绕过去

同一工程统一采样率，减少反复转换。给视频做配乐直接录 48 kHz，省掉最后一次转换。母带保持在录制时的采样率，交付前一次性转换。离线导出时选高质量设置，实时监听用低延迟设置即可。位深与采样率是两件事，转采样率不会自动加抖动。超过 96 kHz 的采样率对回放收益有限，麦克风与房间往往先成为瓶颈。

规避的关键词是"少转"：每次重采样都是一次滤波，次数越多，损失与相位改变越累积。工程统一采样率、视频配乐直接录 48 kHz、母带留在录制采样率直到交付才转换一次，都是在减少转换次数。离线导出可以选高质量设置，实时监听用低延迟设置，两个场景的需求不同。位深与采样率是独立维度，转采样率不会自动加抖动，别把它们混为一谈。超过 96 kHz 对回放收益有限，因为麦克风与房间往往先成为瓶颈——更高的采样率主要给变调、时间伸缩与非线性处理留余量。

## 听这几处

从同一条高采样率录音导出两个目标采样率相同、转换质量设置不同的版本，关闭其他处理并匹配电平。用盲听与频谱检查寻找差别；没有听出差别也是有效结果。这里的 MIDI 与合成器演示不是重采样处理前后对照，不能拿它证明某个转换器改变了泛音、低频或瞬态。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C6","E6","G6","C7","G6","E6","C6","G5"],"label":"高音区旋律","label_en":"High-register phrase","hint":"这段只提供高音区的音符素材，不切换重采样算法。要验证转换，须从同一音频制作已知设置的渲染版本。","hint_en":"This supplies high-register notes, not switchable resampling algorithms. Test conversion using known-setting renders of the same audio."}
```

这段高音区旋律只提供音符素材，不切换任何重采样算法。要核查转换质量，必须从同一条音频出发，用已知的不同转换器设置渲染出目标采样率相同的两版，关闭其他处理并匹配电平后再盲听，必要时配合频谱检查。没有听出差别也是有效结果，不必强行找出不同。把 MIDI 演示当成转换前后的证据，会得出没有依据的结论。

```image
{"src":"assets/images/prod-sample-rate-conversion.svg","alt":"采样率转换的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample-Rate Conversion: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条高采样率录音作为唯一源，保留原始文件不改动。
2. 确认目标采样率，并从同一源导出两版：目标采样率相同，转换质量设置不同。
3. 关闭两版上的其他处理，匹配电平，再做盲听与频谱检查。
4. 重点听高频空气感与瞬态起音；若听不出差别，记录为"未听出差别"这一有效结果。
5. 检查降采样路径是否带抗混叠滤波，确认新奈奎斯特频率以上的能量没有被折回。
6. 把结论限定在"这段素材、这两组设置"，不要推广为某个转换器在所有素材上都更好。

## 具体案例

场景一：44.1 kHz 的唱片素材要进 48 kHz 的视频工程。可核查的做法是从同一高采样率源导出两版 48 kHz，质量设置不同，匹配电平盲听高频与瞬态。判断依据是这次对照，不是"44.1 转 48 是整数比"这类推断。

场景二：降采样后高频出现不该有的金属味。先检查转换器是否带抗混叠滤波，再看频谱在新奈奎斯特频率附近是否有折返能量；每次只改一项设置。

场景三：想比较两款转换器。从同一音频制作已知设置的渲染版本，匹配电平与采样率后盲听；这里的 MIDI 演示不能充当比较依据。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 播放速度或音高变了 | 是否只改了采样率标签 | 改标签而不重采样 | 用正确的重采样流程重新生成 |
| 高频变暗、瞬态变糊 | 转换质量设置 | 滤波器通带与相位响应不佳 | 换高质量离线设置再导出一版 |
| 高频出现金属味 | 降采样抗混叠 | 新奈奎斯特以上能量折回 | 确认抗混叠滤波，重新渲染 |
| 两版听不出差别 | 对照条件是否成立 | 素材差异太小或设置相近 | 记录"无差别"为有效结果，不强行归因 |
| 拿 MIDI 演示当证据 | 证据来源是否是对照渲染 | MIDI 不切换转换算法 | 改用同一音频的已知设置渲染版本 |

排查顺序建议为：先确认是真正重采样而非改标签，再确认目标采样率一致，然后确认抗混叠与质量设置，最后才讨论差别是否可闻。标签层面出错时，后面所有听感判断都无意义。

## 练习与验收标准

练习一：从同一高采样率源导出两版目标采样率相同、质量设置不同的文件，匹配电平后盲听。验收标准是你能说出高频与瞬态的差别，或在听不出时明确记录为有效结果。

练习二：检查一次降采样路径的抗混叠设置，并看频谱。验收标准是你能说明新奈奎斯特频率以上的能量是否被折回，而不是只凭听感猜测。

练习三：比较 44.1 与 48 的比值关系，并实际导出两版对照。验收标准是你能说明整数比不等于自动更好的音质，判断要落到滤波器与实际渲染上。

完成这三步后，面对采样率不一致的素材你应该先确认是否需要重采样，再一次性转换并做可核查对照。如果第一反应是直接改文件头上的数字，回到排查表从"标签还是数据"重新走一遍。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:bit-depth]]、[[glossary:latency]]。
:::

::: en
## Prerequisites and goals

This assumes you can view and set a session's sample rate in your DAW and export two audio files with different settings for a blind comparison. You do not need digital signal processing, but you should know that changing the number in a file header and truly resampling are two different things: the first changes speed and pitch, the second recomputes samples. By the end you should explain why 44.1 to 48 kHz cannot be done by relabelling, why the filter rather than the ratio decides quality, and what checkable comparison on a high-register passage tells you about lost detail — and why the MIDI examples here cannot serve as evidence.

## Where it blocks

Material arrives at 44.1 kHz from records, 48 kHz from video projects and 96 kHz from location recordings, and all of it has to meet in one session. Simply relabelling the rate changes speed and pitch, so the audio must be resampled. Whether it goes well is audible in how much high end survives and whether transients smear.

The core of the blockage is the gap between label and data: the sample rate in a header tells a player how fast to read samples, and changing that number without touching the data changes speed and pitch together. Changing rate without changing pitch requires recomputing samples — resampling. Quality shows up in high-frequency detail and transients: a poor filter attenuates the top, smears transients, or folds energy above the new Nyquist frequency back into the signal as aliasing.

## Why it happens

Digital resampling can be understood as interpolation, low-pass filtering and sampling on a new grid; it need not construct an analogue waveform. For 44.1 to 48 kHz, the ratio reduces to 160/147. Polyphase implementations avoid calculating samples that would later be discarded. Passband, stopband attenuation, phase response and computation budget all matter; an integer ratio alone does not establish better sound. Downsampling must limit energy above the new Nyquist frequency to prevent aliasing.

Imagining resampling as converting to analogue and back is common but unnecessary. In the digital domain you can interpolate, low-pass and sample on a new grid without ever building an analogue waveform. The 44.1-to-48 ratio reduces to 160/147, and polyphase implementations compute only the samples that survive. Quality is decided jointly by passband, stopband attenuation, phase response and computation budget — an integer ratio should not be assumed better. Downsampling especially must limit energy above the new Nyquist before filtering, or it folds back into the audible band as aliasing.

```image
{"src":"assets/images/prod-sample-rate-conversion-en.svg","alt":"采样率转换的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample-Rate Conversion: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to get around it

Keep one sample rate per project and convert as few times as possible. For picture work, record at 48 kHz and skip the last conversion. Keep the master at its recording rate and convert once at delivery. Use high-quality settings for offline export and low-latency settings only for live monitoring. Bit depth and sample rate are separate issues, and resampling does not add dither by itself. Rates above 96 kHz buy little on playback, because microphones and rooms usually limit first.

The key word is "fewer": every resampling is a filtering operation, and repeated conversions accumulate loss and phase change. One rate per session, recording picture work at 48 kHz, and keeping the master at its recording rate until a single delivery conversion all reduce the count. Offline export can use high-quality settings while live monitoring needs low latency; the two cases have different demands. Bit depth and sample rate are independent dimensions, and resampling does not add dither by itself. Above 96 kHz the playback benefit is limited because microphones and rooms usually limit first — higher rates mainly leave margin for pitch shifting, time stretching and nonlinear processing.

## Listen to these

Export one high-rate recording twice to the same target rate using different converter quality settings, with other processing off and levels matched. Use blinded listening and spectrum inspection; finding no audible difference is a valid result. The MIDI and synthesizer examples here are not before/after resampling renders and cannot demonstrate a converter's effect on harmonics, bass or transients.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C6", "E6", "G6", "C7", "G6", "E6", "C6", "G5"], "label": "High-register phrase", "label_en": "High-register phrase", "hint": "This supplies high-register notes, not switchable resampling algorithms. Test conversion using known-setting renders of the same audio.", "hint_en": "This supplies high-register notes, not switchable resampling algorithms. Test conversion using known-setting renders of the same audio."}
```

This high-register phrase supplies notes only; it switches no resampling algorithm. To check conversion quality, start from one piece of audio and render two versions at the same target rate with known, different converter settings, turn off other processing, match levels and listen blind, using a spectrum check if useful. Hearing no difference is a valid result; you do not have to find one. Treating a MIDI demo as before/after evidence produces conclusions with no basis.

## Actionable steps

1. Pin one high-rate recording as the only source and leave the original untouched.
2. Decide the target rate and export two versions from the same source at that rate with different converter-quality settings.
3. Turn off other processing on both, match levels, then listen blind and inspect the spectrum.
4. Focus on top-end air and transient attacks; if you hear no difference, record "no audible difference" as a valid result.
5. Confirm the downsampling path has anti-aliasing and that energy above the new Nyquist has not folded back.
6. Limit the conclusion to this material and these two settings; do not generalise that one converter is better on everything.

## A concrete case

Case one: a 44.1 kHz record headed into a 48 kHz video project. A checkable approach is to export two 48 kHz versions from the same high-rate source with different quality settings, match levels and listen blind to top end and transients. The evidence is that comparison, not an inference such as "44.1 to 48 is an integer ratio".

Case two: a metallic edge appears after downsampling. Check first whether the converter has anti-aliasing, then look for folded energy near the new Nyquist in the spectrum; change one setting at a time.

Case three: you want to compare two converters. Render from the same audio with known settings, match levels and rate, then listen blind; the MIDI demo here cannot serve as a comparison basis.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Speed or pitch changed | Whether only the label was changed | Relabelling instead of resampling | Regenerate with a proper resampling pass |
| Top end darkens, transients smear | Converter quality settings | Poor filter passband or phase response | Export another version with high-quality settings |
| A metallic edge appears | Downsampling anti-aliasing | Energy above the new Nyquist folded back | Confirm the anti-aliasing filter and re-render |
| No difference between versions | Whether the comparison holds | Material too similar or settings too close | Record "no difference" as valid rather than forcing an attribution |
| A MIDI demo is used as evidence | Whether the source is a comparison render | MIDI switches no conversion algorithm | Use known-setting renders of the same audio instead |

Check genuine resampling rather than relabelling first, then equal target rates, then anti-aliasing and quality settings, and only then whether a difference is audible. If the label is wrong, every later judgement of sound is meaningless.

## Exercises and acceptance

Exercise one: from one high-rate source, export two files at the same target rate with different quality settings and listen blind at matched levels. You pass when you can name the difference in top end and transients, or explicitly record no difference as a valid result.

Exercise two: inspect the anti-aliasing setting of one downsampling pass and look at the spectrum. You pass when you can say whether energy above the new Nyquist folded back rather than guessing from sound alone.

Exercise three: compare the 44.1-to-48 ratio relationship and actually render two versions. You pass when you can say an integer ratio does not automatically mean better quality, and that the judgement belongs to the filter and the actual render.

With these done, material at mismatched rates should first prompt a check of whether resampling is needed, then a single conversion and a checkable comparison. If your first move is to edit the header number, go back to the check table and start from "label or data".

## Related entries

See also: [[glossary:sample-rate]], [[glossary:bit-depth]], [[glossary:latency]].
:::
