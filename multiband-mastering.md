---
id: multiband-mastering
site: prod
cat: A8
title: 母带多段处理
title_en: Multiband Mastering
summary: 把频段分开处理，只修需要修的地方，保住整体音色。
summary_en: Splitting the spectrum so only the problem band is controlled, while the rest of the master keeps its tone and impact.
level: core
tags: [母带, 多段压缩, 频段]
tags_en: [mastering, multiband, frequency]
alias: [多段压缩, 多段处理, multiband processing]
links:
  - "[[glossary:limiter]]"
  - "[[glossary:maximizer]]"
  - "[[glossary:lufs]]"
instances:
  - musicnet-000257 | 德沃夏克四重奏的中频密集，适合听多段处理是否让人声区变薄
  - pdmx-001129 | 贝多芬第五的低频与定音鼓冲击，适合观察低频段是否抽吸
  - groove-000008 | 灵魂乐鼓循环的低频稳定，适合对照分频点前后的鼓组
sources:
  - 多段压缩的分频、斜率与相位取舍——依据来自动态处理与母带教材惯例。
  - 多段处理只修正问题频段的原则，对照母带工程惯例整理。
  - "https://en.wikipedia.org/wiki/Special:Search?search=Multiband%20Mastering · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
多段处理把频谱分成几块，分别控制动态。它的价值是让一个问题频段不要拖累整首。用得好，听众听不出处理过；用得不好，分频点附近会留下断层，整首的相位也变得脆弱。

## 读者前提与学习目标

读这一条前，应已知道均衡与压缩各自做什么，也听过底鼓引起的整体抽吸。不必熟悉多段压缩器的内部电路，但要能听出「低频一敲、全曲一起缩」与「只压低频」的差别。读完应能做到：判断问题是否真的来自某个频段；从两段开始逐步增加，而不是一上来分很多段；每次调整都用 bypass 对比，并检查分频点附近的相位与单声道折叠。相关术语可回查 [[glossary:limiter]] 与 [[glossary:maximizer]]。

## 问题

全频压缩时，底鼓一敲，整首音量往下缩，高频也跟着抽吸。人声所在的中频本来就挤，再用单段压缩压整体，只会更扁。

抽吸的本质是「一个频段的问题被当成整首的问题来处理」。底鼓的能量集中在低频，全频压缩却让所有频段一起让位，于是高频跟着忽大忽小。中频同理：它本来就挤，再被整体压一次，人声与乐器的轮廓一起消失。多段处理的出发点因此不是「分得越细越好」，而是「只让真正需要控制的频段被控制」。

## 目标与标准

只修需要修的频段，其他频段尽量不动。常见做法是分两到三段，分频点放在 100 到 200 Hz 与 1 到 3 kHz 附近。低频段可以更稳，中频保持人声与乐器的轮廓，高频只做轻微柔化。处理后整体音色、相位与单声道兼容都不应明显变化。

这些分频点是起点而不是标准答案：不同素材的能量分布不同，分频点要跟着问题频段走。判断处理是否成功，不靠参数好看，而靠三条「不应明显变化」——整体音色、相位与单声道兼容。只要其中一条明显变了，就说明处理越界，需要退回重做。

```image
{"src":"assets/images/prod-multiband-mastering.svg","alt":"母带多段处理的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Multiband Mastering: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先问问题是否真的来自某个频段，能用均衡解决就不要上多段。
2. 从两段开始，起点可把分频点设在 100 到 200 Hz 之间，而不是一次分很多段。
3. 低频段用较慢的启动与释放，让它更稳；中频轻压，高频少动。
4. 每次调整都用 bypass 对比，确认改善来自处理而不是响度差。
5. 检查分频点附近的相位，把两版折成单声道听是否出现抵消。
6. 需要更多段时逐步增加，每加一段都重做一次 bypass 与单声道检查。
7. 最后确认整体音色、相位与单声道兼容都没有明显变化，再进入后续处理。

## 做法

先问问题是否真的来自某个频段，能用均衡解决就不要上多段。需要时从两段开始，逐步增加。低频段启动与释放较慢，中频轻压，高频少动。每次调整都用 bypass 对比，并检查分频点附近的相位与单声道折叠。

「能用均衡解决就不要上多段」是这条做法里最省事的一步。如果问题只是某些频率过强，均衡直接衰减即可，不需要引入动态处理与分频相位；多段的代价是分频点附近的相位风险，这个代价只有在问题确实是动态性的时候才值得付。确认值得之后，仍从两段起步：两段已经能解决大多数「低频抽吸、中频挤」的问题。

## 具体案例

musicnet-000257 是德沃夏克四重奏，中频密集，适合听多段处理是否让人声区变薄：如果中频被压过头，四个声部的轮廓会一起消失。pdmx-001129 是贝多芬第五的低频与定音鼓冲击，适合观察低频段是否抽吸——把低频段单独拿掉，听全曲是否跟着忽大忽小。

groove-000008 是灵魂乐鼓循环，低频稳定，适合对照分频点前后的鼓组：把分频点移过底鼓的主要能量区，听鼓组是否从完整变成断层。三条素材都在库中有真实 ID，可按 ID 检索核对；它们提供的是听音参照，不含已经做好多段处理的母带。

## 听什么

听底鼓出现时低频是否整体下沉，人声是否变薄，镲片是否突然更亮。下面这段钢琴的低音与和弦可以听分频点附近有没有断层。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","C4","E4","G4"],"label":"低音与和弦的接缝","label_en":"Seam between bass and chord","hint":"注意低音与中高音之间是否还连成一件乐器","hint_en":"Does bass and mid still sound like one instrument"}
```

