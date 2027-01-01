---
id: what-is-mastering
site: prod
cat: A8
title: 母带是什么
title_en: What Mastering Is
summary: 母带是混音之后的最后一道加工，让作品在各系统上站得住。
summary_en: The final pass after the mix, shaping loudness, tone and peaks so a finished track holds up on many playback systems.
level: standard
tags: [母带, 响度, 流程]
tags_en: [mastering, loudness, workflow]
alias: [母带处理, 母带制作, mastering]
links:
  - "[[glossary:lufs]]"
  - "[[glossary:limiter]]"
  - "[[glossary:maximizer]]"
instances:
  - mutopia-000497 | 贝多芬第五第一乐章动态跨度大，能听出母带是否压扁了起伏
  - musicnet-000067 | 晚期四重奏的弱奏细节，适合检查母带噪声与尾音
  - groove-000010 | 放克鼓循环电平稳定，适合对照限制器前后的瞬态
sources:
  - 母带链中均衡、压缩与限制的分工——依据来自母带工程惯例。
  - 流媒体响度归一与真峰值交付惯例，对照平台公开说明整理。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
母带是混音定稿后的最后一道加工。它不改写编曲，也不替混音补课，只让作品在不同系统上站得住。

## 问题

同一首歌在监听上刚好，到了手机或车里却又薄又轻。几首单曲分开听都不错，放进专辑却响度忽大忽小。

## 目标与标准

母带要守住混音的比例与情绪，同时统一响度、音色和真峰值。常见做法是把整首的 integrated LUFS 定在明确目标，真峰值留在 -1 dBTP 附近，转成有损格式也不削波。标准不是固定数字，而是可重复、可交付，在各系统上都不露馅。

## 做法

先完整听几遍混音，记下低频、动态与声场的问题，只做全局修正。用均衡整理音色，用压缩或限制收住峰值，再检查响度与真峰值。导出高分辨率母带与无损交付版，保留未限制版本。

## 听什么

