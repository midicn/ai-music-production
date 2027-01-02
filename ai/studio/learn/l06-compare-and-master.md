---
id: "studio/learn/l06-compare-and-master"
site: "ai"
cat: "M"
title: "AI 音乐入门 06：看懂 QA、歌词门禁与母带"
title_en: "AI Music 101, Lesson 06: reading QA, the lyric gate and mastering"
summary: "12 项 QA、歌词完整度门禁、五维代理评审、母带处理，以及两种首选口径的差别。"
summary_en: "Twelve QA checks, a lyric-completeness gate, a five-dimension proxy review, -16 LUFS mastering and two kinds of best pick."
level: standard
tags: ["AI音乐工坊", "入门课程", "QA", "歌词门禁", "母带", "响度"]
tags_en: ["ai music studio", "beginner course", "QA", "lyric gate", "mastering", "loudness"]
alias: ["QA 与母带", "五维评审", "歌词门禁", "L06"]
order: 936
links: ["[[glossary:loudness-normalization]]", "[[glossary:true-peak]]", "[[glossary:mastering]]"]
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/core/qa_audio.py
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/core/lyric_check.py
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/core/review_theme.py
updated: 2027-01-02
example_mode: "references"
example_basis: "阈值与规则来自 music-studio/core/{qa_audio,lyric_check,review_theme}.py 与 batch-01 验收报告（2026-12-30）。"
reviewed_on: 2026-12-30
next_review: 2027-06-28
freshness: current
source_level: B
content_type: article
---

::: zh
当同一主题出现四个模型版本，你需要一套**不靠嗓门大**的判断方式。工坊的顺序是：先过硬门禁（12 项客观 QA），人声主题再过歌词门禁（100% 行被唱到），最后才看五维代理分做横向参考；**代理分不是人工听感，定稿前必须自己听**。

```image
{"src":"assets/images/studio-pipeline-gates.svg","alt":"从 S0 主题卡到 S6 打包的七步管线，下方为 12 项客观 QA 硬门禁、人声 100% 歌词完整度门禁与五维代理评分规则。","alt_en":"The seven-step S0–S6 pipeline above the 12 objective QA hard gates, the 100% vocal lyric-completeness gate and the five-dimension proxy review.","caption":"自绘示意图：先过 12 项 QA 硬门禁，人声再过歌词门禁，最后看五维代理分；代理分只作参考。","caption_en":"Original diagram: pass the 12 QA hard gates first, then the lyric gate for vocal themes, then read the five-dimension proxy score — as a reference only.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 门禁一：12 项客观 QA，全过才算 PASS

`qa_audio.py` 对每条母带做 12 项检查：raw/母带/MP3 都能完整解码；母带为 48 kHz 立体声；响度 -16 LUFS ±0.5；真峰值 ≤ -1 dBTP；零削波；非静音；起始静音 ≤ 5 秒；MP3 为 48 kHz；时长在目标的 0.5–1.6 倍之间。任何一项失败即 `rejected`，不进入素材库，也不参与首选。

母带目标在 S3 完成：48 kHz 立体声、-16 LUFS ±0.4、真峰值 ≤ -1 dBTP。响度是“整体听感大小”，真峰值是“重建波形可能超过 0 dBFS 的瞬时峰值”；只看采样峰值会漏掉编码或重采样后的削波。batch-01 修过“母带限幅振荡”和“截段响度守卫”等问题，说明**单次响度达标不代表循环或 MV 截段后仍达标**。

## 门禁二：人声主题的歌词完整度

人声主题只用“唱对了”的版本参与排名。`lyric_check.py` 用本地 faster-whisper-small 做转写：30 秒分窗、5 秒重叠；把识别文本转成无声调拼音字符，与 `lyrics/lyrics.txt` 逐行做模糊匹配与单调区间 DP 对齐；**全部歌词行都被唱到（100%）才 `gate_pass`**。结果写入 `review/lyric-check.json`，包含每行起止时间、缺失行与 ASR 文本。

这条门禁解决的是“漏唱、吞字、唱到一半跳段”。如果没有通过，即使代理分再高，也不能作为该主题的最佳配乐，更不能建人声 MV。也正因如此，写歌词时要控制行数与密度，别让 48 秒塞进十句。

## 评审三：五维 50 分代理评分

通过门禁的曲目再看五维，每项 10 分、满分 50：**风格/场景贴合度、编曲层次、人声或旋律质量、动态与情绪推进、瑕疵控制**。batch-01 没有人工听感分，评分来自可复现的声学代理指标：时长、节拍估计、循环首尾包络相关、频段平衡、立体声宽度、频谱平坦度、起音密度、人声频段占比与调制、1 秒窗 RMS 动态范围与推进斜率、削波/静音/直流/高频刺耳惩罚。

所以代理分的正确用法是：**在同一主题内比较差异、排查异常、辅助排序**；不要跨主题直接比绝对分，也不要把“44.4 分”当成“比 44.0 更好听”。最终定稿请戴耳机复听，尤其是人声咬字与情感。

## 自动首选 vs 公开首选

`best_pick` 是自动评审首选：在通过 QA 与歌词门禁的曲目中按总分 → 立体声宽度 → 固定模型顺序选第一条，用于 S5 的示范 MV 与对比表参考。`public_best_pick` 还必须 `release_status=open`：如果自动首选是 `pending_review`（例如 ACE Music V1 Flash INT8），就顺延到下一名合格曲目；**如果一个都没有，就留空，绝不回退到漏唱或 pending 曲目**。

以 batch-01 为例：19-01 的自动首选是 ACE Music V1 Flash，公开首选则顺延为 MiniMax Music 3；其余 9 个主题的自动与公开首选一致。

## 本课动作：读一张主题对比卡

1. 打开 `https://studio.midicn.com/theme.html?id=19-01`，找到 19-01 的 best_pick 与 public_best_pick 各是谁。
2. 打开 `https://studio.midicn.com/theme.html?id=1-01`，对照人声主题的歌词门禁结果与四个模型分数。
3. 点开任意一首的详情/试听，别只看分数：记录你最喜欢的版本与代理分排名是否一致。
4. 在素材库筛选一个 `pending_review` 曲目，确认它不可下载、不可导入工作台。
5. 写一句结论：如果让你定稿，你会选自动首选还是自己听感更好的版本？为什么？

