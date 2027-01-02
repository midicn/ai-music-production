---
id: score-to-midi-export
site: prod
cat: B6
title: 从乐谱导出 MIDI
title_en: Exporting MIDI from a Score
summary: 乐谱导出 MIDI 时，时值、力度与表情会被折成离散事件。
summary_en: Exporting a score to MIDI turns durations, dynamics and expression into discrete events.
level: core
tags: [MIDI, 导出, 乐谱, 回放]
tags_en: [MIDI, export, score, playback]
alias: [从乐谱导出 MIDI, 乐谱导出, 谱面转 MIDI, score to MIDI, MIDI export]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:tempo]]"
  - "[[glossary:velocity]]"
  - "[[glossary:rubato]]"
instances:
  - atepp-000369 | 自由速度的夜曲，导出后最能听出量化抹掉了多少呼吸
  - m21-000000 | 四声部众赞歌节拍规整，适合检查和弦是否被导齐
  - oga-000045 | 配乐中间有速度变化，可对照速度事件是否写进文件
  - atepp-001875 | 三声部创意曲的连奏与断奏，导出后容易变成同一种音头
sources:
  - MIDI 1.0 规范中音符、速度与控制器消息的定义（MMA 公开规范）。
  - 制谱软件导出 MIDI 的反复、装饰音与力度选项，参考公开文档。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 为什么会用到

作曲家在谱上写渐强、延长记号与自由速度，回放却只有固定的拍点与有限的力度级。导出设置不同，同一份谱会得到完全不同的 MIDI。

用到的场合通常有两种：一是把谱面当作创作稿，导出到 DAW 里继续编曲；二是把谱面当作给客户的试听稿，导出后直接播放。两种情况对保真度的要求不同，前者更在意速度与力度能否继续编辑，后者更在意听感是否接近谱面意图。问题在于谱面是给演奏者看的符号系统，MIDI 是给机器执行的事件系统，两者不是一一对应，导出的每一步都伴随取舍。

## 它怎么运转

每个音变成 Note On 与 Note Off，时值换算成 tick；速度记号写成 tempo 事件；力度记号映射成 velocity；连奏、踏板与颤音写成控制器。装饰音被分配极短时值，颤音有时被展开，反复记号按设置决定展开次数。量化会把演奏的微小偏移吸到网格上。

把事件流展开看：Note On 带音高与力度，Note Off 标记结束，两者之间的 tick 数决定时值；速度记号写成 tempo 事件，改变后续 tick 对应的实际时间；力度记号映射成 velocity 数值，软件按预设曲线换算；连奏、踏板与颤音写成控制器消息，分别对应延音踏板与颤音深度一类参数。装饰音没有自己的时值概念，导出时按规则分到极短的 tick；颤音可以选择展开成一串音符或只留记号；反复记号按设置决定展开一次还是多次。量化把演奏的微小偏移吸到网格上，网格越细，偏移被吸得越彻底，分句反而越平。

## 做法与判断

导出前确认反复是否展开、速度曲线是否写入、装饰音如何分配。到 DAW 里检查第一个音是否落在拍点、尾音是否被截断、和弦是否齐。需要保留演奏感时，把原始演奏轨单独留一份，不要让量化覆盖它。

判断发生在导出之后而不是之前：到 DAW 里看钢琴卷帘，确认第一个音是否落在拍点，尾音有没有被下一个音切掉，和弦的几个音是否同时到达；再听一遍渐强是否变成一级一级的台阶。导出前的设置要逐项确认：反复是否展开、速度曲线是否写入文件、装饰音分配多少 tick。需要保留演奏感时，把原始演奏轨单独留一份，导出轨用于编辑，不要让量化覆盖原始轨。量化网格的选择要看素材，规整的众赞歌可以用较细网格，自由速度的夜曲则要保留偏移。

## 耳朵要抓的点

