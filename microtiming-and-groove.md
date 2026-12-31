---
id: microtiming-and-groove
site: prod
cat: B2
title: 微时序与律动
title_en: Microtiming and Groove
summary: 音符不必落在整格上，几毫秒的前后推拉决定律动的手感。
summary_en: Notes need not sit on exact grid lines; a few milliseconds of push and pull decide how a groove feels.
level: core
tags: [微时序, 律动, 摇摆, 量化]
tags_en: [microtiming, groove, swing, quantisation]
alias: [微时序, 律动, 摇摆感, microtiming, groove]
links:
  - "[[glossary:tempo]]"
  - "[[glossary:velocity]]"
  - "[[glossary:daw]]"
instances:
  - groove-000000 | 138 BPM 放克鼓组，军鼓比网格稍晚、踩镲稍早，律动才有推力（C1）
  - groove-000005 | 87 BPM 嘻哈鼓组，底鼓与采样切片的错位是风格的来源（C1）
  - thesession-005995 | 吉普赛风格曲调，装饰音在拍前抢进，听的是弹性而不是整齐（C1）
sources:
  - 摇摆比例与微时序的测量方法，参考节奏研究公开资料。
  - 鼓组时值与律动的关系；制作实践惯例是主要依据。
  - "https://en.wikipedia.org/wiki/Special:Search?search=Microtiming%20and%20Groove · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
把鼓组全部量化到网格，听起来干净却没有劲；把演奏原样保留，又可能散得合不拢。区别常在几毫秒：军鼓稍微落后、踩镲稍微提前、贝斯与底鼓咬合的方式，决定了这段律动是推着走还是拖着走。

## 读者前提与学习目标

读这一条前，应已知道网格量化做什么，也听过摇摆感。不必会打鼓，但要能听出同一段鼓组在「全部对齐」和「保留偏移」两种版本里的区别。读完应能做到：说清微时序为什么不是错误；按乐器决定量化哪些、保留哪些；在复制段落时连同微时序一起复制，避免段落之间接不上。相关术语可回查 [[glossary:tempo]] 与 [[glossary:velocity]]。

## 门槛

把鼓组全部量化到网格，听起来干净却没有劲；把演奏原样保留，又可能散得合不拢。区别常在几毫秒：军鼓稍微落后、踩镲稍微提前、贝斯与底鼓咬合的方式，决定了这段律动是推着走还是拖着走。

这条门槛不是绝对界线，而是随风格移动：放克要靠稍晚的军鼓制造推力，嘻哈可以让底鼓与切片错位形成摇摆，吉普赛曲调则靠装饰音抢拍制造弹性。同一套量化设置不可能同时适合这三种情形，所以先定风格再定参数，顺序不能反。

## 原因

人耳对时间差的辨别在毫秒级，几毫秒的偏移就能改变律动的感觉。摇摆是把八分音符的后半拍往后推，推的比例从均分到三连音不等。不同乐器对时间的处理不同：鼓组里底鼓常在拍上，军鼓略后，踩镲略前；贝斯跟底鼓咬合，吉他扫弦可以稍早。量化把偏移抹平，也抹掉了风格。

摇摆比例不是一个固定值：从均分到三连音之间是一条连续线，不同风格落在不同位置。一律套三连音，会把本该轻摇的段落变成拖沓。同样，军鼓略后与踩镲略前是两种相反方向的偏移，它们共同制造张力；如果只把军鼓量化对齐，张力就少了一半。理解这一点，才能明白为什么「只量化底鼓」常常比「全量化」更有效。

```image
{"src":"assets/images/prod-microtiming-and-groove.svg","alt":"微时序与律动的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Microtiming and Groove: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先完整保留原始演奏，做一份不做任何量化的备份。
2. 听一遍，标出真正出错的音和故意的偏移，不要把两者一起处理。
3. 只量化明显出错的音，起点可设为一次只处理一件乐器。
4. 鼓组先只量化底鼓，保留军鼓与踩镲的手感，再听推力是否还在。
5. 用摇摆量化时选合适的比例，从均分到三连音之间试几个起点，不一刀切。
6. 贝斯与底鼓对齐，但保留细微时间差以增加厚度。
7. 复制段落时连同微时序一起复制，最后整段听一遍，检查段落之间是否接得上。

## 怎么绕过去

先保留原始演奏，再局部量化：只量化明显出错的音，保留有意的偏移。用摇摆量化时选合适的比例，别一律套三连音。鼓组可以只量化底鼓，保留军鼓与踩镲的手感。贝斯与底鼓对齐，但保留细微的时间差以增加厚度。复制段落时连同微时序一起复制。过度对齐会让节奏失去人味，过度保留又会让段落之间接不上。

「连同微时序一起复制」常被忽略：如果只复制音符而重置了时间偏移，第二遍段落会突然变整齐，听感上像换了一个演奏者。反过来，如果原始演奏的偏移本身不稳定，复制它也会把不稳定带到每一遍。因此复制前要先判断这份微时序是否值得保留。

## 具体案例

groove-000000 是 138 BPM 的放克鼓组，军鼓比网格稍晚、踩镲稍早，律动才有推力；它适合用来验证「只量化底鼓」的做法，听军鼓的偏移被抹平后推力是否消失。groove-000005 是 87 BPM 的嘻哈鼓组，底鼓与采样切片的错位是风格的来源，可用来听量化会把风格抹掉多少。

thesession-005995 是吉普赛风格曲调，装饰音在拍前抢进，听的是弹性而不是整齐，适合练习「不要把所有音都对齐」。三条素材都在库中有真实 ID，可按 ID 检索核对；它们提供的是节奏参照，不是已经做过量化的工程文件。

## 听这几处

在放克鼓组里听军鼓略后带来的推力，在嘻哈鼓组里听底鼓与切片错位形成的摇摆，在吉普赛曲调里听装饰音抢拍的弹性。律动的差别不在音符本身，而在它们落下的时刻。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":138,"label":"推着走的十六分","label_en":"Sixteenths with forward lean","hint":"重音稍早一点会显得急，稍晚一点会显得拖，听两种的差别","hint_en":"Nudge accents earlier and the groove hurries; later and it drags; hear the difference"}
```

