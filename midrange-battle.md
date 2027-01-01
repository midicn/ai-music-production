---
id: midrange-battle
site: prod
cat: A6
title: 中频才是战场
title_en: The Midrange Is the Battlefield
summary: 可懂度、攻击感与听觉疲劳都挤在中频，先决定谁占这块地。
summary_en: Intelligibility, attack and listening fatigue all live in the midrange, so decide who owns it first.
level: standard
tags: [混音, 中频, 可懂度, 掩蔽]
tags_en: [mixing, midrange, intelligibility, masking]
alias: [中频, 中频处理, midrange]
links:
  - "[[glossary:eq]]"
  - "[[glossary:compressor]]"
  - "[[instrument:voice]]"
  - "[[period:contemporary]]"
instances:
  - openscore-000018 | 无词练声曲只有一个主角，最容易听出中频是否过满（C1）
  - musicnet-000067 | 弦乐四重奏在中音区交织，适合判断谁该退半步（C1）
  - groove-000002 | 灵魂乐鼓组军鼓与踩镲集中在中频，适合对照疲劳感（C1）
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, midrange and vocal clarity.
  - David Gibson, The Art of Mixing, midrange density and listener fatigue.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
中频是最容易做错的地方，因为在这里“更亮”和“更清楚”看起来像同一件事。这一节把可懂度、攻击感与疲劳拆开，给出先定主人再处理竞争者的顺序，并用三种编制说明怎样判断退让是否到位。

## 读者前提与学习目标

开始前你需要一段含人声或主奏的节目、一个能做窄带衰减的均衡器，以及一副能听清辅音的监听。你不必先背下所有频率数值，但要知道宽频与窄带衰减的区别。读完这一节，你应能回答四件事：中频为什么是战场、为什么刺不等于清楚、怎么在低音量下判断中频是否站住、以及哪些处理会让乐器被掏空。学习目标是一句可执行的句子：在这段节目里，两到四千赫兹归谁，谁在它出现时退半步。

## 是什么：问题

高频决定空气感，低频决定体量，但让人听清歌词、分辨乐器、判断攻击的，是八百到五千赫兹。几乎所有轨都在这块区域有能量，于是越加越满，初听刺激，十分钟后只想关掉。八百到五千赫兹是频段起点示例，不同乐器与人声的具体重心会移动。中频拥挤之所以特殊，是因为它同时承载信息量和刺激感：多一点可能更清楚，也可能更刺，两者只隔着很小的幅度差。

## 为什么：目标与判断

中频要有明确的主人。主唱或主奏站在最前，军鼓与吉他轮换出现，铺底让出位置。判断时把音量降到很小，若歌词仍可懂，中频就站住了；若只剩一片嗡嗡声，说明低中频堆积。刺不等于清楚，厚也不等于有力量。原因是低音量拿掉了高频与响度的额外刺激，只留下可懂度本身；嗡嗡声说明能量集中在四百到八百赫兹一带，把语言轮廓糊住了。刺则来自过窄的窄带提升或过强的辅音区，它增加的是边缘而不是信息。把这两者分开听，才不会用“亮一点”去解决“糊一点”。

## 做法与参数：怎么做

先定主角的两到四千赫兹，用窄带小幅衰减竞争声部，而不是把主角推高。四百到八百赫兹的盒子感用宽而浅的衰减处理，避免把乐器掏空。需要密度时加一点饱和，让谐波填补空隙，再回到整段检查。两到四千赫兹与四百到八百赫兹都是起点示例，具体位置要用自己的素材扫出来。窄带小幅是手段的核心：它只拿走竞争者在该频段的一小部分，不破坏它的整体音色；宽而浅则用于低中频，因为那里的堆积是面状的，不是点状的。饱和提供的谐波会向上填补空隙，但过量会重新制造拥挤。

