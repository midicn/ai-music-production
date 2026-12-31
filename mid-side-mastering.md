---
id: mid-side-mastering
site: prod
cat: A8
title: 中侧处理
title_en: Mid-Side Mastering
summary: 中间与两侧分开处理，宽度和低频各管一头。
summary_en: Processing mid and side separately lets width and low end be handled without undoing each other.
level: core
tags: [母带, 中侧, 立体声, 相位]
tags_en: [mastering, mid-side, stereo, phase]
alias: [中侧处理, 中侧均衡, MS处理, mid-side, M/S mastering]
links:
  - "[[glossary:mid-side]]"
  - "[[glossary:stereo-technique]]"
  - "[[glossary:eq]]"
instances:
  - oga-000004 | 战斗音乐声部铺得开，中侧分开后中央与两侧的取舍听得出来
  - pdmx-000087 | 钢琴织体宽，侧声道一动就与低音争夺中心
  - musicnet-000090 | 贝多芬四重奏声部位置清楚，适合检查中置是否被拉空
sources:
  - Bob Katz, Mastering Audio.
  - Brainworx, bx_digital V3 user manual, mid-side EQ behaviour.
  - FabFilter, Pro-Q 4 user manual, mid/side processing mode.
  - "https://en.wikipedia.org/wiki/Special:Search?search=Mid-Side%20Mastering · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
order: 456
---

::: zh
把侧声道整体推 3 dB，镲片散开了，人声却退后了半步。中侧处理分开的是位置，不是音量。理解这一句，才知道为什么宽度动一下，中央就跟着变。

## 读者前提与学习目标

读这一条前，应已知道左右声道如何构成立体声，也用过均衡与压缩。不必自己搭过矩阵电路，但要能听出单声道折叠后哪些内容消失了。读完应能做到：说清中声道与侧声道各由左右怎样算出；解释为什么放进侧声道的宽度在单声道里收不回来；按单声道检查每一次侧声道改动，并避免中央被拉空。相关术语可回查 [[glossary:mid-side]] 与 [[glossary:stereo-technique]]。

## 编码与还原

中声道是左右之和的一半，侧声道是左右之差的一半。还原时两路相加相减，回到左右。单声道播放只保留中声道，侧声道的内容完全消失。侧声道读数为负，说明两侧反相，折成单声道会互相抵消。这个性质决定了中侧处理的边界，放进侧声道的宽度，在单声道里收不回来。

加与减这两个动作解释了绝大多数现象。侧声道里的内容在还原时，一路被加、一路被减，所以它在左右声道里相位相反；折成单声道时两路相加，这些内容正好抵消。因此侧声道不是「另一条音量轨」，而是一组只在立体声里存在的差值。每次动侧声道，都要问一句：这些内容在单声道里还要不要。

## 分开做的四件事

- 侧声道在 120–200 Hz 以下高通，低频留在中间
- 侧声道窄带衰减，去掉刺耳的中高频
- 中声道轻压缩，稳住人声与底鼓
- 侧声道少量提升，只扩展 2 kHz 以上
- 全频段不动，只在中频加宽

这五条是起点而不是配方：分频点、提升量与频段都要按素材调整。共同原则是低频居中、中频稳中心、高频才扩宽。把低频放到侧声道，等于把最容易在单声道消失的内容推出去；而在 2 kHz 以上动侧声道，对单声道的影响最小。记住这个原则，比记住具体数值更重要。

```image
{"src":"assets/images/prod-mid-side-mastering.svg","alt":"中侧处理的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Mid-Side Mastering: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先在立体声下听一遍，标出中央（人声、底鼓）与两侧（镲片、宽声部）各是哪一层。
2. 在中声道修平衡，起点可设为轻压缩稳住人声与底鼓，不在这一步动宽度。
3. 侧声道在 120–200 Hz 以下做高通，把低频留在中间，起点可设在这一范围的下沿。
4. 侧声道窄带衰减刺耳的中高频，记录衰减的频点与量，便于回退。
5. 只在中高频以上少量提升侧声道，起点设在略低于「听起来够宽」的位置。
6. 每次改动都折成单声道检查，看相关性表是否长期偏向负值。
7. 多段中侧处理要检查分频点，并在最后再折一次单声道确认整体兼容。

## 操作与监听

先在中声道修平衡，再动侧声道。每次改动都按单声道检查，相关性表不要长期偏向负值。侧声道提升超过 2 dB，中央声像会变空。中声道提升低频比侧声道衰减更安全，前者不会把内容推出单声道。多段中侧处理要检查分频点，宽窄切换处的相位容易出问题。中侧压缩的启动与释放要和主链一致，否则两侧的呼吸不同步。

顺序是这里的核心：先中后侧，先平衡后宽度。如果一上来就推侧声道，人声会被挤压到听众注意不到的位置，之后再修中声道也回不到原来的比例。相关性表偏向负值不是绝对禁止，而是提示你侧声道里的内容正在单声道里互相抵消；长期偏负就该回头查是不是把该留中间的东西推出去了。

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C3","G3","C4","E4"],"label":"铺底和弦，听中间与两侧","label_en":"A sustained pad, listen to centre and sides","hint":"先听整体，再想侧声道被衰减后，哪一层会先退到中间","hint_en":"Hear the whole, then ask which layer falls back to the centre when the side is cut"}
```

