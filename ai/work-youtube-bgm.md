---
id: "work-youtube-bgm"
site: "ai"
cat: "K"
title: "视频背景乐"
title_en: "Background Music for Video"
summary: "背景乐的任务是不抢戏，还要经得起十分钟重复"
summary_en: "Background music has to stay out of the way and survive ten minutes of repeats."
level: standard
tags: ["视频", "背景乐", "授权", "循环"]
tags_en: ["video", "background", "licensing", "loops"]
alias: ["视频背景乐", "YouTube 配乐", "BGM", "youtube bgm"]
order: 3
links: ["[[glossary:loudness-normalization]]", "[[glossary:sync-license]]", "[[glossary:stems]]"]
instances: []
sources:
  - https://support.google.com/youtube/answer/3376882?hl=en
  - https://support.google.com/youtube/answer/2797370?hl=en
updated: 2027-01-02
example_mode: "references"
example_basis: "视频背景乐要同时检查口播关系、音乐来源许可与 Content ID 处理，具体视频才是验收对象；单独播放配乐不能保证视频不被声明或适用于广告，证据只取平台规格、操作步骤与自绘图。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 需求长什么样

一条八到十五分钟的视频要全程铺底，不能盖住口播。观众戴耳机也听手机外放，音乐在小喇叭上仍要有轮廓。频道一旦开广告，音乐必须能商用，还要避开版权声明。视频按章节推进，音乐要跟着换段，但不能换得突然。片头片尾与正片用同一套素材，听感才连成一条。本页不用曲目试听作证据，因为单独播放配乐不能保证视频不被声明或适用于广告。

## 工具与权利边界

用 Suno 或 Udio 生成无人声版本，Udio 适合多出几个变体做段落；需要唱句时用 ACE Studio；剪辑与段落拼接在 Ableton Live、Logic Pro 或 REAPER 里做；Demucs 处理参考曲，iZotope RX 去噪声，Ozone 统一到平台响度。生成只提供材料，段落关系在时间线上决定。工具的功能、版本、价格与条款会变，编辑按 2026-11-28 核对官方说明，推断处标明，不作永久承诺。授权要覆盖频道广告收入；平台允许生成不等于取得同步许可，也不等于不侵权，清单不是法律保证。

## 上手操作

1. 按脚本划章节，标出每段情绪、长度与口播位置。
2. 每段生成一到三分钟的循环素材，提示里写明 instrumental。
3. 把段落贴到时间线，用两到四秒交叉淡化或留白过渡。
4. 口播段把音乐降 6 到 10 dB，中频留给说话。
5. 整体听一遍重复感，必要时换配器或删层，让段落切换电平差不超过 1.5 dB。
6. 母带到 -14 LUFS、真峰值不高于 -1 dBTP，导出并填写元数据。
7. 写交付记录：来源、授权范围、Content ID 状态与核验日。

## 图示：先定位任务，再比较工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

这张自绘图把视频背景乐放进需求、生成、分离编辑、混音交付四段流程，权利核验贯穿全程。它只说明任务位置，不代表任何工具的当前功能清单。

## 常见故障定位

- 提示写了 instrumental、仍出现人声切片：换种子重生成，或用 Demucs 处理后复听确认。
- 同一段循环用满十分钟、观众听腻：按章节换配器或删层，保留动机连续但避免重复。
- 段落硬切、鼓点断在半拍：改用两到四秒交叉淡化，让节奏自然过渡。
- 响度做到 -9 LUFS、被平台压回去：按 -14 LUFS 重做母带，不靠平台压限。
- 风格过于接近某首曲子、收到版权声明：改提示拉开距离，并保留生成记录以便申诉。
- 授权不含商业频道、广告开通后下架：补写广告收入范围并标核验日；平台许可不等于著作权。
- 文件按章节命名混乱、交付后无法对应：统一按章节编号命名并保留生成记录。

