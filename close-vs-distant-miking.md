---
id: close-vs-distant-miking
site: prod
cat: A4
title: 近场与远场
title_en: Close and Distant Miking
summary: 距离改变直达声与房间声的比例，近场要细节，远场要空间
summary_en: Distance sets the ratio of direct sound to room sound. Close miking gives detail, distant miking gives space.
level: standard
tags: [录音, 摆位, 空间感]
tags_en: [recording, placement, space]
alias: [近场, 远场, 近距拾音, 远距拾音, 临界距离, close miking, distant miking]
links:
  - "[[glossary:room-treatment]]"
  - "[[glossary:reverb]]"
  - "[[instrument:classical-guitar]]"
instances:
  - atepp-003869 | 钢琴音符与踏板事件参照，不是近、远距离话筒对照 | Piano notes and pedal events, not close and distant microphone recordings
  - mutopia-001411 | 稀疏钢琴织体参照，音源尾音不等于原房间声 | Sparse piano texture; instrument decay is not the original room sound
  - m21-000602 | 合唱声部的谱面参照，不包含远距离拾音记录 | Scored choral parts without a distant-microphone recording
sources:
  - Eargle, The Microphone Book, 3rd ed., close and distant pickup chapters
  - Everest, Master Handbook of Acoustics, direct and reverberant field chapters
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题

近距离有细节，但没有空间；远距离有空间，但细节被房间盖住。录音要先决定这一段需要哪一种，而不是把所有东西都录成同一个距离。一段独奏钢琴需要指尖与踏板，一段室内乐需要几件乐器之间的空气，一段合唱需要人群聚在一起的感觉；把它们都放在三十厘米，得到的只是同一种干声。反过来，把所有东西都退到三米，细节就交给房间去决定。距离不是音色的装饰，而是决定录什么、不录什么的第一次选择。

## 信号链

话筒收到直达声与房间反射的混合。距离越近，直达声占比越高；超过临界距离，房间声开始主导。近场不是没有房间声，只是比例低。距离同时改变近讲效应与乐器的辐射角度：靠近音孔、鼓皮中心和号口，听到的发声部位与远处完全不同。临界距离不是一条画在地板上的线，它随房间大小、墙面吸声和话筒指向变化，所以同一个位置换一间房就可能跨过去。把这条链记住，后面所有摆位都只是在调直达与反射的比分，而不是在换一种乐器。

## 摆位与参数

