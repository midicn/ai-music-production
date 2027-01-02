---
id: ai-notation-transcription
site: prod
cat: B7
title: AI 记谱与转写
title_en: AI Transcription and Scoring
summary: AI 记谱把演奏或音频转成谱面，量化与分句是主要误差来源。
summary_en: AI transcription turns a performance or audio into notation, with quantisation and phrasing as the main error sources.
level: standard
tags: [AI, 记谱, 转写, 扒谱]
tags_en: [AI, notation, transcription, scoring]
alias: [AI 记谱与转写, 自动记谱, 音频转谱, AI transcription, automatic transcription]
links:
  - "[[glossary:score]]"
  - "[[glossary:rubato]]"
  - "[[glossary:velocity]]"
  - "[[glossary:midi-protocol]]"
instances:
  - atepp-000369 | 自由速度的夜曲，最能检验转写会不会把呼吸压成网格
  - atepp-000075 | 钢琴奏鸣曲音区宽、踏板多，复调与和声都难分
  - m21-000000 | 四声部众赞歌起音整齐，是转写最容易成功的对照
  - oga-000052 | 多层游戏配乐，声部多且音色接近，适合看分声部的误差
sources:
  - 自动音乐转写的音高、起音与量化流程；公开论文是主要依据。
  - 乐谱语义与 MusicXML 交换格式——依据来自公开规范。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
把一段演奏变成谱面，要同时判断音高、起音、拍子与分句。每一项都有歧义，模型只是把歧义摆到明面上。

## 起点：一个问题

演奏不会严格落在网格上，和弦会滚开，踏板会让和声重叠。自动转写若只抓音高，谱面就会布满奇怪的时值。

## 原理与流程

音频转写先做音高检测与起音检测，再量化到网格，最后分配声部与节奏。复调与踏板是难点，因为同一时刻有多个音，且它们未必属于同一个声部。符号转写则从 MIDI 推断拍号、调号与分句。模型给出候选，拍点与声部仍要人工确认。

## 做法与判断

先定拍号与速度，再转写。单声部先用单音模型，复调再分声部。检查装饰音是否被写成正规时值、跨小节连线是否断开、休止符是否被填满。用慢速回放对照，导出 MusicXML 后在制谱软件里修。

```image
{"src":"assets/images/prod-ai-notation-transcription.svg","alt":"AI 记谱与转写的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for AI Transcription and Scoring: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先听完整段素材，确定拍号与一个可用的速度起点，再开始转写。
2. 单声部先用单音模型，复调再分声部处理，不要一次要求模型解决所有声部。
3. 转写后先查装饰音有没有被写成正规时值，再查跨小节连线是否被断开。
4. 检查休止符有没有被填满，真正的气口常被模型写成延音。
5. 用慢速回放对照原素材，逐句确认重音与长音是否被切成多个音。
6. 检查踏板造成的和声重叠，判断该写成延音还是该分成两个声部。
7. 导出 MusicXML，在制谱软件里修时值、分句与声部，再回听一次。
8. 最后写一条核对记录：哪几处是模型给的、哪几处是你改的、为什么。

## 耳朵要抓的点

听转写后的重音是否与演奏一致，长音是否被切成多个音，踏板是否让和声变浑。再听休止，真正的气口常被模型填成延音。

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 谱面布满奇怪的时值 | 没有先定拍号与速度 | 退回起点重设，再转写一次 |
| 和弦被写成琶音 | 滚奏被当成先后音符 | 检查起音检测，按和弦重新归组 |
| 长音被切成多个音 | 检测窗口太短或踏板干扰 | 慢速回放对照，手动合并 |
| 跨小节连线断开了 | 量化时没有保留分句 | 在制谱软件里重连，再回听确认 |
| 休止被填成延音 | 把气口当成持续 | 回到原素材听停顿，再修正 |
| 踏板让和声变浑 | 多个声部被并成一个 | 分声部处理，再判断延音写法 |
| 导出后谱面读不顺 | 只改了音高没改分句 | 优先修分句与节拍重音，再看音高 |

## 容易弄错的

转写等于扒谱；音高对就够；自动量化能替代拍点判断。谱面读得顺不顺，取决于分句，不取决于音高数量。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["E4","G4","B4","D5","B4","G4","E4"],"label":"一串带踏板的和弦，听音与音怎样叠","label_en":"Pedalled chords, hear how the notes overlap","hint":"听上一个和弦的尾音有没有留到下一个，再想转写该把它写成延音还是休止","hint_en":"Hear whether the previous chord rings into the next, then decide whether notation should show a tie or a rest"}
```
## 相关条目