## 相关条目

进一步对照：[[glossary:loudness-normalization]]、[[glossary:sync-license]]、[[glossary:stems]]。
:::

::: en
## What the brief looks like

An eight-to-fifteen-minute video needs music underneath throughout without covering narration. Viewers listen on headphones and on phone speakers, so the music still needs a shape on a tiny driver. The channel may run ads, which means the music must be cleared for commercial use and must not trigger a claim. The video moves in chapters, so the music changes with them, but never abruptly. Opening, body and end use one pool of material, or the piece stops feeling continuous. This page does not use track audition as evidence, because playing music alone cannot guarantee the video avoids a claim or qualifies for ads.

## Tools and rights boundary

Generate instrumental versions with Suno or Udio, and use Udio when several variants are needed for sections; ACE Studio covers sung lines; edit and join sections in Ableton Live, Logic Pro or REAPER; Demucs handles references, iZotope RX removes noise, and Ozone sets platform loudness. Generation supplies material; the timeline decides how sections relate. Features, versions, prices and terms change: the editor checked official notes on 2026-11-28, inferences are marked, and no permanent claim is made. The licence must cover channel advertising revenue; a platform allowing generation is neither a sync licence nor a guarantee of non-infringement, and the checklist is not legal advice.

## Walkthrough

1. Map chapters from the script and note each section's mood, length and narration position.
2. Generate one to three minutes of loopable material per section, with instrumental stated in the prompt.
3. Place sections on the timeline and join them with a two-to-four-second crossfade or a gap.
4. Under narration, drop the music 6 to 10 dB and leave the midrange to the voice.
5. Listen through once for repetition and change orchestration or remove layers, keeping section level changes under 1.5 dB.
6. Master to -14 LUFS with true peak no higher than -1 dBTP, then export and fill in metadata.
7. Write a delivery record: source, licence scope, Content ID status and verification date.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

This original diagram places video background music across brief, generation, separation and editing, and mixing and delivery, with rights checks throughout. It shows task position only, not any tool's current feature list.

## Worked case: background music for a twelve-minute video

Take a twelve-minute video in six chapters, with one to two minutes of instrumental loop material per section joined by three-second crossfades; under narration the music drops 8 dB, and section level changes stay at 1.2 dB. The finished track reads -14.0 LUFS and -0.9 dBTP, with a two-second fade at the end.

| Check | Recorded value | Verdict |
|---|---|---|
| Track and video length | 12 min 00 s, matching | Pass |
| Loudness / true peak | -14.0 LUFS / -0.9 dBTP | Pass |
| Music below narration | 8 dB | Pass (6 to 10 dB) |
| Section level change | 1.2 dB | Pass (≤1.5 dB) |
| Voices and lyrics | None | Pass |
| Licence and Content ID | Covers ad revenue, no conflict | Pass (with date) |

Figures are a teaching example from an editor-tested workflow; the claim status of a specific video follows the platform's actual detection, and this page gives no legal guarantee.

## Troubleshooting

- The prompt says instrumental and vocal chops still appear: regenerate with a new seed, or process with Demucs and recheck.
- One loop runs for ten minutes and wears out: change orchestration or remove layers per chapter while keeping the motif continuous.
- Sections are hard-cut and the drums stop mid-beat: use a two-to-four-second crossfade so the rhythm transitions naturally.
- The mix is pushed to -9 LUFS and the platform turns it down: remaster to -14 LUFS rather than relying on platform compression.
- The style sits too close to a known record and draws a claim: rewrite the prompt to increase distance and keep generation records for an appeal.
- The licence excludes commercial channels, so ads force a takedown: add ad-revenue scope with a verification date; platform terms are not copyright.
- Files are named chaotically and cannot be matched after delivery: number files by chapter and keep generation records.

### Related entries

See also: [[glossary:loudness-normalization]], [[glossary:sync-license]], [[glossary:stems]].
:::
