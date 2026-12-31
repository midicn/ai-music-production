---
id: digital-audio-cables
site: prod
cat: B5
title: 数字音频线缆
title_en: Digital Audio Cables
summary: 数字线传的是码流，阻抗与长度不对时误码率上升，声音先变得不稳。
summary_en: A digital cable carries a bitstream; wrong impedance or length raises error rates and the sound turns unstable.
level: core
tags: [数字线缆, 阻抗, AES3, ADAT]
tags_en: [digital cable, impedance, AES3, ADAT]
alias: [数字线, AES3, S/PDIF, ADAT, 同轴线]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:bit-depth]]"
  - "[[glossary:latency]]"
instances:
  - groove-000000 | 138 BPM 放克鼓组，数字链路出错时镲片会先出现细碎的杂音（C1）
  - atepp-000122 | 德彪西练习曲的和弦，码流失步时高频会变得粗糙（C1）
  - cyberhymnal-000000 | 苏格兰诗篇的管风琴，长音最能听出数字链路是否稳定（C1）
sources:
  - AES3 与 S/PDIF 的阻抗与电平差异，参考公开标准说明。
  - 数字线缆长度对误码的影响；接口厂商技术资料是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能认出常见的数字接口：卡侬口上的 AES3、同轴或光纤的 S/PDIF、光纤的 ADAT，也知道采样率是什么，能在设备菜单里找到数字输入的状态与错误计数。不需要示波器，但要能换一根线、换一个口，并在换完以后重新听同一段素材。读完你应该能回答四件事：数字链路为什么有"半坏不坏"的中间状态；阻抗、长度与电磁干扰各自通过什么途径制造误码；为什么排查要从最短的一段开始；光纤什么情况下反而不如同轴稳。更重要的是，你要能用错误记录和可重复的听感对照定位故障段，而不是凭"高频发毛"就换线。下面出现的长度与阻抗数值是选型和排查的起点，不是所有设备通用的承诺，具体以接口说明为准。

## 难在哪

数字线看起来和模拟线差不多，其实是两回事。它传的是采样点组成的码流，线材阻抗不对、长度过长或接头氧化，都会让接收端认错位，严重的直接失锁，轻微的表现为偶发爆音或高频毛刺。数字不是"要么通要么不通"，它有中间状态。

这个中间状态正是难查的地方：误码率低到一定程度时，锁定指示可能仍然亮着，错误计数却悄悄增加，听感上只是偶发的一点不稳。故障还常常和时间、温度、线材被碰动有关，安静段落里更容易被听到，一放到密集段落就被掩盖。把这种间歇性的毛刺直接归为"线材贵不贵"或"时钟好不好"，会把排查方向带偏。先确认它是数字链路的问题，再谈线材档次；模拟系统的哼声、射频干扰和接触不良也会造成类似听感，但机理与处理方式都不同。

## 它怎么工作

AES3 用 110 欧姆平衡线，S/PDIF 同轴用 75 欧姆，光纤用塑料或玻璃纤维。阻抗不匹配会在接头处反射，方波边沿变钝，接收端采样窗口变窄。时钟信息与音频数据在同一码流里，误码会同时影响两者。长距离传输时衰减与抖动累积，超过几十米就要考虑重新分配或改用光纤。光纤不受电磁干扰，但弯折半径太小时会漏光。

把机理拆开看，排查就有方向了。阻抗失配造成的是反射：信号沿线缆走到阻抗突变处会有一部分折返，与后续边沿叠加，接收端看到的跳变沿变钝，判决时刻的余量缩小。长度增加带来的是衰减与高频损失，边沿越钝，对抖动越敏感。平衡传输靠两根线上的电压差抵消共模干扰，所以两根线的长度、绞合和焊接质量都算数；同轴靠屏蔽层回流，阻抗由线径、介质和接头几何共同决定，不能只看接头长得像不像。光纤切断的是电磁干扰这条路径，但把风险换成了弯折损耗和接头污染：弯得太急会漏光，端面有指纹或灰尘会让接收功率掉下来。这些数值是常见接口的选型起点，实际允许距离要看标准和线材规格，不要当成一条固定上限。

## 参数与做法

