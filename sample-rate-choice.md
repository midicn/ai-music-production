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
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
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

## 为什么这些判据成立

采样率决定能记录的最高频率，也决定文件大小与处理负担；44.1、48 与 96 kHz 没有绝对优劣，只有与用途、后续流程是否匹配。话筒信号经话放进入转换器的抗混叠滤波器，再按设定速率采样；转换器内部的过采样与滤波设计，往往比工程上标称的数字更影响高频表现，所以不能只看数字。音乐成品用 44.1 kHz、影视与视频用 48 kHz、需要大量变调或重处理时用 88.2 或 96 kHz，是因为这些是各自流程的约定；整张工程只用一个速率、避免反复转换，是因为每次转换都是一次滤波，会累积误差。交付前先确认平台要求，是因为不要等到母带阶段才改。44.1 kHz 的奈奎斯特频率为 22.05 kHz，不能据此推断 15 kHz 以上必然变钝；要比较采样率，使用同一源文件、已知转换设置和匹配电平的音频，不要用不同录音互比，否则音源差异会被误当成采样率差异。没有听出可靠差别时按交付与协作要求选择即可，因为本站 MIDI 试听不是不同采样率录音的盲听测试。96 kHz 不一定更好听，因为多数回放设备听不出，代价是体积与 CPU；44.1 与 48 只差一点的说法也不成立，差的是整条流程的兼容性。这些判据之所以成立，是因为它们把采样率选择从数字崇拜拉回到用途与可验证的比较。

```image
{"src":"assets/images/prod-sample-rate-choice.svg","alt":"采样率选择的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Choosing a Sample Rate: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先确定用途，起点是音乐成品用 44.1 kHz、影视与视频用 48 kHz、大量变调或重处理用 88.2 或 96 kHz。
2. 让整张工程只用一个速率，起点是避免反复转换，每次转换都当作一次滤波。
3. 交付前先确认平台要求，起点是不要等到母带阶段才改采样率。
4. 比较采样率时使用同一源文件、已知转换设置和匹配电平的音频，起点是不要用不同录音互比。
5. 回到本页 audiolab，注意这里只提供镲片音色、不能切换采样率；采样率差异须通过受控音频导出测试，不能用换音色来替代。
6. 没有听出可靠差别时按交付与协作要求选择，起点是承认 MIDI 试听不是盲听测试。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 认为 96 kHz 一定更好 | 把数字当成音质 | 多数回放设备听不出，代价是体积与 CPU |
| 反复转换后音质变差 | 每次转换都是一次滤波 | 整张工程固定一个速率，避免来回改 |
| 母带阶段才发现速率不对 | 交付前没确认平台要求 | 开工前先确认，不要等母带才改 |
| 比较采样率得出错误结论 | 用不同录音互比 | 用同一源文件、已知设置、匹配电平的音频 |
| 把 MIDI 试听当盲听测试 | 音源本身不是录音 | 用受控音频导出测试，不用换音色替代 |
| 听出 15 kHz 以上变钝 | 从奈奎斯特频率推断 | 22.05 kHz 的奈奎斯特频率不支持这个推断 |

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

## Walkthrough

1. Define the use first, starting with 44.1 kHz for music releases, 48 kHz for film and video, and 88.2 or 96 kHz for heavy pitch shifting or reprocessing.
2. Keep one rate for the whole project, starting by avoiding repeated conversion and treating each conversion as a filtering step.
3. Confirm the platform requirement before delivery, starting by not waiting until mastering to change the rate.
4. Compare rates using one source, known conversion settings and matched level, starting by not using different recordings against each other.
5. Return to the audiolab on this page and note that it provides a cymbal sound without a sample-rate switch; compare controlled audio exports rather than substituting a change of timbre.
6. If no reliable audible difference emerges, follow delivery and collaboration requirements, starting by admitting the MIDI preview is not a blind test.

## Troubleshooting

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
