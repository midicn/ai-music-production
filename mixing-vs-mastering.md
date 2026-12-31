---
id: mixing-vs-mastering
site: prod
cat: A8
title: 母带与混音的分工
title_en: Mixing versus Mastering
summary: 混音决定作品内部，母带决定作品与外界之间的最后一道关口。
summary_en: Mixing builds the internal balance, while mastering makes the finished record translate to the outside world without changing its intent.
level: core
tags: [母带, 混音, 分工]
tags_en: [mastering, mixing, workflow]
alias: [混音与母带, 母带分工, mixing and mastering]
links:
  - "[[glossary:limiter]]"
  - "[[glossary:maximizer]]"
  - "[[glossary:lufs]]"
instances:
  - pdmx-000435 | 贝多芬第九的合唱与乐队层次，适合判断混音平衡是否已经完成
  - musicnet-000236 | 勃拉姆斯钢琴四重奏的声部交织，能听出母带是否破坏内部比例
  - oga-000004 | 短小的游戏战斗循环，适合练习混音交付与母带处理的边界
sources:
  - 混音交母带的余量、采样率与是否含总线处理的惯例——依据来自后期制作惯例。
  - 母带只做全局判断而不重混的原则，对照母带工程教材惯例整理。
  - "https://en.wikipedia.org/wiki/Special:Search?search=Mixing%20versus%20Mastering · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
混音与母带是两道不同的工序。混音决定作品内部怎么组织，母带决定它作为成品如何面对外界。把两件事混在一起做，最常见的结果是两边都没做好：内部比例没定，外部关口也没守。

## 读者前提与学习目标

读这一条前，应已知道均衡、压缩与声像在混音里做什么，也见过限制器。不必做过母带，但要能听出单件乐器被压扁与整体被处理的差别。读完应能做到：说清混音与母带各自解决什么问题；按规格交付一个留有余量、不含最终限制器的混音；遇到人声后退或鼓变扁时，判断该回混音还是该收母带处理。相关术语可回查 [[glossary:limiter]] 与 [[glossary:maximizer]]。

## 问题

有人把限制器挂在混音总线上，边混边压，结果鼓的瞬态没了，人声也前后不定。也有人把频段冲突与混乱声场留到母带，指望最后一步自动变好。

这两种错误方向相反，后果却一样：前者让母带失去可判断的空间，后者让母带被迫做它不该做的事。混音总线上的限制器会掩盖平衡问题，等关掉它再听，前后不定的问题才暴露；而把单轨的频段冲突留到母带，母带只能用全局处理去压，结果是把整首一起压扁。两道工序的边界不是形式，而是效率。

## 目标与标准

混音解决平衡、空间与情绪，单件乐器的取舍都在这里完成。母带解决整体响度、音色一致性与交付规格。交给母带的混音通常留 4 到 6 dB 峰值余量，不挂最终限制器，也不做位深抖动，并写清总线处理。

这些数值是起点而非硬规定：余量取决于素材动态与后续处理，总线处理也要如实写明，让对方知道你已经在总线上做了什么。写清处理比「听起来没问题」更重要，因为母带方需要根据它判断还能加多少。交付规格同样以对方要求为准，这里给出的只是常见做法。

```image
{"src":"assets/images/prod-mixing-vs-mastering.svg","alt":"母带与混音的分工的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Mixing versus Mastering: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在混音阶段解决频率冲突、动态与声像，确保单件乐器的取舍都在这一层完成。
2. 导出与工程同采样率、24 bit 的版本，起点可设为留出若干 dB 的峰值余量。
3. 不在交付混音上挂最终限制器，也不做位深抖动，并在说明里写清总线处理。
4. 与母带方共用一首参考曲和一份说明，避免各听各的。
5. 母带阶段只做全局微调，一次只改一个参数，并用 bypass 对比。
6. 遇到单件乐器的问题就回混音，不在母带里替它修补。
7. 最后按发行规格导出母带，检查响度、真峰值与命名。

## 做法

混音阶段处理频率冲突、动态和声像，导出与工程同采样率、24 bit 的版本。母带阶段只做全局微调，遇到单件乐器的问题就回混音。双方共用一首参考曲与一份说明，避免各听各的。

「遇到单件乐器的问题就回混音」是这条分工里最难执行也最重要的一句。它要求母带方克制、混音方负责，双方都把问题定位到正确的工序。如果母带阶段发现镲片太刺，正确做法是回混音调整那件乐器的音色与电平，而不是在母带上切一个窄带——后者会影响所有素材。共用参考曲则是为了统一「好」的标准，省去来回猜对方在听什么。

## 具体案例

pdmx-000435 是贝多芬第九的合唱与乐队层次，适合判断混音平衡是否已经完成：如果合唱与乐队的关系已经清楚，母带只需处理整体；如果层次本身混乱，母带无能为力。musicnet-000236 是勃拉姆斯钢琴四重奏的声部交织，能听出母带是否破坏内部比例——过度的全局压缩会把四个声部糊成一块。

oga-000004 是短小的游戏战斗循环，适合练习混音交付与母带处理的边界：它短到可以反复对比，用来听「全局处理越界」发生在哪一步。三条素材都在库中有真实 ID，可按 ID 检索核对；它们提供的是听音参照，不是已经分好工序的工程文件。

## 听什么

对比混音版与母带版，听人声位置、低频紧度和鼓的起音。若人声后退、鼓变扁，说明处理越界了。下面这段弦乐可以听声部是否仍然分得开。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","G4","E4","C5"],"label":"声部是否还分得开","label_en":"Do the parts still separate","hint":"先听四个音各自的轮廓，再想母带压缩会不会把它们糊成一块","hint_en":"Hear each note's outline, then ask whether master compression would smear them together"}
```