同轴用 75 欧姆视频线或专用数字线，别拿普通话筒线凑合。平衡 AES3 用 110 欧姆双绞线，接头焊点要牢。光纤接头保持清洁，弯折留出余量。线不要盘成小圈，多余长度松散盘放。数字链路先短后长地排查，换线换口是最快的定位方法。需要长距离时用分配器或网络音频协议。

具体做的时候，可以把下面几条当作起点。选线先看接口标注：写 75 欧姆的同轴口就用 75 欧姆线，写 110 欧姆的平衡口就用双绞线，音频市场里"万能数字线"的说法不能替代接口规格。运输和收纳时给光纤留大弯折半径，接头在不使用时盖上保护帽，插拔前检查端面。多余线材松散盘放，不要缠成紧圈，紧圈会改变传输特性也容易压伤光纤。排查时先用一根已知良好的短线直通两端，确认设备本身能锁；然后一次只加长一段或只换一个环节，每换一次都看错误计数并回听同一素材。距离超过常见范围时，用分配器重整信号或改用网络音频协议，比起继续加长被动线缆更可控。这些做法是起步经验，最终以设备说明为准。

## 耳朵要抓的点

在放克鼓组的镲片上听有没有偶发的细碎杂音，在德彪西和弦上听高频是否粗糙，在管风琴长音上听是否稳定。数字链路的问题常常是间歇性的，安静段落里反而更容易听见。

