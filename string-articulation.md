---
id: string-articulation
site: prod
cat: A3
title: 弦乐奏法与记谱
title_en: String Articulation and Notation
summary: 连奏、断奏、顿弓与滑音都要写成演奏动作，不能只靠一个力度记号。
summary_en: Legato, staccato and slides are playing actions to write down, not effects left to a dynamic mark.
level: core
tags: [配器, 弦乐, 弓法, 记谱]
tags_en: [orchestration, strings, bowing, notation]
alias: [弦乐奏法, 弓法, 连奏断奏, 滑音记谱, string articulation, bowing]
order: 330
links:
  - "[[glossary:legato]]"
  - "[[glossary:staccato]]"
  - "[[glossary:glissando]]"
  - "[[instrument:violin]]"
  - "[[instrument:cello]]"
instances:
  - musicnet-000097 | 贝多芬《第八弦乐四重奏》第一乐章，四把琴各占一个通道，换弓与音头都露在外面 | Beethoven's Eighth Quartet, first movement, four separate channels expose every bow change
  - musicnet-000067 | 贝多芬《第十五弦乐四重奏》第一乐章，长线条乐句可听连奏在哪里换弓 | Beethoven's Fifteenth Quartet, first movement, long lines reveal where the bow changes
  - pdmx-000065 | 巴赫《第一大提琴组曲》，单声部大提琴，任何音头与尾音都无处可藏 | Bach's First Cello Suite, a single line with no place to hide an attack or a release
sources:
  - Samuel Adler, The Study of Orchestration, W. W. Norton, 弦乐弓法与分奏章节
  - Norman Del Mar, Anatomy of the Orchestra, Faber, 弦乐组的弓法处理
  - Elaine Gould, Behind Bars, Faber, 弦乐奏法与连音线记谱
  - "https://en.wikipedia.org/wiki/Special:Search?search=String%20Articulation%20and%20Notation · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
把整句写成一排没有起伏的长音，弦乐组只会还你一片没有方向的音墙。奏法写作从弓速、弓压与换弓点开始，音高只是其中一项。

## 先写弓，再写音

弦乐的可控项比键盘多：连弓、分弓、断奏、顿弓、跳弓、泛音、弱音器，以及靠码与靠指板。谱上只写力度，首席只能按习惯猜。把弓法、连音线、点与弓位写出来，一组人才有同一套动作。落笔前先决定这一句是一口气，还是一下一下，再排音高与和声。

## 读者前提与学习目标

读这一节只需要看懂一行谱上的连音线、点与楔形，并知道 MIDI 里音长与力度各是什么；不必先会拉琴，也不必背下全部弓法术语。读完应做到四件事：说清连音线该跨过句法单位，而不是每小节断一次；区分点、楔形、连音线下的点三种断奏各自对应什么右手动作；写出一条短句在 MIDI 里用音长与力度近似的起点做法；在四把琴齐奏的录音里听出换弓点是否统一。下面提到的速度、力度档位与时值都是起点和示例，不是固定设置，换编制或换采样库要重新试。还要接受一个前提：谱面写的是动作，听到的才是结果；MIDI 只能近似，不能替代真正的弓法。

## 连奏的缝在换弓处

[[glossary:legato|连奏]]也有缝。同一弓内的音靠手指落指，痕迹小；换弓、换弦时右手要提前。连音线该跨过句法单位，而不是每小节断一次。长音结尾留一点弓速，别让声音在换弓前先虚掉。四把琴写齐奏，换弓点要统一，否则同一旋律会出现四条不同的呼吸。

## 断奏不是一种

点、楔形、连音线下的点不是一回事。短分弓停在弦上，顿弓让弓咬住再放，跳弓让弓离弦弹回。速度越快步幅越小，慢速硬写跳弓只会变成一片噪声。MIDI 里只能用音长与力度近似：断奏写成十六分时值、力度抬高一档，比单纯缩短音符更接近。[[glossary:staccato|断奏]]的记号写清楚，排练才不用猜。