重音稍早一点会显得急，稍晚一点会显得拖，听两种的差别。这段演示把偏移的方向单独拿出来，练的是对几毫秒差异的注意。真实制作里，偏移往往藏在一件乐器里，因此听的时候先单听军鼓或踩镲，再听整体，否则会被其他声部带偏。

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 全量化后没有推力 | 军鼓与踩镲的偏移是否被抹平 | 只量化底鼓，恢复军鼓略后、踩镲略前 |
| 摇摆像拖沓 | 摇摆比例是否一律套三连音 | 在均分到三连音之间试几个起点 |
| 段落之间接不上 | 复制时是否重置了微时序 | 连同微时序一起复制 |
| 贝斯与底鼓脱节 | 两者是否对齐、时间差是否过大 | 对齐底鼓与贝斯，保留细微差异 |
| 节奏显得急躁 | 重音是否普遍偏早 | 把重音稍后移，重听推力 |
| 律动散得合不拢 | 是否过度保留原始演奏 | 只量化明显出错的音 |

## 常见误解

第一个误解是量化等于修正。实际上量化同时修正错误与抹掉风格，所以必须先分清哪些偏移是故意的。第二个误解是摇摆等于三连音，实际上从均分到三连音之间是一个连续范围，选哪一点取决于风格。第三个误解是微时序只在鼓组里存在，实际上贝斯、吉他与装饰音都携带微时序，影响的是整段律动。

## 练习与验收标准

做三个练习。第一，取一段鼓组，分别做全量化、只量化底鼓、不量化三版，听哪一版还有推力。第二，在同一段上试三个摇摆比例，从接近均分到接近三连音，记录哪一版最贴合风格。第三，复制一个段落两次，一次连同微时序复制、一次重置微时序，听段落之间是否接得上。

验收标准是：能说清微时序为什么不是错误、量化会同时抹掉什么；能按乐器决定量化哪些、保留哪些，并解释为什么只量化底鼓常常有效；遇到没有推力、摇摆拖沓或段落接不上，能分别定位到偏移被抹平、比例选择不当与微时序未复制。做到这三点，律动就从「凭感觉」变成了可逐项调节的参数。
:::

::: en
Quantise a drum kit fully to the grid and it sounds clean but has no push; leave the take untouched and it may fall apart. The difference often lies in a few milliseconds: a snare slightly late, a hi-hat slightly early, the way bass locks with kick. That is what makes a groove drive or drag.

## Reader prerequisites and learning goals

Before reading, know what grid quantisation does and have heard a swing feel. You need not play drums, but you should be able to hear the difference between a fully aligned version of a passage and one that keeps its offsets. By the end you should be able to: say why microtiming is not an error; decide per instrument what to quantise and what to keep; and copy microtiming along with duplicated sections so they still connect. Revisit [[glossary:tempo]] and [[glossary:velocity]] for terminology.

## The threshold

Quantise a drum kit fully to the grid and it sounds clean but has no push; leave the take untouched and it may fall apart. The difference often lies in a few milliseconds: a snare slightly late, a hi-hat slightly early, the way bass locks with kick. That is what makes a groove drive or drag.

This threshold is not a fixed line but moves with style. Funk relies on a slightly late snare for push, hip-hop may let the kick and sliced samples lean against each other, and a gypsy tune gets elasticity from ornaments arriving early. No single quantisation setting suits all three, so choose the style before the parameters — the order cannot be reversed.

## The reason