实际对照时，把同一段素材循环播放，先确认设备处于锁定状态并记录错误计数，再把注意力放在最不容易被掩蔽的位置：镲片尾音的细碎颗粒、钢琴或和弦高端的粗糙感、长音里突然出现的一瞬毛刺。判断依据是这段声音在换线前后是否可重复地变化，而不是某一次主观觉得"更亮了"。下面的管风琴素材提供的是长音听感参照，它本身不会模拟码流失步，也不能替你判断某根线的好坏；要核查就得在自己的链路上导出或录制两份音频做对照。

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C3","G3","C4","E4","G4","C4","G3","C3"],"label":"管风琴长音","label_en":"A sustained organ chord","hint":"长音里任何一次码流失步都会留下短暂的毛刺","hint_en":"Any dropped frame leaves a brief rasp inside a sustained chord"}
```

## 容易弄错的

以为数字线只要"通"就没事；以为越贵的线一定误码越低；以为光纤在任何场景都胜过同轴；以为换线能解决所有爆音。

逐条拆开：第一，"通"只说明链路建立了锁定，不代表误码率为零，看错误计数比看锁定灯更早发现问题。第二，价格与误码率没有必然关系，匹配接口阻抗、接头可靠性和长度往往比线材标价更关键，先用已知良好的短线验证再谈升级。第三，光纤免疫电磁干扰，但弯折半径与端面清洁度成了新的弱点，在经常插拔、弯折的舞台走线上未必比同轴省心。第四，爆音也可能来自插件自动化、采样率切换或文件本身，换线之前先用最短链路排除数字传输这一段。还有一个容易被忽略的点：平衡 AES3 的接地点与屏蔽接法要按设备说明处理，随意改接可能引入新的噪声路径。

```image
{"src":"assets/images/prod-digital-audio-cables.svg","alt":"数字音频线缆的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Digital Audio Cables: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把排查写成固定流程，每次只改变一个变量。第一步，画链路：从音源到接收端列出每一段线缆、每个接口与每台的采样率，标出哪里是同轴、哪里是平衡、哪里是光纤。第二步，确认两端接口标注的阻抗与电平规格，按规格选线，不用外形相似代替规格。第三步，用一根已知良好的短线直通，确认能锁定并记录错误计数，先排除设备本身故障。第四步，逐段加长或逐段替换，每换一次都回听同一素材并检查错误计数是否上升；一旦某一段让计数增加，问题就落在这段或它的两端接口。第五步，检查物理层：接头是否氧化、焊点是否牢固、光纤端面是否清洁、弯折半径是否足够、线材是否被压在设备下。第六步，检查环境：让线缆远离电源线与无线发射设备，轻轻晃动接头看错误计数是否跳动。第七步，需要长距离时改用分配器或网络音频协议，重新做一次锁定与错误计数检查，并保留一份可重复对照的录音。

## 具体案例

库里的三条都是可核查的音乐参照，本身都不包含数字链路的错误记录，所以要拿它们当"听什么"的材料，在自己的系统上另做对照。

第一个场景对应放克鼓组那条：把它作为节拍素材在自己系统里播放并录制，先确认锁定与错误计数，再故意换上一条偏长的同轴或阻抗不符的线，循环听镲片尾音是否多出细碎颗粒。判断依据是错误计数与可重复的听感变化，不是谱面上的鼓点密度。

第二个场景对应德彪西练习曲那条：织体稀疏，和弦之间的空隙给了毛刺显露的机会。做法是固定音量，分别用短线与长线录同一段，比较和弦高频是否出现粗糙感；如果两版在错误计数上没有差别，就不要把听感差异归给线材。

第三个场景对应管风琴长音那条：长音最能把一次码流失步暴露成一瞬毛刺。做法是在长音持续期间轻碰接头或改变线材弯折，看错误计数是否同步跳动；若计数不动而声音变化，先查监听链或渲染环节，而不是继续换数字线。

## 失败案例与排查

| 症状 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 偶发细碎杂音，锁定灯仍亮 | 数字输入错误计数 | 阻抗失配或边沿变钝 | 换规格正确的短线直通再逐段加回 |
| 长音里出现一瞬毛刺 | 接头是否松动、氧化 | 接触电阻随碰动变化 | 清洁或重做接头，晃动时看计数 |
| 光纤链路突然掉锁 | 弯折半径与端面 | 弯折过急或接头污染 | 放大弯折、清洁端面再试 |
| 换线后高频变粗 | 是否只换了线一个变量 | 误把电平或采样率变化当线材差异 | 固定其余设置，只换线重测 |
| 近距离也持续报错 | 两端接口规格 | 75 欧姆与 110 欧姆混用 | 按设备标注统一阻抗 |
| 线缆旁边有电源线就有杂音 | 干扰耦合路径 | 未屏蔽或走线过近 | 分开走线，优先用平衡或光纤 |
| 距离一长就不稳 | 累积衰减与抖动 | 超过常见传输范围 | 用分配器或网络音频协议 |
| 换遍线材仍有问题 | 故障是否在数字段 | 源在插件、文件或监听链 | 用最短直通链路排除数字传输 |

排查顺序建议固定为：锁定状态、错误计数、接口规格、线缆与接头、光纤弯折与端面、外部干扰、距离。先在最短链路上建立稳定基线，再逐段引入变量。

## 练习与验收标准

练习一：为一台设备画出一个完整的数字链路图，标出每段介质与两端阻抗规格。验收标准是你能在不拆线的情况下说出哪一段最可能先出问题，并说明理由。

练习二：用一根已知良好的短线和一根待查长线分别录同一素材，比较错误计数与镲片尾音。验收标准是你能在两版之间指出哪一份是短线，并说明判断来自计数与可重复的听感位置，而不是一次主观印象。

练习三：故意让光纤弯折过急或端面受污，观察错误计数变化后恢复。验收标准是你能在表格八种症状里认出至少三种，并为每种说出第一步该查什么。

完成这三步后，你应该能把"数字链路问题"从音质玄学变成可定位的排查流程。做不到时，回到最短直通链路重新建立基线。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:bit-depth]]、[[glossary:latency]]。
:::

::: en

