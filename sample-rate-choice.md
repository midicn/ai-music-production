---
id: sample-rate-choice
site: prod
cat: A4
title: 采样率选择
title_en: Choosing a Sample Rate
summary: 采样率决定能记录的最高频率，也决定体积与流程兼容
summary_en: Sample rate sets the highest frequency you can capture, and the file size and workflow that follow.
level: standard
tags: [录音, 采样率, 交付]
tags_en: [recording, sample rate, delivery]
alias: [采样率, 采样频率, 取样率, sample rate, sample frequency]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:bit-depth]]"
  - "[[instrument:cymbals]]"
instances:
  - groove-001062 | 打击乐编制参照，不能由 MIDI 直接听出降采样损失 | Percussion instrumentation reference; MIDI alone does not reveal downsampling loss
  - mutopia-000981 | 人声旋律的音符参照，不包含真实演唱齿音的录音 | Vocal-melody notes without a recording of real vocal sibilants
  - openscore-001257 | 钢琴与人声声部的 MIDI 素材，没有不同采样率对照 | Piano-and-voice MIDI material without alternate sample-rate renders
sources:
  - "https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.resample_poly.html"
  - Pohlmann, Principles of Digital Audio, sampling and conversion chapters
  - AES recommended practice for sampling frequency and studio interchange
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题

采样率决定能记录的最高频率，也决定文件大小与处理负担。44.1、48 与 96 kHz 没有绝对优劣，只有与用途、后续流程是否匹配。

## 信号链

话筒信号经话放进入转换器的抗混叠滤波器，再按设定速率采样。转换器内部的过采样与滤波设计，往往比工程上标称的数字更影响高频表现。

## 摆位与参数

音乐成品用 44.1 kHz，影视与视频用 48 kHz，需要大量变调或重处理时用 88.2 或 96 kHz。整张工程只用一个速率，避免反复转换。交付前先确认平台要求，不要等到母带阶段才改。

```audiolab
{"type":"instrument","drum":"49","synth":"perc","phrase":["49","49"],"label":"镲片音色参照","label_en":"Cymbal timbre reference","hint":"这里只提供镲片音色，不能切换采样率。采样率差异须通过受控音频导出测试，不能用换音色来替代。","hint_en":"This provides a cymbal sound without a sample-rate switch. Compare controlled audio exports rather than substituting a change of timbre."}
```

## 听什么

44.1 kHz 的奈奎斯特频率为 22.05 kHz，不能据此推断 15 kHz 以上必然变钝。要比较采样率，使用同一源文件、已知转换设置和匹配电平的音频，不要用不同录音互比。没有听出可靠差别时，按交付与协作要求选择即可；本站 MIDI 试听不是不同采样率录音的盲听测试。

## 常见误解

- 96 kHz 一定更好听 → 多数回放设备听不出，代价是体积与 CPU。
- 采样率可以随时改 → 每次转换都是一次滤波。
- 44.1 与 48 只差一点 → 差的是整条流程的兼容性。

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道数字音频按固定速率采集样本，也知道文件越大处理负担越重，不必先学滤波器设计。你要先分清三件事：采样率决定能记录的最高频率，转换是滤波过程，整张工程共用一个速率。学完应该能回答三个问题：44.1、48 与 96 kHz 该怎么选，为什么采样率不能随时改，以及怎样比较不同采样率而不被音源差异误导。下面的赫兹、千赫兹与奈奎斯特数只是起点和示例，用来建立尺度感，不是固定配方；真正的判断要回到你自己的交付与协作要求。本节之后的所有判据都围绕三条线：用途与流程是否匹配、是否避免了反复转换、比较是否用了受控音频。把越高越好换成与用途匹配，是这一节最重要的转变。

## 为什么这些判据成立

采样率决定能记录的最高频率，也决定文件大小与处理负担；44.1、48 与 96 kHz 没有绝对优劣，只有与用途、后续流程是否匹配。话筒信号经话放进入转换器的抗混叠滤波器，再按设定速率采样；转换器内部的过采样与滤波设计，往往比工程上标称的数字更影响高频表现，所以不能只看数字。音乐成品用 44.1 kHz、影视与视频用 48 kHz、需要大量变调或重处理时用 88.2 或 96 kHz，是因为这些是各自流程的约定；整张工程只用一个速率、避免反复转换，是因为每次转换都是一次滤波，会累积误差。交付前先确认平台要求，是因为不要等到母带阶段才改。44.1 kHz 的奈奎斯特频率为 22.05 kHz，不能据此推断 15 kHz 以上必然变钝；要比较采样率，使用同一源文件、已知转换设置和匹配电平的音频，不要用不同录音互比，否则音源差异会被误当成采样率差异。没有听出可靠差别时按交付与协作要求选择即可，因为本站 MIDI 试听不是不同采样率录音的盲听测试。96 kHz 不一定更好听，因为多数回放设备听不出，代价是体积与 CPU；44.1 与 48 只差一点的说法也不成立，差的是整条流程的兼容性。这些判据之所以成立，是因为它们把采样率选择从数字崇拜拉回到用途与可验证的比较。

