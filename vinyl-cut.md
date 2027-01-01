---
id: vinyl-cut
site: prod
cat: A8
order: 463
title: 黑胶刻片
title_en: Vinyl Cutting
summary: 黑胶刻片受侧长、低频与高频三条物理限制，母带要另做一版。
summary_en: A vinyl cut is limited by side length, low-end motion and high-frequency heat, so it needs its own master.
level: standard
tags: [母带, 黑胶, 刻片, 低频, 动态]
tags_en: [mastering, vinyl, cutting, low end, dynamics]
alias: [黑胶刻片, 黑胶母带, 刻片, vinyl cut, lacquer cut]
links:
  - "[[glossary:headroom]]"
  - "[[glossary:lufs]]"
  - "[[glossary:limiter]]"
  - "[[glossary:phase]]"
instances:
  - pdmx-001129 | 贝多芬第五的定音鼓与低弦冲击密集，适合检查低频是否该收成单声道
  - groove-000008 | 灵魂乐鼓循环的低频稳定，适合对照刻片前后底鼓与贝斯的重心
  - aria-002937 | 霍尔斯特《行星》的铜管与打击动态大，适合观察高潮段是否需要让刻片头留余量
sources:
  - Katz, Bob，Mastering Audio（Focal Press）— 黑胶预母带、刻片电平与低频处理章节。
  - AES（Audio Engineering Society）关于黑胶刻片与纹槽几何的公开论文 — 刻片头运动与高频过热的依据。
  - RIAA 均衡曲线（Recording Industry Association of America）— 刻片与回放的低频补偿口径。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
黑胶不是把 24 位 WAV 换个容器。刻片头要在有限的时间里推动纹槽：低频振幅太大就会跳针，高频能量太高会烧刻片头，单面太长则纹槽变窄、电平下降。

## 三条物理限制

第一是侧长。12 英寸 33 转的单面通常控制在 18 到 22 分钟，越长，纹槽越密，可用的电平与高频越少。第二是低频。左右声道反相的低频会让刻片头垂直行程过大，通常把 100 Hz 以下收成单声道，或至少检查相位。第三是高频。密集的齿音、失真吉他与强压缩的镲片会让刻片头过热，刻出的纹槽回放时发糙。

## 为黑胶另做一版母带

| 问题 | 刻片上的后果 | 母带上的做法 |
| --- | --- | --- |
| 单面超过 22 分钟 | 纹槽变窄、电平下降 | 拆面或调整曲序 |
| 低频反相 | 刻片头行程过大、跳针 | 100 Hz 以下转单声道 |
| 高频过密 | 刻片头过热、回放失真 | 轻降 8 到 12 kHz，减少削波 |
| 整体过响 | 刻片头没有余量 | 留 3 到 6 dB 峰值余量 |
| 尾音太长 | 纹槽间距不够 | 收短尾音或换曲序 |

## 刻片前的检查

先问厂方要刻片规格：转速、单面时长、是否半速刻片、是否需要 DMM。若一张专辑超过两面容量，先决定拆成双张还是删曲，再开始刻片；曲序定了再改，试刻也要重做。再单独做一版黑胶母带：不追求流媒体响度，保留更多动态；低频收单声道；高频做轻微柔化；每面最后一首的尾音留够空间。试刻必须听，尤其听每面最后一首的内圈。刻片厂通常还要一份曲序表，写清每面时长与首尾淡出，和母带一起交能减少来回。

```audiolab
{"type":"instrument","gm":"Timpani","synth":"perc","phrase":["C2","G2","C2","G1"],"label":"低频的行程","label_en":"Low-end travel","hint":"注意低频脉冲的幅度，刻片头要为此留出余量","hint_en":"Hear the size of the low pulses; the cutter head needs room for them"}
```

## 不该做的事

