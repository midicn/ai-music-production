---
id: midi-quantize-notes
site: prod
cat: B1
title: 录制量化的取舍
title_en: The Cost of Quantizing
summary: 量化修的是时间，代价是演奏的微差；先决定哪里必须对齐。
summary_en: Quantizing fixes timing at the cost of performance nuance, so decide first what must sit on the grid.
level: standard
tags: [MIDI, 量化, 律动, 演奏]
tags_en: [MIDI, quantize, groove, performance]
alias: [量化, 录制量化, 音符量化, 对齐网格, quantize, quantizing]
order: 341
links:
  - "[[glossary:rubato]]"
  - "[[glossary:tempo]]"
  - "[[glossary:velocity]]"
instances:
  - atepp-000004 | 斯克里亚宾《练习曲》Op.8 之十，霍洛维茨的演奏，可听同一动机每次落点的差别 | Scriabin's Etude Op.8 No.10 played by Horowitz, with each return of the motive placed differently
  - atepp-000005 | 同一首的阿什肯纳齐版本，可与前一版对照句尾收束的时间 | The same etude by Ashkenazy, useful for comparing where phrases end
  - atepp-000006 | 同一首的索科洛夫版本，同一和弦在不同演奏者手里落点不同 | A third reading by Sokolov, where the same chords land in different places
sources:
  - https://www.ableton.com/en/live-manual/11/editing-midi-notes-and-velocities/
  - Ableton Live Reference Manual, 量化 MIDI 音符与 groove
  - Apple Logic Pro User Guide, 量化与时间校正
  - Steinberg Cubase Operation Manual, 量化面板与迭代量化
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
一段听起来不齐的钢琴，量化到十六分音符后往往不是齐了，而是死了。量化修的是时间，代价是演奏的微差，所以真正要先决定的不是强度设多少，而是哪里必须对齐、哪里必须保留。

## 读者前提与学习目标：是什么与为什么

读者需要知道音符有起点与终点、网格是最小时间单位、力度与时间是两类独立数据，用过任意音序器的量化面板即可。这里的「是什么」是把音符起点向网格靠拢的一种编辑，强度决定靠拢多少；「为什么」要单独讲，因为不齐有三种来源，只有一种该被对齐，其余两种要么保留要么补偿。读完应能回答：量化是什么、为什么不能一律推到网格、怎么听出来微差被抹掉、哪里容易错。四问答完，才知道什么时候不该点那个按钮。

## 先分清不齐的三种来源

不齐有三种：演奏本身的时间差、录音链路的延迟、编辑时误拖的音符。前两种要保留或补偿，第三种才该对齐。把所有音都推到网格上，等于把三种问题当成一种处理。先听一遍，标出哪几拍是真的错，再决定量化范围。演奏本身的提前与推迟属于表达，尤其是装饰音与句尾收束；链路延迟通常表现为整体偏移，应到延迟设置里处理；误拖的音符往往是孤立的一两个，局部修比全曲量化更合适。把三种来源分开写进记录，后面才不会反复回滚。

## 网格与强度

网格决定最小单位，强度决定往格子上靠多少。八分网格适合铺底与长音，十六分适合快速音型，三连音段落要用三连音网格。强度不必百分之百：六十到八十之间，听感还在演奏者手里。先确认量化作用于起点、终点还是两者；终点量化会改变音符长度。踏板等控制器是否随动取决于软件与编辑设置，应在处理后逐项检查。

| 素材 | 网格 | 强度 | 备注 |
|---|---|---|---|
| 贝斯与底鼓 | 十六分 | 九十到一百 | 先对齐重音 |
| 节奏吉他 | 十六分 | 七十到八十五 | 保留扫弦先后 |
| 钢琴伴奏 | 八分 | 五十到七十 | 旋律轨不动 |
| 独奏 rubato | 不对齐 | 零 | 只修明显错音 |
| 鼓的轻击 | 十六分三连 | 三十到五十 | 别压成平均 |

表中数值是起点而非定规，最终要回到耳朵判断。网格选错比强度选错更难补救：十六分网格套在三连音上，会把音移到根本不存在的位置。

## 哪些素材不该硬量化

独奏的 [[glossary:rubato|rubato]]、装饰音、吉他扫弦、竖琴琶音，这些时间差就是表情。把它们对齐，听起来会像自动伴奏。鼓的轻击也一样：轻轻提前的半拍是律动，不是错误。[[glossary:tempo|速度]]自由的段落，网格本身就不成立。还有一种容易忽略的素材是长音的进入，若它故意晚于伴奏以制造呼吸感，硬量化会把这层对比抹平。判断原则很简单：如果时间差本身携带信息，就不要对齐；只有当时间差来自误操作时才动手。

## 保留微差的做法

先复制一轨，再在副本上量化；用强度而不是硬对齐；对手工修过的段落做局部量化，不要全曲套用。需要统一律动时，从一段演奏里提取 groove 再套到别的轨上，比统一网格自然。量化完把副本静音留着，下一次改版还能找回原来的时间。还可以把量化拆成几步：先只对齐重音，再逐步处理次要音符，每步都听一次。这样一旦听感变死，就能退回上一步而不是从头再来。原始时间信息一旦覆盖就无法恢复，[[glossary:velocity|力度]]可以事后补，时间不行。

