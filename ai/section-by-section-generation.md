---
id: "section-by-section-generation"
site: "ai"
cat: "B"
title: "分段生成"
title_en: "Section-by-Section Generation"
summary: "长曲难以一次生成，分段写提示、再缝合，结构才守得住。"
summary_en: "Long pieces rarely survive one generation; prompt section by section and stitch, or the form collapses."
level: standard
tags: ["分段", "结构", "拼接", "工作流"]
tags_en: ["sections", "form", "stitching", "workflow"]
alias: ["分段生成", "分段提示", "section generation"]
order: 8
links: ["[[glossary:tempo]]", "[[glossary:key]]", "[[glossary:ternary-form]]"]
instances: []
sources:
  - https://help.suno.com/en/articles/6141505
  - https://help.suno.com/en/articles/2409601
updated: 2027-01-02
example_mode: "references"
example_basis: "分段生成应检查同一项目的扩展位置、歌词修改和接缝处理；无关曲目播放无法证明平台保留了前段内容或延长后结构仍然连贯。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
一次要四分钟，模型通常给得出开头，守不住中段，结尾草草收。本页不提供曲目试听，判断依据是段落表、接缝参数与可复算的拼接步骤；合成音只作示意，不作为结构是否连贯的证据。

## 症状与位置

长结构需要计划，一次生成没有计划。四分钟按八到十二段切，每段十六到三十二小节，单独写提示、单独生成，再到边界上拼。问题几乎都出现在边界：速度差、调性差、混响尾音不一致。判断要落到具体某个接缝的某个参数，而不是笼统说「后面散了」。

## 为什么会这样

接缝暴露的是三个参数：速度、调性、混响。两段差 2 BPM，三十秒后就能听出来；调性差一个全音，接上去像换了一首歌；前段尾音 2.5 秒、后段 0.8 秒，交界处会突然变干。模型在单段内擅长保持局部一致，但没有跨段的全局计划，长段落还会出现歌词重复、配器递减和能量曲线塌陷。最稳的接法是边界落在主和弦上，前段收束、后段同调同速进入；硬切只用于明确对比，比如室内乐切到电子鼓。

## 上手操作

1. 先画段落表：每段的小节数、调性、配器、情绪与进入点。
2. 四分钟切成八到十二段，每段十六到三十二小节，逐段生成。
3. 写提示时带上相邻段的信息，例如「90 BPM，D 小调，弦乐铺底，结尾停在 A 和弦」。
4. 每段生成三到五条候选，按结构、歌词、音质、可编辑性四项打分后再选。
5. 拼接留两小节重叠，交叉淡化 200 到 500 毫秒；氛围段落可以放到一秒。
6. 接缝落在主和弦上，前段收束、后段同调同速进入；核对速度与调性无偏差。
7. 统一两段的混响尾音，或在交界处做短淡化，避免突然变干。
8. 拼接后整段复听一遍，记录每个接缝的判定，并把段落表与参数写进工程记录。

## 图示：结构控制写清进入与过渡

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

分段生成对应图中的段落与接缝：写清每段如何进入与过渡，比只写段落名字更能守住长结构。

## 常见故障定位

- 三十秒后听着不对：两段速度差 2 BPM，回到段落表核对并统一速度。
- 接上去像换歌：调性差一个全音，改到同调，或用共同和弦过渡。
- 交界处突然变干：前段尾音 2.5 秒、后段 0.8 秒，统一尾音或做短淡化。
- 中段配器越来越薄：模型没有全局计划，按段落表逐段重生成。
- 歌词重复或错乱：提示里带上相邻段歌词信息，生成后逐句核对。
- 拼完整体塌陷：只在接缝处修，没做整段复听，按段落表逐段回查能量曲线。

## 相关条目

进一步对照：[[glossary:tempo]]、[[glossary:key]]、[[glossary:ternary-form]]。
:::

::: en
Ask for four minutes in one pass and the model gives you an opening, loses the middle and rushes the end. This page offers no track audition; the evidence is a section table, seam parameters and a reproducible stitching workflow. Synthesis is illustrative only, never proof that a structure holds together.

## Symptom and location

Long form needs a plan; one generation has none. Cut four minutes into eight to twelve sections of sixteen to thirty-two bars, prompt each one, then stitch at the boundaries. The faults nearly always sit at a boundary: tempo drift, key change or mismatched reverb tail. Judge a specific parameter at a specific seam rather than saying the ending fell apart.

## Why it happens

Three parameters give a seam away: tempo, key and reverb. Two BPM of drift is audible after thirty seconds; a whole tone of key change sounds like another song; a 2.5-second tail meeting a 0.8-second tail goes abruptly dry. A model keeps local consistency within one section but has no global plan across sections, and long spans invite repeated lyrics, thinning instrumentation and a collapsing energy curve. The safest join lands on the tonic chord, with the first section closing and the next entering in the same key and tempo. Save hard cuts for deliberate contrast, such as chamber music into electronic drums.

## Walkthrough

1. Draw a section table first: bars, key, instrumentation, mood and entrance point for each section.
2. Cut four minutes into eight to twelve sections of sixteen to thirty-two bars and generate them one at a time.
3. Include neighbouring-section information in each prompt, for example 90 BPM, D minor, strings underneath, ending on an A chord.
4. Generate three to five candidates per section and score them on structure, lyrics, audio and editability before choosing.
5. Overlap two bars at the join and crossfade 200 to 500 ms; atmospheric sections can take a full second.
6. Land the seam on the tonic chord with the next section entering in the same key and tempo; verify neither drifted.
7. Match the two reverb tails, or add a short fade at the join so it does not go abruptly dry.
8. Listen through the whole stitched piece, record a verdict for every seam, and keep the table and parameters in the project log.

## Diagram: structure control defines entrances and transitions

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Section generation maps to the sections and seams in that diagram: stating how each section enters and transitions protects long form better than naming sections alone.

## Worked case: a four-minute section table

Below is an example section table for a four-minute piece. Values are teaching examples; your own table is the authority. Write an entrance and energy target for each section, then generate and stitch one by one.

| Section | Bars | Key and tempo | Entrance and energy | Seam treatment |
|---|---|---|---|---|
| Intro | 16 | D minor, 90 BPM | Single timbre fades in, low energy | Hold an A chord, overlap two bars |
| Verse | 32 | D minor, 90 BPM | Drums enter, low-mid energy | Crossfade 300 ms |
| Pre-chorus | 16 | D minor, 90 BPM | Energy lifts, tail shortens | Unify tail to 1.2 s |
| Chorus | 32 | D minor, 90 BPM | Full arrangement, high energy | Hard cut back to verse needs clear contrast |
| Bridge | 16 | F major, 90 BPM | Key change, brighter mood | Land on a shared chord |
| Outro | 16 | D minor, 90 BPM | Falls back and closes | Natural decay, no extra reverb |

Record tool capability in three categories: official statements come from platform documentation, editorial tests come from comparisons reproduced on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Troubleshooting

- It sounds wrong thirty seconds in: two sections differ by 2 BPM; return to the table and unify tempo.
- The join sounds like another song: a whole tone of key change; move to the same key or pivot on a shared chord.
- The join goes abruptly dry: one tail is 2.5 s and the next 0.8 s; match tails or add a short fade.
- Instrumentation thins in the middle: the model has no global plan; regenerate sections against the table.
- Lyrics repeat or break: include neighbouring lyrics in the prompt and check line by line after generation.
- The whole piece collapses: seams were fixed without a full listen; review the energy curve section by section.

### Related entries

See also: [[glossary:tempo]], [[glossary:key]], [[glossary:ternary-form]].
:::
