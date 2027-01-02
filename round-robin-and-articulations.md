---
id: round-robin-and-articulations
site: prod
cat: B4
title: 轮替采样与奏法切换
title_en: Round Robin and Articulation Switching
summary: 同一个音连打会露出机器味，轮替与奏法切换让它像真乐器。
summary_en: Repeating one sample exposes the machine; round robin and articulation switching make it sound played.
level: standard
tags: [轮替采样, 奏法, 采样器, 拟真]
tags_en: [round robin, articulation, sampler, realism]
alias: [轮替采样, 奏法切换, round robin, articulation switching]
links:
  - "[[glossary:sampler]]"
  - "[[glossary:velocity]]"
  - "[[instrument:violin]]"
instances:
  - thesession-006629 | 爱尔兰曲调的连奏与断奏，同一把琴的奏法切换决定乐句语气（C1）
  - musicnet-000067 | 贝多芬四重奏的弓法变化，分弓与连弓是同一音高的不同发声（C1）
  - atepp-000126 | 德彪西六度练习曲，重复音若每次都用同一个样本会立刻露馅（C1）
sources:
  - 轮替采样与奏法切换的实现方式——依据来自采样器公开文档。
  - 乐器奏法对起音与衰减的影响，对照配器惯例整理。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 起点：一个问题

用采样做弦乐或管乐，最容易露馅的是重复音：同一个音连打三次，如果每次都放同一个样本，三次的起音、噪声与尾音完全一样，耳朵立刻听出是机器。轮替采样与奏法切换就是解决这个问题。

## 原理

轮替采样为同一个音准备多个录音，每次触发换一个，避免机械重复。奏法切换为连奏、断奏、滑音、弱音器等准备不同的样本组，用键位或控制器切换。力度层解决强弱，轮替解决重复，奏法解决语气。三者结合才能接近真实演奏。切换点若处理不好，会出现音量跳变或音色断层。

## 参数与做法

先设好力度层与轮替组的数量，再分配切换键。连奏段落用连音样本，断奏用短音样本。滑音用专门的过渡样本，别用弯音轮硬拉。切换时用渐变更自然，避免硬切。检查轮替组的音量是否一致，不一致会听起来忽大忽小。演奏时把奏法切换当成演奏的一部分，而不是后期修补。

## 耳朵要抓的点