之后到 [第 07 课：完整 MV](../l07-make-a-mv/) 看这些门禁如何延续到画面与字幕；也可以读 [AI 音乐工坊的 S0–S6 流程](../../how-it-works/) 了解完整命令。

## 相关条目

进一步对照：[[glossary:loudness-normalization]]、[[glossary:true-peak]]、[[glossary:mastering]]。
:::

::: en
When one theme has four model versions, you need a way to judge **that does not depend on who shouts loudest**. The studio order is: pass hard gates first (12 objective QA checks), then the lyric gate for vocal themes (100% of lines sung), and only then read the five-dimension proxy score for comparison. **The proxy score is not human listening — listen yourself before finalising.**

```image
{"src":"assets/images/studio-pipeline-gates.svg","alt":"The seven-step S0–S6 pipeline above the 12 objective QA hard gates, the 100% vocal lyric-completeness gate and the five-dimension proxy review.","alt_en":"The seven-step S0–S6 pipeline above the 12 objective QA hard gates, the 100% vocal lyric-completeness gate and the five-dimension proxy review.","caption":"Original diagram: pass the 12 QA hard gates first, then the lyric gate for vocal themes, then read the five-dimension proxy score — as a reference only.","caption_en":"Original diagram: pass the 12 QA hard gates first, then the lyric gate for vocal themes, then read the five-dimension proxy score — as a reference only.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Gate one: 12 objective QA checks, all must pass

`qa_audio.py` checks 12 things on every master: raw, master and MP3 all decode fully; master is 48 kHz stereo; loudness -16 LUFS ±0.5; true peak ≤ -1 dBTP; zero clipping; not silent; leading silence ≤ 5 seconds; MP3 is 48 kHz; duration between 0.5× and 1.6× target. Any failure marks the track `rejected`, keeping it out of the library and picks.

S3 mastering targets 48 kHz stereo, -16 LUFS ±0.4 and true peak ≤ -1 dBTP. Loudness is overall perceived level; true peak is the reconstructed waveform peak that may exceed 0 dBFS. Checking only sample peaks misses clipping after encoding or resampling. Batch-01 fixed a “master limiter oscillation” and added a loudness guard for MV excerpts — proof that **one-off loudness compliance does not survive looping or excerpting automatically**.

## Gate two: lyric completeness for vocal themes

Vocal themes only rank versions that actually sing the words. `lyric_check.py` runs local faster-whisper-small transcription with 30-second windows and 5-second overlaps; it converts recognised text to toneless pinyin characters, performs fuzzy matching against each line of `lyrics/lyrics.txt` and a monotonic interval DP alignment; **all lyric lines must be sung (100%) to pass**. Results go to `review/lyric-check.json` with per-line start/end times, missing lines and ASR text.

This catches omitted lines, swallowed words and skipped sections. A track that fails cannot become the theme's best score even with a higher proxy score, nor can it build a vocal MV. It also means you must control lyric line count and density — do not squeeze ten lines into 48 seconds.

## Review three: the five-dimension proxy score out of 50

Tracks that pass the gates are scored on five dimensions, 10 each: **genre/scene fit, arrangement layers, vocal or melody quality, dynamics and emotional build, and artifact control**. Batch-01 has no human listening scores; the score uses reproducible acoustic proxies: duration, tempo estimate, loop head/tail envelope correlation, band balance, stereo width, spectral flatness, onset density, vocal-band share and modulation, 1-second RMS dynamic range and build slope, and penalties for clipping, silence, DC offset and harsh highs.

Use proxy scores to **compare versions within a theme, spot anomalies and assist ranking**. Do not compare absolute scores across themes or treat “44.4” as “sounds better than 44.0”. Final approval needs headphones, especially for vocal diction and emotion.

## Automated pick versus public pick

`best_pick` is the automated review pick: among tracks passing QA and the lyric gate, take the first by total score → stereo width → fixed model order; it supplies the S5 demo MV and comparison reference. `public_best_pick` must also have `release_status=open`: if the automated pick is `pending_review` (for example ACE Music V1 Flash INT8), move to the next qualifying track; **if none qualifies, leave it empty — never fall back to a track that missed lyrics or is pending**.

In batch-01, theme 19-01's automated pick was ACE Music V1 Flash but its public pick fell through to MiniMax Music 3; the other nine themes had identical automated and public picks.

## Lesson action: read two comparison cards

1. Open `https://studio.midicn.com/theme.html?id=19-01` and find its `best_pick` and `public_best_pick`.
2. Open `https://studio.midicn.com/theme.html?id=1-01` and compare the lyric-gate result with four model scores.
3. Audition tracks rather than reading scores alone: note whether your favourite matches the proxy ranking.
4. Filter a `pending_review` track in the library and confirm it cannot be downloaded or imported into the workbench.
5. Write one sentence: would you finalise the automated pick or your own preferred version, and why?

Next, [Lesson 07: a full MV](../l07-make-a-mv/) follows these gates into visuals and subtitles; for full commands read [the S0–S6 pipeline](../../how-it-works/).

## Related entries

See also: [[glossary:loudness-normalization]], [[glossary:true-peak]], [[glossary:mastering]].
:::
