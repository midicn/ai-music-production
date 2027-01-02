---
id: timecode-ltc-mtc
site: prod
cat: B2
title: 时间码 LTC 与 MTC
title_en: Timecode, LTC and MTC
summary: 用帧地址对齐画面，LTC 走音频，MTC 走 MIDI。
summary_en: Frame addresses align music to picture, with LTC travelling as audio and MTC as MIDI.
level: standard
tags: [音序, 时间码, 同步, 影视]
tags_en: [sequencing, timecode, sync, film]
alias: [时间码, 帧同步, LTC, MTC, timecode, SMPTE]
links:
  - "[[glossary:tempo]]"
  - "[[glossary:midi-protocol]]"
  - "[[glossary:daw]]"
instances:
  - oga-000002 | 九十秒的关卡配乐，需要按画面打同步点
  - oga-000011 | 一分三十六秒的 boss 曲，段落切换要与画面事件吻合
  - oga-000018 | 城堡场景配乐，进入与退出都要对齐画面
sources:
  - LTC 与 MTC 的帧格式和帧率定义；时间码与 MIDI 规范是主要依据。
  - 影视配乐的追逐与触发同步方式——依据来自后期制作惯例。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
时间码给每一个时刻一个帧地址，让音乐、画面与多台机器指向同一个位置。

## 为什么会碰到

配乐要跟画面，广告要跟镜头，现场要跟视频播放。按小节数拍对不上剪辑软件，必须有一把共同的时间尺。

## 声音是怎么来的

时间码写成时、分、秒、帧，帧率有二十四、二十五、三十与二十九点九七。LTC 把地址调制成音频，录在一条音轨上；MTC 把地址拆成 MIDI 的四分帧消息，每帧发四次。两者都只精确到帧。

## 旋钮与做法

帧率必须与画面完全一致，二十九点九七要确认是否丢帧；设定统一的起点偏移，chase 模式让从机跟随，trigger 模式只在大位置跳转时对齐；LTC 录在独立音轨，避免被拉伸或变调处理。

## 耳朵要抓的点

听同步点在十分钟后是否仍然吻合。开头对齐、结尾漂移，说明帧率或丢帧设置错了。

## 容易弄错的

