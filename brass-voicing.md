---
id: brass-voicing
site: prod
cat: A3
title: 铜管声部排列
title_en: Voicing the Brass Section
summary: 铜管排列先算耐力与音区，再谈和声密度。
summary_en: Brass voicing starts with stamina and register, and only then with harmonic density.
level: standard
tags: [配器, 铜管, 和声, 音区]
tags_en: [orchestration, brass, voicing, register]
alias: [铜管排列, 铜管和声, 铜管配器, brass voicing, brass arrangement]
order: 332
links:
  - "[[glossary:voicing]]"
  - "[[glossary:spacing]]"
  - "[[glossary:tessitura]]"
  - "[[instrument:french-horn]]"
  - "[[instrument:trumpet]]"
  - "[[instrument:trombone]]"
  - "[[instrument:tuba]]"
instances:
  - pdmx-000120 | 科普兰《普通人的号角》，两支圆号、三支小号、两支长号与大号分层，936 个音符以齐奏与对答为主 | Copland's Fanfare for the Common Man, two horns, three trumpets, two trombones and tuba in blocks and answers
  - pdmx-002052 | 里姆斯基-科萨科夫《贵族行列》的铜管改编，小号与低音铜管分占两组通道，可听同族音区的分配 | Rimsky-Korsakov's Procession of the Nobles in a brass arrangement, trumpets and low brass on separate channel groups
  - pdmx-001156 | 维耶尔纳《第一交响曲》，管风琴与两支小号、长号、上低音号叠成铜管层，可听强奏时的平衡 | Vierne's First Symphony, organ with two trumpets, trombone and baritone horn forming the brass layer
sources:
  - Samuel Adler, The Study of Orchestration, W. W. Norton, 铜管声部与平衡章节
  - Philip Farkas, The Art of Brass Playing, Wind Music, 圆号的耐力与音区
  - Nikolay Rimsky-Korsakov, Principles of Orchestration, 铜管和弦的排列
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
铜管写四部和声，最贵的不是音符，是气。一个高音写在错误的位置，整段排练都要重来。

## 先算气，再算音

铜管的耐力按分钟掉。小号在极高音区连续吹八小节，后面整段都会发虚；圆号的长音看着省力，其实最耗嘴唇。写作时把高音留给短句，长音放在中音区，声部之间轮流休息。整段齐奏在谱面上很威风，录到第三遍就散了。

## 四部怎么落

圆号负责中间，小号在上，长号铺中低，大号托底。这不是固定公式，但顺序有理由：圆号的音色能融进木管与弦乐，放在内声部不容易突出来；小号在高音区最有效率，低音区反而单薄；长号强奏时声音宽，写密集和声会糊；大号最好只拿根音，别让它跑旋律。

| 声部 | 常用音区 | 角色 | 常见错误 |
|---|---|---|---|
| 小号 | C4 到 C6 | 顶声部、信号 | 长音留在高音区 |
| 圆号 | C3 到 C5 | 内声部、融合 | 与长号写同度 |
| 长号 | C3 到 F4 | 中低和声 | 低音区写三度叠置 |
| 大号 | C1 到 C3 | 根音、低音 | 写快速旋律 |

表内音区按实际发声音高记。

## 强奏、弱奏与弱音器

强奏时铜管整体容易偏高，三度在低音区容易打架，用八度与五度更稳。弱奏时不要把四支都留在低音区，声音会闷成一团；让圆号或小号带一句，其他声部让开。弱音器改变的不只是音色，还有平衡：加弱音器的小号会更靠前，圆号则退得更远。[[glossary:voicing|声部排列]]要和力度一起想，不能先排和弦再补力度。

## 哪里会坏

四支都写高音、都写长音、都在强奏，结果是谁也听不清。低音区把[[glossary:spacing|间距]]挤得太紧，会变成一片轰鸣；大号写快速音型，音头跟不上。连续演奏超过几分钟，最后一遍的质量通常会低于第一遍；改编时把弦乐的长音原样搬给铜管，往往撑不住。采样铜管的渐强常常只是音量曲线，写太长的渐强会露出接缝。

```audiolab
{"type":"instrument","gm":"Brass Section","synth":"brass","phrase":["C3","G3","C4","E4","G4"],"label":"铜管从低到高的排列","label_en":"A brass chord from bottom to top","hint":"听顶声部是否压过中间，再想真实乐队里谁会先累","hint_en":"Hear whether the top drowns the middle, then think who tires first in a real section"}
```

## 为什么这些判据成立

排列顺序不是习惯，是乐器物理决定的。小号在高音区最省力，低音区却单薄，所以放顶声部；圆号泛音密集、音色能融进木管与弦乐，放在内声部不会突出来；长号强奏时频带宽，密排三度会互相打架，所以铺中低并用八度五度；大号起音慢，只拿根音最稳。耐力按分钟掉：高音连续八小节，后面整段都会发虚；长音看着省力，其实最耗嘴唇。于是先算气、再算音不是修辞，而是排练成本的估算。声部排列要和力度一起想，不能先排和弦再补力度。

