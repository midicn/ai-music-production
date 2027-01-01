---
id: comping-and-alignment
site: prod
cat: A4
title: 切片与对齐
title_en: Comping and Alignment
summary: 从多次录音里挑出最好的片段，接成一条听不出接缝的轨
summary_en: Pick the best fragments from several takes and join them into one seamless track.
level: standard
tags: [录音, 剪辑, 拼接]
tags_en: [recording, editing, comping]
alias: [切片, 拼接, 剪辑对齐, comping, take comping, comp]
links:
  - "[[glossary:daw]]"
  - "[[glossary:latency-compensation]]"
  - "[[instrument:acoustic-guitar]]"
instances:
  - groove-000039 | 拉丁打击乐小节短而循环多，切点密集且都落在拍上
  - mutopia-000848 | 独奏吉他练习曲分句清楚，接缝藏在句尾最容易听不出
  - atepp-004305 | 主题反复回到同一句，适合对比不同段落的表现取舍
sources:
  - AES Convention paper on edit-point perception and crossfade length
  - Eargle, Handbook of Recording Engineering, editing and assembly chapters
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要一段至少录过三遍的素材，每条都在同一时间原点开始，并能在工程里单独静音、移动和淡化；不需要自动对齐插件，但要能用耳机或近场音箱听清接缝前后的呼吸与尾音。读完应当会做四件事：按表现而不是按准确度选片段；把切点放在字头之前或换气处；用五到二十毫秒这个起点范围设交叉淡化并随素材调整；用单声道与整段回放确认电平、音色和呼吸连续性。下面的时长是起点，不是万能值，先把这条立住，后面才不会用"越短越安全"代替耳朵判断。

## 问题

一遍录完往往没有一条全对：这一句音准好，那一句情绪好。切片就是把多次录音里最好的片段挑出来，接成一条完整的轨，再让接缝听不出来。这一步考验的是取舍，而不只是剪辑手法：选了音准最好的那一句，可能丢掉整段最有推动力的语气；选了情绪最饱满的一遍，可能带进一处不该有的抢拍。把每一遍从头听到尾，标出哪几句可用，再决定拼哪一条；不要直接从第一遍里剪掉几个错音就交差。接缝听不出来只是最低要求，真正的目标是整条轨听起来像同一次演奏，有统一的呼吸和力度走向。

## 信号链

同一段录三到五遍，各自成轨并对齐到同一时间原点，播放时只让一条发声。选定片段后用短交叉淡化连接，接缝前后的环境声、呼吸与尾音要保持连续。对齐是切片的前提：如果几遍的起点差了几十毫秒，后面的切点都会跟着错。交叉淡化不是把两段声音简单叠一下，而是在切换期间让两者按相反方向渐变，避免波形在切换瞬间跳变产生咔嗒。环境声与呼吸属于同一空间，一旦在接缝处断掉，听众会立刻感到"这里换过"；所以切点前后要留出足够的房间声，让淡化发生在同一底噪之上。

## 摆位与参数