不要把流媒体母带直接送刻片，也不要在刻片后再做有损编码。黑胶的动态与底噪和数字母带不同，A/B 时先对齐响度。内圈失真、跳针与高频过热往往不是靠均衡能补救的，严重时只能重刻或换曲序。黑胶适合完整专辑与有仪式感的发行，不适合把响亮当成唯一目标的单曲。

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道黑胶不是在塑料上复制一个 WAV 文件，而是刻片头在旋转的漆盘上推动一条连续纹槽；也要知道单面时长有限，纹槽越密，能放进去的信息越少。你不必先学刻片机结构，但要分清数字母带与黑胶预母带：前者面向流媒体响度，后者面向刻片头的物理行程。学完应能回答三件事：黑胶刻片是什么，为什么侧长、低频与高频构成三条硬限制，以及怎么从试刻的内圈判断母带是否可用。本页提到的十八到二十二分钟、一百赫兹、八到十二千赫兹与三到六分贝都是起点示例，用来建立第一次沟通的尺度；真正的规格要向厂方索取。后面所有判据都围绕三条线：一面能放多久，刻片头要走多远，以及试刻后内圈是否还能听。

## 为什么这些判据成立

刻片头要在有限时间里推动纹槽，这决定了三条限制不是风格偏好而是物理边界。单面十八到二十二分钟是起点：越长，纹槽越密，可用电平与高频越少，最后一首的内圈最先出问题。左右声道反相的低频会让刻片头垂直行程过大，严重时会跳针，所以把一百赫兹以下收成单声道，或至少先检查相位；这不是为了听起来更厚，而是为了让刻片头走得动。密集的齿音、失真吉他与强压缩的镲片会让刻片头过热，刻出的纹槽回放时发糙，所以高频只做轻微柔化，而不是整体削暗。整体过响会让刻片头没有余量，留三到六分贝峰值余量是为了给刻片留空间；流媒体母带追求响度，正因为它不面对这条边界。尾音太长会占掉纹槽间距，所以每面最后一首要留够空间。曲序定了再改，试刻也要重做，因此先决定拆面还是删曲再开始。试刻必须听，尤其听每面最后一首的内圈，因为数字文件里看不出内圈失真。A/B 时先对齐响度，是因为黑胶的动态与底噪和数字母带不同，不对齐就会把差异误判成好坏。内圈失真、跳针与高频过热往往不是靠均衡能补救的，严重时只能重刻或换曲序。