```image
{"src":"assets/images/prod-digital-audio-cables-en.svg","alt":"数字音频线缆的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Digital Audio Cables: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

This assumes you can recognise the common digital connectors — AES3 on XLR, coaxial or optical S/PDIF, and ADAT on optical fibre — know what sample rate is, and can find a digital input's status and error count in a device menu. No oscilloscope is needed, but you must be able to swap a cable or a port and re-listen to the same passage afterwards. By the end you should answer four questions: why a digital link has half-working states; how impedance, length and interference each create errors; why troubleshooting starts with the shortest run; and when fibre is less stable than coax. More importantly, you should locate the faulty segment from error counts and repeatable listening comparisons rather than replacing cables because the highs sound gritty. The impedances and lengths below are starting points for selection and troubleshooting, not universal promises; follow the interface manual.

## Where it gets hard

A digital cable looks much like an analogue one, but it does a different job. It carries a bitstream of sample points, and wrong impedance, excessive length or oxidised connectors can make the receiver misread positions, losing lock outright or producing occasional clicks and high-frequency grit. Digital is not simply working or broken; it has in-between states.

That in-between state is exactly what makes it hard to trace. At low error rates the lock light may stay on while the error count climbs quietly, and the only audible sign is an occasional instability. Faults often depend on time, temperature and whether the cable has been moved: they show up in quiet passages and vanish under dense material. Blaming the price of the cable or the clock at that point steers the search the wrong way. Establish that the fault is in the digital link before discussing cable quality; hum, RF interference and bad contacts in an analogue system can sound similar but need different treatment.

## How it works

AES3 runs on 110-ohm balanced cable, coaxial S/PDIF on 75 ohm, and optical links on plastic or glass fibre. Impedance mismatches reflect at connectors, blunting square-wave edges and narrowing the receiver's sampling window. Clock and audio data share the same stream, so errors hit both. Over distance, attenuation and jitter accumulate, and runs beyond a few tens of metres call for redistribution or fibre. Fibre ignores electromagnetic interference but leaks light if bent too tightly.

Separating the mechanisms gives the troubleshooting its direction. Impedance mismatch causes reflection: part of the signal turns back at the discontinuity and adds to later edges, so the receiver sees blunt transitions and less margin at the decision point. Length adds attenuation and high-frequency loss; the blunter the edge, the more sensitive it becomes to jitter. Balanced transmission cancels common-mode interference through the voltage difference between two conductors, so matching lengths, twisting and solder quality all matter. Coax returns through the shield, and its impedance comes from conductor size, dielectric and connector geometry, not from how the plug looks. Fibre removes the interference path but trades it for bend loss and dirty end faces. These figures are starting points for common interfaces; the actual working distance depends on the standard and cable specification, not one fixed ceiling.

## Settings and practice

Use 75-ohm video or dedicated digital cable for coax rather than microphone cable. Use 110-ohm twisted pair for balanced AES3 and keep solder joints solid. Keep optical connectors clean and leave slack at bends. Do not coil cable into tight loops; coil surplus loosely. Troubleshoot a digital chain from the shortest link outward, swapping cable and port first. For long runs, use a distribution amplifier or a networked audio protocol.

As a starting routine, choose by the marking on the connector: a 75-ohm coax input gets 75-ohm cable, a 110-ohm balanced input gets twisted pair, and a universal digital cable in a catalogue cannot replace the specification. Give fibre a generous bend radius and cap unused connectors; inspect the end face before plugging in. Coil surplus loosely rather than winding tight loops, which change transmission characteristics and can crush fibre. Check by using one known-good short cable end to end, confirming lock and recording the error count, then adding or replacing one segment at a time; if a segment raises the count, the fault is in that segment or at its ends. Check the physical layer — oxidised contacts, weak solder, dirty fibre ends, sharp bends, cables crushed under gear — and the environment by keeping signal cables away from power wiring and moving connectors gently while watching the counter. For long distances, a distribution amplifier or networked audio protocol is more controllable than an ever-longer passive cable. These are starting practices; follow the device manual.

## What the ear catches

On the funk kit cymbals, listen for occasional fine-grained noise; on the Debussy chords, for roughness in the top; on the organ, for steadiness in long notes. Digital faults are often intermittent and easier to hear in quiet passages.

For a practical comparison, loop the same passage, first confirming lock and recording the error count, then focus on the least masked spots: fine grain in a cymbal tail, roughness at the top of a chord, a brief rasp inside a long note. The judgement is whether that sound changes repeatably when you swap one thing, not whether it once seemed brighter. The organ figure below supplies a sustained reference; it does not simulate dropped frames and cannot judge a cable for you. To check, record or export two versions on your own chain.

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C3","G3","C4","E4","G4","C4","G3","C3"],"label":"A sustained organ chord","label_en":"A sustained organ chord","hint":"Any dropped frame leaves a brief rasp inside a sustained chord","hint_en":"Any dropped frame leaves a brief rasp inside a sustained chord"}
```

## Easy to get wrong

That a digital cable either works or does not; that a pricier cable always means fewer errors; that fibre always beats coax; that changing cables fixes every click.

