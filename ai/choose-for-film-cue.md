---
id: "choose-for-film-cue"
site: "ai"
cat: "K"
title: "影视 cue 选型"
title_en: "Choosing a Tool for a Film Cue"
summary: "画面先定落点，工具只决定你用什么去填这几个落点。"
summary_en: "The picture sets the hit points; the tool only decides what you fill them with."
level: standard
tags: ["选型", "影视配乐", "cue", "同步"]
tags_en: ["selection", "film scoring", "cue", "sync"]
alias: ["配乐选型", "影视音乐工具", "film cue"]
order: 13
links: ["[[glossary:sync-license]]", "[[glossary:incidental-music]]", "[[glossary:lufs]]"]
tool_kind: "guide"
tool_vendor: "—"
tool_form: "网页"
tool_platforms: ["浏览器"]
tool_price: "免费"
tool_jobs: ["选型", "影视配乐"]
tool_verified: "2026-10-30"
instances: []
sources:
  - https://www.ableton.com/en/manual/working-with-video/
  - https://www.wipo.int/
updated: 2027-01-02
example_mode: "references"
example_basis: "本页讨论影视配乐路线选型，需要核对画面同步落点、交付规格与权利范围并测试实际导出文件；曲库试听只能说明某段音乐好听，不能证明工具能精确同步或覆盖同步许可，故不作为证据。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
给画面配乐，先定的不是软件，而是交付物：三十秒短片要一版粗剪能看的配乐，九十秒预告要三个落点都踩住，长片四分钟的底乐要能随对白让路。三种活对控制力的要求差一个量级，路线选错，返工全发生在剪辑台上。

## 能替你做完什么

## 它怎么工作

四种做法，按控制力、交付形态、学习成本、权利风险分。文本生成加剪辑（Suno、Udio 一类）控制力停在段落层面，能要到前十五秒铺、三十秒抬、四十五秒收的走向，要不到第二十七点四秒的落点；交付是立体声成品，贴画面靠剪与拉伸，学习成本最低，权利风险最高。生成加 DAW 重做控制力中高，生成只负责音色与氛围，节奏与落点回工程重排，交付分轨，原生成物条款仍跟着走。采样音源手工写控制力最高，每一拍都能对齐画面，交付分轨与总谱，学习成本最高，音源授权写得清楚。免版税曲库加粗剪控制力最低，只能挑不能改，交付授权文件，授权范围、期限与同曲撞车都要看。

相关背景见[影视配乐](../ai-for-film-scoring/)与[同步与 cue 剪辑](../sync-and-cue-editing/)，交付响度见[响度目标](../mastering-ai-generated/)。

## 图示：先定交付物再选工具

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"先定义交付物，再检查控制、文件、权利、成本和隐私，最后才试听音质。","alt_en":"Define the deliverable, then check control, files, rights, cost and privacy before comparing sound quality.","caption":"自绘示意图：任何硬门不满足，先换路线。","caption_en":"Original diagram: change route when any hard gate fails.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 在画面上标出全部落点，写出时间码与允许误差，例如预告三个落点各允许两帧。
2. 定义交付物：立体声成品、分轨加分轨说明，还是分轨加总谱。
3. 按硬门逐项筛：交付形态、控制精度、文件可改性、权利范围、成本、隐私，任一项不满足就换路线。
4. 提案阶段可用生成出两到三条草图；交片阶段把生成降为找音色，落点回 DAW 写。
5. 导出前核对响度、真峰值、cue sheet、许可文件与同长，缺一不交。
6. 用提示复刻仍在版权期的主题前先停下，旋律轮廓一像就需要单独核权。
7. 每轮只改一个变量，保存带时间码的版本记录。

## 常见故障定位

- 用重生成去追某一帧：停手，改成在 DAW 里剪与对齐；生成不给帧级控制。
- 交片被退回说缺文件：核对响度、真峰值、cue sheet 与许可文件四项是否齐全。
- 同一段配乐给了两个品牌的片子：先查平台条款是否限制再分发，再决定是否换素材。
- 提示写得像某部电影主题：保留提示与版本记录，按版权期单独核权，不要直接商用。
- 用曲库曲投标后发现授权范围不明：投标前读清用途、地域与期限，不清楚就换路线。
- 长片底乐压住对白：改为分轨交付，让混音环节做闪避，而不是继续改生成提示。

## 相关条目

