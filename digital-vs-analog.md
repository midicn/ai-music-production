---
id: digital-vs-analog
site: prod
cat: A4
title: 数字与模拟
title_en: Digital and Analogue
summary: 模拟加噪声与饱和，数字加量化与时钟误差，差别在方式
summary_en: Analogue adds noise and saturation, digital adds quantisation and clock error. The method differs.
level: standard
tags: [录音, 模拟, 数字]
tags_en: [recording, analogue, digital]
alias: [模拟录音, 数字录音, 模拟与数字, analog vs digital, analogue, digital]
links:
  - "[[glossary:bit-depth]]"
  - "[[glossary:dither]]"
  - "[[period:contemporary]]"
instances:
  - mutopia-000180 | 十二分钟的连续长音，模拟介质会随时间长出嘶声
  - atepp-005000 | 变奏尾段的极弱长音，最考验两种介质的底噪
  - cyberhymnal-001740 | 持续和弦没有打击瞬态，差别只剩底噪与高频
sources:
  - Watkinson, The Art of Digital Audio, conversion and storage chapters
  - AES Convention paper on tape saturation and digital capture
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要同一段演奏的两种记录，或者一条能重复渲染的干净数字素材；不需要一台磁带机，但要能在安静的段落里分辨底噪与高频，并在鼓点上听瞬态被削圆的程度。读完应当会做四件事：说清两种介质各自给声音加了什么；按模拟与数字各自的起点电平设定峰值；解释为什么想要模拟染色时先录干净再过磁带；用弱奏尾音与瞬态边缘做一次可核查的对照。下面的电平范围是起点，不是标准值，先把这条立住，后面才不会把"模拟更暖"当成介质本身的属性。

## 问题

模拟录音把声音存成磁带的磁化强度，数字录音把它存成一串采样值。两者都会改变声音，只是改变的方式不同：一边加噪声与饱和，另一边加量化与时钟误差。把差别说成"模拟温暖、数字冰冷"没有帮助，因为温暖来自具体的饱和曲线与高频损失，冰冷多来自量化噪声与转换误差；只要说清楚加了什么，就能预测什么时候该用哪一种。模拟的改动与电平和时长有关，录得越满、时间越长，染色越明显；数字的改动与位深、采样时刻有关，在电平足够时几乎听不出来。选择不是信仰问题，而是这段素材更需要哪种改动的问题。

## 信号链

模拟链是话筒、话放、磁带机；数字链把磁带机换成转换器与文件。磁带会压缩瞬态、随时间长出嘶声，每复制一次再糊一点；数字复制在逐位相同的意义上不损失。信号链的差异决定了工作流：模拟链上每一次复制都要算成本，所以母带处理少、编排先行；数字链上复制没有损失，可以随时分轨、试听与回退。磁带对瞬态的压缩来自磁粉的饱和特性，鼓点会被削圆一点；数字链在电平合适时保留原始边缘，但如果输入过载，削波是硬的、不可恢复的。两种链都有各自的底噪，模拟来自磁粉与电路，数字来自量化与转换，听感不同但都需要提前留出余量。

## 摆位与参数

模拟段把峰值压在饱和点以下 3 至 6 dB，数字段峰值落在 -12 至 -6 dBFS。用 24 位采集，把余量留给弱奏，不要靠推子补。想要模拟染色时，先在数字域录干净，再单独过一道磁带。

```audiolab
{"type":"instrument","gm":"Cello","synth":"bowed","phrase":["C3","G3","C4"],"label":"持续音背后的安静","label_en":"The silence behind sustained notes","hint":"听长音之间有多干净，再想磁带会在这里长出什么","hint_en":"Hear how clean the gaps are, then imagine what tape would grow there"}
```

这些数值是起点。模拟峰值压在饱和点以下，是为了让瞬态还有空间，同时保留一点磁带愿意给出染色；推得太低，嘶声相对变明显，推得太高，瞬态被压死。数字峰值落在负十二到负六 dBFS，是给突发峰值留余量的起点，不是必须填满的目标；24 位采集把弱奏的量化余量留够，后期推子不需要去补录时没留下的信噪比。想要模拟染色时先录干净，是因为磁带是一道不可逆的处理：先录进磁带再想去掉染色，比在干净文件上过一次磁带困难得多。

