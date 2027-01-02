---
id: "tool-ai-lyric-video"
site: "ai"
cat: "J"
title: "歌词视频工具"
title_en: "Lyric Video Tools"
summary: "歌词视频先赢在对齐，再谈模板；词曲与录音授权要分开清。"
summary_en: "Lyric videos are won on sync before templates, and words and recordings clear separately."
level: standard
tags: ["歌词视频", "字幕", "同步", "授权"]
tags_en: ["lyric video", "subtitles", "sync", "licensing"]
alias: ["歌词字幕", "动态歌词", "卡拉 OK 视频"]
order: 253
links: ["[[glossary:sync-license]]", "[[glossary:music-copyright]]", "[[glossary:master-rights]]", "[[glossary:phrase]]"]
tool_kind: "service"
tool_vendor: "剪映、Rotor Videos"
tool_form: "视频编辑器"
tool_platforms: ["macOS", "Windows", "iOS", "Android"]
tool_price: "免费 + 订阅"
tool_jobs: ["字幕", "视频", "发布"]
tool_verified: "2026-11-28"
instances: []
sources:
  - https://www.w3.org/TR/webvtt1/
  - https://support.google.com/youtube/answer/2797370?hl=en
  - https://www.copyright.gov/register/pa-sr.html
  - https://support.distrokid.com/hc/en-us/articles/360013648953-Uploading-Cover-Songs-to-DistroKid
updated: 2027-01-02
example_mode: "references"
example_basis: "歌词视频需要逐句核对时间码、字幕布局及音乐使用权；单独播放音乐没有字幕轨和画幅信息，不能证明词级对齐或视频授权已经完成。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题与适用边界
对齐常见三档：按句手动打点、导入 LRC 或 SRT、词级强制对齐。手动最稳也最慢；字幕文件快，遇到前奏、间奏与反复段落仍要手改；词级对齐能逐字高亮，但中文分词、拖腔与合唱最容易错位。先把精度目标定下来，再选工具。

| 做法 | 精度 | 花的力气 | 适合 |
|---|---|---|---|
| 手动打点 | 到句，可到字 | 高，逐句听 | 单曲、改稿多 |
| LRC / SRT 导入 | 到句 | 低，需清理时间码 | 已有歌词、批量交付 |
| 词级强制对齐 | 到字 | 中，需逐句校对 | 卡拉 OK 式高亮 |
| 节拍网格吸附 | 到拍 | 中，先定速度 | 说唱、密集歌词 |

## 上手操作
1. 定画幅：先确认横屏、竖屏或方形，再选模板。
2. 清文本：歌词存成纯文本加行号，按语义分行，不按字数。
3. 打点：先对齐副歌，再补主歌，最后前奏与尾奏；每句记录入点与出点。
4. 校对：拖腔句按字拆点，合唱句单独标记，逐句回放核对。
5. 加样式：字体、动画与内置素材逐项确认商用许可；副歌可换色，不要整首不停变换。
6. 导出：固定帧率并核对时间码，避免可变帧率导致整体偏移。
7. 留档：保留纯文本歌词与时间码表，换模板时不用重做。

## 图示：按任务找工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位
- 中文分行按字数切断词义：改按语义分行。
- 拖腔句高亮提前跑完：按字设置延迟点。
- 副歌时间码贴到错误一遍：逐句回放并手动改正。
- 导出后字幕整体偏移几帧：固定帧率导出，重新核对时间码。
- 改词后忘记重跑对齐：把时间码表列为交付检查项。
- 以为拿到音频翻唱许可就能发视频：词曲与录音是两层权利，视频同步许可需单独核对，Content ID 声明或分成安排不能代替授权；模板、字体与背景素材也要分别确认。

## 相关条目

进一步对照：[[glossary:sync-license]]、[[glossary:music-copyright]]、[[glossary:master-rights]]、[[glossary:phrase]]。
:::

::: en
A lyric video is won on the timeline, not the effects. This page limits its evidence to subtitle standards, line-by-line checking steps and an original diagram: playing a piece of music alone shows no caption track and no rights status, so it cannot prove word-level alignment or video permission.

## Problem and fit
There are three common levels of alignment: manual cueing per line, importing LRC or SRT, and word-level forced alignment. Manual is steady but slow; subtitle files are quick yet need fixes at intros, interludes and repeated sections; word-level alignment highlights each syllable but stumbles on Chinese segmentation, melisma and stacked vocals. Set the precision target before choosing a tool.

| Method | Precision | Effort | Fits |
|---|---|---|---|
| Manual cueing | Line, optionally word | High, listen line by line | Single songs, many revisions |
| LRC / SRT import | Line | Low, clean the timecodes | Existing lyrics, batch delivery |
| Word-level alignment | Word | Medium, proof every line | Karaoke-style highlighting |
| Beat-grid snapping | Beat | Medium, set tempo first | Rap, dense lyrics |

## Walkthrough
1. Set the frame: decide horizontal, vertical or square before choosing a template.
2. Clean the text: store lyrics as plain text with line numbers, breaking by meaning rather than character count.
3. Cue: align the chorus first, then verses, then intro and outro; record in and out points per line.
4. Proof: split held syllables into per-character points, mark stacked vocals, and replay every line.
5. Style: clear fonts, animations and built-in footage for commercial use; the chorus may change colour but avoid constant motion.
6. Export: fix the frame rate and verify timecodes so variable frame rate cannot shift every caption.
7. Archive: keep plain-text lyrics and the timecode sheet so a template swap does not restart the work.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case
For a three-and-a-half-minute Chinese song, an LRC import yields thirty-six line timecodes. Listening line by line reveals four chorus lines pasted onto the wrong pass, so their in points are corrected. A note held for six beats is changed from word-level to delayed per-character highlighting. A 1080×1920 vertical export leaves 180 pixels at the bottom to clear platform buttons, and the chorus is scaled 1.1 times while other sections stay uniform.

## Troubleshooting
- Lines broken by character count cut the meaning: break by semantics instead.
- Highlighting finishes early on a held syllable: set per-character delay points.
- Chorus timecodes pasted onto the wrong pass: replay and correct by hand.
- Captions shift a few frames after export: export at a fixed frame rate and recheck timecodes.
- Lyrics changed without re-running alignment: make the timecode sheet a delivery check item.
- Assuming an audio cover licence permits a video: composition and recording are separate rights, and video synchronisation needs its own check. A Content ID claim or revenue share is not permission; templates, fonts and backgrounds need separate clearance.

### Related entries

See also: [[glossary:sync-license]], [[glossary:music-copyright]], [[glossary:master-rights]], [[glossary:phrase]].
:::