切点放在字头之前或换气处，避开长音中间。交叉淡化取 5 至 20 毫秒，长度随素材疏密调整。切完逐句用单声道回听，再整体连续播放，检查电平与音色在接缝处是否跳。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e e e e e e e","bpm":100,"label":"切点落在这张网格上","label_en":"Cut points on this grid","hint":"先听八分网格，再想哪一格适合下刀","hint_en":"Hear the eighth grid, then choose the cell to cut on"}
```

五到二十毫秒只是起点。密集的打击乐或快速音阶需要更短的淡化，长音或空气感强的段落需要更长；淡化太长会听到两个版本的尾音叠在一起，太短会留下咔嗒。判断方法不是看数值，而是把接缝前后各两秒单独循环播放：先听有没有点击，再听有没有突然的安静，最后听音色有没有跳。单声道回听能暴露立体声里被掩蔽的相位问题，整段连续播放能暴露力度走向的断裂；两种听法缺一不可。每次调整后只重听那一处接缝，不要从头播放整条，否则注意力会被别处带走。

```image
{"src":"assets/images/prod-comping-and-alignment.svg","alt":"切片与对齐的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Comping and Alignment: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把切片写成固定流程。第一步，把三到五遍素材按时间原点对齐，逐遍从头听到尾，在每一遍上标出可用句和不可用句。第二步，按表现取舍：把每一遍最好的句子排成一张清单，确认整条轨的力度走向连贯，而不是每句都挑"最准"的那一遍。第三步，选切点：落在字头之前或换气处，避开长音中间与重拍正上方；如果只有长音可切，就在长音开始前或结束后下刀。第四步，设交叉淡化，从五到二十毫秒这个起点范围里选，按素材疏密调整；密集处短、长音处长。第五步，循环接缝前后两秒，依次检查咔嗒、突然安静、音色跳变和呼吸断裂。第六步，逐句单声道回听，确认没有相位导致的某频段消失；再整段连续播放，确认力度与重音位置一致。第七步，把最终切点、淡化长度和选择理由记下来，方便返修时回到同一判断。

## 具体案例

库里的三条素材可以练不同切法，都不包含现成的切片工程。拉丁打击乐小节短而循环多，切点密集且都落在拍上：用它练在密集素材里找切点，先听八分网格，再选一个不打断律动的位置下刀，比较五毫秒与二十毫秒淡化对attack的影响。独奏吉他练习曲分句清楚，接缝藏在句尾最容易听不出：用它练"藏在句尾"这条经验，把上一遍的句尾与下一遍的句首相接，听呼吸是否还在同一口。主题反复回到同一句的那条适合对比不同段落的表现取舍：同一句在不同遍里有不同力度与语气，挑出最符合整段走向的一遍，再解释为什么没有挑音准最稳的一遍。这些参照只提供可编辑的素材，不代表你的工程有相同的节奏密度或呼吸位置。

## 听什么

先听接缝有没有咔嗒或突然的安静，再听同一句两个版本交替时的音色差。连续播放整段，注意呼吸是否被打断，重音是否还落在同一位置。咔嗒来自波形跳变，突然的安静来自两句之间的房间声被切掉，音色差来自两次演奏的话筒距离或力度不同；三者各有各的修法，先分辨是哪一种。同一句两个版本交替出现时，听感上像同一个人在同一房间里换了状态，那种"换人"的感觉通常来自呼吸或齿音的位置。连续播放整段时，把注意力放在力度走向与重音位置上：如果每次切完都回到同一力度，整条轨就会像被切成许多小块；好的切片应该让力度像一次演奏那样自然起伏。

## 失败案例与排查

下面几种情形是切片与对齐常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 接缝处有咔嗒 | 交叉淡化太短或波形跳变 | 从五毫秒起加长淡化，循环两秒重听 |
| 接缝后突然安静 | 环境声或尾音被切掉 | 把切点移到换气处，保留两侧房间声 |
| 同一句听起来像两个人 | 两次演奏的力度或距离不同 | 改选另一遍，或把音色差留在该句之外 |
| 合听后某频段消失 | 两条轨相位相反 | 检查极性，再重做对齐 |
| 波形对齐后仍然发飘 | 瞬态未用耳朵确认 | 先听鼓点起音，再微调时间 |
| 整段力度一格一格跳 | 每遍都挑了同一力度的句子 | 按整段走向重排，而不是逐句挑最准的 |
| 淡化处两个尾音叠在一起 | 淡化过长 | 缩短淡化，或把切点移到长音结束之后 |
| 单声道正常、立体声塌陷 | 相位问题被声像掩盖 | 回到单声道检查后再回立体声 |

## 常见误解

切片只是剪掉错音 → 拼的是表现，不只是准确。切点越短越安全 → 淡化太短会留下咔嗒。对齐只靠看波形 → 波形对齐后仍要用耳朵确认瞬态。还要补两条：自动对齐不能替你判断哪一遍情绪更好；切片的目标不是把每句都修到一样，而是让整条轨像同一次演奏。把这些误会放下，切片才会从工具操作回到取舍判断。

## 练习与验收标准

验收看动作，不看说法。第一，能说出按表现取舍与按准确度取舍的区别，并各举一个例子。第二，能把切点放在字头之前或换气处，并解释为什么避开长音中间。第三，能从五到二十毫秒的起点范围里按素材疏密选淡化长度。第四，能用循环两秒的方法依次检查咔嗒、突然安静、音色跳变和呼吸断裂。第五，能用单声道回听发现相位问题，再用整段播放检查力度走向。第六，能在表格八种症状里认出至少三种并给出动作。六项里独立做到五项，就可以把这套流程用到自己的工程；做不到的回到对应那一节。

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:latency-compensation]]、[[instrument:acoustic-guitar]]。
:::

