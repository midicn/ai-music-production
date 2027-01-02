---
id: bass-line-design
site: prod
cat: A2
title: 低音线设计
title_en: Bass Line Design
summary: 低音线决定和声走向与节奏重心，不只是根音列表。
summary_en: A bass line shapes harmony and rhythmic weight, not just a list of roots.
level: standard
tags: [编曲, 低音, 和声]
tags_en: [arranging, bass, harmony]
alias: [低音线设计, 贝斯线, bass line, bassline]
links:
  - "[[glossary:pedal-point]]"
  - "[[glossary:continuo]]"
  - "[[instrument:cello]]"
  - "[[instrument:double-bass]]"
instances:
  - musicnet-000067 | 弦乐四重奏，大提琴以级进与持续音连接和弦，低音线可单独跟唱
  - mutopia-000178 | 巴赫管风琴托卡塔，脚踏板有独立的快速走句，低音不只是根音
  - musicnet-000090 | 贝多芬第十二弦乐四重奏，大提琴以持续音与级进托住和声，低音可单独跟唱
sources:
  - The New Grove Dictionary of Music and Musicians, 2nd ed., entry Bass（Oxford University Press），用于核对低音声部的功能
  - Walter Piston, Harmony, 5th ed.（W. W. Norton, 1987），用于核对低音进行与外声部关系
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
低音线不是和弦根音的列表。它决定和声的走向、节奏的重心，以及段落之间是否接得住。很多编曲听起来散，问题就出在低音只跟着拍子点根音。

## 问题
低音只踩根音时，和声变化要靠别的声部说明，段落交接也会显得突然。低音需要提前一步指出要去哪里。

## 织体或频段
低音在四十到一百二十赫兹一带最有力，过高会占满中低频。它的节奏可以比鼓简单，却要比鼓更早预示变化。在转和弦前用经过音，在段落末尾用上行或下行接近下一个根音。

## 做法与判断
先写每小节第一拍与第三拍的落点，再决定中间填什么。持续音适合稳定段落，级进适合推进，跳进适合强调。低音与底鼓不必完全重合，让底鼓落在低音没有发声的拍上，两者都会更清楚。

## 听什么
听弦乐四重奏的大提琴，注意它在旋律换气时如何用短句补位。再听管风琴的脚踏板，低音换音往往比手上和弦早半拍。

## 常见误解
低音越满越稳是错的。低音长时间不停，反而会让和声变化听不出来。

```audiolab
{"type":"instrument","gm":"Cello","synth":"bowed","phrase":["C3","G2","A2","E2","F2","C3","G2","C2"],"label":"级进下行的低音线","label_en":"A stepwise descending bass","hint":"听每个音怎样靠近下一个根音，而不是每拍重复同一个音","hint_en":"Hear each note approach the next root"}
```