```image
{"src":"assets/images/prod-sample-rate-choice.svg","alt":"采样率选择的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Choosing a Sample Rate: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先确定用途，起点是音乐成品用 44.1 kHz、影视与视频用 48 kHz、大量变调或重处理用 88.2 或 96 kHz。
2. 让整张工程只用一个速率，起点是避免反复转换，每次转换都当作一次滤波。
3. 交付前先确认平台要求，起点是不要等到母带阶段才改采样率。
4. 比较采样率时使用同一源文件、已知转换设置和匹配电平的音频，起点是不要用不同录音互比。
5. 回到本页 audiolab，注意这里只提供镲片音色、不能切换采样率；采样率差异须通过受控音频导出测试，不能用换音色来替代。
6. 没有听出可靠差别时按交付与协作要求选择，起点是承认 MIDI 试听不是盲听测试。

## 具体案例

示例一：groove-001062 是打击乐编制参照，不能由 MIDI 直接听出降采样损失；用 audiolab 的镲片音色先记住它的亮度，再说明为什么换音色不能代替采样率比较。示例二：mutopia-000981 是人声旋律的音符参照，不包含真实演唱齿音的录音；要比较采样率，须用受控音频导出，而不是拿这段 MIDI 当录音。示例三：openscore-001257 是钢琴与人声声部的 MIDI 素材，没有不同采样率对照；用它确认交付流程里的速率设定，而不是指望听出差别。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，赫兹与千赫兹都只是起点，结论必须来自你自己的受控比较。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 认为 96 kHz 一定更好 | 把数字当成音质 | 多数回放设备听不出，代价是体积与 CPU |
| 反复转换后音质变差 | 每次转换都是一次滤波 | 整张工程固定一个速率，避免来回改 |
| 母带阶段才发现速率不对 | 交付前没确认平台要求 | 开工前先确认，不要等母带才改 |
| 比较采样率得出错误结论 | 用不同录音互比 | 用同一源文件、已知设置、匹配电平的音频 |
| 把 MIDI 试听当盲听测试 | 音源本身不是录音 | 用受控音频导出测试，不用换音色替代 |
| 听出 15 kHz 以上变钝 | 从奈奎斯特频率推断 | 22.05 kHz 的奈奎斯特频率不支持这个推断 |

## 练习与验收标准

练习一：为一个音乐成品与一个视频项目分别设定采样率并说明依据。验收：能说清 44.1 与 48 各自对应的流程。练习二：设计一次采样率比较，写出源文件、转换设置与电平匹配三项。验收：能说明为什么不能用不同录音互比。练习三：用 audiolab 的镲片音色说明它为什么不能替代采样率测试。验收：能区分换音色与受控音频导出。三项全过，才说明你能把采样率选择当成与用途匹配的决定，而不是越高越好的数字。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:bit-depth]]、[[instrument:cymbals]]。
:::

::: en

```image
{"src":"assets/images/prod-sample-rate-choice-en.svg","alt":"采样率选择的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Choosing a Sample Rate: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Sample rate sets the highest frequency you can capture, and with it file size and processing load. 44.1, 48 and 96 kHz are not better or worse; they either match the job and workflow, or they do not.

## Signal chain

The microphone signal passes through the preamp into the converter's anti-aliasing filter, then is sampled at the chosen rate. The converter's oversampling and filter design often matter more than the number on the session.

## Placement and settings

Use 44.1 kHz for music releases, 48 kHz for film and video, and 88.2 or 96 kHz for heavy pitch shifting. Keep one rate for the whole project and avoid repeated conversion. Confirm the delivery requirement before mastering.

```audiolab
{"type": "instrument", "drum": "49", "synth": "perc", "phrase": ["49", "49"], "label": "Cymbal timbre reference", "label_en": "Cymbal timbre reference", "hint": "This provides a cymbal sound without a sample-rate switch. Compare controlled audio exports rather than substituting a change of timbre.","hint_en":"This provides a cymbal sound without a sample-rate switch. Compare controlled audio exports rather than substituting a change of timbre."}
```

## What to listen for

The Nyquist frequency at 44.1 kHz is 22.05 kHz; that does not imply inevitable dulling above 15 kHz. Compare rates using one source, known conversion settings and matched level rather than different recordings. If no reliable audible difference emerges, follow delivery requirements. The MIDI examples are not a blind test of recordings at different sample rates.

## Common misconceptions

- 96 kHz always sounds better → most playback systems cannot show it, and it costs space and CPU.
- The rate can be changed at any time → every conversion is another filter.
- 44.1 and 48 are almost the same → what differs is compatibility along the chain.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that digital audio samples sound at a fixed rate and that larger files cost more processing; no filter design is required. Separate three things first: sample rate sets the highest recordable frequency, conversion is a filtering process, and one project shares a single rate. By the end you should answer three questions: how to choose among 44.1, 48 and 96 kHz, why the rate cannot be changed at will, and how to compare rates without being misled by source differences. The hertz, kilohertz and Nyquist figures below are starting points and examples for a sense of scale, not fixed recipes; real judgement returns to your own delivery and collaboration requirements. Every criterion that follows turns on three lines: whether the use and workflow match, whether repeated conversion is avoided, and whether the comparison uses controlled audio. Replacing "higher is better" with "matched to the use" is the most important shift in this section.

## Why these criteria hold

Sample rate sets the highest frequency you can capture along with file size and processing load; 44.1, 48 and 96 kHz are not better or worse, they either match the use and workflow or they do not. The microphone signal passes through the preamp into the converter's anti-aliasing filter and is sampled at the chosen rate, while the converter's oversampling and filter design often affect high frequencies more than the headline number, so the number alone cannot decide. Music releases use 44.1 kHz, film and video 48 kHz, and heavy pitch shifting or reprocessing 88.2 or 96 kHz, because these are the conventions of their workflows; keeping one rate for the project and avoiding repeated conversion is because each conversion is a filtering step that accumulates error. Confirming the platform requirement before delivery is because you should not wait until mastering to change it. The Nyquist frequency at 44.1 kHz is 22.05 kHz, which does not imply inevitable dulling above 15 kHz; comparing rates requires one source, known conversion settings and matched level, not different recordings, or source differences get mistaken for rate differences. If no reliable audible difference emerges, follow delivery and collaboration requirements, because the site's MIDI previews are not a blind test of recordings at different rates. 96 kHz is not automatically better sounding because most playback systems cannot reveal it while it costs space and CPU; the claim that 44.1 and 48 differ only slightly is also wrong, since what differs is compatibility along the chain. These criteria hold because they pull sample-rate choice back from number worship to use and verifiable comparison.

## Executable steps: how to hear it

1. Define the use first, starting with 44.1 kHz for music releases, 48 kHz for film and video, and 88.2 or 96 kHz for heavy pitch shifting or reprocessing.
2. Keep one rate for the whole project, starting by avoiding repeated conversion and treating each conversion as a filtering step.
3. Confirm the platform requirement before delivery, starting by not waiting until mastering to change the rate.
4. Compare rates using one source, known conversion settings and matched level, starting by not using different recordings against each other.
5. Return to the audiolab on this page and note that it provides a cymbal sound without a sample-rate switch; compare controlled audio exports rather than substituting a change of timbre.
6. If no reliable audible difference emerges, follow delivery and collaboration requirements, starting by admitting the MIDI preview is not a blind test.

## A concrete case

Case one, groove-001062: a percussion instrumentation reference from which MIDI alone cannot reveal downsampling loss. Memorise the cymbal's brightness with the audiolab, then explain why changing timbre cannot replace a rate comparison. Case two, mutopia-000981: vocal-melody notes without a recording of real sibilants; to compare rates you need controlled audio exports, not this MIDI as a recording. Case three, openscore-001257: piano-and-voice MIDI material without alternate sample-rate renders; use it to confirm the rate setting in the delivery workflow, not to expect an audible difference. All three are in this page's instance list and can be re-listened to in the library; no figures beyond what can be heard are given, hertz and kilohertz are starting points only, and the conclusion must come from your own controlled comparison.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| 96 kHz assumed automatically better | Number treated as sound quality | Most playback systems cannot show it, and it costs space and CPU |
| Quality drops after repeated conversion | Each conversion is a filtering step | Fix one rate for the project and avoid changing it back and forth |
| Wrong rate found at mastering | Platform requirement not checked earlier | Confirm before starting, not at the mastering stage |
| Wrong conclusion from a rate comparison | Different recordings compared | Use one source, known settings and matched level |
| MIDI preview taken as a blind test | The source is not a recording | Use controlled audio exports, not a change of timbre |
| Dulling above 15 kHz reported | Inferred from the Nyquist frequency | A 22.05 kHz Nyquist frequency does not support that inference |

## Exercises and acceptance criteria

Exercise one: set a rate for a music release and for a video project and explain the basis for each. Pass: you can say which workflow 44.1 and 48 each belong to. Exercise two: design a rate comparison writing down the source, conversion settings and level matching. Pass: you can explain why different recordings must not be compared. Exercise three: use the audiolab's cymbal sound to explain why it cannot replace a rate test. Pass: you can distinguish changing timbre from a controlled audio export. Pass all three and you can treat sample-rate choice as a decision matched to the use rather than a number that is always better when higher.

## Related entries

See also: [[glossary:sample-rate]], [[glossary:bit-depth]], [[instrument:cymbals]].
:::