The ear resolves timing differences in the millisecond range, so a tiny offset changes how a groove feels. Swing pushes the second eighth of each pair later, anywhere from even to triplet feel. Instruments relate to time differently: in a kit the kick usually sits on the beat, the snare a touch behind and the hi-hat a touch ahead; bass locks to kick while guitar strums may lead. Quantisation erases offsets, and with them the style.

Swing ratio is not a single value: from even to triplet is a continuum and styles sit at different points. Applying triplets everywhere turns a lightly swinging passage into a shuffle. Likewise a late snare and an early hi-hat are offsets in opposite directions that together create tension; quantising the snare alone removes half of it. That is why quantising only the kick often works better than quantising everything.

## Actionable steps

1. Keep the original take intact and make a backup with no quantisation at all.
2. Listen once and mark notes that are genuinely wrong separately from deliberate offsets; do not process both together.
3. Quantise only obviously wrong notes, starting with just one instrument at a time.
4. On drums, quantise only the kick and leave the snare and hats alone, then check whether the push survives.
5. With swing quantisation try several ratios between even and triplet rather than one fixed choice.
6. Align bass to kick but keep a small difference for weight.
7. Copy microtiming along with duplicated sections, then listen end to end for gaps between sections.

```image
{"src":"assets/images/prod-microtiming-and-groove-en.svg","alt":"微时序与律动的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Microtiming and Groove: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to get around it

Keep the original take and quantise selectively, fixing obvious errors while preserving deliberate offsets. Choose a swing ratio that fits rather than applying triplets everywhere. On drums, quantise only the kick and leave the snare and hats alone. Align bass to kick but keep a small difference for weight. Copy microtiming along with duplicated sections. Over-alignment kills the human feel, while over-preservation makes sections fail to connect.

"Copy along with microtiming" is often overlooked: if you copy notes but reset the offsets, the second section suddenly becomes too even and sounds like a different player. Conversely, if the original offsets are unstable, copying them carries that instability into every pass. So decide whether the microtiming is worth keeping before duplicating it.

## Concrete cases

groove-000000 is a 138 BPM funk kit whose snare sits slightly behind the grid and hi-hat slightly ahead — that is where the push comes from. It suits testing "quantise only the kick" by hearing whether the drive disappears when the snare's offset is erased. groove-000005 is an 87 BPM hip-hop kit whose kick and sliced samples lean against each other, useful for hearing how much style quantisation removes.

thesession-005995 is a gypsy-style tune whose ornaments arrive before the beat, valuing elasticity over evenness, a good case for "do not align every note". All three have real library IDs and can be checked by ID; they supply rhythmic references, not session files with quantisation already applied.

## Listen to these

On the funk kit, the push from a slightly late snare; on the hip-hop kit, the sway from kick against sliced samples; on the gypsy tune, the snap of ornaments landing early. The difference is not in the notes but in the moment they land.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":138,"label":"Sixteenths with forward lean","label_en":"Sixteenths with forward lean","hint":"Nudge accents earlier and the groove hurries; later and it drags; hear the difference","hint_en":"Nudge accents earlier and the groove hurries; later and it drags; hear the difference"}
```

Nudge accents earlier and the groove hurries; later and it drags; hear the difference. This demo isolates the direction of the offset to train attention to a few milliseconds. In real production offsets hide inside one instrument, so listen to the snare or hi-hat alone first, then the whole kit, or the other parts will pull your ear away.

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| No push after full quantisation | Snare and hat offsets erased? | Quantise only the kick; restore late snare and early hats |
| Swing feels like a shuffle | Triplets applied everywhere | Try several ratios between even and triplet |
| Sections fail to connect | Microtiming reset when copied | Copy the microtiming along with the notes |
| Bass and kick come apart | Alignment lost, offset too large | Align bass to kick, keep a small difference |
| Rhythm feels hurried | Accents generally early | Move accents slightly later and re-listen for push |
| Groove falls apart | Original take kept untouched | Quantise only the clearly wrong notes |

## Common misconceptions

The first is that quantisation equals correction. In fact it corrects errors and erases style at the same time, so deliberate offsets must be identified first. The second is that swing equals triplets, whereas the range from even to triplet is continuous and the point depends on style. The third is that microtiming only exists in drums; bass, guitar and ornaments all carry it, and it affects the whole groove.

## Exercises and acceptance criteria

Run three exercises. First, take a drum passage and make three versions — fully quantised, kick only, and unquantised — and hear which one still has push. Second, try three swing ratios on the same passage, from near-even to near-triplet, and note which fits the style best. Third, copy a section twice, once with microtiming and once with it reset, and hear whether the sections connect.

The acceptance criteria are these: you can say why microtiming is not an error and what quantisation erases along with the mistake; you can decide per instrument what to quantise and explain why quantising only the kick often works; and you can locate no push, a shuffling swing and disconnected sections respectively in erased offsets, a wrong ratio and missing microtiming. Reach that point and groove stops being a matter of feel alone and becomes a set of adjustable parameters.
:::