进一步对照：[[glossary:sync-license]]、[[glossary:incidental-music]]、[[glossary:lufs]]。
:::

::: en
Scoring a picture is not a software decision first; it is a deliverable decision. A thirty-second short needs a cuttable sketch, a ninety-second trailer needs three hit points landed, and four minutes of underscore must step aside for dialogue. The control each demands differs by an order of magnitude, and a wrong route sends every revision back to the edit suite.

## What it finishes for you

This page splits scoring into three checkable delivery lines: a pitch needs a feeling, a finished cut needs landed hit points, and a long edit needs music that breathes with dialogue. The tool decides what fills the hit points, never where they are. Evidence comes from picture timecode, export specifications and terms text, not from any audition; fixed playback of one cue cannot prove frame-accurate alignment.

## How it works

Four approaches, judged on control, deliverable, learning cost and rights exposure. Text generation plus editing, with services such as Suno and Udio, stops at section level: you can ask for fifteen seconds of bed, a lift at thirty, a close at forty-five, but not an event at 27.4 seconds. The deliverable is stereo, aligned by cutting and stretching; learning cost is lowest and rights exposure highest. Generate then rebuild in a DAW gives medium-high control: generation supplies timbre and atmosphere while rhythm and placement are re-laid in the session; the deliverable is stems, and the generator's terms still apply. Writing by hand with sampled instruments gives the most control and the highest learning cost, with stems plus a score and explicit library licences. A royalty-free library plus rough cutting gives the least control, a usable licence file, and moderate risk in scope, term and a rival using the same track.

Background is in [film scoring](../ai-for-film-scoring/) and [sync and cue editing](../sync-and-cue-editing/); delivery loudness is covered in [mastering](../mastering-ai-generated/).

## Diagram: define the deliverable first

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"先定义交付物，再检查控制、文件、权利、成本和隐私，最后才试听音质。","alt_en":"Define the deliverable, then check control, files, rights, cost and privacy before comparing sound quality.","caption":"自绘示意图：任何硬门不满足，先换路线。","caption_en":"Original diagram: change route when any hard gate fails.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Walkthrough

1. Mark every hit point on the picture with timecode and tolerance, for example two frames for each of three trailer hits.
2. Define the deliverable: stereo master, stems with notes, or stems plus a score.
3. Apply hard gates one by one: delivery form, control precision, file editability, rights scope, cost, privacy; any failure means a different route.
4. Use generation for two or three sketches at pitch stage; for delivery, demote it to finding timbre and write the hits in a DAW.
5. Before export, check loudness, true peak, cue sheet, licence paperwork and picture length; ship nothing with a gap.
6. Stop before using prompts to recreate a theme still in copyright, because a matching melodic contour needs separate clearance.
7. Change one variable per round and keep version notes with timecode.

## Worked case: three hits in a ninety-second trailer

A ninety-second trailer needs hits at 12, 47 and 78 seconds with a two-frame tolerance. Text generation produced three drafts whose mood worked but whose hits only landed on section boundaries. The route changed to generation plus DAW rebuild: generation supplied timbre while the three hits were placed against markers in the session. Delivery was four stems, one cue sheet and one licence file, with loudness and true peak checked against the client specification.

| Hit | Timecode | Tolerance | Treatment | Result |
|---|---|---|---|---:|
| One | 00:00:12 | Two frames | DAW marker alignment | Pass |
| Two | 00:00:47 | Two frames | DAW marker alignment | Pass |
| Three | 00:01:18 | Two frames | Stem fade alignment | Pass |
| Export | Ninety seconds | Zero tolerance | Itemised check | Pass |

## Troubleshooting

- Regenerating to chase a single frame: stop and cut in the DAW, since generation gives no frame-level control.
- The cut is returned for missing files: verify loudness, true peak, cue sheet and licence paperwork are all present.
- One cue was given to two brands' films: check whether platform terms restrict redistribution before deciding to replace the material.
- A prompt sounds like a film theme: keep the prompt and version record, clear it separately, and do not release it commercially by default.
- A library track is found to have unclear scope after bidding: read purpose, territory and term before bidding, or change route.
- Underscore covers dialogue at long edits: deliver stems so the mix can duck them, instead of rewriting the generation prompt again.

### Related entries

See also: [[glossary:sync-license]], [[glossary:incidental-music]], [[glossary:lufs]].
:::