```image
{"src":"assets/images/prod-midrange-battle.svg","alt":"中频才是战场的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Midrange Is the Battlefield: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 用整段素材确定主角，写出它在两到四千赫兹附近的重心位置。
2. 旁通所有处理，在低音量下先判断歌词或主奏是否可懂。
3. 对竞争声部做窄带小幅衰减，每次只动一条轨，并回到整段确认。
4. 对四百到八百赫兹的盒子感做宽而浅的衰减，听是否把乐器掏空。
5. 需要密度时加少量饱和，再回到整段检查是否重新拥挤。
6. 连续听十分钟，记录疲劳出现的时间点，作为中频是否过满的辅助证据。

## 具体案例

第一个案例是 openscore-000018 的无词练声曲。它只有一个主角，最容易听出中频是否过满：当伴奏声部在中频加入时，声音边缘会先变硬，练声曲的线条会变模糊。做法是先定主角区域，再让伴奏退半步。第二个案例是 musicnet-000067 的弦乐四重奏。各声部在中音区交织，适合判断谁该退半步：让第一小提琴保留两到四千赫兹的边缘，中提琴与大提琴在四百到八百赫兹做宽浅衰减，听线条是否分开而不是变薄。第三个案例是 groove-000002 的灵魂乐鼓组。军鼓与踩镲集中在中频，适合对照疲劳感：先听十秒，再听十分钟，比较中频刺激是否随时间变得难以忍受。三个案例分别覆盖单主角、多声部交织与节奏组，说明同一套判断如何随编制变化。

## 怎么听出来：听什么

听辅音是否清楚却不扎耳，军鼓起音是否从吉他后面露出来，长时间聆听是否疲劳。下面四个中音连续出现，注意哪一个最先变得刺。听辅音时把音量降到很低，只判断可懂度；听军鼓时回到正常音量，判断音头是否从后面露出来；听疲劳时拉长时间，别用十秒的结论替代十分钟的结果。四个连续中音是一个起点示例：如果第一个就刺，问题可能在源音色；如果最后一个才刺，问题可能在累积的能量。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G4","A4","B4","C5"],"label":"中音区的连续音","label_en":"Sustained notes in the midrange","hint":"听每个音的边缘，想象人声与军鼓挤在同一块区域","hint_en":"Hear each note's edge and picture a vocal and snare sharing that space"}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 歌词清楚但扎耳 | 辅音区提升过量 | 退回小幅设置并检查窄带中心 | 辅音清楚且边缘不硬 |
| 低音量下只剩嗡嗡声 | 四百到八百赫兹堆积 | 做宽而浅的衰减，再回低音量检查 | 语言轮廓重新可辨 |
| 乐器变薄、像被掏空 | 衰减过宽或过深 | 缩小衰减量并回到整段 | 音色保持，堆积减轻 |
| 军鼓被吉他盖住 | 竞争者占据同一频段 | 对吉他窄带小幅衰减或移动声像 | 军鼓起音从后面露出 |
| 十分钟后想关掉 | 中频能量长期过满 | 拉长时间复听并检查饱和用量 | 连续聆听不产生疲劳 |

## 哪里容易错：常见误解

以为中频就是鼻音，必须全部切掉；以为高频越亮越清楚；以为中频越满越有力量。三条误解都把频段当成敌人或补品。中频里有信息也有问题，切掉鼻音不等于解决拥挤；高频亮度只增加空气感，不增加可懂度；满与力量不是一回事，力量来自主次分明与瞬态完整。把“谁占这块地”写在工程旁，每次处理前先回答，能避免大多数误操作。

## 练习与验收标准

练习一：取一段人声加伴奏素材，在低音量下判断可懂度，再对竞争声部做窄带小幅衰减，记录变化。练习二：对同一素材分别做宽浅与窄深两种衰减，听哪一种把乐器掏空。练习三：用一段节奏组素材做十秒与十分钟两种聆听，记录疲劳出现的位置。验收标准是：能说明八百到五千赫兹为何是信息区；能区分刺与清楚、厚与有力量；能描述先定主角再处理竞争者的顺序；看到中频越满越有力量的说法时，能指出主次分明这个前提。四项都做到，这一节就算读完。

## 相关条目

进一步对照：[[glossary:eq]]、[[glossary:compressor]]、[[instrument:voice]]、[[period:contemporary]]。
:::

::: en
The midrange is the easiest place to go wrong, because there brighter and clearer look like the same thing. This section separates intelligibility, attack and fatigue, gives an order of owner first and competitors second, and uses three arrangements to show how to judge whether a step back was enough.

```image
{"src":"assets/images/prod-midrange-battle-en.svg","alt":"中频才是战场的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Midrange Is the Battlefield: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

You need a programme with a vocal or lead part, an equalizer capable of narrow cuts, and monitors that reveal consonants. You do not need to memorise every frequency, but you should know the difference between a wide cut and a narrow one. By the end you should answer four questions: why the midrange is a battlefield, why sharpness is not clarity, how to judge at low volume whether the midrange holds, and which treatments hollow instruments out. The goal is one usable sentence: in this programme, two to four kilohertz belongs to this part, and these others step back when it appears.

## What it is: the problem

Highs supply air and lows supply weight, but intelligibility, instrument separation and attack all depend on eight hundred to five thousand hertz. Almost every track carries energy there. The mix grows fuller, sounds exciting at first, and becomes exhausting after ten minutes. That range is a starting example; the exact centre of an instrument or voice moves. Midrange congestion is special because it carries information and stimulation at once: a little more may mean clearer, or it may mean sharper, with a very small margin between them.

## Why: goal and judgement

The midrange needs a clear owner. The lead vocal or lead instrument stands in front, snare and guitar take turns, and pads step back. Judge at a very low volume. If the words remain intelligible, the midrange holds. If only a blur remains, low-mid energy has piled up. Brightness is not clarity, and thickness is not strength. Low level removes the extra stimulation of highs and loudness, leaving intelligibility alone; a blur means energy around four hundred to eight hundred hertz is masking the language contour. Sharpness comes from an over-narrow boost or excessive consonant energy, adding edge rather than information. Hearing the two apart stops you from using brighter to fix muddier.

## Method and settings: how to do it

Establish the lead between two and four thousand hertz, then cut the competing parts by a small amount with a narrow band instead of pushing the lead higher. Treat boxiness around four hundred to eight hundred hertz with a wide, shallow cut so instruments are not hollowed out. When density is needed, add a little saturation so harmonics fill the gaps, then check the full section again. Those frequency ranges are starting examples; sweep your own material to locate them. Small narrow cuts are the point: they remove a fraction of a competitor's energy at one spot without changing its overall tone. Wide shallow cuts suit the low mids because that build-up is an area, not a point. Saturation harmonics fill upward, but too much recreates congestion.

## Actionable steps

1. Use a full section to choose the lead and locate its centre around two to four kilohertz.
2. Bypass processing and judge at low volume whether the words or lead are intelligible.
3. Make narrow, small cuts to competing parts, one track at a time, returning to the full section after each.
4. Treat boxiness around four hundred to eight hundred hertz with a wide, shallow cut and listen for hollowing.
5. Add a little saturation if density is needed, then return to the full section for a congestion check.
6. Listen for ten minutes and note when fatigue appears as extra evidence of an overfull midrange.

## A concrete case

The first case is the wordless vocalise in openscore-000018. With a single lead it is easy to hear an overfull midrange: when the accompaniment enters there, the edges harden first and the vocal line blurs. Set the lead region first, then let the accompaniment step back. The second is the string quartet in musicnet-000067, with parts interwoven in the middle register, ideal for deciding who steps back: keep the first violin's edge around two to four kilohertz and apply wide shallow cuts around four hundred to eight hundred on viola and cello, then hear whether lines separate without thinning. The third is the soul kit in groove-000002, where snare and hi-hat concentrate in the midrange, useful for fatigue comparison: listen for ten seconds, then for ten minutes, and compare whether the stimulation becomes hard to bear. The three cases cover a single lead, interwoven parts and a rhythm section, showing how one judgement adapts to each.

## What to listen for

Check that consonants are clear without stinging, that the snare attack emerges from behind the guitar, and that long listening does not tire you. The four mid notes below repeat; notice which one turns harsh first. For consonants, drop the level and judge only intelligibility; for the snare, return to normal level and judge whether the attack emerges; for fatigue, extend the time and do not let a ten-second conclusion substitute for ten minutes. The four notes are a starting example: if the first one stings, the source tone may be the issue; if only the last one does, accumulated energy may be.

```audiolab
{"type": "instrument", "gm": "Violin", "synth": "bowed", "phrase": ["G4", "A4", "B4", "C5"], "label": "Sustained notes in the midrange", "label_en": "Sustained notes in the midrange", "hint": "听每个音的边缘，想象人声与军鼓挤在同一块区域", "hint_en": "Hear each note's edge and picture a vocal and snare sharing that space"}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Words clear but stinging | Consonant region boosted too far | Return to a smaller cut and check its centre | Consonants clear without hard edges |
| Only a blur at low volume | Build-up around 400 to 800 Hz | Apply a wide shallow cut and re-check at low level | Language contour becomes legible again |
| Instrument thin and hollowed | Cut too wide or too deep | Reduce the amount and return to the full section | Tone survives while build-up eases |
| Snare covered by guitar | Competitor occupies the same band | Narrow-cut the guitar or move its pan | Snare attack emerges |
| Want to switch it off after ten minutes | Midrange energy persistently overfull | Re-listen over time and check saturation amount | Continuous listening stays comfortable |

## Common misconceptions

That the midrange is just nasality and should be cut away; that brighter highs mean clearer sound; that a fuller middle means more power. All three treat a band as an enemy or a supplement. The midrange contains both information and problems, and removing nasality is not the same as solving congestion; high-frequency brightness adds air, not intelligibility; fullness and power differ because power comes from a clear hierarchy and intact transients. Write who owns this ground beside the session and answer it before each move, and most mis-operations disappear.

## Practice and acceptance criteria

Practice one: take a vocal plus accompaniment passage, judge intelligibility at low volume, make narrow small cuts to the competitor and record the change. Practice two: apply a wide shallow cut and a narrow deep cut to the same material and hear which one hollows the instrument. Practice three: use a rhythm section for ten-second and ten-minute listens and note where fatigue appears. Acceptance: you can say why eight hundred to five thousand hertz carries information; you can tell sharpness from clarity and thickness from strength; you can describe the order of owner first, competitors second; and when someone claims a fuller middle is more powerful, you can name clear hierarchy as the missing premise. All four mean this section is done.

## Related entries

See also: [[glossary:eq]], [[glossary:compressor]], [[instrument:voice]], [[period:contemporary]].
:::