::: en

```image
{"src":"assets/images/prod-comping-and-alignment-en.svg","alt":"切片与对齐的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Comping and Alignment: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a passage recorded at least three times, each starting at the same time origin, with tracks you can mute, move and fade independently; automatic alignment tools are optional, but you must be able to hear the breath and tail on either side of a join in headphones or nearfields. By the end you should be able to choose fragments by performance rather than accuracy; place edits before a consonant or inside a breath; set a crossfade from the five-to-twenty-millisecond starting range and adjust it to the material; and confirm level, tone and breath continuity in mono and in full playback. Those durations are starting points, not universal values — fix that idea first or the rule that shorter is always safer will replace your ears.

## The problem

A single pass rarely gets everything right: one phrase has tuning, another has feel. Comping chooses the best fragments from several takes and joins them into one track whose seams no one hears. This is a test of judgement, not just editing skill: the most in-tune phrase may be the one that loses the energy of the whole, and the most expressive take may carry a rushed beat. Listen to every take from start to finish, mark which phrases are usable, then decide which track to keep. Do not simply delete a few wrong notes from take one. An inaudible seam is the minimum; the real goal is a track that sounds like one performance, with one breathing pattern and one dynamic arc.

## Signal chain

Record the section three to five times, each on its own track and aligned to the same start point, only one playing at a time. Join the chosen fragments with short crossfades so room tone, breath and tails stay continuous. Alignment is the precondition: if the takes start tens of milliseconds apart, every edit downstream will be wrong. A crossfade is not a simple overlap; the two signals change in opposite directions across the join so the waveform never jumps and clicks. Room tone and breath belong to one space, and once they break at a join the listener immediately hears that something changed, so leave enough room sound on both sides for the fade to happen over the same noise floor.

## Placement and settings

Put edit points before a consonant or inside a breath, never inside a sustained note. Use crossfades of 5 to 20 ms, scaled to the material. Check each phrase in mono, then play the whole take to hear whether level and tone jump at the joins.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "e e e e e e e e", "bpm": 100, "label": "Cut points on this grid", "label_en": "Cut points on this grid", "hint": "先听八分网格，再想哪一格适合下刀", "hint_en": "Hear the eighth grid, then choose the cell to cut on"}
```

Five to twenty milliseconds is only a starting range. Dense percussion or fast scales need shorter fades; long notes or airy passages need longer ones. Too long and you hear the tails of two versions together, too short and a click remains. The test is not the number but looping the two seconds around the join: first for a click, then for a sudden silence, then for a tone jump. Mono reveals phase problems hidden by stereo, and full playback reveals breaks in the dynamic arc; neither can be skipped. After each adjustment, replay only that join — playing the whole take each time lets your attention wander.

## Executable steps