Taken one at a time: a working link only means lock was established, not that the error rate is zero, and the counter notices trouble before the light does. Price does not determine error rate; matching the interface impedance, connector quality and length matters more, so verify with a known-good short cable before considering an upgrade. Fibre ignores interference but adds bend radius and connector cleanliness as new failure points, which may be less convenient than coax on a stage where cables are constantly moved. Clicks can also come from automation, sample-rate changes or the file itself, so rule out the digital segment with the shortest possible chain first. One more easy miss: follow the device manual for grounding and shield termination on balanced AES3, since improvising a rewire can introduce a new noise path.

## Executable steps

Make the check a fixed routine and change one variable at a time. First, draw the chain: list every cable segment, interface and sample rate from source to receiver, marking which runs are coaxial, balanced or optical. Second, confirm the impedance and level marked on both ends and choose cable to match rather than relying on appearance. Third, patch a known-good short cable directly and confirm lock and error count, ruling out the devices themselves. Fourth, add length or replace segments one at a time, re-listening to the same passage and checking the count after each change; when one segment raises it, the fault is in that segment or its ends. Fifth, inspect the physical layer: oxidation, solder joints, fibre end faces, bend radius, cables crushed under equipment. Sixth, check the environment by routing away from power wiring and gently moving connectors while watching the counter. Seventh, for long distances use a distribution amplifier or networked audio protocol, then repeat the lock and error-count check and keep a repeatable recording for comparison.

## Concrete cases

The three library references are checkable musical material with no digital error records of their own, so use them for what to listen to and make the comparison on your own system.

The funk-kit case: play the groove as a timing source, record it, confirm lock and error count, then deliberately use a longer or wrongly terminated coax and loop the cymbal tail to hear whether fine grain appears. Judge by the counter and a repeatable change, not by the notated density of the pattern.

The Debussy case: the sparse texture leaves gaps where grit can show. Fix the volume and record the same passage with a short and a long cable, comparing roughness in the chord tops; if the counter is identical, do not attribute a tonal difference to the cable.

The organ case: a long note exposes a dropped frame as a brief rasp. While the note sustains, gently move the connector or change the cable bend and watch whether the counter moves with it; if the count stays still but the sound changes, look at the monitoring or render chain before replacing more digital cables.

## Failure cases and checks

| Symptom | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Occasional fine grit while lock stays on | Digital input error count | Impedance mismatch or blunt edges | Patch a correct short cable, then add segments back |
| A brief rasp inside a long note | Loose or oxidised connector | Contact resistance changes when moved | Clean or remake the joint and watch the count while moving it |
| Optical link drops lock | Bend radius and end face | Too-tight bend or contaminated connector | Ease the bend, clean the face and retry |
| Highs turn rough after a swap | Whether only the cable changed | Level or rate change mistaken for cable difference | Hold everything else fixed and retest |
| Continuous errors even up close | Connector specifications at both ends | 75 ohm mixed with 110 ohm | Unify impedance to the device markings |
| Noise appears near a power cable | Interference coupling path | Unshielded or poorly routed cable | Separate the runs, prefer balanced or fibre |
| Long runs become unstable | Accumulated attenuation and jitter | Beyond the usual working range | Use a distributor or networked audio protocol |
| Every cable swap leaves the fault | Whether the fault is in the digital segment | Source is a plug-in, file or monitor chain | Rule out the digital chain with the shortest patch |

Keep the order fixed: lock state, error count, interface specifications, cable and connectors, fibre bend and end face, external interference, distance. Establish a stable baseline on the shortest chain before introducing variables.

## Exercises and acceptance

Exercise one: draw a complete digital chain for one device, marking the medium and impedance at each end. You pass when you can name the segment most likely to fail first without unplugging anything and explain why.

Exercise two: record one passage with a known-good short cable and one with the suspect long cable, comparing error counts and the cymbal tail. You pass when you can identify which version used the short cable and cite the counter and a repeatable listening spot rather than a one-off impression.

Exercise three: deliberately over-bend fibre or dirty its end face, watch the error count change, then restore it. You pass when you recognise at least three of the eight symptoms in the table and can name the first check for each.

After these, you should turn digital-link problems from guesswork into a locatable routine. If not, go back to the shortest direct patch and rebuild the baseline.

## Related entries

See also: [[glossary:sample-rate]], [[glossary:bit-depth]], [[glossary:latency]].
:::
