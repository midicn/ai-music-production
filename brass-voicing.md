---
id: brass-voicing
site: prod
cat: A3
title: 铜管声部排列
title_en: Voicing the Brass Section
summary: 铜管排列先算耐力与音区，再谈和声密度。
summary_en: Brass voicing starts with stamina and register, and only then with harmonic density.
level: core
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
  - "https://en.wikipedia.org/wiki/Special:Search?search=Voicing%20the%20Brass%20Section · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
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

## 读者前提与学习目标：这是什么

前提：你能读出四部和弦，知道实际发声音高与记谱音高的差别。学完要能用一张表判断铜管四部能不能站稳：谁在顶、谁在内、谁托底，以及这段能连续吹多久。下文的音区按实际发声音高记，全部是起点；圆号是移调乐器，落笔前先换算。四要素在这里对应四件事：是什么指声部排列本身，为什么指耐力与泛音的约束，怎么听出来靠本页 audiolab，哪里容易错在末尾表里逐条排查。

## 为什么这些判据成立

排列顺序不是习惯，是乐器物理决定的。小号在高音区最省力，低音区却单薄，所以放顶声部；圆号泛音密集、音色能融进木管与弦乐，放在内声部不会突出来；长号强奏时频带宽，密排三度会互相打架，所以铺中低并用八度五度；大号起音慢，只拿根音最稳。耐力按分钟掉：高音连续八小节，后面整段都会发虚；长音看着省力，其实最耗嘴唇。于是先算气、再算音不是修辞，而是排练成本的估算。声部排列要和力度一起想，不能先排和弦再补力度。

```image
{"src":"assets/images/prod-brass-voicing.svg","alt":"铜管声部排列的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Voicing the Brass Section: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先写四件的音区：小号 C4 到 C6，圆号 C3 到 C5，长号 C3 到 F4，大号 C1 到 C3，作为起点；把四行画在同一张谱上，看有没有挤在一条窄带。
2. 分配角色：顶声部给短句，内声部给长音，低声部只给根音；高音连续段起点压到两小节。
3. 选间距：低音区用八度与五度，中高音区才用三度；四件同度是最危险的选择。
4. 定力度：强奏时整体会偏高，三度在低音区容易打架；弱奏时不要让四件都留在低音区，让圆号或小号带一句。
5. 决定弱音器：加弱音器的小号更靠前，圆号退得更远；把它当平衡工具而不是装饰。
6. 听本页 audiolab：低到高 C3、G3、C4、E4、G4，先听顶声部是否压过中间，再想真实乐队里谁先累；把音量匹配后再判断一次。

## 具体案例

示例一：一首八小节号角。起点写法是小号承担第 1、2 与第 5、6 小节的高音短句，圆号贯穿长音，长号在中间给五度，大号每小节只给根音；第 3、4 小节让小号休止，音色由圆号接手。示例二：强奏段落。四件都写高音、都写长音、都在强奏，结果是谁也听不清；改成两件高音短句加两件低音长音，能量仍在但轮廓回来。示例三：弱音器段落。先决定谁在前景，再给小号加弱音器让它靠前，圆号保持开放音色自然后退；如果先加弱音器再想平衡，通常要重写力度。三例的共同点是：排列、间距与力度必须在同一轮里决定。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 排练第三遍散掉 | 连续高音耗尽耐力 | 起点：高音句缩到两小节，插入休止 |
| 低音区轰鸣 | 三度在低音区叠置、间距过紧 | 起点：改八度与五度，或移高一个八度 |
| 大号音头跟不上 | 写了快速旋律 | 起点：只给根音和长音 |
| 圆号与长号同度 | 内声部与中低声部重叠 | 起点：把圆号移高五度或改三度位置 |
| 强奏时音准发飘 | 铜管整体偏高 | 起点：降一档力度，或减掉密集三度 |
| 采样渐强露接缝 | 只是音量曲线 | 起点：缩短渐强，分层触发 |

## 练习与验收标准

练习一：把一条八小节四部和声按上面的音区表分配，标出每件的高音位置与休息拍。验收：没有一件连续高音超过两小节。练习二：同一个和弦分别用低音区三度与八度五度写两版，听后说出哪版更清楚。验收：能用间距解释判断。练习三：把一段弦乐长音原样搬给铜管，写出会坏的两处。验收：至少指出耐力与音头两处。三项全过，才说明你把排列当成了一张可核查的表。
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

## Prerequisites and learning goals: what this is

You can read a four-part chord and you know the difference between written and sounding pitch. By the end you should use one table to decide whether a brass chord will stand: who is on top, who sits inside, who holds the floor, and how long the passage can last. Registers below are sounding pitch and every number is a starting point; the horn transposes, so convert before writing. The four signals map to four questions: what voicing is, why stamina and the harmonic series constrain it, how to hear it in the audiolab, and where it goes wrong in the table at the end.

## Why these criteria hold

The order is not habit, it is instrument physics. The trumpet is most efficient high up and thin low down, so it takes the top. The horn has dense partials and blends into woodwind and strings, so an inner part will not stick out. Trombones spread wide at loud dynamics, so stacked low thirds fight, and they take the middle-low with octaves and fifths. The tuba speaks slowly and is steadiest on roots. Stamina falls by the minute: eight bars of high notes leave the rest of the page weak, and a long note that looks easy costs the most lip. Counting the breath before the notes is therefore an estimate of rehearsal cost. Voicing and dynamics belong to the same decision; adding markings after the chord is written is too late.

## Executable steps: how to hear it

1. Write the four registers as starting points: trumpet C4 to C6, horn C3 to C5, trombone C3 to F4, tuba C1 to C3; draw them on one stave and look for a narrow band.
2. Assign roles: short phrases to the top, long notes to the inner parts, roots only to the bottom; keep unbroken high passages under two bars as a starting point.
3. Choose spacing: octaves and fifths low down, thirds only in the middle-high; unison across four parts is the most dangerous choice.
4. Set dynamics: brass tends sharp when loud and low thirds fight, so thin them; at soft levels do not leave all four in the basement, let the horn or a trumpet lead.
5. Decide mutes: a muted trumpet moves forward, a muted horn moves back, so treat mutes as a balance tool rather than decoration.
6. Hear the audiolab: C3, G3, C4, E4, G4 bottom to top; ask whether the top drowns the middle, then who tires first in a real section, and judge again after matching levels.

## A concrete case

Case one, an eight-bar fanfare. Starting point: the trumpet takes high short phrases in bars 1, 2, 5 and 6, the horn holds long notes, the trombone supplies a fifth in the middle, and the tuba gives only roots; bars 3 and 4 rest the trumpet and hand the colour to the horn. Case two, a loud passage: all four high, all sustained, all loud, and nobody is heard; rewrite as two high short phrases over two low sustained lines, and the energy stays while the contour returns. Case three, a muted passage: decide who is in front first, then mute the trumpet to bring it forward while the open horn naturally recedes. If you add the mute first and balance afterwards, you usually have to rewrite the dynamics. All three cases share one rule: voicing, spacing and dynamics are decided in the same pass.

## Failure cases and troubleshooting: where it goes wrong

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