在爱尔兰曲调里听连奏与断奏的语气差别，在四重奏的弓法变化里听同一音高的不同发声，在德彪西的重复音里听轮替是否消除了机械感。好的采样演奏让人忘记这是采样。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["A4","A4","A4","A4","G4","F4","E4","D4"],"label":"重复音的轮替","label_en":"Repeated notes with round robin","hint":"四个同音若每次都一样就露馅，轮替让每次起音略有不同","hint_en":"Four identical notes expose a single sample; round robin varies each attack slightly"}
```

## 为什么这些判据成立

用采样做弦乐或管乐，最容易露馅的是重复音：同一个音连打三次，如果每次都放同一个样本，起音、噪声与尾音完全一样，耳朵立刻听出是机器，所以轮替采样要为同一个音准备多个录音、每次触发换一个。奏法切换为连奏、断奏、滑音、弱音器准备不同的样本组，用键位或控制器切换，是因为真实演奏的语气来自不同的发声方式，而不是同一个样本的音高变化。力度层解决强弱、轮替解决重复、奏法解决语气，三者结合才接近真实演奏，缺任何一层都会在对应的地方露馅。切换点若处理不好，会出现音量跳变或音色断层，所以用渐变更自然、避免硬切；检查轮替组的音量是否一致，是因为不一致会听起来忽大忽小。滑音用专门的过渡样本，别用弯音轮硬拉，是因为弯音改变的是音高而不是发声方式。演奏时把奏法切换当成演奏的一部分而不是后期修补，是因为切换的时机本身就是语气。这些判据之所以成立，是因为它们把拟真拆成了三个可分别检查的机制。

```image
{"src":"assets/images/prod-round-robin-and-articulations.svg","alt":"轮替采样与奏法切换的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Round Robin and Articulation Switching: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先设力度层与轮替组的数量，起点是覆盖你要演奏的强弱范围与重复次数，不追求越多越好。
2. 再分配切换键，起点是连奏用连音样本、断奏用短音样本，确认键位在演奏中够得着。
3. 滑音用专门的过渡样本，起点是别用弯音轮硬拉，听过渡是否自然。
4. 切换时用渐变更自然，起点是避免硬切，听有没有音量跳变或音色断层。
5. 检查轮替组的音量是否一致，起点是让重复音听起来不忽大忽小。
6. 回到本页 audiolab，听四个同音若每次都一样就露馅，轮替让每次起音略有不同；若你能听出机械感消失，这套判据已经可用。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 重复音机械 | 每次触发同一个样本 | 增加轮替组，让每次起音略有不同 |
| 忽大忽小 | 轮替组音量不一致 | 先统一各组电平，再加第三组 |
| 切换处跳变 | 硬切没有渐变 | 用渐变过渡，避免音量跳变 |
| 语气不对 | 连奏用了短音样本 | 按奏法分配样本组，不是只改音高 |
| 滑音不自然 | 用弯音轮硬拉 | 用专门的过渡样本 |
| 演奏像拼接 | 把切换当后期修补 | 把奏法切换当成演奏的一部分 |

## 相关条目

进一步对照：[[glossary:sampler]]、[[glossary:velocity]]、[[instrument:violin]]。
:::

::: en
```image
{"src":"assets/images/prod-round-robin-and-articulations-en.svg","alt":"轮替采样与奏法切换的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Round Robin and Articulation Switching: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Starting point: a problem

Sampled strings and winds give themselves away on repeated notes: play the same pitch three times and, if the same sample fires each time, the attack, noise and tail are identical, and the ear hears a machine. Round robin and articulation switching exist to fix that.

## Principle

Round robin keeps several recordings of one note and rotates through them so repeats never duplicate. Articulation switching supplies separate sample sets for legato, staccato, portamento and mutes, selected by keyswitch or controller. Velocity layers handle loud and soft, round robin handles repetition, articulation handles phrasing. Only all three together approach a real performance. Poorly handled switches produce level jumps or breaks in timbre.

## Settings and practice

Set velocity layers and round-robin groups first, then assign keyswitches. Use legato samples in connected passages and short samples for staccato. Reserve dedicated transition samples for slides instead of bending the pitch wheel. Crossfade switches where possible rather than cutting. Check that round-robin groups match in level, or the part will seem to swell and shrink. Treat articulation switching as part of playing, not as post-production repair.

## What the ear catches

In the Irish tune, the difference in tone between legato and staccato; in the quartet's bowing changes, one pitch produced two ways; in the Debussy repeats, whether rotation removes the mechanical edge. Good sampled playing makes you forget it is sampled.

```audiolab
{"type": "instrument", "gm": "Violin", "synth": "bowed", "phrase": ["A4", "A4", "A4", "A4", "G4", "F4", "E4", "D4"], "label": "Repeated notes with round robin", "label_en": "Repeated notes with round robin", "hint": "Four identical notes expose a single sample; round robin varies each attack slightly", "hint_en": "Four identical notes expose a single sample; round robin varies each attack slightly"}
```

## Walkthrough

1. Set velocity layers and round-robin group counts first, starting with enough to cover the dynamic range and repetition count you will play, without chasing ever larger numbers.
2. Assign keyswitches next, starting with legato samples for legato and short samples for staccato, and confirm the switches are reachable while playing.
3. Use dedicated transition samples for slides, starting by not bending the pitch wheel, and hear whether the transition sounds natural.
4. Crossfade switches rather than cutting, starting by avoiding hard cuts, and listen for level jumps or timbre breaks.
5. Check that round-robin groups match in level, starting so repeated notes do not swell and shrink.
6. Return to the audiolab on this page: four identical notes expose a single sample, while round robin varies each attack slightly. If you can hear the mechanical edge disappear, the criteria are working.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| Repeated notes sound mechanical | The same sample fires every time | Add round-robin groups so each attack differs slightly |
| Swell and shrink | Round-robin groups differ in level | Match group levels before adding a third group |
| Jump at the switch | Hard cut with no crossfade | Use a crossfade to avoid a level jump |
| Wrong phrasing | Legato passage uses short samples | Assign sample sets by articulation, not by changing pitch |
| Unnatural slide | Pitch wheel bent by hand | Use a dedicated transition sample |
| Performance sounds spliced | Switching treated as post-production repair | Treat articulation switching as part of playing |

## Exercises and acceptance criteria

Exercise one: play the same note four times with and without round robin and listen to both. Pass: you can say where the mechanical feel comes from. Exercise two: switch between legato and staccato and compare a hard cut with a crossfade. Pass: you can hear whether the level jump or timbre break disappeared. Exercise three: assign velocity layers and round-robin groups to a repeated passage and check group levels. Pass: you can explain what each of the three mechanisms solves. Pass all three and you can treat sampled playing as a checkable realism process rather than swapping sounds and hoping.

## Related entries

See also: [[glossary:sampler]], [[glossary:velocity]], [[instrument:violin]].
:::