| 记号 | 演奏动作 | 适合速度 | MIDI 近似 |
|---|---|---|---|
| 连音线 | 一弓多音，换弦不换弓 | 中慢 | 音尾相接，CC11 平顺 |
| 点 | 短分弓，弓不离弦 | 中快 | 时值减半，力度加十左右 |
| 楔形 | 顿弓，咬住再放 | 中慢 | 时值更短，起音更重 |
| 直线加 gliss. | 换把滑音 | 任意 | 弯音轮或重叠级进 |
| 靠指板或靠码 | 音色变暗或变薄 | 任意 | 换音色或衰减高频 |

```image
{"src":"assets/images/prod-string-articulation.svg","alt":"弦乐奏法与记谱的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for String Articulation and Notation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先决定这一句是一口气还是一下一下，再把决定写成弓法与连音线，然后排音高与和声。
2. 给长线条画连音线，让它跨过句法单位，逐小节检查有没有被迫断开的地方。
3. 在长音结尾留一点弓速，回听或看波形，确认声音没有在换弓前先虚掉。
4. 四把琴写齐奏时把换弓点排在同一拍，逐把核对有没有出现四条不同的呼吸。
5. 按速度选断奏写法：中快速用短分弓，慢速避免硬写跳弓，在点、楔形与连音线下的点之间选清楚。
6. 在 MIDI 里把断奏写成十六分时值、力度抬高一档作为起点，再与采样库实际音头对照。
7. 换把滑音写清起点、终点与时值，不只画一条斜线；特殊弓位先确认演奏人数再下笔。
8. 导出 mockup 逐轨回听，找出被采样切换延迟吃掉的音头，再回调弓法密度。

## 滑音与特殊弓位

滑音分两种：换把时手指沿弦移动是 [[glossary:portamento|portamento]]，按弦滑过所有音是 [[glossary:glissando|glissando]]。谱上要写起点、终点和时值，别只画一条斜线。靠指板、靠码、加弱音器、弓杆击弦都是音色指令，写上去之前先确认人数：一个人做是颜色，十个人做是另一件乐器。

## 具体案例

拿 musicnet-000097 做第一组对照：贝多芬《第八弦乐四重奏》第一乐章，四把琴各占一个通道，换弓与音头都露在外面；听同一旋律进入四把琴时有没有出现四条不同的呼吸，再把连音线排齐后重听。第二组用 musicnet-000067，《第十五弦乐四重奏》第一乐章，长线条乐句可听连奏在哪里换弓；找出换弓点，看它是否落在句法单位上，而不是小节线上。第三组用 pdmx-000065，巴赫《第一大提琴组曲》单声部大提琴，任何音头与尾音都无处可藏；分别听短分弓、顿弓与滑音的音头形状。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 同一旋律听起来有四条呼吸 | 四把琴换弓点没排齐 | 把换弓点写在同一拍，逐把回听 |
| 长音在换弓前先虚掉 | 长音结尾没留弓速 | 补一点弓速，再听接缝 |
| 连奏每小节都断一次 | 连音线按小节画 | 让连音线跨过句法单位重画 |
| 断奏变成一片噪声 | 慢速硬写跳弓 | 改用短分弓或顿弓，按速度重选 |
| MIDI 里断奏听着像长音 | 只缩短了音符没动力度 | 用十六分时值加力度抬高一档作起点 |
| 滑音听不出起止 | 只画了斜线，没写起止与时值 | 补写起点、终点、时值再听 |
| 十个人做特殊弓位变成另一件乐器 | 没按人数核对音色指令 | 先确认人数，再决定写不写 |
| mockup 里音头被吃掉 | 采样库切换奏法有延迟 | 减少弓法切换密度，重导一次 |

## 写满之后坏在哪

分奏超过四部，每个声部都弱，音准开始漂；断奏铺满整段，弓法没有喘息；滑音每个乐句都来一次，听感发腻。采样库切换奏法还有延迟，弓法写得太碎，mockup 里会先吃掉音头。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G3","A3","B3","D4","G4"],"label":"五个音与它们的缝","label_en":"Five notes and the gaps between them","hint":"这条短句每个音之间都有缝，谱上的连音线要做的正是把缝收掉","hint_en":"Every note here is separated; a slur on the score exists to close those gaps"}
```

