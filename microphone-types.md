---
id: microphone-types
site: prod
cat: A4
title: 麦克风类型
title_en: Microphone Types
summary: 电容、动圈、铝带各有换能方式，选型先看声源与声压
summary_en: Condenser, dynamic and ribbon microphones transduce sound differently. Choose by source and sound pressure.
level: standard
tags: [录音, 话筒, 换能方式]
tags_en: [recording, microphone, transducer]
alias: [话筒类型, 麦克风种类, 电容麦, 动圈麦, 铝带麦, condenser, dynamic, ribbon]
links:
  - "[[glossary:condenser-microphone]]"
  - "[[glossary:dynamic-microphone]]"
  - "[[glossary:ribbon-microphone]]"
  - "[[instrument:voice]]"
instances:
  - openscore-000008 | 声乐与钢琴可作录音练习曲目；换能类型比较需同一声源的实际录音 | Voice and piano supply a practice piece; transducer comparisons require recordings of the same actual source
  - mutopia-001541 | 吉他织体可帮助选择录音片段，不能由 MIDI 渲染推断电容话筒瞬态 | Guitar texture helps select recording passages; MIDI rendering cannot establish condenser transient response
  - groove-000003 | 鼓组可作节奏参考，高声压稳定性需依据话筒规格及实际摆位测试 | Drums offer rhythm reference; high-SPL stability requires model specifications and placement tests
sources:
  - "https://service.shure.com/articles/en_US/Knowledge/what-is-phantom-power"
  - Eargle, The Microphone Book, 3rd ed., transducer and directivity chapters
  - Olson, Acoustical Engineering, pressure and pressure-gradient microphone theory
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
电容、动圈和铝带描述的是换能方式，不是音质等级。选型先看声源和声压，再看指向、频响、供电与摆位；把三个类型当成三个档次，几乎必然选错。

## 读者前提与学习目标

读这一条前，应已知道话筒把声压变成电信号，也知道幻象电源是通过线缆供电的一种方式。不必懂换能器的物理细节，但要能区分「类型」与「具体型号」两个层次。读完应能做到：说清电容、动圈、铝带各如何检测振动；在给一支铝带送幻象电源前知道该查什么；比较两支话筒时固定声源、距离、方向与输出响度。相关术语可回查 [[glossary:condenser-microphone]]、[[glossary:dynamic-microphone]] 与 [[glossary:ribbon-microphone]]。

## 问题

电容、动圈和铝带描述换能方式，不是音质等级。选择还要看指向性、频响、灵敏度、自噪声、最大声压与实际摆位；同一类型内部的差别也可能很大。

把类型当等级，会出现两种典型误判：认为电容一定比动圈「高级」，于是拿它去贴近高声压声源；认为铝带一定柔和，于是不查供电就接线。类型只告诉你换能原理，声压承受、供电要求和环境适应都要落到具体型号的手册上。先问声源能产生多大声压、现场有什么供电，再谈音色偏好。

## 信号链

电容话筒以电容变化检测振动，其供电可能来自幻象电源、电池或专用电源，并非全部要求48V。动圈利用线圈在磁场中运动；铝带让导电薄带在磁场中运动。主动铝带可能需要幻象电源，被动型号的要求也各不相同；必须按具体手册接线供电，不能只凭是否有变压器判断安全。

这段里最该记住的是「并非全部」。电容不一定吃 48V，铝带不一定怕幻象，变压器也不是安全与否的判据。真正的判据只有一支话筒的手册：先查型号，再查供电、最大声压与接线方式，最后才考虑音色。任何从类型名推出来的结论，都只是待验证的假设。

