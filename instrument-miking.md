---
id: instrument-miking
site: prod
cat: A4
title: 乐器拾音
title_en: Miking Instruments
summary: 钢琴、吉他、鼓与人声的拾音点不同，移动几厘米就能改变音色
summary_en: Pianos, guitars, drums and voices need different pickup points. A few centimetres can change the tone.
level: standard
tags: [录音, 摆位, 乐器]
tags_en: [recording, placement, instruments]
alias: [乐器拾音, 乐器录音, 拾音点, 钢琴拾音, 吉他拾音, 鼓拾音, instrument miking]
links:
  - "[[instrument:piano]]"
  - "[[instrument:drum-kit]]"
  - "[[instrument:classical-guitar]]"
  - "[[glossary:microphone]]"
instances:
  - atepp-003869 | 钢琴独奏，弦槌与音板的拾音点差别明显
  - mutopia-001541 | 尼龙弦吉他，12 品与音孔的音色差别清楚
  - groove-000010 | 鼓组各鼓件距离近，适合听鼓皮与鼓边的选择
sources:
  - Eargle, The Microphone Book, 3rd ed., instrument miking chapters
  - Bartlett, Practical Recording Techniques, acoustic instrument chapters
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题

每种乐器的发声方式不同，拾音点决定了你听到的是哪一部分。钢琴的弦槌、吉他的音孔、鼓的鼓皮、人声的唇齿，位置差几厘米，音色就换一个方向。弦槌附近拿到的是击弦的攻击，音板附近拿到的是琴体的共鸣；音孔是空腔的低频，十二品是琴弦的细节；鼓皮中心是硬攻击，鼓边是鼓腔的体感；人声离嘴唇太近只剩气流，太远又失去字的边缘。同一支话筒放在这些位置，录到的是不同的乐器，这比换话筒型号的影响更大。先把拾音点当成一次创作决定，再谈设备。

## 信号链

声源 → 话筒 → 话放 → 转换器。乐器拾音先选点，再选距离，最后选指向。近点取攻击与细节，远点取整体与空间；双点拾音要先查相位，再谈混合比例。这个顺序不能倒过来：指向不能替代选点，距离不能替代乐器本身的平衡，话放也不能把错误的拾音点变对。近点把乐器切成局部，适合需要清晰攻击的段落；远点把乐器还原成整体，适合独奏或室内乐。双点拾音带来两路信号，也带来两路的时间差；在极性没查清之前混合，可能把最需要的那个频段抵消掉。把这条链记熟，摆位时就知道自己在链的哪一环。

## 摆位与参数

