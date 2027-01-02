---
id: source-separation
site: prod
cat: B7
title: 音源分离
title_en: Source Separation
summary: 音源分离把混音拆成若干轨，分离质量取决于重叠与相位。
summary_en: Source separation splits a mix into parts, and quality depends on overlap and phase.
level: standard
tags: [AI, 音源分离, 分轨, 混音]
tags_en: [AI, source separation, stems, mixing]
alias: [音源分离, 分轨, 人声分离, source separation, stem separation]
links:
  - "[[glossary:stems]]"
  - "[[glossary:mix-bus]]"
  - "[[glossary:timbre]]"
instances:
  - oga-000045 | 配乐层次厚，弦乐与合成垫音重叠，适合听分离后的串音
  - oga-000324 | 多层游戏配乐，鼓与低音的瞬态关系清楚，便于判断分离是否变软
  - mutopia-000439 | 人声与钢琴两个源，重叠少，是分离最容易成功的情形
  - thesession-000000 | 单声部民间曲调，分离前后几乎无差别，可当作对照
sources:
  - 音源分离的时频掩码与深度模型方法，对照公开论文整理。
  - 分离轨的伪影与串音评估（音乐信息检索资料）。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
手上只有一轨立体声，却想单独改人声或鼓，音源分离就是把这层混合物拆开。

## 起点：一个问题

混音把各声部压进两个声道，频段、相位与混响都缠在一起。分离要判断每个时刻的每个频率属于谁，判断错就留下串音。

## 它怎么运转

常见做法是时频掩码，模型估计每个频点属于人声、鼓、贝斯或其他源，再重建波形。人声与鼓在频段和瞬态上差异大，容易分；两把吉他或弦乐群重叠多，容易互相带走。相位与混响会让分离轨留下金属味或空洞感。

## 做法与判断

先确定用途。只要人声就选人声模型，要重混就选多轨模型。分离前统一采样率，分出来后检查串音，用均衡与门限清理，不要把分离轨当原始分轨做大幅处理。需要反复调整时，保留未处理版本。

## 耳朵要抓的点

听齿音是否被削掉，鼓的瞬态是否变软，背景和声是否留在人声轨里。再听独奏时的房间尾巴，混响被拆散后常显得不自然。

## 容易弄错的

分离等于拿到分轨；分离越干净越好；分离后可以随意重混。分离是估计，不是还原，伪影会跟着处理一起被放大。

## 上手操作