Make comping a fixed routine. First, align the three to five takes to the same origin, listen to each from start to finish and mark the usable and unusable phrases. Second, choose by performance: list the best phrase from each take, then check that the resulting arc makes sense as a whole rather than always picking the most in-tune version. Third, choose edit points before a consonant or inside a breath, away from the middle of a long note and from the top of a strong beat; if a long note is the only option, cut before it starts or after it ends. Fourth, set a crossfade from the five-to-twenty-millisecond starting range, shorter for dense material, longer for sustained passages. Fifth, loop the two seconds around the join and check in order for clicks, sudden silence, tone jumps and broken breath. Sixth, listen phrase by phrase in mono to rule out cancellation, then play the whole section to confirm dynamics and accent positions stay consistent. Seventh, record the final edit points, fade lengths and reasons so a later fix returns to the same judgement.

## Concrete cases

The three references in the library train different kinds of cutting, and none contains a ready-made comp. The Latin percussion reference has short bars, many loops and dense, on-the-beat edit points: use it to find cuts in dense material — hear the eighth grid, choose a cell that keeps the groove intact, and compare five against twenty milliseconds at the attack. The solo guitar study has clear phrasing, where a join hidden at a phrase ending is least audible: use it to practise hiding an edit at the end of a line and check that the breath stays in one piece. The theme that returns to the same phrase suits comparing interpretation across takes: the same line carries different weight and tone in different passes, so pick the one that fits the whole arc and explain why it was chosen over the most in-tune version. These references supply editable material; they do not prove your session has the same rhythmic density or breath positions.

## What to listen for

Listen first for a click or sudden silence at the join, then for tone changes as two versions of the same phrase alternate. Play the whole section and notice whether the breathing is broken and the accents still fall in the same place. A click comes from a waveform jump, a sudden silence from the room tone being cut, a tone change from a different microphone distance or level between takes; each has its own fix, so identify which one you have. When two versions of a line alternate, the sense that one person has changed is usually carried by breath or consonant placement. In full playback, watch the dynamic arc and accent positions: if every edit returns to the same level, the track sounds cut into pieces. Good comping lets the level rise and fall as it would in one performance.

## Failure cases and troubleshooting

These are common detours in comping and alignment. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| A click at the join | Crossfade too short, waveform jump | Lengthen from five milliseconds and loop two seconds |
| Sudden silence after the join | Room tone or tail cut away | Move the edit to a breath and keep room sound on both sides |
| One phrase sounds like two different people | Level or distance differs between takes | Choose another pass, or keep that difference outside the line |
| A band disappears in the sum | Polarity opposed between tracks | Check polarity and redo the alignment |
| Waveforms aligned but the feel floats | Transients not confirmed by ear | Listen to the drum attack first, then nudge timing |
| Level steps through the whole take | Every phrase chosen at the same dynamic | Reorder by the overall arc, not by the most in-tune take |
| Two tails overlap in the fade | Crossfade too long | Shorten it, or move the edit past the end of the note |
| Fine in mono, collapsed in stereo | Phase problem masked by panning | Return to mono to fix it, then go back to stereo |

## Common misconceptions

Comping only removes wrong notes → it chooses interpretation, not just accuracy. Shorter fades are always safer → too short a fade leaves a click. Alignment is a visual job → after matching waveforms, confirm attacks by ear. Two more: automatic alignment cannot tell you which take has the better feel, and the goal is not to make every phrase identical but to make the track sound like one performance. Set those aside and comping moves from tool operation back to judgement.

## Practice and acceptance criteria

Judge actions, not claims. One: explain the difference between choosing by performance and by accuracy, with an example of each. Two: place an edit before a consonant or inside a breath and explain why the middle of a long note is avoided. Three: choose a fade length from the five-to-twenty-millisecond starting range according to the material. Four: use the two-second loop to check in order for clicks, sudden silence, tone jumps and broken breath. Five: hear a phase problem in mono and a dynamic break in full playback. Six: recognise at least three of the eight symptoms and give an action for each. Manage five of the six independently and the routine is ready for your sessions; revisit the relevant section for the rest.

## Related entries

See also: [[glossary:daw]], [[glossary:latency-compensation]], [[instrument:acoustic-guitar]].
:::