听低频是否紧实，人声是否稳定，最响处是否刺耳，最静处是否还在。下面这段钢琴可听起音与尾音是否被压扁。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","G4","C5","G4"],"label":"听起音与尾音","label_en":"Attack and tail","hint":"注意每个音的头和余韵，母带过度会先吃掉这两头","hint_en":"Watch the attack and the decay; heavy mastering eats both first"}
```

## 常见误解

母带救不了混音，频段冲突与失衡要回混音解决。它也不等于挂一个限制器，还包括音色判断、曲序与交付。更响不代表更好，平台会做响度归一。

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道混音定稿后还有一道整体处理，也知道同一首歌在不同播放系统上听起来会不一样。你不必先学完母带硬件，但要分清混音与母带：混音决定各声部的比例，母带只做全局修正，不改写编曲，也不替混音补课。学完应能回答三件事：母带是什么，为什么目标是可重复、可交付而不是某个固定数字，以及怎么从起音、尾音与小系统的表现判断处理是否过头。本页提到的响度目标与真峰值都是起点示例，用来建立第一次检查的尺度；真正的交付规格要以平台与项目要求为准。后面所有判据都围绕三条线：混音的比例有没有被守住，响度与真峰值是否稳定，以及转成有损格式后还会不会削波。

## 为什么这些判据成立

同一首歌在监听上刚好，到了手机或车里却又薄又轻，说明混音的完成不等于交付的完成。母带要守住混音的比例与情绪，同时统一响度、音色和真峰值；把整首的 integrated LUFS 定在明确目标、真峰值留在负一分贝真峰值附近，是为了让转成有损格式也不削波。标准不是固定数字，而是可重复、可交付、在各系统上都不露馅：数字只提供检查点，判断仍来自听。先完整听几遍再动手，是为了把低频、动态与声场的问题记下来，只做全局修正；一旦开始逐轨修补，你就回到混音了。均衡整理音色、压缩或限制收住峰值，顺序之所以重要，是因为先修音色再控峰值，能让判断不被响度变化带偏。导出高分辨率母带与无损交付版并保留未限制版本，是为了给后续不同格式与复查留出余地。母带救不了混音：频段冲突与失衡属于声部之间的关系，只能回混音解决；更响也不代表更好，平台会做响度归一，把推高的电平还回去。起音与尾音最先被过重的处理吃掉，所以它们是判断处理量是否过头的可靠位置。

```image
{"src":"assets/images/prod-what-is-mastering.svg","alt":"母带是什么的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for What Mastering Is: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先完整听几遍混音，起点是只记低频、动态与声场的问题，不做任何处理。
2. 判断这些问题是否属于声部比例，起点是若属于冲突或失衡就退回混音，不在母带里补课。
3. 用均衡整理整体音色，起点是全局修正；任何需要单独处理的轨都应回到混音。
4. 用压缩或限制收住峰值，起点是守住混音的动态比例，而不是把最响处推到极限。
5. 检查响度与真峰值，起点是定一个明确目标并留够余量；确认转成有损格式也不削波。
6. 在监听、手机与车里各听一遍，起点是问比例与情绪是否还在，而不是问哪版更响。
7. 导出高分辨率母带与无损交付版，起点是同时保留未限制版本，供日后复查。
8. 回到本页 audiolab，听钢琴每个音的头与余韵；若你能说出两头有没有被吃掉，这套判据已经可用。

## 具体案例

示例一，贝多芬第五第一乐章动态跨度大：起点是听母带有没有把起伏压扁，把最弱处与最强处各记一个参照点再对比。示例二，晚期四重奏的弱奏细节：起点是检查母带噪声与尾音，确认安静处没有因为整体提升而露出底噪或丢掉余韵。示例三，放克鼓循环电平稳定：起点是对比限制器前后的瞬态，判断鼓的冲击有没有被削成一片。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，响度目标与真峰值都只是起点示例，结论要来自你自己的多系统复听。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 起伏被压平 | 限制量过大 | 起点是退回未限制版本，只控峰值不追响度 |
| 最响处刺耳 | 高频被推得过亮 | 起点是回到音色判断，用均衡整理而不是继续推电平 |
| 最静处消失 | 整体提升抬高了底噪 | 起点是检查噪声与尾音，必要时回混音整理 |
| 起音与尾音变短 | 处理量过重 | 起点是听钢琴示范的两头，减少限制或压缩 |
| 转成有损格式后削波 | 真峰值余量不够 | 起点是把真峰值留在负一分贝真峰值附近再导出 |
| 各平台响度忽大忽小 | 没有设定统一目标 | 起点是定一个明确响度目标并检查整张专辑的一致性 |
| 频段冲突仍在 | 把混音问题留给母带 | 起点是退回混音解决声部关系，母带只做全局修正 |
| 日后无法复查 | 没留未限制版本 | 起点是导出时同时保留高分辨率、无损与未限制版本 |

## 练习与验收标准

练习一：听一段大动态作品，标出最弱与最强的参照点。验收：能说出母带有没有压扁起伏。练习二：把同一首分别做轻与重两种限制量。验收：能指出起音与尾音从哪一种开始被吃掉。练习三：按目标导出后再转有损格式。验收：能确认没有削波，并说明真峰值余量的作用。练习四：在监听、手机与车里各听同一版。验收：能判断比例与情绪是否在各系统都站得住，而不是只比响度。四项全过，才说明你能把母带当成可重复、可交付的最后一道判断，而不是一个限制器预设。

## 相关条目

进一步对照：[[glossary:lufs]]、[[glossary:limiter]]、[[glossary:maximizer]]。
:::

::: en
Mastering is the final pass after the mix is approved. It does not rewrite the arrangement or repair the mix.

```image
{"src":"assets/images/prod-what-is-mastering-en.svg","alt":"母带是什么的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for What Mastering Is: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

A song that sits well on studio monitors can turn thin on a phone or in a car. Singles that sound fine alone may jump in level on one album.

## Goals and standards

Mastering preserves the mix's proportions while unifying loudness, tone and true peak. A common approach sets one integrated LUFS target and keeps true peak near -1 dBTP, so lossy encoding does not clip. The result should be repeatable and survive phones, cars and headphones.

## Practice

Listen through the mix and note low-end, dynamic and stereo issues. Make global changes only. Use EQ for tone and compression or limiting for peaks, then check loudness and true peak. Export a high-resolution master and a lossless version, and keep an unlimited copy.

## What to listen for

Hear whether the low end stays tight, the vocal stays stable, loud passages turn harsh and quiet ones still exist. The piano phrase checks attack and tail.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "G4", "C5", "G4"], "label": "Attack and tail", "label_en": "Attack and tail", "hint": "注意每个音的头和余韵，母带过度会先吃掉这两头", "hint_en": "Watch the attack and the decay; heavy mastering eats both first"}
```

## Common misunderstandings

Mastering cannot rescue a mix; frequency clashes belong in the mix. It is more than a limiter, since it includes tone, sequencing and delivery. Louder is not better, because platforms normalise loudness.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that a finished mix still goes through one overall pass, and that the same song sounds different on different playback systems. You need no mastering hardware course, but you must separate mixing from mastering: mixing decides the balance between parts, while mastering makes global corrections, rewriting neither the arrangement nor the mix. By the end you should answer three questions: what mastering is, why the goal is a repeatable and deliverable result rather than one fixed number, and how attack, tail and small-system playback reveal over-processing. The loudness target and true-peak figure here are starting examples for a first check; the real delivery spec must follow the platform and the project. Every criterion turns on three lines: whether the mix's proportions survived, whether loudness and true peak are stable, and whether a lossy encode still avoids clipping.

## Why these criteria hold

A song that sits well on monitors can turn thin on a phone or in a car, so finishing a mix is not the same as finishing a deliverable. Mastering preserves the mix's proportions and emotion while unifying loudness, tone and true peak; setting one integrated LUFS target and keeping true peak near minus one dBTP makes a lossy encode safe from clipping. The standard is not a fixed number but a repeatable, deliverable result that holds up everywhere: numbers are checkpoints and the judgement still comes from listening. Listening through before touching anything lets you note low-end, dynamic and stereo problems and make only global changes; once you start fixing individual tracks you are back in the mix. EQ shapes tone and compression or limiting controls peaks, and the order matters because shaping tone first keeps the decision from being dragged by changing loudness. Exporting a high-resolution master and a lossless version while keeping an unlimited copy leaves room for later formats and review. Mastering cannot rescue a mix: frequency clashes and imbalance belong to relationships between parts and must return to the mix; louder is not better because platforms normalise loudness and take the pushed level back. Attack and tail are eaten first by heavy processing, which makes them reliable places to judge how much is enough.

## Executable steps: how to hear it

1. Listen through the mix completely, starting by noting only low-end, dynamic and stereo problems; change nothing yet.
2. Decide whether a problem is about part balance, starting by returning to the mix for clashes or imbalance instead of patching them in mastering.
3. Shape the overall tone with EQ, starting with global changes; anything needing a single track belongs back in the mix.
4. Control peaks with compression or limiting, starting by preserving the mix's dynamic proportions rather than pushing the loudest point to the limit.
5. Check loudness and true peak, starting with one clear target and enough margin; confirm a lossy encode does not clip.
6. Listen on monitors, a phone and in a car, starting with whether proportions and feeling survived rather than which version is louder.
7. Export a high-resolution master and a lossless version, starting by also keeping an unlimited copy for later review.
8. Return to the audiolab on this page and hear the head and tail of each piano note. If you can say whether both survived, the criteria are working.

## A concrete case

Case one: the wide dynamic span of Beethoven's Fifth, first movement. Start by marking a reference at the quietest and loudest points and comparing whether the arc was flattened. Case two: the soft details of a late quartet. Start by checking noise and tails, confirming that an overall lift did not reveal a noise floor or erase the decay. Case three: a funk drum loop with steady level. Start by comparing the transient before and after limiting and judging whether the punch became a flat wall. All three are in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here, and loudness and true peak are starting examples only. The conclusion must come from your own listening on several systems.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| The arc is flattened | Too much limiting | Start with the unlimited copy and control peaks without chasing loudness |
| The loudest passage is harsh | Highs pushed too bright | Start with the tone decision and use EQ rather than more level |
| The quietest passage disappears | The overall lift raised the noise floor | Start by checking noise and tails, then return to the mix if needed |
| Attack and tail are shortened | Processing is too heavy | Start with the piano demo and reduce limiting or compression |
| A lossy encode clips | Not enough true-peak margin | Start by leaving true peak near minus one dBTP before export |
| Levels jump between platforms | No common target was set | Start with one loudness target and check consistency across the album |
| Frequency clashes remain | Mix problems were left to mastering | Start by returning to the mix for part relationships |
| No way to review later | No unlimited copy was kept | Start by exporting high-resolution, lossless and unlimited versions together |

## Exercises and acceptance criteria

Exercise one: mark references at the quietest and loudest points of a wide-dynamic piece. Pass: you can say whether the arc was flattened. Exercise two: limit the same song lightly and heavily. Pass: you can name the point at which attack and tail begin to disappear. Exercise three: export to target, then encode lossily. Pass: you can confirm no clipping and explain what true-peak margin buys. Exercise four: hear one version on monitors, a phone and in a car. Pass: you can judge whether proportions and feeling hold everywhere rather than comparing loudness. Pass all four and you can treat mastering as a repeatable, deliverable final judgement rather than a limiter preset.

## Related entries

See also: [[glossary:lufs]], [[glossary:limiter]], [[glossary:maximizer]].
:::