先听四个音各自的轮廓，再想母带压缩会不会把它们糊成一块。这是合成演示，没有真实的主链处理，练的是对「内部比例是否被破坏」的注意。做真实对比时，用 bypass 在母带处理前后对切，并保持响度一致，否则响度差会冒充比例差。

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 鼓的瞬态没了 | 混音总线是否挂了限制器、边混边压 | 关掉总线限制器，回混音重做动态 |
| 人声前后不定 | 总线压缩是否在掩盖平衡问题 | 修混音平衡，再关掉总线处理复听 |
| 母带后声部糊成一块 | 全局压缩是否过量 | 收母带处理，或回混音重做声部比例 |
| 单轨问题被全局处理掩盖 | 问题是否来自某一件乐器 | 回混音修那件乐器，不在母带切窄带 |
| 双方听到的「好」不一致 | 是否共用参考曲与说明 | 固定一首参考曲，写清处理意图 |
| 交付版被退回 | 余量、位深、采样率与总线处理说明 | 按规格重导，补齐说明 |

## 常见误解

母带师不会替你重混，也不该靠母带修单轨。混音阶段先上最大化器并不省事，只会让后面失去判断空间。混音够响也不等于母带合格。

还有一种误解是把母带当成「让声音变大」的步骤。响度确实是母带的目标之一，但它必须与音色一致性、交付规格一起考虑；为了响度牺牲内部比例，等于把混音的工作在母带里重做一遍，而且做得更粗糙。

## 练习与验收标准

做三个练习。第一，取一段混音，分别挂与不挂总线限制器各听一遍，记录鼓瞬态与人声稳定性的变化。第二，把同一段分别做轻、中、重三档全局压缩，听四个声部从分开到糊成一块的分界。第三，为一段素材写一份交付说明，列出余量、位深、采样率与总线处理，请人按说明核对导出文件。

验收标准是：能说清混音与母带各自解决什么问题，以及为什么把单轨问题留到母带效率更低；能按规格交付一个留有余量、不含最终限制器的混音；遇到人声后退、鼓变扁或声部糊住，能分别定位到总线处理、全局压缩过量与内部比例。做到这三点，两道工序就从「谁更响」变成了可明确交接的流程。
:::

::: en
Mixing and mastering are separate stages. The mix builds the record inside; mastering makes it meet the outside world. Doing both at once usually leaves neither done well: the internal balance is unset and the outer gate unguarded.

