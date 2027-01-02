---
id: "work-slides"
site: "ai"
cat: "K"
title: "给演示文稿配乐"
title_en: "Music for Presentations"
summary: "音乐只负责开场、换段和收尾，歌词与长旋律都会分心"
summary_en: "Music only opens, bridges and closes; lyrics and long melodies pull attention away."
level: standard
tags: ["演示文稿", "开场", "淡出", "无歌词"]
tags_en: ["presentation", "opening", "fades", "instrumental"]
alias: ["演示配乐", "PPT 配乐", "演讲音乐", "presentation music"]
order: 269
links: ["[[glossary:loudness-normalization]]", "[[glossary:dynamics]]", "[[glossary:reference-track]]"]
instances: []
sources:
  - https://support.microsoft.com/en-gb/powerpoint/play-music-across-multiple-slides-in-your-slide-show-in-powerpoint?nochrome=true
  - https://support.microsoft.com/en-us/powerpoint/tips-for-improving-audio-and-video-playback-and-compatibility-in-powerpoint
updated: 2027-01-02
example_mode: "references"
example_basis: "演示文稿配乐要测试音频嵌入、跨页播放与换机后的可用性；只播放音乐无法证明幻灯片会自动播放、按页停止或在演讲电脑上正常运行，证据只取软件规格、操作步骤与自绘图。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 需求长什么样

给演示文稿配乐，交付的通常不是一整首，而是三段：开场二十到三十秒、换段提示两到四秒、结尾三十到六十秒。长演讲可在问答环节留一条极轻的循环，但要有随时关掉的开关。所有文件无人声、无歌词，采样率 48 kHz，留三秒尾巴方便淡出。嵌入版与独立播放版各交一份。本页不用曲目试听作证据，因为播放音乐不能证明幻灯片会自动播放或在演讲电脑上可用。

## 工具与权利边界

剪辑在 Audacity 或 Adobe Audition 里做，生成用 Suno 或 Udio 的纯音乐模式；Ozone 统一三段响度，iZotope RX 去生成素材的尾噪。PowerPoint 的跨幻灯片播放与 Keynote 的播放列表都要实测，嵌入后文件会变大，超过限制就改用链接并随包带音频。工具的功能、版本、价格与条款会变，编辑按 2026-11-28 核对官方说明，推断处标明，不作永久承诺。授权要覆盖现场与可能的录播上传；平台允许生成不等于取得著作权，也不等于不侵权，清单不是法律保证。

## 上手操作

1. 把演讲按分钟切开，标出必须换气的三到五个位置，算出每段音乐长度。
2. 用一个动机做素材：开场陈述、换段压缩成短句、结尾放慢；三段同调，速度差不超过 4 BPM。
3. 无人声、无歌词，采样率 48 kHz，每段留三秒尾巴。
4. 嵌进 PowerPoint 或 Keynote，设跨幻灯片播放、淡入两秒、淡出三到五秒。
5. 逐页试播，讲话时音乐压在人声下 18 dB，换段提示不盖住上一句尾字。
6. 在会议室音响与笔记本自带喇叭各听一遍，确认小喇叭上仍有轮廓。
7. 交付嵌入版与独立播放版，附时长表与授权说明。

## 图示：先定位任务，再比较工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

这张自绘图把演示配乐放进需求、生成、分离编辑、混音交付四段流程，权利核验贯穿全程。它只说明任务位置，不代表任何工具的当前功能清单；先小样本验证再比较工具。

## 常见故障定位

- 幻灯片翻得比音乐快：说明段落写长了，缩短开场或换段音乐。
- 开场还在响、主讲人已经开始说话：把淡入提前，或把开场压到 18 dB 以下。
- 结尾淡出没做完、放映员直接切黑：把淡出写进软件并在彩排时确认时长。
- 嵌入的音频在别人电脑上变成红叉：换机实测，超限则改用链接并把音频随包带上。
- 歌词是观众懂的语言、大家开始听词：改用纯音乐模式，重新生成无人声版本。
- 授权只覆盖现场、录播上传收到声明：先写清现场与录播范围并标核验日；平台许可不等于著作权。

