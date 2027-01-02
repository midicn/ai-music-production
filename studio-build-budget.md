---
id: studio-build-budget
site: prod
cat: A5
title: 录音棚预算
title_en: Budgeting a Studio Build
summary: 钱先给房间、电与监听，麦克风和插件放到后面，顺序错了很难补。
summary_en: Spend on the room, power and monitoring first; microphones and plugins come later, and that order is hard to reverse.
level: standard
tags: [录音棚, 预算, 声学处理, 隔声, 监听]
tags_en: [studio, budget, acoustic treatment, sound isolation, monitoring]
alias: [录音棚预算, 工作室建造, 装修预算, studio budget, build budget]
order: 398
links:
  - "[[glossary:room-treatment]]"
  - "[[glossary:absorption]]"
  - "[[glossary:nearfield-monitor]]"
  - "[[glossary:monitoring]]"
instances:
  - groove-000001 | 105 BPM 放克鼓组，房间反射多时鼓点会糊成一片，最能显出处理的价值（C1）
  - atepp-000369 | 钢琴独奏余响长，房间做与不做，尾巴的干净程度差别明显（C1）
  - essen-000517 | 单声部民歌，人声干净，适合检查新房间有没有把中频吸空（C1）
  - cyberhymnal-006346 | 持续和弦，低频厚度能验证角落处理是否到位（C1）
sources:
  - Newell, Philip，Recording Studio Design（Focal Press）— 录音棚建造流程与预算分配
  - Everest, F. Alton，Master Handbook of Acoustics（McGraw-Hill）— 隔声、吸声与房间处理
  - Ballou, Glen，Handbook for Sound Engineers（Focal Press）— 录音棚电气与空调噪声
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
先买一支好麦克风，房间没处理，录出来还是糊的，这笔钱花得最冤。录音棚预算有一条顺序：先解决声音进出的边界，再解决房间内部，最后才是设备。

## 先花的四项

| 顺序 | 项目 | 为什么在前面 | 能省吗 | 后补的代价 |
|---|---|---|---|---|
| 1 | 尺寸与隔声 | 尺寸改不了，漏声吸声补不回 | 不能 | 拆改重来 |
| 2 | 电、接地、空调 | 本底噪声决定录音下限 | 不能 | 返工穿墙 |
| 3 | 声学处理 | 决定监听可不可信 | 不能 | 设备越买越听不准 |
| 4 | 监听与摆位 | 决定所有判断 | 可分批 | 混音翻译差 |

## 隔声与吸声是两笔钱

隔声解决声音传出去和传进来，靠质量、密封与浮筑结构；吸声解决房间内部的反射，靠多孔材料与扩散体。两者常被混为一谈：把吸声棉塞进墙里，隔声几乎不增加。空调与风管的噪声属于第三笔，风量不足或风速过高都会让本底噪声压在录音上，改起来比买设备贵。

## 后花的设备怎么排

麦克风、话放、插件可以按项目逐步添置，因为它们不改变房间。先买一只通用的大振膜电容麦与一支动圈麦，覆盖人声与鼓；话放够用即可；插件先补均衡与压缩，混响放在最后。升级音箱要谨慎：房间没处理时，换更贵的监听只会把问题听得更清楚。

## 预算最容易失控的地方

