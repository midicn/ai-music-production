---
id: "documentary-scoring"
site: "ai"
cat: "F"
title: "纪录片配乐"
title_en: "Scoring Documentary"
summary: "纪录片音乐要能铺十分钟，也要在采访开口时立刻消失"
summary_en: "Documentary music must sustain ten minutes and vanish the moment an interview begins."
level: standard
tags: ["纪录片", "铺底", "采访", "历史质感"]
tags_en: ["documentary", "underscore", "interview", "period texture"]
alias: ["纪录片音乐", "纪实配乐", "documentary score"]
order: 166
links: ["[[glossary:cue]]", "[[glossary:dynamics]]", "[[glossary:incidental-music]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/working-with-video/
  - https://www.ableton.com/en/manual/mixing/
updated: 2027-01-02
example_mode: "references"
example_basis: "本页讨论对白与画面下的音乐编辑，需要在真实画面、对白和混音轨中确认进出点；普通 MIDI 没有采访录音和视频，不能证明纪录片对白被正确让位。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题：音乐托着信息，不抢戏

判断一段配乐合不合格，把画面关掉只听声音：如果音乐抢走了注意力，它就太满了。好的纪录片配乐常常让人记不住旋律，只记得某个时刻的感觉。生成工具擅长给八小节，不擅长给十分钟，因此长段要自己拼，并逐段确认它有没有盖过信息。

## 长段靠什么维持

纪录片的一个段落可能长达十分钟，音乐要在里面持续存在又不重复到烦。做法是用一个很小的材料：几个音、一个音色、一个低频脉动，靠配器和音区变化维持，而不是靠旋律不断展开。每两到三分钟换一次织体，让耳朵有新的东西抓，但不要换主题。历史段落的年代感来自录音质感、乐器编制和演奏习惯：更窄的频响、更少的低频、轻微噪声底、不平均律动；模仿时要克制，噪声太多会像收音机故障。

## 上手操作

1. 通看全片，标出采访、旁白、现场声与情绪高潮的时间范围。
2. 为每段写一句音乐职责，参照下面的段落表，不写「感人」「宏大」这类结论。
3. 设计一个小材料，列出可调维度：音区、音色、密度、低频脉动。
4. 按段落生成素材，长段用多段拼接，接缝处检查尾音与情绪是否连续。
5. 采访开口前一至两秒把音乐收到很低或直接停，句尾后再回来。
6. 回来时不做原音量的突然跳变，设置复位时间并试听。
7. 有多个受访者时保持一条音乐线，不每换一个人就换一首。
8. 清理长渐弱与循环尾巴，最后在真实对白轨上复听，见[交付到引擎](../delivering-to-engine/)。

## 图示：时间线切点与响度

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 音乐从头铺到尾：按段落表设留白，让高潮有地方可去。
- 采访开口音乐还在：提前一至两秒收，句尾后再复位，别突然回到原音量。
- 每换一个受访者就换一首：保持一条音乐线，只改织体。
- 情绪替观众下结论：画面还在陈述时不要先把音乐哭出来。
- 长渐弱盖到采访开头：清理生成素材的尾巴，再复听接缝。
- 复古质感太满：减少噪声与失真量，避免整部片子泡在同一种复古里。
- 十分钟逐段生成不一致：固定一个小材料，每两到三分钟只换织体不换主题。

## 相关条目

进一步对照：[[glossary:cue]]、[[glossary:dynamics]]、[[glossary:incidental-music]]。
:::

::: en
Documentary carries information first: interviews, voice-over, location sound. Music exists to make that information easier to take in, not to speak in its place. This page turns long underscore, ducking and period texture into checkable steps and a section table. Tool manuals are official statements, the editing order here is an editorial test, and how much music a passage needs is editorial inference; verification date 2026-11-28, with no permanent promise.

## The problem: music supports, it does not lead

A simple test is to close the picture and listen: if the music takes attention, it is too full. A good documentary score is often hard to hum afterwards; what stays is the feeling of a particular moment. Generation tools are good at eight bars and poor at ten minutes, so long spans have to be assembled and each section checked for whether it covers the information.

## Sustaining a long stretch

A single sequence can run ten minutes, and the music has to remain present without becoming repetitive. Use a small cell, a few notes, one timbre, a low pulse, and hold it through changes of orchestration and register rather than continuous melodic development. Change texture every two or three minutes so the ear has something new, but do not change the theme. Period feel comes from recording character, instrumentation and playing habits: narrower bandwidth, less low end, a little noise floor, uneven timing. Imitation takes restraint, because too much noise sounds like a broken radio.

## Walkthrough

1. Watch the whole film and mark the ranges of interviews, narration, location sound and emotional peaks.
2. Write one musical job per section using the table below, avoiding conclusions such as moving or epic.
3. Design a small cell and list its adjustable dimensions: register, timbre, density and low pulse.
4. Generate per section, assemble long spans and check tails and mood continuity at each seam.
5. Pull the music down or stop it one to two seconds before an interview begins, and bring it back after the last word.
6. Avoid returning in one jump at the previous level; set a restore time and audition it.
7. With several subjects, keep one musical thread instead of changing tracks with each face.
8. Clean long fades and loop tails, then review against the real dialogue track; see [Delivering to the Engine](../delivering-to-engine/).

## Diagram: edit points and loudness

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a section table for ten minutes

The following is a fictional teaching project; density levels are relative and describe no real scoring plan.

| Section | Duration | Musical job | Density | Entry and exit |
|---|---:|---|---|---|
| Opening | 0:00–1:30 | Establish time and place | Medium, one distinctive timbre | Fade in from location sound |
| Interview 1 | 1:30–4:00 | Yield | Low or none | Duck 1 s before first word, restore after last |
| Narration montage | 4:00–6:00 | Maintain momentum | Medium, steady pulse | Cut on the picture edit |
| Archive material | 6:00–8:00 | Suggest period | Low, mostly acoustic | Sit clear of the archival audio |
| Emotional peak | 8:00–8:40 | Support the argument | High but brief | Once in the whole film |
| Ending | 8:40–10:00 | Leave space | Low, or ambience only | Do not summarise |

Only forty seconds of ten minutes are high density; the rest is held by timbre and texture change. A second emotional peak leaves the audience unsure which one matters, so density values must be adjusted against the real mix.

## Troubleshooting

- Wall-to-wall music: use the section table to create space so the climax has somewhere to go.
- Music still playing as an interview starts: duck one to two seconds early and restore after the last word.
- Changing tracks with each new subject: keep one thread and change only texture.
- Music concluding the argument before the picture does: do not weep while the film is still stating facts.
- A long fade covering the first words: clean generated tails and recheck the seam.
- Too much retro wash: reduce noise and distortion so the film does not sit in one mannerism.
- Inconsistent ten-minute assembly: hold one small cell and change texture every two or three minutes, not the theme.

### Related entries

See also: [[glossary:cue]], [[glossary:dynamics]], [[glossary:incidental-music]].
:::