## 具体案例

oga-000004 是战斗音乐，声部铺得开，中侧分开后中央与两侧的取舍听得出来；它适合练习「哪一层可以安全地被推宽」。pdmx-000087 是钢琴织体，侧声道一动就与低音争夺中心，可用来验证「低频留在中间」这条原则——钢琴的宽织体一旦被扩到侧声道，低音区的中心就空了。

musicnet-000090 是贝多芬四重奏，声部位置清楚，适合检查中置是否被拉空：四个声部各有位置，如果侧声道提升过量，中央的对话会失去支点。三条素材都在库中有真实 ID，可按 ID 检索核对；它们提供的是听音参照，不含已经做过中侧处理的母带。

## 听什么

先听整体，再想侧声道被衰减后，哪一层会先退到中间。这是合成演示，没有可切换的中侧处理，所以它练的是对「中间与两侧」的分辨，不是某台设备的评测。听的时候先把注意力放在持续的和弦上，想象把两侧慢慢收窄，看哪一层最先消失；那一层就是侧声道内容。

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 单声道里内容消失 | 是否把低频或主唱放进了侧声道 | 把该留中间的内容移回中声道 |
| 中央声像变空 | 侧声道提升是否过量、是否超过 2 dB 这一起点 | 降低侧声道提升，恢复中声道 |
| 相关性表长期偏负 | 两侧是否反相、侧声道是否过强 | 查相位，减弱侧声道 |
| 分频点附近有断层 | 多段处理的分频点设置 | 调整分频点，检查切换处相位 |
| 两侧呼吸不同步 | 中侧压缩的启动释放是否与主链一致 | 匹配启动与释放时间 |
| 限制器之后峰值又越线 | 中侧提升是否放在限制器之后 | 把宽度处理移到限制器之前 |

## 哪里会坏

混音本身相位不稳，中侧处理会把问题放大。已经铺满的混响再加宽，尾巴盖住主唱。中侧提升放在限制器之后，峰值会重新越线。左右电平本来不齐，侧声道会带上一个偏移，听起来像声像歪了。修正声像先回混音，宽度只是收尾的修饰。

这些故障的共同点是：中侧处理不创造信息，只重新分配位置。混音里的相位问题、电平不齐与过满的混响，都会被它放大而不是修复。因此遇到故障时，第一反应应是回到混音检查，而不是继续调中侧参数。把宽度留到最后一步，等于给它一个不会破坏前面工作的位置。

## 练习与验收标准

做三个练习。第一，取一段宽织体素材，分别听立体声与单声道折叠，记录哪些层在单声道里消失，再把它们移回中声道重听。第二，逐渐提升侧声道，从轻微到中央变空，找出分界点，并折成单声道确认相关性表的变化。第三，把一段中侧提升放在限制器前后各做一次，比较峰值是否重新越线。

验收标准是：能说清中声道与侧声道的加法与减法关系，以及为什么侧声道内容在单声道里会抵消；能按「先中后侧、先平衡后宽度」的顺序操作并每次做单声道检查；遇到中央变空、相关性偏负或峰值越线，能分别定位到侧声道提升过量、相位问题与处理顺序。做到这三点，中侧处理就从「把声音拉宽」变成了一个有边界的位置工具。
:::

::: en
Lift the side channel by 3 dB and the cymbals spread while the vocal steps back. Mid-side processing separates position, not level. Understand that sentence and you will see why moving the width changes the centre.