听和弦是否同时到达，长音是否被下一个音切掉，渐强是否变成一级一级的台阶。再听自由速度段落，判断导出后是否还剩呼吸。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["G4","F4","E4","D4","C4"],"label":"一条下行旋律，听它的音头","label_en":"A descending line, hear each attack","hint":"先听每个音是否一样重，再想象导出后力度被压成几个固定档","hint_en":"Hear whether every note has the same weight, then imagine velocity reduced to a few fixed levels"}
```

先听每个音是否一样重，再想象导出后力度被压成几个固定档。听辨要按固定顺序：和弦是否同时到达、长音是否被切、渐强是否变成台阶、自由速度段落是否还剩呼吸。这里的下行旋律演示只提示音头轻重的差异，不做实际导出，不能代替导入 DAW 后的逐项核对。

## 容易弄错的

MIDI 能保留所有记号；音色选对就等于还原；量化越细越忠实。事实正相反，量化越细，越容易把分句磨平。

第一个错误把 MIDI 当成谱面的无损容器，实际上力度记号只能映射到有限级 velocity，表情记号可能完全没有对应事件。第二个错误以为选对音色就等于还原作曲家意图，音色只决定播放声音，不改变时间、力度与控制器事件本身。第三个错误把量化网格当成忠实度旋钮，网格越细，演奏中的微小偏移被吸得越干净，分句的呼吸与轻重反而消失。还有一个常见误解是以为反复记号会自动按谱展开，实际是否展开取决于导出设置。

```image
{"src":"assets/images/prod-score-to-midi-export.svg","alt":"从乐谱导出 MIDI 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Exporting MIDI from a Score: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 导出前逐项确认设置：反复是否展开、速度曲线是否写入、装饰音如何分配 tick。
2. 保留一份原始演奏轨或原始谱面文件，不与导出轨合并。
3. 导出到 DAW 后打开钢琴卷帘，检查第一个音的落点、尾音是否截断、和弦是否齐。
4. 听渐强是否变成台阶、自由速度段落是否还剩呼吸，把问题记到具体小节。
5. 若分句被磨平，放宽量化网格或改用原始演奏轨，再导出一版对照。
6. 把结论限定在这份谱面与这组设置，不推广为某个软件的导出一定忠实。

## 常见故障定位

| 听到或看到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 自由速度段落变规整 | 速度曲线是否写入、量化网格 | 曲线缺失或网格过细 | 写入速度事件、放宽网格，用原始轨对照 |
| 和弦不同时到达 | 各 Note On 的 tick | 装饰音或反复设置改变时值 | 校正分配，重新导出并看卷帘 |
| 长音被下一个音切掉 | Note Off 位置 | 时值换算截断 | 检查乐谱上的时值，重新导出 |
| 渐强变成台阶 | velocity 级数 | 力度记号映射到有限级 | 保留原始演奏轨，不依赖自动映射 |
| 连奏与断奏听起来一样 | 控制器消息 | 音头差异被量化抹平 | 放宽网格，检查控制器是否写入 |
| 反复次数不对 | 导出设置 | 反复记号按默认只导出一次 | 按需要设置展开次数，重新导出 |

排查顺序是：先看事件是否齐全，再看时值与量化，最后才判断听感。事件缺失时调整听感设置没有意义，应先回到导出选项。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:tempo]]、[[glossary:velocity]]、[[glossary:rubato]]。
:::