```image
{"src":"assets/images/prod-vinyl-cut.svg","alt":"黑胶刻片的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Vinyl Cutting: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先向厂方要刻片规格，起点是转速、单面时长、是否半速刻片、是否需要 DMM。
2. 把曲序按面排好，起点是算出每面时长；超过两面容量时先决定双张还是删曲。
3. 单独做一版黑胶母带，起点是不追求流媒体响度、保留更多动态。
4. 检查低频相位，起点是把一百赫兹以下收成单声道；至少先确认没有反相。
5. 轻微柔化高频，起点是处理八到十二千赫兹一带最密集的区域，而不是整体削暗。
6. 留峰值余量，起点是三到六分贝；再确认每面最后一首的尾音不会占掉纹槽间距。
7. 做试刻并实听，起点是每面最后一首的内圈；同步交一份曲序表，写清每面时长与首尾淡出。
8. 回到本页 audiolab，听低频脉冲的幅度，再想刻片头要为此留出的行程；若你能说出哪一条限制对应哪一种听感，这套判据已经可用。

## 具体案例

示例一，贝多芬第五的定音鼓与低弦冲击密集：起点是检查低频是否该收成单声道，把反相造成的垂直行程先排除，再听冲击是否还在。示例二，灵魂乐鼓循环的低频稳定：起点是用它对照刻片前后底鼓与贝斯的重心，确认收单声道没有把律动改成一团。示例三，霍尔斯特《行星》的铜管与打击动态大：起点是观察高潮段是否需要给刻片头留余量，把峰值收紧之前先确认动态没有被压平。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，时间与频率范围都只是起点示例，结论要来自你的试刻与厂方规格。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 内圈听起来发糙 | 单面太长，纹槽间距不够 | 起点是拆面或调整曲序，再试刻 |
| 播放时跳针 | 低频反相让刻片头垂直行程过大 | 起点是把一百赫兹以下收成单声道 |
| 高频回放发硬 | 高频能量过密，刻片头过热 | 起点是轻微柔化八到十二千赫兹，减少削波 |
| 高潮段失去冲击 | 整首被过响母带压平 | 起点是留三到六分贝峰值余量，保留动态 |
| 每面最后一首尾音被切 | 尾音占掉纹槽间距 | 起点是收短尾音或换曲序 |
| A/B 判断失真 | 没有先对齐响度 | 起点是先把两条对齐，再比较动态与音色 |
| 试刻反复重做 | 曲序在试刻后才改 | 起点是定稿曲序并附曲序表，再送厂 |
| 刻片后声音变差 | 刻片后又做了有损编码 | 起点是让刻片链路止于母带，不再编码 |

## 练习与验收标准

练习一：为一面专辑排曲序并算出时长。验收：能说明超过容量时为什么先决定拆面或删曲。练习二：检查一条低频密集轨的相位。验收：能判断何时该把一百赫兹以下收成单声道。练习三：把流媒体母带与黑胶预母带对齐响度后对照。验收：能指出动态与峰值余量的差别，而不是只说哪个更响。练习四：听一张试刻的每面最后一首内圈。验收：能说出内圈失真该从曲序还是母带去找原因。四项全过，才说明你能把黑胶当成有物理边界的交付流程，而不是换一种文件格式。

## 相关条目

进一步对照：[[glossary:headroom]]、[[glossary:lufs]]、[[glossary:limiter]]、[[glossary:phase]]。
:::

::: en
Vinyl is not a 24-bit WAV in another container. The cutter has to move a groove in limited time: too much low-frequency amplitude and the stylus jumps, too much high-frequency energy and the cutter head overheats, too long a side and the grooves narrow and the level drops.

```image
{"src":"assets/images/prod-vinyl-cut-en.svg","alt":"黑胶刻片的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Vinyl Cutting: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Three physical limits

Side length first. A 12-inch side at 33 rpm usually stays between 18 and 22 minutes; longer means tighter grooves and less available level and high end. Low end second. Out-of-phase bass makes the cutter head travel too far vertically, so everything below 100 Hz is usually summed to mono, or at least checked for phase. High end third. Dense sibilance, distorted guitars and heavily compressed cymbals heat the head, and the groove plays back rough.

## Cut a separate master

| Problem | What happens at the lathe | What to do in the master |
| --- | --- | --- |
| A side over 22 minutes | Narrower grooves, lower level | Split the side or change the order |
| Out-of-phase bass | Excessive head travel, jumps | Sum below 100 Hz to mono |
| Dense high end | Overheated head, distorted playback | Ease 8 to 12 kHz, reduce clipping |
| Overall too loud | No headroom for the cutter | Leave 3 to 6 dB peak margin |
| Very long tails | Not enough groove spacing | Shorten tails or resequence |

## Checks before cutting

Ask the plant for its specs: speed, side length, half-speed or DMM. If an album exceeds two sides, decide between a double LP and cutting a track before work starts; changing the order later means a new test cut. Then make a separate vinyl master: less loud than the streaming version, more dynamics kept, bass summed, highs gently softened, and enough room at the end of each side. A test cut must be heard, especially the inner groove of the last track on each side. The plant usually wants a running-order sheet with side timings and fade points, and sending it with the master saves a round of questions.

```audiolab
{"type": "instrument", "gm": "Timpani", "synth": "perc", "phrase": ["C2", "G2", "C2", "G1"], "label": "Low-end travel", "label_en": "Low-end travel", "hint": "注意低频脉冲的幅度，刻片头要为此留出余量", "hint_en": "Hear the size of the low pulses; the cutter head needs room for them"}
```

## What not to do

Do not send the streaming master straight to the cutter, and do not encode lossily after cutting. Vinyl has a different noise floor and dynamic feel, so match loudness before A/B. Inner-groove distortion, jumps and high-frequency heat rarely respond to EQ; severe cases mean recutting or changing the running order. Vinyl suits a complete album and a release with ceremony, not a single whose only goal is loudness.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that vinyl does not copy a WAV into plastic but asks a cutter head to move one continuous groove across a rotating lacquer, and that a side holds only so much groove. You need no knowledge of lathe mechanics, but you must separate a streaming master from a vinyl pre-master: the first aims at streaming loudness, the second at the physical travel of the cutter. By the end you should answer three questions: what a vinyl cut is, why side length, low end and high end form three hard limits, and how the inner groove of a test cut tells you whether a master is usable. The eighteen to twenty-two minutes, a hundred hertz, eight to twelve kilohertz and three to six decibels here are starting examples for a first conversation; the real specification must come from the plant. Every criterion turns on three lines: how long a side can run, how far the cutter must travel, and whether the inner groove still sounds right after a test cut.

## Why these criteria hold

The cutter has to move a groove in limited time, which turns all three limits into physics rather than taste. Eighteen to twenty-two minutes per side is a starting point: the longer the side, the tighter the grooves and the less available level and high end, with the last track's inner groove failing first. Out-of-phase low end makes the head travel too far vertically and can cause jumps, so everything below a hundred hertz is summed to mono, or at least checked for phase; the point is travel, not thickness. Dense sibilance, distorted guitars and heavily compressed cymbals overheat the head and the groove plays back rough, so the highs get a gentle softening rather than a global cut. An overall loud master leaves the cutter no headroom, so three to six decibels of peak margin is kept; the streaming master pursues loudness precisely because it does not face this boundary. Long tails eat groove spacing, so the last track on each side needs room. Changing the order after locking it means a new test cut, so the double-LP or track-drop decision comes first. A test cut must be heard, especially the inner groove of the last track on each side, because a digital file cannot reveal inner-groove distortion. Loudness must be matched before A/B, since vinyl has a different dynamic feel and noise floor. Inner-groove distortion, jumps and high-frequency heat rarely respond to EQ, so severe cases mean recutting or changing the order.

## Executable steps: how to hear it

1. Ask the plant for its specs, starting with speed, side length, half-speed cutting and whether DMM is needed.
2. Sequence the record by side, starting with the timing of each side; if it exceeds two sides, decide between a double LP and dropping a track.
3. Make a separate vinyl master, starting with less loudness than the streaming version and more dynamics kept.
4. Check low-end phase, starting by summing below a hundred hertz to mono; at minimum confirm there is no inversion.
5. Soften the highs gently, starting with the densest area around eight to twelve kilohertz rather than a global cut.
6. Leave peak margin, starting with three to six decibels, then confirm the last track's tail does not eat groove spacing.
7. Cut a test and listen to it, starting with the inner groove of the last track on each side; send a running-order sheet with side timings and fade points.
8. Return to the audiolab on this page, hear the size of the low pulses, then picture the travel the cutter needs. If you can say which limit matches which sound, the criteria are working.

## A concrete case

Case one: the dense timpani and low strings of Beethoven's Fifth. Start by checking whether the low end should be summed to mono, ruling out phase-induced vertical travel before judging the impact. Case two: a soul groove with steady low end. Start by comparing the centre of kick and bass before and after the cut, confirming that summing did not turn the groove into a blur. Case three: the wide dynamics of Holst's Planets. Start by watching whether the climax needs headroom for the cutter, and make sure the dynamics are not flattened before peaks are controlled. All three are in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here, and times and ranges are starting examples only. The conclusion must come from your test cut and the plant's specification.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| The inner groove sounds rough | The side is too long and grooves too tight | Start by splitting the side or changing the order, then cutting again |
| The stylus jumps | Out-of-phase low end makes the head travel vertically | Start by summing below a hundred hertz to mono |
| Playback highs sound hard | Dense high end overheated the head | Start by gently easing eight to twelve kilohertz and reducing clipping |
| The climax loses impact | An over-loud master flattened dynamics | Start by leaving three to six decibels of peak margin |
| The last track's tail is cut | The tail consumed groove spacing | Start by shortening the tail or changing the order |
| The A/B judgement is wrong | Loudness was not matched | Start by matching levels, then comparing dynamics and tone |
| Test cuts keep being redone | The order changed after the test | Start by locking the order and sending a running-order sheet |
| Sound degrades after the cut | A lossy encode followed cutting | Start by ending the chain at the master with no further encoding |

## Exercises and acceptance criteria

Exercise one: sequence one side of a record and calculate its timing. Pass: you can say why a side over capacity forces a split or a drop before cutting. Exercise two: check the phase of a low-end-heavy track. Pass: you can say when below a hundred hertz should be summed. Exercise three: compare a streaming master and a vinyl pre-master at matched loudness. Pass: you can name the difference in dynamics and peak margin rather than just which is louder. Exercise four: listen to the inner groove of the last track on each side of a test cut. Pass: you can say whether to look at the running order or the master. Pass all four and you can treat vinyl as a delivery process with physical boundaries rather than another file format.

## Related entries

See also: [[glossary:headroom]], [[glossary:lufs]], [[glossary:limiter]], [[glossary:phase]].
:::