```image
{"src":"assets/images/prod-digital-vs-analog.svg","alt":"数字与模拟的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Digital and Analogue: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把对照写成固定流程。第一步，选一段包含弱奏尾音和一个清晰瞬态的素材，最好是同一演奏的两种记录。第二步，先听弱奏之后的空隙：模拟版应当有嘶声，数字版是均匀安静；把音量降到舒适位置，不要为了找嘶声抬高监听。第三步，听瞬态：比较鼓点或拨弦起音被削圆的程度，模拟通常会软一点，数字保留原来的尖。第四步，按起点设电平：模拟峰值在饱和点以下三到六 dB，数字峰值在负十二到负六 dBFS，24 位采集。第五步，确认余量是按素材和设备的起点，而不是标准答案；弱奏多就多留一点。第六步，若要模拟染色，先在数字域录干净，再单独过一道磁带，比较处理前后的瞬态与底噪。第七步，记下两种记录在底噪、瞬态与高频上的具体差别，而不是只写"模拟更暖"。

## 具体案例

库里的三条都是可核查的素材，能按上面几步练耳朵，但本身不含录音介质对照。十二分钟的连续长音那条适合听时间带来的变化：选开头与靠后的两段弱奏，比较背景嘶声是否随时间增长；这条只是音乐参照，模拟介质长出嘶声需要你自己用相应记录去验证。变奏尾段的极弱长音那条最考验两种介质的底噪：把尾音单独循环，先听数字版的均匀安静，再听模拟版在同样位置的嘶声；极弱段落最容易暴露底噪差别。持续和弦那条没有打击瞬态，差别只剩底噪与高频：用它练"去掉瞬态之后还剩什么"这个判断，先确认两种记录在高频上的明暗，再确认安静段落的噪声形状。这些参照只提供可听内容，不代表你的设备会有相同的噪声或饱和特性。

## 听什么

对比同一次演奏的两种记录：模拟版的弱奏尾音背后有嘶声，数字版是均匀的安静。再听瞬态，模拟常把鼓点削圆一点，数字保留原来的尖。听底噪时先降低监听音量，把注意力放在音符之间的空隙，那里没有旋律掩盖噪声；再慢慢回到正常音量，确认噪声在整段里是否均匀。听瞬态时挑一个孤立的鼓点或拨弦，分别听起音的前几十毫秒：被削圆的起音少了攻击的棱角，保留的尖则更直接。两种听法都要在同一段落上来回切换，而不是听一遍模拟再听一遍数字；记忆会迅速抹掉细节。把结论写成"嘶声多少、瞬态圆尖、高频明暗"三项，比笼统的暖与冷更可核查。

## 失败案例与排查

下面几种情形是两种介质对照常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 数字录出来有硬削波 | 峰值设得太满 | 回到负十二到负六 dBFS 的起点重录 |
| 模拟版嘶声盖过弱奏 | 峰值压得过低 | 向饱和点靠近一些，但保留三到六 dB 余量 |
| 模拟鼓点没有攻击 | 磁带饱和过度 | 降低模拟段电平，再听瞬态是否回来 |
| 先过磁带再想去掉染色 | 处理顺序反了 | 回到干净数字文件，重新过一道磁带 |
| 两种版本响度不同却直接比较 | 电平没有匹配 | 先对齐响度，再判断音色差别 |
| 抬高监听找嘶声反而听错 | 监听过量带来疲劳 | 降低音量，在舒适位置重听空隙 |
| 以为位深越高越像模拟 | 位深只改变噪声底 | 回到噪声与瞬态两个可听判据 |
| 复制多次后模拟越来越糊 | 模拟复制有累积损失 | 减少复制次数，保留一次母版 |

## 常见误解

数字就是原声 → 采样与量化同样是一种改写。模拟一定更暖 → 暖来自饱和与高频损失，不是介质本身。位深越高越像模拟 → 位深只决定噪声底。还要补两条：数字复制的逐位相同不等于听感永远不变，转换与处理仍会引入误差；模拟的染色也不是越多越好，过度的饱和会把瞬态压死。把介质当成一组可描述的改动，而不是一种信仰，才谈得上选择。

## 练习与验收标准

验收看动作，不看说法。第一，能说清模拟与数字各给声音加了什么，各举一项。第二，能按起点设出模拟与数字两档峰值，并解释为什么它们是起点。第三，能解释为什么想要模拟染色要先录干净再过磁带。第四，能用弱奏尾音与瞬态边缘做一次可核查对照，并写出三项具体差别。第五，能说明为什么提高位深不等于更暖。第六，能在表格八种症状里认出至少三种并给出动作。六项里独立做到五项，就可以把这套判断用到自己的工程；做不到的回到对应那一节。

## 相关条目

进一步对照：[[glossary:bit-depth]]、[[glossary:dither]]、[[period:contemporary]]。
:::

::: en

```image
{"src":"assets/images/prod-digital-vs-analog-en.svg","alt":"数字与模拟的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Digital and Analogue: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need two records of the same performance, or a clean digital source you can render repeatedly; a tape machine is not required, but you must be able to tell floor noise from high-frequency loss in quiet passages and hear how much a transient has been rounded on a drum hit. By the end you should be able to say what each medium adds to the sound; set peaks from the respective starting ranges; explain why tape colour is best applied after a clean digital capture; and make a checkable comparison using soft tails and transient edges. The levels below are starting points, not standards — fix that idea first or warmer-sounding analogue will keep being treated as a property of the medium itself.

## The problem

Analogue recording stores sound as magnetisation on tape; digital recording stores it as a stream of samples. Both change the sound, each in its own way: one adds noise and saturation, the other quantisation and clock error. Saying analogue is warm and digital is cold does not help, because warmth comes from a specific saturation curve and high-frequency loss, while coldness often comes from quantisation noise and conversion error. Name what is added and you can predict when to use each. Analogue changes depend on level and duration: the fuller and longer the recording, the more audible the colour. Digital changes depend on bit depth and sampling instants and are nearly inaudible at proper levels. The choice is about which change the material needs, not about belief.

## Signal chain

The analogue chain is microphone, preamp, tape machine. The digital chain replaces the tape machine with a converter and a file. Tape compresses transients, grows hiss over time and blurs with every copy; a digital copy stays bit-for-bit identical. The difference shapes the workflow: on tape every copy has a cost, so mastering decisions are few and arrangement comes first; digitally, copies are free and you can split, audition and undo at will. Tape's transient compression comes from the saturation of the magnetic particles, so drum hits soften slightly; the digital chain keeps the original edge at proper levels, but overload clips hard and irreversibly. Both chains have a floor — tape from particles and circuitry, digital from quantisation and conversion — and both need headroom reserved in advance.

## Placement and settings

Keep analogue peaks 3 to 6 dB below the saturation point, and digital peaks between -12 and -6 dBFS. Record at 24 bits and leave headroom for the soft passages instead of fixing them with a fader. If you want tape colour, record clean digitally first and pass the signal through tape afterwards.

```audiolab
{"type": "instrument", "gm": "Cello", "synth": "bowed", "phrase": ["C3", "G3", "C4"], "label": "The silence behind sustained notes", "label_en": "The silence behind sustained notes", "hint": "听长音之间有多干净，再想磁带会在这里长出什么", "hint_en": "Hear how clean the gaps are, then imagine what tape would grow there"}
```

These values are starting points. Analogue peaks below saturation leave room for transients while retaining a little of the colour tape likes to give; too low and hiss becomes relatively obvious, too high and transients are crushed. Digital peaks between minus twelve and minus six dBFS leave room for unexpected peaks as a starting point, not a level to fill; 24-bit capture leaves enough quantisation headroom for soft passages so a fader does not have to recover a signal-to-noise ratio that was never recorded. Record clean first if you want tape colour, because tape is an irreversible process: removing colour after the fact is far harder than passing a clean file through tape once.

## Executable steps

Make the comparison a fixed routine. First, choose a passage with a soft tail and one clear transient, ideally two records of the same performance. Second, listen to the space after the soft note: the analogue version should carry hiss, the digital one even silence; lower the monitor level to a comfortable position and do not raise it to hunt for hiss. Third, listen to the transient: compare how much a drum or plucked attack has been rounded; analogue usually softens it, digital keeps the edge. Fourth, set levels from the starting points: analogue peaks three to six dB below saturation, digital peaks between minus twelve and minus six dBFS, captured at 24 bits. Fifth, treat the headroom as a starting point for your material and gear, not a fixed answer; leave more when soft passages dominate. Sixth, if tape colour is wanted, record clean digitally and pass through tape once, comparing the transient and floor before and after. Seventh, write down the specific differences in noise, transient and top end rather than simply calling one warmer.

## Concrete cases

The three references in the library are checkable material for the steps above, though none contains a medium comparison. The twelve-minute continuous note suits listening for change over time: pick a soft passage near the start and another later, and compare whether background hiss grows; the reference only supplies music, and the growth of tape hiss must be verified with an actual recording. The very soft tail of the variation suits checking the two floors: loop the tail alone, hear the digital version's even silence, then the analogue hiss in the same spot; soft passages expose floor differences most readily. The sustained chord has no transient, leaving only noise and high frequencies: use it to practise the judgement of what remains without attacks — first compare the brightness of the two records, then the shape of the noise in the quiet passages. These references supply playable material; they do not prove your equipment has the same noise or saturation.

## What to listen for

Compare two recordings of one performance: behind the soft tails, the analogue version has hiss, the digital one has even silence. Listen to transients too; tape rounds the drum attack slightly, while digital keeps the original edge. To hear the floor, lower the monitor level and put your attention in the gaps between notes where no melody masks the noise; then return to normal level and check whether the noise stays even across the section. To hear a transient, pick an isolated hit and focus on its first moments: a rounded attack loses its edge, a preserved one stays direct. Both comparisons must alternate on the same passage rather than playing one whole version then the other, because memory erases detail quickly. Write the conclusion as three items — how much hiss, rounded or sharp attack, bright or dark top — which is more checkable than warm versus cold.

## Failure cases and troubleshooting

These are common detours when comparing media. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Digital recording clips harshly | Peak set too full | Re-record from the minus-twelve-to-minus-six dBFS starting point |
| Analogue hiss covers soft passages | Peak set too low | Move closer to saturation, keeping three to six dB of margin |
| Analogue drums have no attack | Tape saturated too far | Lower the analogue level and listen for the transient to return |
| Tape colour applied before the clean capture | Processing order reversed | Return to the clean digital file and pass through tape again |
| Versions compared at different loudness | Levels not matched | Align loudness before judging tone |
| Raising monitors to find hiss misleads the ear | Excessive monitoring level | Lower it and listen to the gaps again |
| More bits assumed to sound more analogue | Bit depth only changes the floor | Return to the two audible tests: noise and transient |
| Tape copies grow duller each time | Analogue copying accumulates loss | Reduce copies and keep one master |

## Common misconceptions

Digital is the original sound → sampling and quantisation are a rewrite as well. Analogue is always warmer → warmth comes from saturation and high-frequency loss, not the medium. More bits sound more analogue → bit depth only sets the noise floor. Two more: bit-identical digital copies do not mean the result can never change, since conversion and processing still introduce error; and more tape colour is not automatically better, since heavy saturation crushes transients. Treat the medium as a set of describable changes rather than an article of faith and a choice becomes possible.

## Practice and acceptance criteria

Judge actions, not claims. One: name one thing each medium adds to the sound. Two: set both analogue and digital peaks from the starting points and explain why they are starting points. Three: explain why tape colour is applied after a clean digital capture. Four: make a checkable comparison using a soft tail and a transient, and write three specific differences. Five: explain why a higher bit depth does not sound warmer. Six: recognise at least three of the eight symptoms and give an action for each. Manage five of the six independently and the routine is ready for your sessions; revisit the relevant section for the rest.

## Related entries

See also: [[glossary:bit-depth]], [[glossary:dither]], [[period:contemporary]].
:::