注意低音与中高音之间是否还连成一件乐器。这是合成演示，没有真实的多段处理链路，练的是对「断层」的注意。真实检查时把处理前后用 bypass 对切并保持响度一致，再折成单声道听分频点附近有无抵消；响度差会冒充音质差，单声道则能暴露立体声里藏着的相位问题。

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 底鼓一敲全曲抽吸 | 是否还在用全频压缩 | 分出低频段单独控制，其他频段不动 |
| 人声区变薄 | 中频段是否压得过量 | 减轻中频压缩，恢复轮廓 |
| 分频点附近出现断层 | 分频点位置、斜率与相位 | 调整分频点，检查切换处相位 |
| 折成单声道后内容抵消 | 分频处理引入的相位问题 | 回退分段，或减少段数 |
| 处理前后只是「更响」 | bypass 对比时是否匹配了响度 | 匹配响度后重听，确认改善真实存在 |
| 镲片突然更亮 | 高频段是否被无意提升 | 高频只做轻微柔化，不多动 |

## 常见误解

多段不一定比单段好，分得越细越容易破坏相位与自然感。多段压缩也修不了单轨的问题，那些要回混音。它更不是响度工具，响度仍由限制与增益决定。

还有一种误解是把多段当成「更精细的均衡」。均衡直接改变频响，多段改变的是不同频段的动态，两者解决的问题不同：频率过强用均衡，动态不稳才用多段。把多段当均衡用，既引入相位代价，又没有解决真正的动态问题。

## 练习与验收标准

做三个练习。第一，取一段带底鼓的素材，分别用全频压缩和只压低频段各做一版，听高频是否还跟着抽吸。第二，把分频点移过底鼓的主要能量区，听鼓组是否从完整变成断层，再移回原处重听。第三，把同一段多段处理前后折成单声道，检查分频点附近有无抵消，并记录段数增加后变化。

验收标准是：能说清多段处理的价值在于「只修问题频段」，以及为什么分得越细相位风险越大；能从两段起步并用 bypass 与单声道检查每一步；遇到全曲抽吸、人声变薄或分频点断层，能分别定位到全频压缩、中频过量与分频相位。做到这三点，多段处理就从「分得越多越高级」回到了只修该修的频段。
:::

::: en
Multiband processing splits the spectrum and controls each range. Its value is keeping one problem band from dragging down the whole master. Used well, no one hears it; used badly, it leaves a gap at the crossover and makes the phase fragile throughout.