1. 先定用途：只要人声就选人声模型，要重混才选多轨模型，别默认全分。
2. 分离前统一采样率与声道设置（起点做法），避免重采样把伪影混进来。
3. 原始混音与分离结果各留一份，方便随时回到未经处理的版本判断。
4. 先听人声轨：齿音有没有被削、鼓的瞬态有没有变软、背景和声有没有留下。
5. 再听独奏时的房间尾巴，混响被拆散后常显得不自然。
6. 用均衡与门限做轻清理，不要把分离轨当原始分轨做大幅提升或压缩。
7. 素材或段落换了就重新分离一次，别用旧结果套新材料。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 统一采样率 | 避免重采样伪影 | 与原始文件对齐听 |
| 只分人声 | 目标更明确、串音更少 | 与多轨结果对比 |
| 均衡轻清理 | 串音减少、音质仍在 | 处理前后 A/B |
| 门限收紧 | 尾音更干净、齿音可能受损 | 听齿音是否被削 |
| 保留原件 | 随时回到原始判断 | 对照未处理版本 |

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 齿音消失 | 门限或均衡过狠 | 退回起点，轻处理 |
| 鼓瞬态变软 | 掩码估计误差 | 换模型或只取人声 |
| 人声轨里还有和声 | 素材重叠太多 | 接受结果或改用原始分轨 |
| 独奏有金属味或空洞 | 相位与混响被拆散 | 不再大幅处理该轨 |
| 换段落后伪影变多 | 用旧结果套新材料 | 重新分离 |
| 重混后越修越糟 | 把估计当还原 | 回到录音或原始分轨 |

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C3","G3","C4","E4","G4"],"label":"一层厚垫音，听各音能否被分开","label_en":"A thick pad, hear whether its notes can be pulled apart","hint":"先听整体，再试着只跟踪最低的那个音，分离算法面对的就是这件事","hint_en":"Hear the whole first, then follow only the lowest note; that is the task given to a separation model"}
```

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:mix-bus]]、[[glossary:timbre]]。
:::

::: en
A single stereo file may be all you have, yet you want to change only the vocal or the drums. Source separation pulls the mixture apart.

## Starting point: a problem

A mix presses every part into two channels, where frequency ranges, phase and reverb overlap. Separation must decide which source owns each frequency at each moment; a wrong decision leaves bleed.

## How it runs

A common approach predicts a time-frequency mask for vocals, drums, bass or other sources, then rebuilds the waveform. Vocals and drums differ in range and attack, so they separate well; two guitars or a string section overlap and pull each other along. Phase and reverb leave a metallic or hollow residue.

## Practice and judgement

Decide the use first. Choose a vocal model for an a cappella, a multi-stem model for a remix. Match sample rates before separation, check bleed afterwards, clean with EQ and gating, and avoid heavy processing on separated stems. Keep an unprocessed copy.

## What the ear catches

Hear whether sibilance is dulled, drum transients softened and backing vocals left in the vocal stem. Then hear the room tail in solo; separated reverb sounds unnatural.

## Walkthrough

1. Decide the use first: choose a vocal model for a vocal only, and a multi-stem model when a remix really needs it.
2. Match sample rates and channel settings before separating, as a starting practice, so resampling does not add artefacts.
3. Keep both the original mixture and the separated result, so you can return to an untreated reference at any point.
4. Listen to the vocal stem first: check dulled sibilance, softened drum transients and leftover backing vocals.
5. Then hear the room tail in solo; separated reverb often sounds unnatural.
6. Clean gently with EQ and gating; do not treat the stem as an original multitrack for large boosts or compression.
7. Re-run the separation when the material or section changes instead of applying an old result to new material.

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| Matched sample rate | Fewer resampling artefacts | Line up with the original and listen |
| Vocal only | Clearer target, less bleed | Compare with the multi-stem result |
| Gentle EQ clean-up | Less bleed, tone preserved | A/B before and after |
| Tighter gate | Cleaner tails, sibilance at risk | Listen for dulled sibilance |
| Original kept | Return to an untreated reference | Compare whenever in doubt |

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Sibilance disappears | Gate or EQ too aggressive | Go back to the starting point and ease off |
| Drum transients soften | Mask estimation error | Try another model or take the vocal only |
| Harmonics remain in the vocal stem | Too much overlap in the material | Accept it or use original stems |
| Metallic or hollow solo | Phase and reverb pulled apart | Stop processing that stem heavily |
| More artefacts in a new section | An old result used on new material | Separate again |
| Remix gets worse with each fix | An estimate treated as a recovery | Go back to the recording or original stems |

## Exercises and acceptance criteria

Exercise one: separate the vocal on mutopia-000439. Pass when sibilance and the piano tail survive without a hollow sound. Exercise two: compare before and after on oga-000045. Pass when you can name the layer that bled through and decide whether it is acceptable. Exercise three: run a control separation on thesession-000000. Pass when you can tell the thinness of the material from artefacts introduced by separation. All three mean you know whether this separation is usable.

```audiolab
{"type": "instrument", "gm": "Pad 2 (warm)", "synth": "bowed", "phrase": ["C3", "G3", "C4", "E4", "G4"], "label": "A thick pad, hear whether its notes can be pulled apart", "label_en": "A thick pad, hear whether its notes can be pulled apart", "hint": "先听整体，再试着只跟踪最低的那个音，分离算法面对的就是这件事", "hint_en": "Hear the whole first, then follow only the lowest note; that is the task given to a separation model"}
```

## Related entries

See also: [[glossary:stems]], [[glossary:mix-bus]], [[glossary:timbre]].
:::