```image
{"src":"assets/images/prod-brass-voicing.svg","alt":"铜管声部排列的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Voicing the Brass Section: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先写四件的音区：小号 C4 到 C6，圆号 C3 到 C5，长号 C3 到 F4，大号 C1 到 C3，作为起点；把四行画在同一张谱上，看有没有挤在一条窄带。
2. 分配角色：顶声部给短句，内声部给长音，低声部只给根音；高音连续段起点压到两小节。
3. 选间距：低音区用八度与五度，中高音区才用三度；四件同度是最危险的选择。
4. 定力度：强奏时整体会偏高，三度在低音区容易打架；弱奏时不要让四件都留在低音区，让圆号或小号带一句。
5. 决定弱音器：加弱音器的小号更靠前，圆号退得更远；把它当平衡工具而不是装饰。
6. 听本页 audiolab：低到高 C3、G3、C4、E4、G4，先听顶声部是否压过中间，再想真实乐队里谁先累；把音量匹配后再判断一次。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 排练第三遍散掉 | 连续高音耗尽耐力 | 起点：高音句缩到两小节，插入休止 |
| 低音区轰鸣 | 三度在低音区叠置、间距过紧 | 起点：改八度与五度，或移高一个八度 |
| 大号音头跟不上 | 写了快速旋律 | 起点：只给根音和长音 |
| 圆号与长号同度 | 内声部与中低声部重叠 | 起点：把圆号移高五度或改三度位置 |
| 强奏时音准发飘 | 铜管整体偏高 | 起点：降一档力度，或减掉密集三度 |
| 采样渐强露接缝 | 只是音量曲线 | 起点：缩短渐强，分层触发 |
:::

::: en
The most expensive thing in a four-part brass chord is not the notes; it is the air. Put one high note in the wrong place and the whole rehearsal starts again.

```image
{"src":"assets/images/prod-brass-voicing-en.svg","alt":"铜管声部排列的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Voicing the Brass Section: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Count the breath first

Brass stamina falls by the minute. Eight bars in the extreme high register leave a trumpet weak for the rest of the page, and a long horn note that looks easy costs the most lip. Write high notes in short phrases, keep sustained notes in the middle, and let the parts rest in turn. A continuous tutti looks impressive on paper and falls apart on the third take.

## Placing four parts

Horns take the middle, trumpets the top, trombones the middle-low, and the tuba the floor. It is not a fixed rule, but the order has reasons: the horn blends into woodwind and strings, so an inner part does not stick out; the trumpet is most efficient high up and thin low down; trombones spread wide at loud dynamics, so dense harmony turns muddy; the tuba is better on roots than on melody.

| Part | Register | Role | Common fault |
|---|---|---|---|
| Trumpet | C4 to C6 | Top line, signal | Sustains left high |
| Horn | C3 to C5 | Inner blend | Unison with trombone |
| Trombone | C3 to F4 | Middle-low harmony | Thirds stacked low |
| Tuba | C1 to C3 | Root and bass | Fast melodic writing |

## Loud, soft, muted

At high dynamics brass tends to go sharp, and thirds in the low register fight; octaves and fifths hold better. At low dynamics, do not leave all four parts in the basement or the sound turns into a mutter. Let a horn or trumpet lead a phrase while the others step back. Mutes change balance as well as colour: a muted trumpet moves forward, a muted horn moves back. Think about voicing and dynamics together rather than adding markings afterwards.

## Where it breaks

Four parts all high, all sustained and all loud means nobody is heard. Pack the low register too tightly and it becomes a roar; give the tuba a fast figure and the attack lags. After several minutes of continuous playing, the last take is usually weaker than the first; lifting string sustains straight into the brass often does not survive. Sampled brass crescendos are often just volume curves, and a long one exposes the seam.

```audiolab
{"type": "instrument", "gm": "Brass Section", "synth": "brass", "phrase": ["C3", "G3", "C4", "E4", "G4"], "label": "A brass chord from bottom to top", "label_en": "A brass chord from bottom to top", "hint": "Hear whether the top drowns the middle, then think who tires first in a real section", "hint_en": "Hear whether the top drowns the middle, then think who tires first in a real section"}
```

## Walkthrough

1. Write the four registers as starting points: trumpet C4 to C6, horn C3 to C5, trombone C3 to F4, tuba C1 to C3; draw them on one stave and look for a narrow band.
2. Assign roles: short phrases to the top, long notes to the inner parts, roots only to the bottom; keep unbroken high passages under two bars as a starting point.
3. Choose spacing: octaves and fifths low down, thirds only in the middle-high; unison across four parts is the most dangerous choice.
4. Set dynamics: brass tends sharp when loud and low thirds fight, so thin them; at soft levels do not leave all four in the basement, let the horn or a trumpet lead.
5. Decide mutes: a muted trumpet moves forward, a muted horn moves back, so treat mutes as a balance tool rather than decoration.
6. Hear the audiolab: C3, G3, C4, E4, G4 bottom to top; ask whether the top drowns the middle, then who tires first in a real section, and judge again after matching levels.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| Falls apart on take three | Continuous high notes spent stamina | Starting point: cut high phrases to two bars with rests |
| Low register roars | Low thirds stacked, spacing too tight | Starting point: use octaves and fifths, or move up an octave |
| Tuba attack lags | Fast melodic writing | Starting point: roots and long notes only |
| Horn and tuba in unison | Inner and middle-low parts overlap | Starting point: move the horn up a fifth or to a third position |
| Pitch drifts when loud | Brass tends sharp | Starting point: drop one dynamic or thin the thirds |
| Sampled crescendo shows its seam | Only a volume curve | Starting point: shorten it and trigger layers |

## Exercises and acceptance criteria

Exercise one: allocate an eight-bar four-part chord using the register table, marking high notes and rests for each part. Pass: no part stays high for more than two bars. Exercise two: write the same chord twice, once with low thirds and once with octaves and fifths, and say which reads more clearly. Pass: you explain it through spacing. Exercise three: move a string sustain straight into brass and write two things that break. Pass: you name at least stamina and attack. Pass all three and you are reading voicing as a checkable table.
:::