把预算全押在设备上，房间只做软装；隔声只做一面墙，声音从门缝与管道绕过去；空调留到最后，风噪无法接受又没有预算改；监听摆位迁就家具，买再好的箱子也白搭。报价单里还应留出一成到一成半的余量，用于拆改与不可预见的结构问题。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"房间做完之后的中频","label_en":"Midrange after the room is done","hint":"在空房间与处理后的房间各播一次，注意和弦的每个音是否一样清楚；有帮助的是均匀，不是更响。","hint_en":"Play this once in the bare room and once after treatment; listen for whether every note stays equally clear. Evenness is the gain, not loudness."}
```

## 为什么这些判据成立
先买一支好麦克风、房间没处理，录出来还是糊的，这笔钱花得最冤，因为录音棚预算有一条顺序：先解决声音进出的边界，再解决房间内部，最后才是设备。尺寸改不了、漏声吸声补不回，所以尺寸与隔声排第一，后补要拆改重来；电、接地、空调决定本底噪声，而本底噪声决定录音下限，后补要返工穿墙；声学处理决定监听可不可信，设备越买越听不准；监听与摆位决定所有判断，摆位迁就家具，买再好的箱子也白搭。隔声解决声音传出去和传进来，靠质量、密封与浮筑结构；吸声解决房间内部的反射，靠多孔材料与扩散体；两者常被混为一谈，把吸声棉塞进墙里，隔声几乎不增加，所以它们是两笔钱。空调与风管的噪声属于第三笔，风量不足或风速过高都会让本底噪声压在录音上，改起来比买设备贵。麦克风、话放、插件可以按项目逐步添置，因为它们不改变房间；先买一只通用的大振膜电容麦与一支动圈麦覆盖人声与鼓，话放够用即可，插件先补均衡与压缩、混响放最后；房间没处理时换更贵的监听只会把问题听得更清楚。把预算全押在设备上、隔声只做一面墙、空调留到最后，都是顺序错了的典型；留出一成到一成半余量，是为了拆改与不可预见的结构问题。

```image
{"src":"assets/images/prod-studio-build-budget.svg","alt":"录音棚预算的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Budgeting a Studio Build: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作
1. 先把尺寸与隔声定下来，确认漏声与尺寸问题没有留到后面。
2. 处理电、接地与空调，确认本底噪声没有压在录音上。
3. 再做声学处理，在空房间与处理后的房间各播一次同一段素材，听和弦每个音是否一样清楚。
4. 最后定监听与摆位，确认摆位不迁就家具。
5. 按项目添置麦克风、话放与插件，先均衡与压缩、后混响。
6. 在报价单里留出一成到一成半余量，用于拆改与结构问题。
7. 回到本页 audiolab，在空房间与处理后的房间各播一次，注意有帮助的是均匀而不是更响。

## 常见故障定位
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 买了好麦克风录出来还是糊 | 房间没有处理 | 先做声学处理，再谈设备 |
| 声音从门缝与管道漏出去 | 隔声只做一面墙 | 按质量、密封与浮筑结构补齐 |
| 录音里有持续风噪 | 空调风量或风速不当 | 先处理空调与风管，再谈麦克风 |
| 换更贵监听问题更明显 | 房间没处理 | 回到吸声与扩散，不要换箱子 |
| 中频被吸空 | 吸声过量或扩散不足 | 按回听结果调整材料与扩散 |
| 预算中途用完 | 没有留余量 | 报价时留一成到一成半 |

## 相关条目

进一步对照：[[glossary:room-treatment]]、[[glossary:absorption]]、[[glossary:nearfield-monitor]]、[[glossary:monitoring]]。
:::

::: en
Buy a good microphone first, record in an untreated room, and the result is still mushy; that is the worst value in the build. Studio budgets have an order: settle the boundary the sound crosses, then the inside of the room, then the gear.

```image
{"src":"assets/images/prod-studio-build-budget-en.svg","alt":"录音棚预算的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Budgeting a Studio Build: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The four things that come first

| Order | Item | Why it comes first | Can it wait | Cost of doing it late |
|---|---|---|---|---|
| 1 | Dimensions and isolation | A room's size is fixed; absorption cannot stop a leak | No | Demolish and rebuild |
| 2 | Power, earth, HVAC | Sets the noise floor of every recording | No | Cutting walls again |
| 3 | Acoustic treatment | Makes monitoring trustworthy | No | Better gear, worse decisions |
| 4 | Monitors and placement | Shapes every judgement | In stages | Mixes that fail elsewhere |

## Isolation and absorption are separate bills

Isolation keeps sound in and out, using mass, seals and floating construction. Absorption handles reflections inside, using porous material and diffusers. The two get confused: packing absorptive fibre into a wall adds almost no isolation. HVAC is a third bill, and undersized ducts or high air velocity put noise right on top of the recording; correcting that later costs more than any microphone.

## Ordering the gear that comes later

Microphones, preamps and plugins can arrive project by project because they do not change the room. Start with one general-purpose large-diaphragm capacitor mic and one dynamic, enough for voice and drums; a clean preamp is enough; plugins should cover EQ and compression before reverb. Upgrade monitors with care: in an untreated room, a better speaker only makes the problem clearer.

## Where the budget escapes

All the money on gear and only soft furnishings on the walls; isolation on one wall while sound slips through door gaps and ducts; HVAC left to the end, with unacceptable noise and no budget to fix it; monitors placed to suit the furniture, which defeats any speaker. Keep a contingency of ten to fifteen per cent for demolition surprises and structural work.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"Midrange after the room is done","label_en":"Midrange after the room is done","hint":"Play this once in the bare room and once after treatment; listen for whether every note stays equally clear. Evenness is the gain, not loudness.","hint_en":"Play this once in the bare room and once after treatment; listen for whether every note stays equally clear. Evenness is the gain, not loudness."}
```

## Walkthrough
1. Settle dimensions and isolation first and confirm leaks and size problems are not being left for later.
2. Deal with power, earth and HVAC, and confirm the noise floor is not sitting on the recording.
3. Do the acoustic treatment, then play the same material in the bare and treated room and hear whether every chord note is equally clear.
4. Set monitors and placement last, and confirm placement is not dictated by the furniture.
5. Add microphones, preamps and plugins project by project, EQ and compression before reverb.
6. Keep a ten-to-fifteen-per-cent contingency in the quote for demolition and structural work.
7. Return to the audiolab on this page, play the phrase in the bare room and after treatment, and note that the gain is evenness rather than loudness.

## Troubleshooting
| Symptom | Likely cause | First check |
|---|---|---|
| A good microphone still sounds mushy | The room is untreated | Treat the room before discussing gear |
| Sound leaks through door gaps and ducts | Isolation done on only one wall | Complete mass, seals and floating construction |
| Constant wind noise in recordings | HVAC airflow or velocity is wrong | Fix the air conditioning and ducts before buying microphones |
| A pricier monitor makes the problem more obvious | The room is untreated | Return to absorption and diffusion rather than changing speakers |
| Mids sucked out | Too much absorption or too little diffusion | Adjust material and diffusion by listening |
| Budget runs out midway | No contingency kept | Hold back ten to fifteen per cent in the quote |

## Exercises and acceptance criteria
Exercise one: record a passage in the bare and treated room and write down three listening observations. Pass: you can state the difference between evenness and loudness. Exercise two: list the three bills for isolation, absorption and HVAC and say what each solves. Pass: you can point out that packing fibre into a wall is not isolation. Exercise three: make a gear-acquisition order with microphones before plugins. Pass: you can explain why an untreated room makes a pricier monitor only clarify the problem. Pass all three and you have treated the budget as an ordered set of problems rather than a shopping list.

## Related entries

See also: [[glossary:room-treatment]], [[glossary:absorption]], [[glossary:nearfield-monitor]], [[glossary:monitoring]].
:::