```image
{"src":"assets/images/prod-multiband-mastering-en.svg","alt":"母带多段处理的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Multiband Mastering: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know what EQ and compression each do and have heard the whole mix duck when a kick lands. You need not know a multiband compressor's internal circuit, but you should be able to hear the difference between "the kick pulls everything down" and "only the low band is controlled". By the end you should be able to: judge whether a problem really comes from one band; start with two bands and add gradually; and compare every adjustment with bypass while checking phase near the crossover and in mono. Revisit [[glossary:limiter]] and [[glossary:maximizer]] for terminology.

## The problem

With full-band compression, one kick pulls the whole level down and the highs pump. The midrange where the vocal lives is already crowded, and single-band compression flattens it further.

Pumping is essentially a band's problem treated as the whole record's problem. A kick's energy sits in the lows, but full-band compression makes every band step aside, so the highs swell and shrink. The mids are the same: already crowded, pressed once more as a whole, the vocal and instruments lose their outlines. The starting point of multiband is therefore not "the more bands the better" but "only control the band that truly needs it".

## Goals and standards

Fix only the band that needs it and leave the rest alone. A common approach uses two or three bands with crossovers near 100 to 200 Hz and 1 to 3 kHz. The low band can be steadier, the mid keeps outlines, and the top is only gently softened. After processing, overall tone, phase and mono compatibility should not change noticeably.

Those crossover points are starting points, not answers: energy distribution differs by material, so the crossover follows the problem band. Success is judged not by handsome settings but by three "should not change noticeably" items — tone, phase and mono compatibility. If any one changes clearly, the processing has overstepped and should be undone.

## Actionable steps

1. First ask whether the problem really comes from one band; if EQ solves it, skip multiband.
2. Start with two bands and put the crossover between 100 and 200 Hz as a starting point, rather than splitting into many bands at once.
3. Use slower attack and release on the low band to steady it; compress the mid lightly and touch the top very little.
4. Compare every adjustment with bypass, confirming the improvement is real and not a loudness difference.
5. Check phase near the crossover by folding both versions to mono and listening for cancellation.
6. Add bands gradually if needed, repeating the bypass and mono check after each new band.
7. Finally confirm tone, phase and mono compatibility are all unchanged before moving on.

## Practice

Ask whether the problem really comes from one band; if EQ solves it, skip multiband. Start with two bands and add complexity slowly. Use slower attack on the low band, light mid compression and very little on top. Compare bypass and check phase.

"if EQ solves it, skip multiband" is the most economical step here. If a few frequencies are simply too strong, direct attenuation is enough and there is no need to introduce dynamic processing and crossover phase. Multiband's cost is phase risk near the crossover, a price worth paying only when the problem is genuinely dynamic. Even then, start with two bands: they already handle most cases of low-end pumping and a crowded mid.

## Concrete cases

musicnet-000257 is a Dvořák quartet with a dense midrange, suited to hearing whether multiband processing thins the vocal region: if the mids are over-compressed, all four parts lose their outlines. pdmx-001129 is Beethoven's Fifth with its low end and timpani impact, suited to observing low-band pumping — remove the low band alone and hear whether the whole record swells and shrinks.

groove-000008 is a soul drum loop with a steady low end, suited to comparing the kit before and after the crossover: move the crossover across the kick's main energy and hear the kit go from whole to split. All three have real library IDs and can be checked by ID; they supply listening references, not masters with multiband processing already applied.

## What to listen for

Hear whether the low end ducks when the kick lands, whether the vocal thins, and whether cymbals brighten.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C3", "G3", "C4", "E4", "G4"], "label": "Seam between bass and chord", "label_en": "Seam between bass and chord", "hint": "注意低音与中高音之间是否还连成一件乐器", "hint_en": "Does bass and mid still sound like one instrument"}
```

Does bass and mid still sound like one instrument? This is a synthesis demo with no real multiband chain, so it trains attention to a "gap" rather than evaluating a device. For a real check, cut between processed and bypassed versions at matched loudness, fold to mono to hear cancellation near the crossover, and remember that a loudness difference will masquerade as a quality difference while mono exposes phase hidden in stereo.

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Whole record pumps with the kick | Full-band compression still in use | Split the low band and leave the rest alone |
| Vocal region thinned | Mid band over-compressed | Lighten mid compression and restore outlines |
| Gap near the crossover | Crossover position, slope and phase | Adjust the crossover and check phase at the split |
| Content cancels in mono | Phase introduced by the split | Undo the split or reduce the band count |
| Only "louder" on bypass compare | Loudness not matched | Match loudness and re-listen for a real improvement |
| Cymbals suddenly brighter | High band lifted unintentionally | Only gently soften the top; do little else |

## Common misunderstandings

Multiband is not automatically better than single-band, and finer splits damage phase more easily. It cannot fix a single track either; that belongs in the mix. Nor is it a loudness tool.

A further misconception treats multiband as a finer EQ. EQ changes frequency response; multiband changes the dynamics of different bands, and the two solve different problems — strong frequencies call for EQ, unstable dynamics for multiband. Using multiband as EQ both pays the phase cost and leaves the real dynamic problem untouched.

## Exercises and acceptance criteria

Run three exercises. First, take a passage with a kick and make two versions — full-band compression and low band only — and hear whether the highs still pump. Second, move the crossover across the kick's main energy and hear the kit go from whole to split, then move it back. Third, fold the same multiband processing before and after to mono, check for cancellation near the crossover, and note what changes as bands are added.

The acceptance criteria are these: you can say that multiband's value lies in fixing only the problem band and why finer splits increase phase risk; you can start with two bands and check every step with bypass and in mono; and you can locate whole-record pumping, a thinned vocal and a crossover gap respectively in full-band compression, excessive mid compression and crossover phase. Reach that point and multiband stops being "more bands are better" and returns to fixing only what needs fixing.
:::