进一步对照：[[glossary:score]]、[[glossary:rubato]]、[[glossary:velocity]]、[[glossary:midi-protocol]]。
:::

::: en
Turning a performance into notation means judging pitch, onset, metre and phrasing at once. Every judgement is ambiguous; a model simply makes the ambiguity visible.

```image
{"src":"assets/images/prod-ai-notation-transcription-en.svg","alt":"AI 记谱与转写的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for AI Transcription and Scoring: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Starting point: a problem

Performances do not sit on the grid. Chords roll, and the pedal overlaps harmony. A transcription that tracks only pitch produces strange durations.

## Principle and process

Audio transcription detects pitch and onsets, quantises to a grid, then assigns voices and rhythm. Polyphony and pedalling are hard because several notes sound at once and need not belong to one voice. Symbolic transcription infers metre, key and phrasing from MIDI. The model proposes; beats and voices still need confirmation.

## Practice and judgement

Set metre and tempo before transcribing. Use a monophonic model first, then split voices. Check whether grace notes became full values, ties break across systems and rests are filled. Compare at slow playback, then export MusicXML and correct in notation software.

## Walkthrough

1. Listen to the whole passage, set the metre and a workable starting tempo, then begin transcription.
2. Use a monophonic model for a single line, then split voices; do not ask one pass to solve every voice.
3. Check whether grace notes became full note values, then whether ties were broken across systems.
4. Check whether rests were filled, since real breaths are often written as sustain.
5. Compare at slow playback, confirming accents and whether long notes were split into several.
6. Check harmony overlap caused by pedalling and decide whether to write a tie or split voices.
7. Export MusicXML, correct durations, phrasing and voices in notation software, then listen once more.
8. Write a short record: which passages came from the model, which you changed, and why.

## What the ear catches

Hear whether accents match the performance, long notes split into several and pedalling muddies harmony. Then hear the rests; real breaths are filled with sustain.

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The score is full of strange durations | Metre and tempo were not set first | Go back to the start, reset them, and transcribe again |
| A chord became an arpeggio | A rolled chord was read as successive notes | Inspect onset detection and regroup as a chord |
| A long note was split into several | The detection window is short, or the pedal interfered | Compare at slow playback and merge by hand |
| Ties break across systems | Phrasing was lost in quantisation | Re-tie in notation software and confirm by listening |
| Rests were filled with sustain | A breath was read as a held note | Return to the source, hear the pause, and correct it |
| Pedalling muddies the harmony | Several voices were merged | Split voices, then decide how to write the sustain |
| The exported score reads badly | Only pitch was corrected, not phrasing | Fix phrasing and accents first, then pitch |

## Exercises and acceptance criteria

Exercise one: complete one transcription of m21-000000 and record how you chose metre and tempo. The acceptance criterion is explaining why both come before transcription.

Exercise two: find a breath crushed into the grid in atepp-000369 and write the fix. The acceptance criterion is pointing to the exact phrase restored to rubato on the score.

Exercise three: inspect pedal overlap and voice splitting in atepp-000075, then compare with oga-000052. The acceptance criterion is telling tie-writing errors apart from voice-assignment errors.

Exercise four: export a MusicXML, correct it in notation software, and list what the model gave versus what you changed. The acceptance criterion is that every listed item maps to a place on the score.

## Related entries

See also: [[glossary:score]], [[glossary:rubato]], [[glossary:velocity]], [[glossary:midi-protocol]].
:::