```image
{"src":"assets/images/prod-mid-side-mastering-en.svg","alt":"中侧处理的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Mid-Side Mastering: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know how left and right form a stereo image and have used EQ and compression. You need not have built a matrix circuit, but you should be able to hear what disappears when a stereo signal is folded to mono. By the end you should be able to: say how mid and side are computed from left and right; explain why width placed in the side cannot be recovered in mono; and check every side change in mono so the centre is not hollowed out. Revisit [[glossary:mid-side]] and [[glossary:stereo-technique]] for terminology.

## Encode and decode

Mid is half the sum of left and right; side is half the difference. Decoding adds and subtracts them back into left and right. Mono playback keeps only mid, so everything in the side disappears. A negative side reading means the channels are out of polarity and cancel when folded to mono. That property defines the limits of the technique: width placed in the side cannot be recovered in mono.

The two operations, sum and difference, explain most of what you hear. Side content is added to one channel and subtracted from the other, so it sits out of polarity between them; folding to mono sums the channels and that content cancels. Side is therefore not "another volume track" but a set of differences that exist only in stereo. Every time you move the side, ask whether that content still needs to exist in mono.

## Four things to do separately

- High-pass the side below 120–200 Hz so the low end stays centred
- Cut a narrow band in the side to remove harsh upper mids
- Compress the mid gently to steady vocal and kick
- Lift the side a little, only above 2 kHz
- Leave the full band alone and widen the mids only

These five are starting points, not a recipe: crossover, amount and band all follow the material. The shared principle is lows centred, mids steady, highs widened. Putting lows in the side means pushing the content most likely to vanish in mono outwards, while working above 2 kHz has the least mono impact. Remembering the principle matters more than memorising the figures.

## Actionable steps

1. Listen in stereo first and mark which layers are centre — vocal, kick — and which are sides — cymbals, wide parts.
2. Fix balance in the mid, starting with gentle compression on vocal and kick; do not touch width yet.
3. High-pass the side below 120–200 Hz to keep lows centred, starting near the lower end of that range.
4. Cut a narrow, harsh band in the side and note the frequency and amount so you can undo it.
5. Lift the side only above the midrange, starting just below the point where it sounds "wide enough".
6. Check mono after every change and watch whether the correlation meter sits negative for long.
7. With multiband mid-side work, inspect the crossovers and fold to mono once more at the end.

## Working and listening

Fix balance in the mid first, then move to the side. Check mono after every change, and do not let the correlation meter sit negative for long. More than 2 dB of side lift hollows out the centre. Lifting low end in the mid is safer than cutting it in the side, since the mid cannot push content out of mono. With multiband mid-side work, inspect the crossover, since phase is fragile where the bands split. Match mid-side compression attack and release to the main chain, or the two sides breathe at different rates.

Order is the core here: mid before side, balance before width. Push the side first and the vocal gets squeezed into a place the listener no longer notices, after which fixing the mid cannot restore the original proportion. A negative correlation reading is not an absolute ban, but a signal that side content is cancelling in mono; sustained negative means you probably pushed outward something that belongs in the centre.

```audiolab
{"type": "instrument", "gm": "Pad 2 (warm)", "synth": "bowed", "phrase": ["C3", "G3", "C4", "E4"], "label": "A sustained pad, listen to centre and sides", "label_en": "A sustained pad, listen to centre and sides", "hint": "先听整体，再想侧声道被衰减后，哪一层会先退到中间", "hint_en": "Hear the whole, then ask which layer falls back to the centre when the side is cut"}
```

## Concrete cases

oga-000004 is battle music with wide parts, where the trade-off between centre and sides becomes audible once mid and side are separated; it suits practising which layers can safely be widened. pdmx-000087 is a wide piano texture where moving the side immediately fights the bass for the centre, useful for verifying "keep lows in the middle" — widening the piano's wide texture empties the low centre.

musicnet-000090 is a Beethoven quartet with clearly placed parts, suited to checking whether the centre has been hollowed out: four voices each have a position, and excessive side lift removes the centre's anchor. All three have real library IDs and can be checked by ID; they supply listening references, not masters with mid-side processing already applied.

## What to listen for

Hear the whole, then ask which layer falls back to the centre when the side is cut. This is a synthesis demo with no switchable mid-side processing, so it trains the distinction between centre and sides rather than evaluating a device. Focus on the sustained chord and imagine the sides slowly narrowing; the first layer to disappear is the side content.

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Content vanishes in mono | Lows or lead vocal placed in the side | Move that content back to the mid |
| Centre hollowed out | Side lift excessive, past the 2 dB starting point | Reduce side lift, restore the mid |
| Correlation meter sits negative | Channels out of polarity, side too strong | Check phase and reduce the side |
| Gap at the crossover | Multiband crossover settings | Adjust crossover and check phase at the split |
| Sides breathe out of sync | Mid-side compression attack/release not matched to the main chain | Match attack and release times |
| Peaks over the ceiling again | Side lift placed after the limiter | Move width processing before the limiter |

## Where it breaks

If the mix itself has unstable phase, mid-side work magnifies it. A reverb that already fills the field becomes a tail over the vocal when widened further. Side lift after the limiter pushes peaks over the ceiling again. Uneven left and right levels put an offset in the side, which reads as a tilted image. Fix image problems in the mix; width is the last touch.

All these faults share one fact: mid-side processing creates no information, it only redistributes position. Phase problems, uneven levels and an overfull reverb in the mix get amplified rather than repaired. So the first response to a fault is to go back and check the mix, not to keep adjusting mid-side parameters. Leaving width to the last step gives it a place where it cannot damage the work already done.

## Exercises and acceptance criteria

Run three exercises. First, take a wide texture and listen in stereo and folded to mono, noting which layers vanish in mono, then move them back to the mid and listen again. Second, raise the side gradually from slight to hollow-centred, find the boundary, and fold to mono to confirm the correlation meter's change. Third, apply one side lift before and after the limiter and compare whether peaks cross the ceiling again.

The acceptance criteria are these: you can describe the sum and difference behind mid and side and why side content cancels in mono; you can work mid before side and balance before width, checking mono after every change; and you can locate a hollow centre, a negative correlation reading and renewed clipping respectively in excessive side lift, phase problems and processing order. Reach that point and mid-side stops being "making it wider" and becomes a positional tool with clear limits.
:::