::: en
```image
{"src":"assets/images/prod-score-to-midi-export-en.svg","alt":"从乐谱导出 MIDI 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Exporting MIDI from a Score: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you have written notes, dynamic marks and tempo changes in an engraving program, and have imported MIDI into a DAW to look at a piano roll. You do not need to master the MIDI protocol, but you must accept one premise: a score carries signs while MIDI carries time, pitch and velocity, and export folds continuous expression into discrete events. By the end you should explain how a note becomes Note On and Note Off, how duration converts to ticks, where tempo and dynamics map, how grace notes and repeats are handled, and how to check imported results against the chosen settings. You should also know that the descending line here only suggests differences in attack weight and cannot replace a point-by-point check in the DAW.

## Why you reach for it

Composers write crescendos, fermatas and rubato, but playback offers fixed beats and a limited set of velocity levels. Different export settings turn one score into very different MIDI.

There are two common situations: using the score as a working draft to be developed in a DAW, or using it as a reference playback for a client. The two demand different fidelity, the first caring whether tempo and dynamics remain editable, the second whether the sound resembles the score's intent. The problem is that a score is a symbolic system for a performer while MIDI is an event system for a machine, and they do not correspond one to one; every export step involves a trade-off.

## How it runs

Each note becomes Note On and Note Off, with duration in ticks. Tempo marks become tempo events; dynamics map to velocity; legato, pedals and trills become controller data. Grace notes receive very short durations, trills may be written out, and repeats may export once. Quantisation snaps small timing offsets to the grid.

Follow the event stream: Note On carries pitch and velocity, Note Off marks the end, and the tick count between them sets duration; a tempo mark becomes a tempo event changing the real time of subsequent ticks; dynamics map to velocity values through a preset curve; legato, pedals and trills become controller messages for sustain and vibrato depth among others. Grace notes have no duration concept of their own and are assigned very short ticks; a trill can be written out or left as a mark; repeats may unfold once or more depending on settings. Quantisation snaps small offsets to the grid, and a finer grid removes more of them, flattening phrasing.

## Practice and judgement

Before export, decide whether repeats unfold, whether the tempo curve is written and how grace notes divide time. In the DAW, check the first attack, truncated tails and chord alignment. Keep the original performance take when feel matters.

Judgement happens after export, not before: open the piano roll in the DAW and check whether the first attack lands on the beat, whether tails are cut by the next note, and whether chord notes arrive together; then listen for a crescendo turning into steps. Before export, confirm each setting: whether repeats unfold, whether the tempo curve is written, and how many ticks grace notes receive. When feel matters, keep a separate original performance take and use the exported track for editing; do not let quantisation overwrite the original. Grid size depends on material: a regular chorale can use a fine grid, while a rubato nocturne needs its offsets preserved.

## What the ear catches

Hear whether chords arrive together, whether long notes are cut and whether a crescendo becomes a staircase. Then hear a rubato passage and ask whether any breath remains.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["G4", "F4", "E4", "D4", "C4"], "label": "A descending line, hear each attack", "label_en": "A descending line, hear each attack", "hint": "先听每个音是否一样重，再想象导出后力度被压成几个固定档", "hint_en": "Hear whether every note has the same weight, then imagine velocity reduced to a few fixed levels"}
```

Hear whether every note has the same weight, then imagine velocity reduced to a few fixed levels. Keep a fixed listening order: chord alignment, cut tails, stepped crescendos, and whether any breath remains in a rubato passage. The descending line here only suggests attack weight and performs no export, so it cannot replace a point-by-point check in the DAW.

## Actionable steps

1. Confirm settings before export: whether repeats unfold, whether the tempo curve is written, and how grace notes divide ticks.
2. Keep a separate original performance take or the original score file, not merged with the exported track.
3. After import, open the piano roll and check the first attack, cut tails and chord alignment.
4. Listen for stepped crescendos and lost breath in rubato passages, noting the exact bars.
5. If phrasing is flattened, widen the grid or use the original take and export another version for comparison.
6. Limit conclusions to this score and these settings rather than claiming one program's export is always faithful.

## Failure cases and checks

| What you hear or see | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Rubato becomes regular | Tempo curve written and grid size | Curve missing or grid too fine | Write tempo events, widen the grid, compare with the original |
| Chord notes do not arrive together | Tick of each Note On | Grace notes or repeat settings altered durations | Correct allocation, re-export and inspect the roll |
| Long notes are cut | Note Off position | Duration conversion truncated | Check notated durations and re-export |
| Crescendo becomes steps | Velocity levels | Dynamics mapped to too few levels | Keep the original take rather than relying on mapping |
| Legato and staccato sound alike | Controller messages | Attack differences flattened by quantisation | Widen the grid and check controllers were written |
| Repeat count is wrong | Export settings | Repeats exported once by default | Set the unfold count and re-export |

Check whether events are present first, then durations and quantisation, and only then judge sound. Adjusting listening settings when events are missing achieves nothing; go back to the export options.

## Exercises and acceptance

Exercise one: export a score with a crescendo and rubato, then inspect tempo events, velocity levels and the grid in the DAW. You pass when you can say which marks became events and which did not, with evidence.

Exercise two: export a phrase with clear articulation using too fine a grid and compare with the original take. You pass when you can hear phrasing flattened and explain why a finer grid is not automatically more faithful.

Exercise three: export a score with grace notes and repeats and check the unfold count and grace note ticks item by item. You pass when you can state whether repeats unfolded and how many ticks grace notes took, and limit the conclusion to this score and these settings.

With these done, a score export should first prompt a settings check, then an event check, and only then a listening judgement. If your first move is to import and listen once, return to the check table and start at whether events are present.

### Related entries

See also: [[glossary:midi-protocol]], [[glossary:tempo]], [[glossary:velocity]], [[glossary:rubato]].
:::