钢琴双话筒在弦上方 20 至 30 厘米，避开中央，分别偏向高低音区。木吉他对准 12 品，距离 15 至 25 厘米，略偏琴颈可减少音孔轰鸣。军鼓上话筒距鼓皮 3 至 5 厘米，指向鼓心。人声 15 至 25 厘米，加防喷罩。

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["E3","B3","E4","G4"],"label":"拾音点改变音色","label_en":"The pickup point changes the tone","hint":"先听合成近似，再听 GM 采样，注意指板噪声与音孔厚度","hint_en":"Compare synth and GM sample, listening for fret noise and body depth"}
```

这些数字是起点。钢琴话筒避开中央是为了不让中音区挤在一起，分别偏向高低音区才能让整台琴的宽度展开；木吉他的十二品位置兼顾指板噪声与琴体厚度，往琴颈偏一点能进一步收掉空腔轰鸣；军鼓上话筒指向鼓心偏边可以拿到攻击与鼓腔，太靠中心只剩鼓皮；人声十五到二十五厘米配合防喷罩，能在气流与字句清晰度之间取得平衡。每一次调整只改点、距离、指向中的一项，回听同一句，否则你无法知道是哪一项起作用。

```image
{"src":"assets/images/prod-instrument-miking.svg","alt":"乐器拾音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Miking Instruments: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

把乐器拾音写成固定流程。第一步，先听乐器本身：让演奏者弹一段，你在房间里走到不同位置，找出这件乐器最好听的发声部位，把位置记下来。第二步，按起点摆第一支话筒：钢琴在弦上方二十到三十厘米避开中央，木吉他在十二品十五到二十五厘米，军鼓上话筒三到五厘米指向鼓心，人声十五到二十五厘米加防喷罩。第三步，录一句短句，独听并记下音头、木质与金属的比例。第四步，以五厘米为步长移动话筒，每步录一遍，保持演奏力度一致，比较同一个比例如何变化。第五步，确定单点后再决定是否加第二支；加之前先查极性，再谈混合比例。第六步，选定后记下乐器、位置、距离、指向与话筒型号，作为下一次的起点。第七步，把这套流程换到另一件乐器上重复，验证"拾音点由发声方式决定"这条判断。

## 听什么

每移动 5 厘米录一次，听音头、木质与金属的比例。近点听手指与鼓棒细节，远点听乐器整体是否平衡。音头是判断拾音点的第一线索：离击弦点近，音头短而硬；离开一段距离，音头变圆，琴体与空气开始参与。木质与金属的比例决定乐器听起来是温暖还是明亮，木吉他上这一点尤其明显。近点会放大手指、指甲与鼓棒细节，这些细节在独奏里讨喜，在合奏里可能变成噪声；远点把乐器还原成整体，但也把房间一起收进来。每次只盯一项听，比一次评价全部更可靠；把几遍录音排在一起连续放，比单独听某一遍更容易听出方向性的变化。

## 常见故障定位

下面几种情形是乐器拾音常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 钢琴中音区挤成一团 | 双话筒都对着中央 | 分别偏向高低音区，避开中央 |
| 木吉他轰鸣 | 话筒对着音孔 | 移到十二品、略偏琴颈再听 |
| 军鼓只剩鼓皮没有腔体 | 话筒太靠鼓皮中心 | 向外移到鼓心偏边，距离不变 |
| 人声全是气流 | 距离过近或没用防喷罩 | 退到十五厘米以外并加防喷罩 |
| 双话筒合听某频段消失 | 极性相反 | 翻转其中一支再合听 |
| 越近越干净却越不自然 | 近点只取到局部 | 后退五到十厘米听整体是否恢复 |
| 指板噪声盖过琴体 | 话筒偏琴颈过多 | 向音孔方向回移一点，再比较 |
| 换话筒型号也没有改善 | 问题在拾音点而不在设备 | 回到发声部位重新选点 |

## 常见误解

一支话筒能录好所有乐器 → 发声方式不同，拾音点无法通用。越近越好 → 太近会放大气流、噪声与近讲效应。立体声必须两支同型号 → 不同型号也能用，但要先查相位与音色差。还要补一条：拾音点不是越靠发声源越好，很多时候稍微退开反而拿到更完整的乐器；再补一条：话放与转换器排在链条后面，它们无法修正选点错误。把这些误会放下，设备讨论才会回到乐器本身。

## 相关条目

进一步对照：[[instrument:piano]]、[[instrument:drum-kit]]、[[instrument:classical-guitar]]、[[glossary:microphone]]。
:::

::: en
```image
{"src":"assets/images/prod-instrument-miking-en.svg","alt":"乐器拾音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Miking Instruments: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Every instrument radiates sound differently, and the pickup point decides which part you hear. A piano hammer, a guitar soundhole, a drum skin and a singer's lips all change character when the microphone moves a few centimetres. Near the hammers you get the strike; near the soundboard you get the body. The soundhole is cavity low end, the 12th fret is string detail; the centre of a drum head is hard attack, the edge is shell body; too close to a singer's lips you get breath, too far you lose the edge of the words. The same microphone in those places records different instruments, and that matters more than the microphone model. Treat the pickup point as a creative decision before talking about gear.

## Signal chain

Source → microphone → preamp → converter. Choose the point first, then the distance, then the pattern. Close pickup gives attack and detail; distant pickup gives the whole instrument and the space. With two microphones, check phase before setting the blend. This order cannot be reversed: pattern cannot replace point, distance cannot replace the instrument's own balance, and a preamp cannot make a wrong point right. Close pickup slices the instrument into local parts, useful when the attack must be clear; distant pickup returns it to a whole, useful for solo or chamber work. Two microphones bring two signals and a time difference between them; mixing before checking polarity can cancel the very band you most need. Learn the chain and you will always know which link you are adjusting.

## Placement and settings

For piano, place two microphones 20 to 30 cm above the strings, off centre and angled toward the high and low registers. For acoustic guitar, aim at the 12th fret from 15 to 25 cm, slightly toward the neck to reduce boom from the soundhole. For snare, put the top microphone 3 to 5 cm above the head, aimed at the centre. For voice, work at 15 to 25 cm with a pop filter.

```audiolab
{"type": "instrument", "gm": "Acoustic Guitar (nylon)", "synth": "plucked", "phrase": ["E3", "B3", "E4", "G4"], "label": "The pickup point changes the tone", "label_en": "The pickup point changes the tone", "hint": "先听合成近似，再听 GM 采样，注意指板噪声与音孔厚度", "hint_en": "Compare synth and GM sample, listening for fret noise and body depth"}
```

These numbers are starting points. Keeping piano microphones off centre stops the middle register from crowding and lets the full width of the instrument open up; the 12th fret on acoustic guitar balances finger noise and body depth, and leaning toward the neck cuts cavity boom further; the snare top aimed off the centre takes both attack and shell, while dead centre leaves only the head; voice at fifteen to twenty-five centimetres with a pop filter balances breath against word clarity. Change only one of point, distance or pattern at a time and replay the same phrase, or you will not know which one made the difference.

## Walkthrough

Make instrument miking a fixed routine. First, listen to the instrument itself: have the player perform while you walk around the room and find where it sounds best, then note that spot. Second, set the first microphone at the starting point: 20 to 30 cm above piano strings off centre, 15 to 25 cm at the guitar's 12th fret, 3 to 5 cm above the snare head aimed at the centre, 15 to 25 cm with a pop filter for voice. Third, record a short phrase, solo it and note the balance of attack, wood and metal. Fourth, move the microphone in five-centimetre steps, recording each position while keeping the playing level constant, and compare how that balance changes. Fifth, once a single point is settled, decide whether a second microphone is needed; check polarity before discussing the blend. Sixth, write down the instrument, position, distance, pattern and microphone model for the next session. Seventh, repeat the routine on a different instrument to test the claim that the point follows the way the instrument radiates.

## What to listen for

Record at every 5 cm and compare the balance of attack, wood and metal. Close up, listen for fingers and sticks; farther away, check whether the instrument sounds balanced as a whole. The attack is the first clue to a pickup point: near the striking point it is short and hard, and farther out it rounds as the body and the air join in. The balance of wood and metal decides whether the instrument sounds warm or bright, most obvious on acoustic guitar. Close pickup amplifies fingers, nails and stick hits — welcome in a solo, noisy in an ensemble; distant pickup restores the whole instrument but brings the room along. Follow one item at a time rather than judging everything at once, and play several takes in sequence rather than one in isolation — that is when directional changes become clear.

## Troubleshooting

These are common detours in instrument miking. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Piano middle register crowds together | Both microphones aimed at the centre | Angle them toward the high and low registers |
| Acoustic guitar booms | Microphone aimed at the soundhole | Move to the 12th fret, slightly toward the neck |
| Snare is all head, no shell | Microphone too close to the head centre | Move toward off centre without changing distance |
| Voice is nothing but breath | Too close, or no pop filter | Back past fifteen centimetres and add a filter |
| A band disappears when two mics combine | Polarity is opposed | Flip one microphone and listen again |
| Closer sounds cleaner but less natural | Close point captures only a local part | Back off five to ten centimetres and check the whole |
| Fret noise covers the body | Microphone too far toward the neck | Move back toward the soundhole and compare |
| Changing microphones changes nothing | The fault is the point, not the gear | Go back and choose the radiating spot again |

## Common misconceptions

One microphone suits every instrument → the pickup point cannot be shared across different radiation patterns. Closer is always better → too close amplifies breath, noise and proximity effect. Stereo requires matched models → mismatched pairs can work, but check phase and tonal difference first. Two more: the point is not necessarily closest to the source — stepping back often gives a more complete instrument; and preamps and converters come later in the chain and cannot fix a wrong point. Set those aside and talk about equipment returns to the instrument itself.

## Related entries

See also: [[instrument:piano]], [[instrument:drum-kit]], [[instrument:classical-guitar]], [[glossary:microphone]].
:::
