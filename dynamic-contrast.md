---
id: dynamic-contrast
site: prod
cat: A2
title: 动态对比
title_en: Dynamic Contrast
summary: 对比来自前后参照，先用配器做出落差，再动推子。
summary_en: Contrast needs a reference. Build the drop with orchestration first, then move faders.
level: standard
tags: [编曲, 动态, 力度]
tags_en: [arranging, dynamics, contrast]
alias: [动态对比, 力度对比, dynamic contrast, terraced dynamics]
links:
  - "[[glossary:dynamics]]"
  - "[[glossary:crescendo]]"
  - "[[instrument:timpani]]"
  - "[[period:classical]]"
instances:
  - mutopia-000497 | 贝多芬第五交响曲首乐章，主题在弱与强之间反复换挡
  - mutopia-000514 | 贝多芬第七交响曲首乐章，长段渐强靠重复与配器累积
  - atepp-004908 | 贝多芬 Op.110 第二乐章，突强、停顿与尾声的力度落差清楚
sources:
  - The New Grove Dictionary of Music and Musicians, 2nd ed., entry Dynamics（Oxford University Press），用于核对力度层级与配器关系
  - Walter Piston, Orchestration（W. W. Norton, 1955），用于核对强弱对比在乐队中的实现方式
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
动态对比靠参照。全曲都强，强就不再是强。先有弱，才有大。编曲可以用配器做出落差，撤一层比推推子更自然，也更容易在回放设备上成立。

## 问题
从头到尾一个力度，高潮会消失。只靠自动化推音量，弱段往往糊，强段又挤。

## 织体或频段
弱奏时减层数与高频，强奏时加宽低音，加入铜管或鼓。低频的增减比整体响度更能制造大小。旋律音区要保住，否则强奏只剩厚度，没有方向。

## 做法
先画一条力度曲线，标出三个必须听见的落差。用配器实现，先决定撤哪层、加哪层，再动推子。突强前留一拍空，长渐强至少预留八小节，否则听起来像突然变响。

## 听什么
听贝多芬第五交响曲首乐章主题的弱强交替。听第七交响曲首乐章的长渐强怎样靠重复累积。再听 Op.110 第二乐章的突强与停顿。

## 常见误解
动态不等于音量自动化，换织体往往更有效。强弱记号也不是绝对值，取决于前后文与演奏空间。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C2","C2","C5","C5","G2","G2","E5","E5"],"label":"低音与高音交替","label_en":"Low and high in alternation","hint":"听音区与厚度的变化怎样制造大小，不要只比较响度","hint_en":"Hear how register and weight create size, not just loudness"}
```

```image
{"src":"assets/images/prod-dynamic-contrast.svg","alt":"动态对比的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Dynamic Contrast: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

第一步，把全曲按段落切成若干块，在每块上写一个力度记号，标出三个必须听见的落差。第二步，为每个落差指定配器动作：弱奏减层数与高频，强奏加宽低音、加入铜管或鼓。第三步，保住旋律音区，别让强奏只剩厚度没有方向。第四步，安排准备：突强前留一拍空，长渐强至少预留八小节，这些都是起点示例，按曲速调整。第五步，先只做配器改动回放一遍，确认落差成立，再动音量推子补一点。

## 常见故障定位

第一种失败是全程一个力度，高潮消失，排查时把整曲波形拉平看，找不出三个落差就要重画曲线。第二种是弱段发糊、强段发挤，多半是只靠推子，回到配器：弱奏减层，强奏加宽低音而不是一起推高。第三种是突强听起来像突然变响，原因是前面没有留空，补一拍静默。第四种是长渐强太短，听起来像跳变，按曲速预留至少八小节。

| 症状 | 先查什么 | 处理动作 |
|---|---|---|
| 高潮听不出来 | 全曲有几个可辨落差 | 重画曲线，标出三个落差 |
| 弱段糊、强段挤 | 是否只动了音量推子 | 弱奏减层，强奏加宽低音 |
| 突强像突然变响 | 突强前有没有留空 | 补一拍静默 |
| 长渐强像跳变 | 渐强预留长度 | 按曲速预留至少八小节 |
| 强奏只剩厚度 | 旋律音区是否保住 | 把旋律移回原有音区 |

## 相关条目

进一步对照：[[glossary:dynamics]]、[[glossary:crescendo]]、[[instrument:timpani]]、[[period:classical]]。
:::

::: en
Dynamic contrast depends on a reference. If everything is loud, loud stops being loud. The quiet has to exist first. Arrangement can build the drop with orchestration, and removing a layer usually sounds more natural than pushing a fader.

```image
{"src":"assets/images/prod-dynamic-contrast-en.svg","alt":"动态对比的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Dynamic Contrast: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem
One level from start to finish erases the climax. Rely on volume automation alone and quiet passages turn muddy while loud ones crowd.

## Texture or frequency band
In soft passages, reduce layers and high frequencies. In loud ones, widen the bass and add brass or drums. Adding and removing low end creates more size than overall level. Keep the melody's register intact, or the loud passage becomes weight without direction.

## Approach
Draw a dynamic curve and mark three drops that must be heard. Realise them through orchestration first, deciding which layer leaves and which enters, then move faders. Leave one beat of silence before a sudden accent, and allow at least eight bars for a long crescendo, or it will sound like a sudden jump.

## What to listen for
Hear the alternation of soft and strong in the first movement of Beethoven's Fifth. Hear how repetition accumulates in the long crescendo of the Seventh. Then hear the sudden accents and pauses in the second movement of Op. 110.

## Common misunderstandings
Dynamics are not volume automation, and changing texture is often more effective. A dynamic mark is not an absolute value either, since it depends on context and the performance space.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C2", "C2", "C5", "C5", "G2", "G2", "E5", "E5"], "label": "Low and high in alternation", "label_en": "Low and high in alternation", "hint": "听音区与厚度的变化怎样制造大小，不要只比较响度", "hint_en": "Hear how register and weight create size, not just loudness"}
```

## Actionable steps

First, divide the song into sections and write a dynamic mark on each, naming three drops that must be heard. Second, assign an orchestration action to each drop: reduce layers and high frequencies in soft passages, widen the bass and add brass or drums in loud ones. Third, keep the melody's register intact so a loud passage has direction, not just weight. Fourth, allow preparation: one beat of silence before a sudden accent and at least eight bars for a long crescendo, all starting examples to adjust for tempo. Fifth, play back with only the orchestration changes first, confirm the drops are audible, then add a little level with faders.

## Failure cases and how to troubleshoot

The first failure is one level throughout, so the climax vanishes; flatten the whole waveform and if you cannot find three drops, redraw the curve. The second is a muddy soft passage and a crowded loud one, usually from faders alone; return to orchestration and widen the bass instead of raising everything. The third is an accent that sounds like a sudden jump in level, because nothing prepared it; add a beat of silence. The fourth is a crescendo too short to build; allow at least eight bars at the given tempo.

| Symptom | Check first | Action |
|---|---|---|
| No audible climax | How many distinct drops the song has | Redraw the curve with three drops |
| Soft passage muddy, loud one crowded | Whether only faders moved | Remove layers, widen the bass |
| Accent sounds like a jump | Whether a beat of silence was left | Add one beat of silence |
| Crescendo sounds like a step change | How long the build was allowed | Allow at least eight bars at tempo |
| Loud passage is weight without direction | Whether the melody's register is intact | Return the melody to its original register |

## Related entries

See also: [[glossary:dynamics]], [[glossary:crescendo]], [[instrument:timpani]], [[period:classical]].
:::