```image
{"src":"assets/images/prod-mixing-vs-mastering-en.svg","alt":"母带与混音的分工的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Mixing versus Mastering: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know what EQ, compression and panning do in a mix and have seen a limiter. You need not have mastered a record, but you should be able to hear the difference between a single instrument being squashed and a whole record being processed. By the end you should be able to: say what each stage solves; deliver a mix with headroom and no final limiter according to spec; and, faced with a receding vocal or flattened drums, decide whether to return to the mix or pull back the master processing. Revisit [[glossary:limiter]] and [[glossary:maximizer]] for terminology.

## The problem

Some engineers put a limiter on the mix bus and compress while balancing, until transients vanish and the vocal drifts. Others leave frequency clashes and a vague image for mastering.

The two errors point in opposite directions with the same result: the first leaves mastering nothing to judge, the second forces mastering to do work it should not. A bus limiter hides balance problems, which only surface once it is switched off. Leaving a single track's frequency clash to mastering means global processing has to press the whole record down. The boundary between the stages is not ceremonial; it is about efficiency.

## Goals and standards

A mix aims at balance, space and emotion, and every individual choice belongs there. Mastering aims at overall loudness, tonal consistency and delivery specs. A mix for mastering usually leaves 4 to 6 dB of headroom, with no final limiter or dither, and a note on bus processing.

These figures are starting points, not hard rules: headroom depends on the material's dynamics and downstream processing, and bus processing should be stated honestly so the other side knows how much room is left. Writing down what was done matters more than "it sounds fine", because the mastering engineer needs it to judge what can still be added. Delivery specs follow the recipient's requirements; what is given here is common practice.

## Actionable steps

1. Solve frequency clashes, dynamics and panning during the mix so every individual choice is made at that layer.
2. Export at the session rate and 24 bit, starting with a few dB of peak headroom.
3. Do not put a final limiter on the delivered mix and do not apply dither; note all bus processing.
4. Share one reference track and one brief with the mastering engineer.
5. In mastering, make global changes only, one parameter at a time, and compare with bypass.
6. If one instrument is wrong, return to the mix rather than patching it in mastering.
7. Finally export the master to the delivery spec and check loudness, true peak and naming.

## Practice

Solve clashes, dynamics and panning in the mix, and export at the session rate and 24 bit. In mastering, make global changes only; if one instrument is wrong, return to the mix. Share one reference and one brief.

"If one instrument is wrong, return to the mix" is the hardest line to keep and the most important. It asks the mastering engineer to be restrained and the mixing engineer to be responsible, both locating the problem in the right stage. If a cymbal is too harsh at mastering, the right fix is to adjust that instrument's tone and level in the mix, not to cut a narrow band globally, which affects everything. A shared reference fixes the standard of "good" and removes the guesswork about what the other person is hearing.

## Concrete cases

pdmx-000435 is Beethoven's Ninth with its chorus and orchestral layers, suited to judging whether the mix balance is finished: if the relation between choir and orchestra is already clear, mastering only handles the whole; if the layers are muddy, mastering cannot help. musicnet-000236 is a Brahms piano quartet with interwoven parts, able to show whether mastering has damaged internal proportions — too much global compression turns four parts into one blur.

oga-000004 is a short game battle loop, suited to practising the boundary between mix delivery and mastering: short enough to compare repeatedly, it shows where "global processing overstepped" happens. All three have real library IDs and can be checked by ID; they supply listening references, not session files with the stages already separated.

## What to listen for

Compare the mix and master for vocal position, low-end tightness and drum attack. If the vocal moves back or drums flatten, processing has overstepped.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C4", "G4", "E4", "C5"], "label": "Do the parts still separate", "label_en": "Do the parts still separate", "hint": "先听四个音各自的轮廓，再想母带压缩会不会把它们糊成一块", "hint_en": "Hear each note's outline, then ask whether master compression would smear them together"}
```

Hear each note's outline, then ask whether master compression would smear them together. This is a synthesis demo with no real master chain, so it trains attention to whether internal proportions survive. For a real comparison, cut between the processed and bypassed master at matched loudness, or a loudness difference will masquerade as a difference in proportion.

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Drum transients gone | Bus limiter on, compressing while balancing | Remove the bus limiter and redo dynamics in the mix |
| Vocal drifts in and out | Bus compression hiding a balance problem | Fix the mix balance, then switch off bus processing and re-listen |
| Parts blur after mastering | Global compression excessive | Pull back master processing or redo part balance in the mix |
| Track-level problem masked globally | Problem belongs to one instrument | Fix that instrument in the mix, not a global narrow cut |
| The two sides disagree on "good" | Shared reference and brief used? | Fix one reference track and write down the intent |
| Delivered mix rejected | Headroom, depth, rate and bus-processing note | Re-export to spec and complete the note |

## Common misunderstandings

A mastering engineer will not remix for you, and mastering should not repair one track. A maximizer on the mix bus early removes room to judge later. A loud mix is not a finished master.

A further misconception treats mastering as "making it louder". Loudness is one of its goals, but it must be weighed against tonal consistency and delivery specs; chasing loudness at the cost of internal proportion is doing the mix's job in mastering, and doing it more crudely.

## Exercises and acceptance criteria

Run three exercises. First, take a mix and listen with and without a bus limiter, logging changes in drum attack and vocal stability. Second, apply light, medium and heavy global compression to the same passage and hear where four parts go from separate to blurred. Third, write a delivery note for a passage listing headroom, depth, rate and bus processing, and ask someone to check the exported file against it.

The acceptance criteria are these: you can say what each stage solves and why leaving a track-level problem to mastering is less efficient; you can deliver a mix with headroom and no final limiter according to spec; and you can locate a receding vocal, flattened drums and blurred parts respectively in bus processing, excessive global compression and internal proportions. Reach that point and the two stages stop competing over loudness and become a workflow you can hand off.
:::
