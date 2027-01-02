---
id: "delivering-to-engine"
site: "ai"
cat: "F"
title: "交付到引擎"
title_en: "Delivering to the Engine"
summary: "采样率、循环点、响度、命名，四项错一项就返工"
summary_en: "Sample rate, loop points, loudness and naming, one mistake means a redo"
level: standard
tags: ["交付", "采样率", "响度", "命名"]
tags_en: ["delivery", "sample rate", "loudness", "naming"]
alias: ["引擎交付", "中间件导入", "engine delivery"]
order: 9
links: ["[[glossary:sample-rate]]", "[[glossary:loudness-normalization]]", "[[glossary:stem-mastering]]"]
instances: []
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.fmod.com/docs/2.04/studio/glossary.html
updated: 2027-01-02
example_mode: "references"
example_basis: "本页讨论音频资产进入引擎后的事件、循环和构建，需要按中间件文档与实际运行测试检查；普通 MIDI 回放不能证明编码、状态切换或引擎交付成功。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题：DAW 里好听不等于引擎里可用

引擎按采样播放，而不是按小节播放。一个循环若长度不是整数采样，接缝就会漏出咔声；一次重采样会改变高频；一组素材若逐条归一化，层与层之间的平衡就被抹掉。返工往往发生在最后一天，因为这些问题在 DAW 的线性播放里听不出来。

## 四条技术线

| 线 | 要核对什么 | 常见问题 |
|---|---|---|
| 采样率与位深 | 导出与目标工程一致 | 44.1 kHz 进 48 kHz 工程被转换一次 |
| 循环点 | 整数采样、BPM 与拍号写在文件里 | 差几个采样，每圈咔一声 |
| 响度 | 按整组素材统一 | 逐条归一化破坏层间关系 |
| 命名 | 项目、类别、名称、变体、版本 | 字段顺序不一，团队找不到文件 |

文件头里的速度、拍号、循环点决定引擎如何解释这段音频；同一段音频在两个平台上的时长可能差一两个采样，循环就会慢慢漂。重采样先损伤镲和齿音，因此转换次数要写进交付说明，具体规格按所用引擎与平台要求核对。

## 上手操作

1. 交付前锁定采样率、位深、声道数，写进文档，并与引擎工程一致。
2. 循环点放在整数采样上，在文件里标注 BPM 与拍号。
3. 响度按整组素材统一目标，不要逐条归一化；层与层的相对关系保留。
4. 命名用固定字段顺序：项目、类别、名称、变体、版本。
5. 导入中间件后逐条试听，检查循环、淡入淡出和随机容器的行为。
6. 做状态切换测试：进入、退出、中断后重启，确认没有残留尾音。
7. 在目标设备上听一遍；手机扬声器与耳机差得很远。
8. 留一天做检查，把退回条件写清，参照[交付清单：文件、规格与版本记录](../delivery-manifest-template/)。

## 图示：交付与验收流程

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 音高偏高或偏低：核对导出与目标工程的采样率，避免多次重采样。
- 每圈咔一声：把循环点移到整数采样，并检查淡入淡出。
- 切场景时音量跳：按整组统一响度，不要逐条归一化。
- 镲和齿音发闷：统计转换次数，尽量一次性按目标采样率导出。
- 随机容器听起来重复：检查变体数量与切换规则，再复听。
- 状态切换后尾音残留：测试中断后重启，清理长尾与循环尾巴。
- 团队找不到文件：按固定字段顺序重命名，并附清单。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:loudness-normalization]]、[[glossary:stem-mastering]]。
:::

::: en
Music can sound fine in the DAW and change once it reaches the engine: a wrong sample rate shifts pitch, a loop point a few samples off clicks on every pass, loudness never unified jumps at a scene change, and chaotic naming means nobody can find the file. This page turns those items into a checklist. Middleware documents are official statements, the running tests here are editorial tests, and project-specific trade-offs are editorial inference; verification date 2026-11-28, with no permanent promise.

## The problem: sounding good is not engine-ready

An engine plays by sample, not by bar. A loop whose length is not a whole number of samples leaves a click at the seam; one resampling pass changes the top end; normalising every loop individually erases the balance between layers. Rework usually lands on the last day because these faults are inaudible in linear DAW playback.

## Four technical lines

| Line | What to check | Common problem |
|---|---|---|
| Sample rate and bit depth | Export matches the target project | 44.1 kHz into 48 kHz converted once |
| Loop points | Whole samples, BPM and meter in the file | A few samples off clicks every pass |
| Loudness | One target across the whole set | Per-file normalisation destroys layer balance |
| Naming | Project, category, name, variant, version | Inconsistent fields make files hard to find |

Tempo, meter and loop points in the file header decide how the engine reads the audio. The same file may differ by a sample or two between platforms, so the loop drifts. Resampling damages cymbals and sibilance first, so count the conversions and write them into delivery notes; check exact specifications against your engine and platform requirements.

## Walkthrough

1. Lock sample rate, bit depth and channel count before delivery and write them down, matching the engine project.
2. Place loop points on whole samples and state BPM and meter in the file.
3. Normalise loudness against one target for the whole set rather than file by file, preserving layer relationships.
4. Name files with a fixed field order: project, category, name, variant, version.
5. After importing into middleware, audition every file and check loops, fades and random container behaviour.
6. Test state changes: enter, exit, interrupt and restart, with no leftover tails.
7. Listen on the target device; a phone speaker and headphones are far apart.
8. Leave a day for checks and write return conditions, following the [Delivery Manifest Template](../delivery-manifest-template/).

## Diagram: delivery and acceptance flow

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a delivery table for a loop set

The following is a fictional teaching project; the values are examples and describe no engine's actual specification.

| File | Sample rate | Loop point | Loudness | Verdict |
|---|---|---|---|---|
| loop_amb_01_v03 | 48 kHz / 24 bit | Whole samples, BPM 90 | Set -18 LUFS | Pass |
| loop_amb_02_v03 | 48 kHz / 24 bit | 3 samples off | Set -18 LUFS | Return: fix loop |
| loop_perc_01_v03 | 44.1 kHz | Whole samples, BPM 90 | Per-file -18 LUFS | Return: resample and unify |
| loop_perc_02_v03 | 48 kHz / 24 bit | Whole samples, BPM 90 | Set -18 LUFS | Pass |

Two of four pass and two return. The second needs a seam repair; the third breaks both the sample-rate and loudness lines. Both were caught before the build instead of on release day. See the [Delivery Manifest Template](../delivery-manifest-template/) for specifications and version records.

## Troubleshooting

- Pitch shifted up or down: check export versus target sample rate and avoid repeated resampling.
- A click every pass: move the loop point to a whole sample and review fades.
- Level jumps at a scene change: normalise across the set, not file by file.
- Muffled cymbals and sibilance: count conversions and export once at the target rate.
- Random container sounds repetitive: check variant count and switching rules, then audition again.
- Tails remain after a state change: test interrupt and restart, and clean long fades and loop tails.
- Nobody can find a file: rename with fixed field order and attach a manifest.

### Related entries

See also: [[glossary:sample-rate]], [[glossary:loudness-normalization]], [[glossary:stem-mastering]].
:::