时间码不是速度时钟，它不规定每分钟多少拍；MTC 也不传音频，只传位置。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q","bpm":100,"label":"按拍打的参考点","label_en":"Reference points on the beat","hint":"先听拍点，再想它与帧的关系","hint_en":"Hear the beats, then relate them to frames"}
```

## 为什么这些判据成立

配乐要跟画面，广告要跟镜头，现场要跟视频播放；按小节数拍对不上剪辑软件，所以必须有一把共同的时间尺。时间码写成时、分、秒、帧，帧率有二十四、二十五、三十与二十九点九七，帧率必须与画面完全一致，否则地址会越走越偏。二十九点九七要确认是否丢帧，因为丢帧与否改变的是地址计数方式，混淆后开头仍可能对齐，但几分钟后就会错开。LTC 把地址调制成音频录在一条音轨上，好处是可以随文件一起走、能在波形里看见；MTC 把地址拆成 MIDI 的四分帧消息，每帧发四次，好处是走 MIDI 线、从设备也能读取位置。两者都只精确到帧，都不传音频、也不规定拍速。设定统一的起点偏移，是让多台机器指向同一个零点；chase 模式让从机持续跟随主时钟，trigger 模式只在大跳转时对齐，选错模式会让中间段落慢慢错开。LTC 录在独立音轨并避开拉伸或变调处理，是因为一旦时间码本身被处理，地址就不再可信。开头对齐、结尾漂移，正是帧率或丢帧设置错误的听觉证据。

```image
{"src":"assets/images/prod-timecode-ltc-mtc.svg","alt":"时间码 LTC 与 MTC 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Timecode, LTC and MTC: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先确认画面帧率，起点是逐项核对二十四、二十五、三十或二十九点九七；不要凭工程默认设置猜。
2. 若用二十九点九七，起点是确认丢帧或不丢帧，并把同一设置写到每一台机器上。
3. 设定统一的起点偏移，起点是让音乐、画面与从机指向同一个零点。
4. 选择同步方式，起点是问需要连续跟随还是只在跳转时对齐；前者用 chase，后者用 trigger。
5. 把 LTC 录在独立音轨，起点是确认这条轨没有经过拉伸、变调或时间压缩。
6. 让从机接收同一地址，起点是检查 MTC 的四分帧消息是否被稳定读取，而不是只看设备亮灯。
7. 跑过十分钟再听同步点，起点是留意缓慢积累的偏移；开头对齐不能证明后面一直对齐。
8. 回到本页 audiolab，先听四拍参考点，再想每个拍点对应的帧地址；若你能说出哪里该查帧率、哪里该查偏移，这套判据已经可用。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 开头对齐，十分钟后漂移 | 帧率与画面不一致 | 起点是逐台核对帧率，再跑一次十分钟 |
| 几分钟后地址跳了一格 | 二十九点九七的丢帧设置不一致 | 起点是统一丢帧设置，重写起点偏移 |
| 从机只在跳转时对齐 | 用了 trigger 而不是 chase | 起点是改用 chase 做连续跟随 |
| 时间码读起来不稳定 | MTC 四分帧消息丢失 | 起点是检查 MIDI 线与接收设置，不要只看指示灯 |
| 同步点整体早了或晚了 | 起点偏移不同 | 起点是统一零点，再对齐一个可听参考点 |
| 时间码对不上画面 | LTC 轨被拉伸或变调 | 起点是把 LTC 单独放轨，禁用任何时间处理 |
| 以为时间码在控速度 | 把帧地址当成拍速 | 起点是分开检查帧率与速度，两者互不相同 |

## 相关条目

进一步对照：[[glossary:tempo]]、[[glossary:midi-protocol]]、[[glossary:daw]]。
:::

::: en
Timecode gives every moment a frame address, so music, picture and several machines can point at the same place.

```image
{"src":"assets/images/prod-timecode-ltc-mtc-en.svg","alt":"时间码 LTC 与 MTC 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Timecode, LTC and MTC: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Why you meet it

A score must follow picture, a commercial must follow shots, and a live show must follow video playback. Counting bars does not match an editing application, so a shared ruler is needed.

## Where the sound comes from

Timecode reads hours, minutes, seconds and frames, with rates of twenty-four, twenty-five, thirty and twenty-nine point nine seven. LTC modulates the address into audio and records it on a track; MTC splits it into MIDI quarter-frame messages, four per frame. Both resolve only to a frame.

## Settings and practice

Match the frame rate exactly, and confirm whether twenty-nine point nine seven uses drop frame. Set a common start offset; chase mode follows the master continuously, while trigger mode aligns only on large jumps. Record LTC on its own track and keep it away from stretching or pitch processing.

## What the ear catches

Check whether sync points still agree after ten minutes. Aligned at the start and drifting at the end means the frame rate or drop-frame setting is wrong.

## Common misunderstandings

Timecode is not a tempo clock and does not set beats per minute. MTC carries position, not audio.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q q q", "bpm": 100, "label": "Reference points on the beat", "label_en": "Reference points on the beat", "hint": "先听拍点，再想它与帧的关系", "hint_en": "Hear the beats, then relate them to frames"}
```

## Walkthrough

1. Confirm the picture frame rate first, starting by checking twenty-four, twenty-five, thirty or twenty-nine point nine seven one by one; do not rely on the project default.
2. If using twenty-nine point nine seven, start by confirming whether frames drop, and write the same setting to every machine.
3. Set one common start offset, starting by making music, picture and slaves point at the same zero.
4. Choose the sync mode, starting by asking whether you need continuous following or alignment only on jumps; use chase for the first and trigger for the second.
5. Record LTC on its own track, starting by confirming it has no stretch, pitch change or time compression.
6. Have slaves read the same address, starting by checking that MTC quarter-frame messages arrive steadily rather than trusting a lit indicator.
7. Check sync points after ten minutes, starting with any slowly accumulating offset; alignment at the start proves nothing about later.
8. Return to the audiolab on this page, hear the four-beat reference, then picture the frame address of each beat. If you can say whether to check rate or offset, the criteria are working.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| Aligned at the start, drifting after ten minutes | Frame rate disagrees with picture | Start by checking rates on every machine, then run ten minutes again |
| Addresses jump a step after minutes | Drop-frame settings disagree at twenty-nine point nine seven | Start by unifying the setting and rewriting the start offset |
| The slave aligns only on jumps | Trigger is used instead of chase | Start by switching to chase for continuous following |
| Timecode reads unsteadily | MTC quarter-frame messages are lost | Start by checking the MIDI line and receive settings, not just the indicator |
| Every sync point is early or late | Start offsets differ | Start by unifying the zero and aligning one audible reference |
| Timecode disagrees with picture | The LTC track was stretched or pitched | Start by keeping LTC alone and disabling time processing |
| Timecode is mistaken for tempo control | Frame address treated as beat rate | Start by checking rate and tempo separately; they are different things |

## Exercises and acceptance criteria

Exercise one: write an hours-minutes-seconds-frames address for a passage and note the rate. Pass: you can say why the rate must match picture exactly. Exercise two: run one pass in chase and one in trigger and compare sync points. Pass: you can describe continuous following versus alignment on jumps. Exercise three: check whether an LTC track has undergone time processing. Pass: you can say how stretching or pitch changes break the address. Exercise four: set twenty-nine point nine seven once with drop frames and once without, and compare after ten minutes. Pass: you can attribute drift to the setting rather than to the performance. Pass all four and you can treat timecode as a checkable alignment tool rather than a light on a device.

## Related entries

See also: [[glossary:tempo]], [[glossary:midi-protocol]], [[glossary:daw]].
:::