## 过度量化会坏在哪

十六分网格套在三连音上，会把音移到错误位置；强度拉满后，重音的位置被网格改写，句子没有方向；控制器与音符分开处理，踏板会和手的落点错开。最麻烦的是不可逆：量化后直接保存，原始时间信息就没了。听感上的坏处更具体：所有音等距之后，推动感消失，段落像被尺子量过；重音落在网格上而不是演奏者强调的位置，强弱关系被重写；踏板的落下与抬起点不再对应手的动作，尾音变得整齐而僵硬。这些问题在单独听一条轨时未必明显，和其余声部合起来才暴露。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4","E4"],"label":"一条完全对齐的动机","label_en":"A motive lined up exactly","hint":"这条动机每个音都等距，量化到网格后大致如此；再想演奏里的微小提前与推迟去了哪里","hint_en":"Every note here is evenly spaced, much like a hard-quantized part; then ask where the tiny early and late notes went"}
```

```image
{"src":"assets/images/prod-midi-quantize-notes.svg","alt":"录制量化的取舍的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Cost of Quantizing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

先复制原轨并命名，把原件静音留底。再完整听一遍，标出疑似误拖的一两个音，以及其他落点是否属于表达。然后选择网格：三连音段落用三连音网格，快速音型才用十六分，铺底用八分。接着设强度，从六十到八十的区间起步，别一上来拉满。然后确认量化作用对象是起点还是包含终点，检查踏板等控制器是否随动。处理完立即与原轨交替播放，比较句子方向与重音位置。最后保存时保留副本，别把原件覆盖掉。每一步都留下一个可回退的版本。

## 具体案例

库里的 atepp-000004 是斯克里亚宾《练习曲》Op.8 之十的霍洛维茨演奏，可听同一动机每次落点的差别；atepp-000005 是同一首的阿什肯纳齐版本，可对照句尾收束的时间；atepp-000006 是索科洛夫版本，同一和弦在不同演奏者手里落点不同。三份放在一起，就能看出「不齐」里有多少是表达：同一和弦在不同人手里根本不该落在同一位置。把这些版本当作听辨训练，而不是拿来做量化前后的对比素材；具体落点以实际解析为准，这里只示范怎样识别表达与误差。

## 失败案例与排查

处理完发现不对时，按现象回查，别继续叠加量化。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 三连音变成错位音符 | 用了十六分网格 | 段落是否含三连音 | 改用三连音网格重做 |
| 句子没有方向 | 强度拉满 | 重音是否被网格改写 | 降回六十到八十区间 |
| 踏板与手错开 | 控制器未随动 | CC 是否被一起处理 | 重做并勾选控制器 |
| 音符长度变了 | 终点也被量化 | 量化对象是否含终点 | 只量化起点 |
| 改不回原样 | 覆盖了原件 | 是否留有静音副本 | 从副本恢复 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从听辨开始：找一段有 rubato 的录音，先不看数据，说出哪几个落点属于表达；再对照三个不同演奏者的版本，确认自己能把「表达」与「误拖」分开。第二步是操作：在副本上分别用六十分强度与一百分强度量化同一段，盲听后指出哪一份还像演奏。验收标准写具体：能说出三种不齐的来源，能解释为什么终点量化会改变长度，能说明强度区间的起点含义。哪里容易错，就错在把表达当误差、把网格当万能、把副本删掉；这三点说清，本条即达标。
:::

::: en
A piano take that sounds unsteady rarely becomes steady after quantizing to sixteenths; it becomes lifeless. Quantizing fixes time at the cost of nuance, so the first decision is not how much strength to use but which notes must sit on the grid and which must not.

```image
{"src":"assets/images/prod-midi-quantize-notes-en.svg","alt":"录制量化的取舍的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Cost of Quantizing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should know notes have starts and ends, a grid is the smallest time unit, and velocity is separate from timing; any sequencer's quantize panel is enough experience. The "what" is an edit that moves note starts toward the grid, with strength deciding how far. The "why" needs its own space because unsteadiness has three sources and only one should be aligned — the other two must be preserved or compensated. By the end you should answer: what quantizing is, why notes cannot all be pushed to the grid, how to hear nuance being erased, and where mistakes hide. All four tell you when not to press the button.

## Three sources of unsteadiness

Timing can be off for three reasons: the performance itself, latency in the recording chain, or a note dragged by mistake while editing. The first two should be kept or compensated; only the third should be aligned. Pushing every note onto the grid treats all three as one problem. Listen once and mark the beats that are actually wrong before choosing a range. A performer's early and late entries are expression, especially in grace notes and phrase endings; chain latency shows up as a global offset and belongs in latency settings; a mistakenly dragged note is usually isolated, so a local fix beats whole-song quantizing. Record which source applies before changing anything.

## Grid and strength

The grid sets the smallest unit, strength sets how far notes move toward it. Eighths suit pads and sustains, sixteenths suit fast figures, and triplet passages need a triplet grid. Strength does not have to be 100 percent; between sixty and eighty the performance still feels played. Check whether the command targets starts, ends or both: end quantization changes note lengths. Whether controllers follow depends on the software and editing settings, so inspect pedal timing after the operation.

| Material | Grid | Strength | Note |
|---|---|---|---|
| Bass and kick | Sixteenths | 90 to 100 | Align accents first |
| Rhythm guitar | Sixteenths | 70 to 85 | Keep the strum order |
| Piano accompaniment | Eighths | 50 to 70 | Leave the melody alone |
| Rubato solo | None | 0 | Fix only clear mistakes |
| Drum ghost notes | Sixteenth triplets | 30 to 50 | Do not flatten them |

These figures are starting points, not rules — return to the ear for the final judgement. A wrong grid is harder to undo than a wrong strength: a sixteenth grid over triplets moves notes to positions that do not exist.

## What not to quantize

Rubato solos, grace notes, guitar strums and harp arpeggios carry expression in their timing. Align them and the result sounds like a backing track. Drum ghost notes work the same way: a touch early is groove, not error. In a passage with free tempo, the grid itself does not apply. Another easily missed case is a long note entering deliberately late against the accompaniment to create a breath — hard quantizing erases that contrast. The rule is simple: if the timing carries information, leave it; only correct timing that came from a mistake.

## Keeping the nuance

Duplicate the track and quantize the copy; use strength instead of hard alignment; quantize locally where you edited by hand rather than across the whole song. When a shared feel is needed, extract the groove from one performance and apply it to the others, which sounds more natural than one grid for everything. Mute the copy and keep it, so the next revision can recover the original timing. You can also split the operation: align accents first, then secondary notes, listening after each step. Once the feel dies you can step back instead of starting over. Original timing cannot be recovered once overwritten; velocity can be fixed later, time cannot.

## Where over-quantizing breaks

A sixteenth grid over triplets moves notes to the wrong place. Full strength lets the grid rewrite the accents and the phrase loses direction. Treating controllers separately from notes leaves the pedal out of step with the hand. The worst part is that it is irreversible: save after quantizing and the original timing is gone. The audible damage is specific: once every note is evenly spaced, forward motion disappears and the passage sounds measured; accents land on the grid rather than where the player stressed them; pedal down and up no longer match the hand, so tails become tidy and stiff. These faults may hide on a solo track and only appear with the rest of the arrangement.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "D4", "E4", "G4", "E4"], "label": "A motive lined up exactly", "label_en": "A motive lined up exactly", "hint": "Every note here is evenly spaced, much like a hard-quantized part; then ask where the tiny early and late notes went", "hint_en": "Every note here is evenly spaced, much like a hard-quantized part; then ask where the tiny early and late notes went"}
```

## Executable steps

Duplicate the original track, name it, and mute the original as a backup. Listen through once and mark the one or two notes that seem dragged, noting whether other placements are expressive. Choose the grid: triplet grid for triplet passages, sixteenths only for fast figures, eighths for pads. Set strength from the sixty-to-eighty range to start; never begin at maximum. Confirm whether the operation targets starts or includes ends, and whether controllers follow. Compare the processed track against the original alternately, focusing on phrase direction and accent position. Save with the copy intact; never overwrite the original. Keep a fall-back version at each step.

## A concrete case

In the library, atepp-000004 is Horowitz playing Scriabin's Etude Op.8 No.10, where each return of the motive is placed differently; atepp-000005 is Ashkenazy's reading of the same piece, useful for comparing where phrases end; atepp-000006 is Sokolov's, with the same chords landing in different places. Together they show how much of "unsteadiness" is expression: the same chord should not land identically for different players. Use these as ear-training material rather than before/after quantizing examples. Verify placements by parsing; these entries only model how to separate expression from error.

## Failure cases and checks

If the result sounds wrong, work back by symptom instead of layering more quantizing.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Triplets become misplaced notes | Sixteenth grid used | Does the passage contain triplets | Redo with a triplet grid |
| Phrase loses direction | Strength at maximum | Were accents rewritten by the grid | Drop back to 60–80 |
| Pedal and hand drift apart | Controllers not included | Was CC processed too | Redo with controllers enabled |
| Note lengths changed | Ends were quantized | Does the target include ends | Quantize starts only |
| Original cannot be restored | Original overwritten | Is there a muted copy | Recover from the copy |

## Exercises and acceptance: how to hear it and where it goes wrong

Start by ear: find a rubato recording and, without looking at data, name which placements are expressive; then compare three performers' versions and confirm you can separate expression from a dragged note. Next, operate: quantize one passage twice on copies at sixty and one hundred strength, then identify blind which still sounds played. Acceptance is concrete: you can name the three sources of unsteadiness, explain why end quantizing changes length, and state what the strength range starts from. The places to go wrong are treating expression as error, grids as universal, and deleting the backup. Get those three right and this entry is learned.
:::