## 相关条目

进一步对照：[[glossary:loudness-normalization]]、[[glossary:dynamics]]、[[glossary:reference-track]]。
:::

::: en
## What a talk actually needs

A presentation rarely needs a whole track. It needs three pieces: twenty to thirty seconds for the opening, a two-to-four-second bridge, and thirty to sixty seconds for the close. A long talk can keep a very light loop under questions, with a switch to kill it instantly. Everything is instrumental and wordless, at 48 kHz, with three seconds of tail for the fade. Deliver an embedded copy and a standalone copy. This page does not use track audition as evidence, because playing music cannot prove slides will advance or that the files work on the speaker's computer.

## Tools and rights boundary

Edit in Audacity or Adobe Audition and generate with Suno or Udio in instrumental mode; Ozone matches the three pieces and iZotope RX removes tail noise. Test both PowerPoint's play-across-slides and Keynote's playlist; embedding inflates the file, and when it exceeds the limit, link the audio and carry it in the same folder. Features, versions, prices and terms change: the editor checked official notes on 2026-11-28, inferences are marked, and no permanent claim is made. The licence must cover the room and any recorded upload; a platform allowing generation is neither copyright ownership nor a guarantee of non-infringement, and the checklist is not legal advice.

## Walkthrough

1. Cut the talk into minutes and mark the three to five places where it changes gear; that sets each piece's length.
2. Build from one motif: state it at the opening, compress it into the bridge, slow it for the close; keep all three in the same key within 4 BPM.
3. Keep everything instrumental and wordless at 48 kHz, with three seconds of tail on each piece.
4. Place them in PowerPoint or Keynote, set play-across-slides, a two-second fade-in and a three-to-five-second fade-out.
5. Run every slide; under speech keep music 18 dB below the voice and never cover the last word of a sentence.
6. Listen once on the room system and once on the laptop speakers, confirming a shape on the small driver.
7. Deliver an embedded copy and a standalone copy with a duration map and licence note.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

This original diagram places presentation music across brief, generation, separation and editing, and mixing and delivery, with rights checks throughout. It shows task position only, not any tool's current feature list; test a small sample before comparing tools.

## Worked case: three pieces for a thirty-minute talk

Take a thirty-minute talk with three pieces: a 25-second opening, a 3-second bridge and a 45-second close, plus a 60-second question loop at -30 LUFS. All three share a key within 3 BPM; under speech the music sits 18 dB below the voice.

| Use | Length | Treatment | Avoid |
|---|---|---|---|
| Opening | 25 s | 2 s fade-in | Voices, lyrics |
| Bridge | 3 s | Hard stop or short fade | A complete tune that grabs attention |
| Close | 45 s | 5 s fade-out | A sudden cut |
| Q&A | 60 s loop | -30 LUFS | Strong pulse, drums |

Run a test on both the room system and the laptop speakers; all three pieces stop on their slide with no residue. Figures are a teaching example from an editor-tested workflow, not a feature list for any software.

## Troubleshooting

- Slides advance faster than the music: a section was written too long, so shorten the opening or bridge.
- The opening is still playing when the speaker starts: bring the fade-in forward or drop the opening below 18 dB.
- The closing fade is unfinished and the operator cuts to black: build the fade into the software and confirm its length in rehearsal.
- An embedded file turns into a red cross on someone else's computer: test on another machine, or link the audio and carry it in the folder when over the limit.
- The lyric is in a language the audience understands: switch to instrumental mode and regenerate without vocals.
- The licence covers the room only and an uploaded recording brings a claim: state room and recorded-upload scope with a verification date; platform terms are not copyright.

### Related entries

See also: [[glossary:loudness-normalization]], [[glossary:dynamics]], [[glossary:reference-track]].
:::