```image
{"src":"assets/images/prod-bass-line-design.svg","alt":"低音线设计的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bass Line Design: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

第一步，拿一张空白小节纸，只写每小节第一拍与第三拍的落点，先不填中间。第二步，标出段落边界，在转和弦前一拍写经过音，在段落末尾用上行或下行接近下一个根音。第三步，给每个段落选一种运动方式：稳定段用持续音，推进段用级进，强调处用跳进。第四步，把低音与底鼓的落点错开，让底鼓落在低音没有发声的拍上。第五步，单独独奏低音轨从头跟唱一遍，再全曲播放，确认和声走向仍然听得懂。频段与小节数是起点示例，具体曲目按实际音区调整。

## 常见故障定位

低音最常见的失败不是写少，而是写满。第一种是每拍点根音导致和声变化听不出来，排查时独奏低音轨，看是否长时间没有经过音。第二种是低音过高占满中低频，和弦层发浑，把落点移回四十到一百二十赫兹再听。第三种是低音与底鼓完全重合，两者互相抵消，改成错开落点。第四种是段落交接突然，低音没有提前一步，补上接近下一个根音的级进。

| 症状 | 先查什么 | 处理动作 |
|---|---|---|
| 和声变化听不出 | 低音是否每拍重复根音 | 在转和弦前加经过音 |
| 中低频发浑 | 低音是否长期高于 120 Hz | 把落点移回 40 到 120 Hz |
| 底鼓与低音互相抵消 | 落点是否每拍重合 | 让底鼓落在低音的空隙拍 |
| 段落交接突然 | 段末有没有接近下一根音 | 补上行或下行级进 |
| 低音线无法跟唱 | 是否只有孤立跳进 | 用级进连接落点 |

## 相关条目

进一步对照：[[glossary:pedal-point]]、[[glossary:continuo]]、[[instrument:cello]]、[[instrument:double-bass]]。
:::

::: en
A bass line is not a list of chord roots. It shapes harmonic direction and rhythmic weight, while many arrangements feel loose because the bass merely marks a root on every beat.

```image
{"src":"assets/images/prod-bass-line-design-en.svg","alt":"低音线设计的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bass Line Design: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem
When the bass only stamps roots, other parts must explain the harmony, and section changes arrive abruptly. The bass needs to point one step ahead.

## Texture or frequency band
The bass is strongest between roughly forty and one hundred twenty hertz. Its rhythm can be simpler than the drums, yet it should announce change earlier. Use passing notes before a chord change and approach the next root by step at a phrase end.

## Approach and judgement
Write the landing points on beats one and three first, then decide what fills the middle. A pedal suits stable sections, stepwise motion drives, and leaps emphasise. Bass and kick need not coincide, so let the kick fall where the bass is silent and both become clearer.

## What to listen for
In a string quartet, notice how the cello fills the melody's breathing space with a short phrase. In organ music, the pedal often changes a half beat before the manuals.

## Common misunderstandings
A busier bass is not a steadier one. A bass that never stops can make harmonic change impossible to hear.

```audiolab
{"type": "instrument", "gm": "Cello", "synth": "bowed", "phrase": ["C3", "G2", "A2", "E2", "F2", "C3", "G2", "C2"], "label": "A stepwise descending bass", "label_en": "A stepwise descending bass", "hint": "听每个音怎样靠近下一个根音，而不是每拍重复同一个音", "hint_en": "Hear each note approach the next root"}
```

## Actionable steps

First, take a blank bar sheet and write only the landing points on beats one and three, leaving the middle empty. Second, mark section boundaries, put a passing note one beat before each chord change, and approach the next root by step at the end of a phrase. Third, choose a type of motion per section: a pedal for stable passages, stepwise motion to drive, and a leap to emphasise. Fourth, offset the bass from the kick so the kick falls where the bass is silent. Fifth, solo the bass track and sing it from start to finish, then play the whole song and confirm the harmonic direction still reads. Frequencies and bar counts here are starting examples; adjust to the real register of the piece.

## Failure cases and how to troubleshoot

The common failure is not writing too little but writing too much. First, a root on every beat hides harmonic change; solo the bass and check whether passing notes ever appear. Second, a bass that sits too high muddies the chord layer; move the landing points back into forty to one hundred twenty hertz. Third, bass and kick on the same beats cancel each other; offset the kick onto the bass's silent beats. Fourth, an abrupt section change means the bass did not point ahead; add a step that approaches the next root.

| Symptom | Check first | Action |
|---|---|---|
| Harmonic change is inaudible | Whether the bass repeats roots every beat | Add a passing note before the chord change |
| Low mids turn muddy | Whether the bass sits above 120 Hz | Move landing points into 40 to 120 Hz |
| Kick and bass cancel | Whether they land on the same beats | Move the kick onto the bass's silent beats |
| Section change feels abrupt | Whether the phrase end approaches the next root | Add an ascending or descending step |
| The line cannot be sung | Whether it is only isolated leaps | Connect landing points with steps |

## Related entries

See also: [[glossary:pedal-point]], [[glossary:continuo]], [[instrument:cello]], [[instrument:double-bass]].
:::