```image
{"src":"assets/images/prod-microphone-types.svg","alt":"麦克风类型的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Microphone Types: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认声源的大致声压范围，以及现场能提供的供电方式，把这两项当作硬约束。
2. 按手册核对候选话筒的供电、最大声压与防风要求，排除不满足的型号。
3. 选一个不会碰撞、不受强气流冲击的位置，起点可设在离声源若干厘米处。
4. 固定增益，逐步改变距离与角度，录一小段，比较直达声、房间声、近讲效应与齿音。
5. 换第二支话筒时保持声源、距离和方向不变，按灵敏度调整增益以匹配输出响度。
6. 记录型号和位置，包括角度与距离，便于重复判断。
7. 最后蒙住身份切换两版，确认听出的差别来自话筒而不是电平。

## 摆位与参数

先按话筒手册确认供电、最大声压和防风要求，再选不会碰撞或受强气流冲击的位置。录一小段，固定增益逐步改变距离与角度，比较直达声、房间声、近讲效应与齿音。具体厘米数只能是某一设备和声源的起点，不能由电容、动圈或铝带三个名称直接决定。

距离改变的不只是音量，还有直达与房间的比例。靠得越近，直达声越多、房间声越少，近讲效应也越明显；离得越远，房间占比越大。因此比较两支话筒时，距离必须固定，否则听到的是摆位差别而不是换能差别。角度同理：偏离正轴会改变高频响应，尤其对指向性强的话筒更是如此。

## 具体案例

openscore-000008 提供声乐与钢琴的练习曲目；换能类型比较需要同一声源的实际录音，因此 MIDI 声部只能用来挑片段，不能证明某类话筒的音色。mutopia-001541 是吉他织体，可帮助选择录音片段，但不能由 MIDI 渲染推断电容话筒的瞬态——渲染没有经过任何话筒。

groove-000003 是鼓组节奏参考，高声压稳定性需依据话筒规格及实际摆位测试，不能因为「动圈耐声压」就省略核对。三条素材都在库中有真实 ID，可按 ID 检索核对；它们提供的是练习与参照材料，不构成对任何话筒型号的评价。

## 听什么

轮换话筒时固定声源、距离和方向，并按灵敏度调整增益以匹配输出响度。比较所需的细节、底噪和离轴染色，不预设电容一定齿音多、动圈一定中频厚或铝带一定柔和。记录型号和位置，才能重复判断。

```audiolab
{"type":"instrument","gm":"Cello","synth":"bowed","phrase":["G3","D4","A4","E5"],"label":"大提琴音色参照","label_en":"A cello-timbre reference","hint":"比较合成与采样的音头和尾音。话筒对照应另录同一演奏，固定距离、方向并匹配输出响度。","hint_en":"Compare synthetic and sampled attack and decay. For mic comparison, record the same performance at fixed distance and angle, matching output loudness."}
```

比较合成与采样的音头和尾音。话筒对照应另录同一演奏，固定距离、方向并匹配输出响度。这段演示没有经过任何话筒，所以它只能建立对音头与尾音的注意，不能用来判断某类话筒。听真实对照时，先匹配响度再切换；响度高一丁点就会被听成「更亮、更好」。

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 铝带接上后没有输出或异常 | 型号、幻象电源要求 | 立即停止送电，查明手册再接线 |
| 高声压声源出现失真 | 最大声压规格、增益设置 | 换耐受更高的型号，降低增益或后移 |
| 两版切换时「更亮的那支总是更好」 | 输出响度是否匹配 | 按灵敏度调增益，匹配后重听 |
| 低频突然变厚 | 距离是否过近、近讲效应 | 后移话筒，减小近轴偏移 |
| 齿音明显 | 角度、防风、声源本身 | 调整角度，加防风，先看声源 |
| 换位置后房间声比例变了 | 距离与指向是否改变 | 固定距离与角度，只换话筒 |

## 常见误解

- 换能类型不能替代具体型号的声压、供电和环境规格
- 防风、防潮和声压要求按手册操作
- 不清楚某支铝带的幻象电源要求时，先停止送电并查明型号
- 摆位与声源状态也会明显改变录音结果

这些误解指向同一个习惯：从类型名跳到操作结论。电容、动圈、铝带只回答「怎么把振动变成电信号」，不回答「这支能不能接 48V」「能不能贴近小号」。把型号手册放在第一位，类型知识才有意义。

## 练习与验收标准

做三个练习。第一，选一件声源，用同一支话筒在三个距离各录一段，听直达与房间比例、近讲效应的变化，确认距离本身就是变量。第二，保持声源、距离与角度不变，换两支不同类型的话筒各录一段，匹配响度后蒙身份切换，判断自己能否可靠分辨。第三，查一支铝带型号的手册，写出它的供电要求与最大声压，并说明为什么不能凭变压器判断安全。

验收标准是：能说清三种换能方式各如何检测振动，以及类型与型号的区别；能在给铝带送幻象电源前先查明型号；比较两支话筒时能固定声源、距离、方向并匹配响度。做到这三点，选型就从「电容更高级」的印象回到了可核查的条件。
:::

::: en
Condenser, moving-coil and ribbon describe transduction, not quality grades. Choose by source and sound pressure first, then by pattern, response, power and placement. Treating the three types as three ranks almost guarantees the wrong choice.

```image
{"src":"assets/images/prod-microphone-types-en.svg","alt":"麦克风类型的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Microphone Types: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that a microphone turns sound pressure into an electrical signal and that phantom power feeds power through the cable. You need not understand the physics of the transducer, but you should separate "type" from "specific model". By the end you should be able to: say how each of the three types detects vibration; know what to check before sending phantom to a ribbon; and compare two microphones with source, distance, angle and output loudness held fixed. Revisit [[glossary:condenser-microphone]], [[glossary:dynamic-microphone]] and [[glossary:ribbon-microphone]] for terminology.

## The problem

Condenser, moving-coil and ribbon describe transduction, not quality grades. Also consider pattern, response, sensitivity, self-noise, maximum SPL and placement; models within one category may differ substantially.

Treating type as rank creates two typical mistakes: assuming a condenser is always "better" and pointing it at a very loud source, or assuming a ribbon is always gentle and connecting power without checking. A type only tells you the principle; SPL tolerance, power requirements and environmental robustness belong to the specific model's manual. Ask first how loud the source is and what power is available, then discuss tone.

## Signal chain

Condenser microphones detect capacitance changes and may use phantom, battery or dedicated power, not universally 48 V. A moving-coil mic moves a coil in a magnetic field; a ribbon moves a conductive strip. Active ribbons may require phantom and passive requirements vary. Follow the exact manual and wiring rather than inferring safety solely from the presence of a transformer.

The phrase to remember is "not universally". A condenser need not take 48 V, a ribbon need not fear phantom, and a transformer is not a safety test. The only criterion is the manual of the particular microphone: check model, then power, maximum SPL and wiring, and only then tone. Any conclusion drawn from the type name is a hypothesis awaiting verification.

## Actionable steps

1. First establish the source's approximate SPL range and the power available on site; treat both as hard constraints.
2. Check each candidate's power, maximum SPL and wind protection in the manual, eliminating models that fail.
3. Choose a position protected from impact and strong airflow, starting a few centimetres from the source as a reference point.
4. Record a short passage at fixed gain while varying distance and angle, comparing direct sound, room, proximity and sibilance.
5. When changing microphones, keep source, distance and orientation fixed and adjust gain by sensitivity to match loudness.
6. Log the model and position, including angle and distance, so the judgement can be repeated.
7. Finally switch between the two versions with the identity hidden, confirming the difference comes from the mic rather than the level.

## Placement and settings

Confirm power, maximum SPL and wind precautions in the mic manual before choosing a position protected from impact and strong airflow. Record a short passage, varying distance and angle at fixed gain to compare direct sound, room, proximity and sibilance. A distance in centimetres is only a starting point for one setup, not something determined solely by condenser, moving-coil or ribbon type.

Distance changes more than level: it changes the direct-to-room ratio and the strength of proximity effect. Closer means more direct sound, less room and more bass lift; farther means more room. That is why distance must be fixed when comparing microphones, or you will hear placement rather than transduction. The same goes for angle: off-axis response changes high frequencies, especially on directional microphones.

## Concrete cases

openscore-000008 supplies voice and piano as a practice piece; transducer comparisons require recordings of the same actual source, so MIDI parts can only help pick a passage, not establish a type's tone. mutopia-001541 is a guitar texture that helps select recording passages but cannot establish condenser transient response from a MIDI render — no microphone was involved.

groove-000003 offers a drum rhythm reference; high-SPL stability requires model specifications and placement tests, so "dynamic handles high SPL" is not a reason to skip the check. All three have real library IDs and can be checked by ID; they supply practice and reference material, not evaluations of any microphone model.

## What to listen for

Keep source, distance and orientation fixed when changing microphones, adjusting gain for matched loudness. Compare required detail, noise and off-axis colour without assuming all condensers are sibilant, moving-coils mid-heavy or ribbons soft. Log model and position for repeatable judgement.

```audiolab
{"type":"instrument","gm":"Cello","synth":"bowed","phrase":["G3","D4","A4","E5"],"label":"A cello-timbre reference","label_en":"A cello-timbre reference","hint":"Compare synthetic and sampled attack and decay. For mic comparison, record the same performance at fixed distance and angle, matching output loudness.","hint_en":"Compare synthetic and sampled attack and decay. For mic comparison, record the same performance at fixed distance and angle, matching output loudness."}
```

Compare synthetic and sampled attack and decay. For mic comparison, record the same performance at fixed distance and angle, matching output loudness. This demo passes through no microphone, so it can only train attention to attack and tail, not judge a type. With real comparisons, match loudness before switching; a slightly louder version is heard as "brighter, better" every time.

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Ribbon gives no output or behaves oddly | Model, phantom requirement | Stop sending power immediately; identify the model from the manual |
| Loud source distorts | Maximum SPL spec, gain setting | Choose a model with higher tolerance, lower gain or move back |
| "Brighter one is always better" on switching | Output loudness matched? | Adjust gain by sensitivity and listen again after matching |
| Low end suddenly thicker | Distance too close, proximity effect | Move back, reduce off-axis angle |
| Sibilance obvious | Angle, wind protection, source itself | Adjust angle, add protection, inspect the source first |
| Room balance changed after moving | Distance or orientation changed | Fix distance and angle, change only the microphone |

## Common misconceptions

- Transduction type does not replace model-specific SPL, power and environment specifications
- Follow documented wind, moisture and sound-pressure precautions
- If ribbon phantom requirements are unknown, leave power off until the model is identified
- Placement and source condition also substantially affect the result

All these misconceptions share one habit: jumping from a type name to an operating conclusion. Condenser, moving-coil and ribbon only answer "how is vibration converted"; they do not answer "can this one take 48 V" or "can it sit close to a trumpet". Type knowledge becomes useful only when the model manual comes first.

## Exercises and acceptance criteria

Run three exercises. First, record one source with the same microphone at three distances, listening to how the direct-to-room ratio and proximity effect change, to confirm that distance alone is a variable. Second, keep source, distance and angle fixed, record with two microphones of different types, match loudness, and switch with the identity hidden to see whether you can reliably tell them apart. Third, look up one ribbon model's manual, write down its power requirement and maximum SPL, and explain why a transformer cannot establish safety.

The acceptance criteria are these: you can say how each of the three transduction types detects vibration and how a type differs from a model; you check a ribbon's model before sending phantom; and you compare microphones with source, distance and angle fixed and loudness matched. Reach that point and selection stops being "condenser is better" and returns to verifiable conditions.
:::