## 练习与验收标准

练习一：在 musicnet-000097 里标出四把琴的换弓点。验收标准是能指出哪一把没有与其他三把对齐，而不是只说「听起来不齐」。

练习二：在 musicnet-000067 里找出一处连音线跨小节的例子。验收标准是说明它为什么按句法断，而不是按小节断。

练习三：把 pdmx-000065 里一个短句分别写成点、楔形与连音线下的点，导出 MIDI 对照。验收标准是能听出三种音头差别，而不是只看谱面符号。

练习四：用十六分时值加力度抬高一档做一版断奏 MIDI。验收标准是能说出它比单纯缩短音符更接近的地方，以及仍然做不到的地方。
:::

::: en
Write a phrase as one flat sustained line and a string section gives you a wall of sound with no direction. Articulation starts with bow speed, bow pressure and where the bow changes; pitch is only one part of it.

```image
{"src":"assets/images/prod-string-articulation-en.svg","alt":"弦乐奏法与记谱的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for String Articulation and Notation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Bow first, pitch second

Strings offer more controls than a keyboard: slurred bowing, separate bows, staccato, martelé, spiccato, harmonics, mutes, and playing near the bridge or the fingerboard. A dynamic mark alone leaves the principal guessing. Write the bowing, slurs, dots and contact point, and the section shares one set of actions. Decide whether the phrase is one breath or a series of strokes before voicing the harmony.

## Prerequisites and learning goals

You only need to recognise slurs, dots and wedges on a line of score, and to know what note length and velocity mean in MIDI. You need not play a string instrument, nor memorise every bowing term. By the end you should be able to do four things: explain why a slur should span a phrase rather than stop at each barline; distinguish the right-hand action behind a dot, a wedge and a dot under a slur; write a starting method for approximating one short phrase with note length and velocity in MIDI; and hear in a four-part unison whether the bow changes line up. The tempos, dynamic steps and note values below are starting points and examples, not fixed settings; retry them with another ensemble or another sample library. Accept one premise too: the page describes actions while the ear hears results, and MIDI can only approximate, never replace real bowing.

## Legato has seams

Legato has seams too. Notes under one bow leave a small mark; a bow change or string crossing needs the right hand to prepare early. Slurs should span phrases, not stop at every barline. Keep a little bow speed at the end of a long note so the tone does not fade before the change. For a four-part unison, align the bow changes or the same line will breathe four different ways.

## Staccato is several things

A dot, a wedge and a dot under a slur are not the same. Short separate bows stay on the string, martelé bites and releases, spiccato lets the bow bounce. The faster the passage, the smaller the stroke; writing spiccato at a slow tempo only makes noise. MIDI can only approximate with length and velocity: a sixteenth-length note with one velocity step up gets closer than simply shortening the note.

| Mark | Action | Tempo | MIDI approximation |
|---|---|---|---|
| Slur | Several notes, one bow | Slow to moderate | Notes end to end, smooth CC11 |
| Dot | Short separate bow on the string | Moderate to fast | Half length, velocity plus ten |
| Wedge | Martelé, bite and release | Slow to moderate | Shorter length, harder attack |
| Line with gliss. | Shift slide | Any | Pitch bend or overlapping steps |
| Sul tasto or ponticello | Darker or thinner tone | Any | Change patch or roll off highs |

## Executable steps

1. Decide first whether the phrase is one breath or a series of strokes, and write that decision as bowing and slurs before voicing the harmony.
2. Draw slurs on the long line so they span phrases, then check bar by bar for any forced break.
3. Keep a little bow speed at the end of a long note and listen back or inspect the waveform for a fade before the change.
4. Put the bow changes of a four-part unison on the same beat and check part by part for four different breaths.
5. Choose the staccato style by tempo: short separate bows at moderate to fast speeds, no forced spiccato when slow, and pick clearly between dot, wedge and dot under slur.
6. In MIDI, write staccato as sixteenth-length notes with velocity one step up as a starting point, then compare with the library's actual attacks.
7. Notate shifts with start, end and duration rather than a diagonal line, and confirm the number of players before writing any colour instruction.
8. Export the mockup, listen track by track for attacks eaten by articulation switching, and thin the bowing density accordingly.

## Slides and contact points

A shift of the hand along the string is portamento; a finger sliding through every pitch is glissando. Notate the start, the end and the duration instead of drawing a diagonal line. Sul tasto, sul ponticello, mutes and col legno are colour instructions; count the players before using them. One player makes a colour, ten make a different instrument.

## A concrete case

Use musicnet-000097 for the first comparison: in the first movement of Beethoven's Eighth Quartet, four separate channels expose every bow change. Hear whether the same line entering four players produces four different breaths, then realign the slurs and listen again. Next, musicnet-000067, the first movement of the Fifteenth Quartet, where long lines reveal where the bow changes; locate the change and check whether it falls on a phrase boundary rather than a barline. Third, pdmx-000065, Bach's First Cello Suite, a single line with no place to hide an attack or a release; hear the attack shapes of short separate bows, martelé and slides. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| One melody sounds like four different breaths | Bow changes are not aligned across parts | Put the changes on the same beat and listen part by part |
| A long note fades before the change | No bow speed left at the end | Restore some bow speed and re-listen to the seam |
| Legato breaks at every barline | Slurs were drawn bar by bar | Redraw them across phrase boundaries |
| Staccato turns into noise | Spiccato written at a slow tempo | Switch to short separate bows or martelé, chosen by tempo |
| MIDI staccato sounds like a long note | Only the note length was shortened | Use sixteenth lengths with velocity one step up as a start |
| A slide has no audible start or end | Only a diagonal line was drawn | Add the start, end and duration, then listen again |
| Ten players on a colour effect sound like another instrument | Player count was not checked | Confirm the number of players before deciding to write it |
| Mockup attacks disappear | Sample libraries lag when switching articulations | Reduce articulation changes and export again |

## Where it breaks

More than four divisions and every part is weak and drifting in pitch. Staccato across a whole page leaves no room to breathe. A slide in every phrase becomes a mannerism. Sample libraries also lag when switching articulations, and bowing written too finely loses its attacks in a mockup.

```audiolab
{"type": "instrument", "gm": "Violin", "synth": "bowed", "phrase": ["G3", "A3", "B3", "D4", "G4"], "label": "Five notes and the gaps between them", "label_en": "Five notes and the gaps between them", "hint": "Every note here is separated; a slur on the score exists to close those gaps", "hint_en": "Every note here is separated; a slur on the score exists to close those gaps"}
```

## Exercises and acceptance criteria

Exercise one: mark the bow changes of all four parts in musicnet-000097. The acceptance criterion is naming which part fails to line up with the other three, rather than only saying "it sounds uneven".

Exercise two: find one slur in musicnet-000067 that crosses a barline. The acceptance criterion is explaining why it breaks at a phrase boundary rather than a barline.

Exercise three: write one short phrase from pdmx-000065 three ways, as dots, as wedges and as dots under a slur, and export the MIDI for comparison. The acceptance criterion is hearing the three attack shapes rather than only reading the symbols.

Exercise four: make a MIDI version of a staccato passage using sixteenth lengths with velocity one step up. The acceptance criterion is saying where it gets closer than simple shortening, and where it still fails.
:::