人声 15 至 25 厘米，木吉他 20 至 30 厘米，鼓皮 2 至 10 厘米。需要空间时退到 1 至 3 米，或把话筒放到房间的有利位置。用距离换混响比，不要用混响器补空间。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["A3","E4","A4","C5"],"label":"音头与尾音","label_en":"Attack and decay","hint":"这里只能比较音色包络，没有同一话筒的近、远距离录音。摆位差异需要实际录制同一乐句并匹配电平。","hint_en":"This compares timbral envelopes, not close and distant recordings with one microphone. Record the same phrase at matched level to evaluate placement."}
```

这些距离是起点。人声往近处走，气流与近讲效应同时增加，所以十五厘米常配防喷罩；木吉他从音孔移向十二品，低频会明显减少；鼓皮从边缘移到中心，攻击变硬而鼓腔变少。每移动一次只改一个变量，回听同一段，不要让"远一点"同时意味着角度也变了。需要空间时，先退到一米以外试几个点，再决定是收房间整体还是收某一面墙的早期反射；不要在近场录完再靠混响器补，插件补不出演奏与房间真实互动的时间关系。

```image
{"src":"assets/images/prod-close-vs-distant-miking.svg","alt":"近场与远场的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Close and Distant Miking: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

把距离决定写成固定流程。第一步，在听参考或想画面时先写下这一轨要细节还是要空间，写成一句话。第二步，按素材选起点：人声十五到二十五厘米，木吉他二十到三十厘米，鼓皮二到十厘米，记下实际数字。第三步，录同一乐句两遍，一遍在起点，一遍向目标方向移动；人声与吉他每次以五厘米为步长，需要空间时以半米为步长退到一到三米。第四步，把两遍电平调到一致再回听，否则响度差会被误听成空间差。第五步，检查被距离一起改变的东西：低频厚度、近讲效应、辐射角度、气流声，并确认哪一个变化是你想要的。第六步，若决定要空间，比较房间内三个不同位置，把最有利于乐器整体平衡的那个留下；若决定要细节，确认尾音仍在但不过量。第七步，记下最终距离与判断，下一次同类型素材可以从这里起步，而不是从零开始。

## 听什么

近场听呼吸、手指与踏板，远场听乐器整体与房间尾巴。对比同一乐句的低频厚度、瞬态边缘与声像宽度。近场时先把注意力放在音符之间的空隙：那里有呼吸、指套摩擦和踏板，它们告诉你演奏者的身体在做什么。远场时把注意力放在音符消失之后：尾音是均匀衰减还是被某次反射拉长，决定了这段录音听起来是在小房间还是大厅。对比时保持电平一致，先听低频厚度有没有因为近讲效应变胖，再听瞬态边缘是变锐还是被糊掉，最后听声像宽度有没有被侧墙拉宽。同一乐句反复听三遍，每遍只盯一项，比一次性评价全部更可靠。

## 常见故障定位

下面几种情形是改变距离时常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 近场声音发胖、有隆隆声 | 近讲效应或气流被一并收进 | 后退五到十厘米，加防喷罩，再看低频是否收住 |
| 退远后细节糊掉 | 房间声越过临界距离成为主导 | 回到中等距离，或换房内有利位置，不要继续后退 |
| 加了混响还是不像在空间里 | 用插件补本该由距离获得的关系 | 关掉混响，退到一米以外重录同一乐句 |
| 两次对比总觉得远的更响 | 电平没有匹配 | 先把两遍峰值对齐，再判断空间差异 |
| 移动话筒后声像忽宽忽窄 | 角度随距离一起变了 | 固定指向角度，只改距离再录一次 |
| 某个音突然轰一下 | 驻波被话筒位置激发 | 在房内平移半米重听，或改听音位 |
| 尾音里出现金属般的梳状感 | 直达与反射叠加 | 换位置或加临时吸声，不要靠均衡填坑 |

## 常见误解

近拾音仍含房间反射，比例受指向性和环境影响。远拾音是否合适，取决于房间声是否值得录入。卷积或算法混响可以合成早期反射，但不能自动修复录音中已经存在的梳状滤波和串音。还需要补两条：临界距离不是固定数值，换房间就要重新找；距离也不是越远越自然，超过某个点之后你录到的只是房间，而不是演奏。

## 相关条目

进一步对照：[[glossary:room-treatment]]、[[glossary:reverb]]、[[instrument:classical-guitar]]。
:::

::: en
```image
{"src":"assets/images/prod-close-vs-distant-miking-en.svg","alt":"近场与远场的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Close and Distant Miking: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Close miking gives detail but little space. Distant miking gives space but lets the room cover the detail. Decide which one this passage needs instead of recording everything from the same distance. A solo piano wants fingers and pedals, a chamber piece wants air between the players, a choir wants the sense of a group gathered in one place. Put them all at thirty centimetres and you get the same dry sound for all three. Pull them all back to three metres and the room decides the detail. Distance is not a cosmetic touch on the tone; it is the first choice about what gets recorded and what does not.

## Signal chain

The microphone hears direct sound mixed with room reflections. The closer it is, the higher the direct share; beyond the critical distance, the room takes over. Close miking still contains room sound, just less of it. Distance also changes proximity effect and the angle at which the instrument radiates: near a soundhole, a drum head's centre or a horn's bell, the radiating surfaces you hear differ from what you hear at a distance. The critical distance is not a line drawn on the floor; it moves with room size, surface absorption and microphone pattern, so the same spot in a different room may already be past it. Keep this chain in mind: every placement decision below only changes the score between direct and reflected sound, not the instrument itself.

## Placement and settings

Place a voice 15 to 25 cm away, an acoustic guitar 20 to 30 cm away, and a drum head 2 to 10 cm away. For space, move back to 1 to 3 metres or find a favourable spot in the room. Trade distance for the reverb ratio instead of adding space with a plugin.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["A3","E4","A4","C5"],"label":"Attack and decay","label_en":"Attack and decay","hint":"This compares timbral envelopes, not close and distant recordings with one microphone. Record the same phrase at matched level to evaluate placement.","hint_en":"This compares timbral envelopes, not close and distant recordings with one microphone. Record the same phrase at matched level to evaluate placement."}
```

These distances are starting points. Move a voice closer and breath and proximity effect rise together, which is why fifteen centimetres usually wants a pop filter. Move a guitar from the soundhole toward the 12th fret and the low end drops noticeably. Move a drum microphone from the edge to the centre and the attack hardens while the shell disappears. Change one variable at a time and replay the same phrase; do not let moving farther also silently change the angle. When you want space, try several points beyond a metre before deciding whether you want the whole room or one wall's early reflections. Do not record close and add a reverb later — a plugin cannot reproduce the timing of a player actually interacting with a room.

## Walkthrough

Make distance decisions a fixed routine. First, write one sentence about whether this track needs detail or space, based on the reference or the picture you have in mind. Second, choose a starting distance for the source: 15 to 25 cm for voice, 20 to 30 cm for acoustic guitar, 2 to 10 cm for a drum head, and write down the actual number. Third, record the same phrase twice, once at the start point and once moved toward the goal — in five-centimetre steps for voice and guitar, in half-metre steps out to one to three metres when you want space. Fourth, match the levels of the two passes before listening, or a loudness difference will be mistaken for a space difference. Fifth, check what else distance changed: low-end weight, proximity effect, radiation angle, breath noise — and decide which change you actually wanted. Sixth, if you chose space, compare three positions in the room and keep the one that balances the instrument best; if you chose detail, confirm the tail is present but not excessive. Seventh, record the final distance and your judgement so the next similar session can start from here.

## What to listen for

Close up, listen for breath, fingers and pedals. Farther away, listen to the whole instrument and the room tail. Compare low-end weight, transient edge and image width on the same phrase. Close up, put your attention in the gaps between notes: breath, finger noise and pedals tell you what the player's body is doing. Farther away, put it after the notes end: a tail that decays evenly or one stretched by a reflection tells you whether you are in a small room or a hall. Keep levels matched while comparing; check first whether the low end has grown fat from proximity effect, then whether the transient edge has sharpened or softened, and finally whether the image has been widened by side walls. Listen to the same phrase three times, following one item each time — that is more reliable than judging everything at once.

## Troubleshooting

These are common detours when changing distance. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Close tone is fat and rumbly | Proximity effect or breath captured too | Back off five to ten centimetres, add a pop filter, recheck the bass |
| Detail blurs after moving back | The room passed the critical distance | Return to a middle distance or find a better spot; do not keep retreating |
| Added reverb still does not sound like a space | A plugin was asked to replace distance | Turn the reverb off and re-record the same phrase beyond a metre |
| The distant take always seems louder | Levels were not matched | Align the peaks of both passes, then judge the space |
| Image swings wide and narrow after a move | The angle changed along with distance | Fix the aiming angle and change only distance |
| One note suddenly booms | A room mode is excited at that spot | Shift half a metre sideways and listen again, or change the listening position |
| A metallic, combed quality in the tail | Direct and reflected sound are summing | Change position or add temporary absorption rather than filling it with EQ |

## Common misconceptions

Close microphones still capture reflections, depending on pattern and room. Distant placement is useful when the room contribution is useful. Convolution and algorithmic reverbs can create early reflections, but do not automatically repair comb filtering or spill already in the recording. Two more: critical distance is not a fixed number, so you must find it again in every room; and farther is not automatically more natural — past a certain point you are recording the room and not the player.

## Related entries

See also: [[glossary:room-treatment]], [[glossary:reverb]], [[instrument:classical-guitar]].
:::
