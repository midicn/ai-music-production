---
id: bass-traps
site: prod
cat: A5
title: 低频陷阱
title_en: Bass Traps
summary: 低频陷阱靠厚度与位置生效，薄棉与墙角小方块几乎不起作用。
summary_en: Bass traps work through depth and placement; thin foam and small corner blocks barely touch the bottom octaves.
level: standard
tags: [低频陷阱, 吸声, 墙角, 驻波, 声学处理]
tags_en: [bass traps, absorption, corners, standing waves, acoustic treatment]
alias: [低频陷阱, 低频吸声, 角落吸声, bass trap, corner trap]
order: 392
links:
  - "[[glossary:bass-trap]]"
  - "[[glossary:absorption]]"
  - "[[glossary:room-mode]]"
  - "[[glossary:room-treatment]]"
instances:
  - cyberhymnal-006346 | 赞美诗《Morgan》的持续和弦，适合判断角落处理是否只吸走了中高频（C1）
  - pdmx-000801 | 低音提琴低音区连续，角落处理前后同一段旋律的厚度会变（C1）
  - cyberhymnal-000527 | 低音声部停在长音上，适合判断陷阱是否只吸中高频（C1）
  - groove-000002 | 86 BPM 灵魂乐鼓组，底鼓与贝斯的尾巴最能验证低频处理（C1）
sources:
  - Everest, F. Alton，Master Handbook of Acoustics（McGraw-Hill）— 多孔吸声材料与低频处理
  - Newell, Philip，Recording Studio Design（Focal Press）— 小房间低频处理与角落构造
  - Howard, David M. & Angus, Jamie，Acoustics and Psychoacoustics（Focal Press）— 吸声系数与驻波
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要一间有低频问题的房间、几处可用的墙角，以及一段有持续低音与清晰尾音的素材；不需要测量仪器，但要能在处理前后播放同一段，听出尾巴长短是否变化、音高有没有改变。读完应当会做四件事：按波长解释薄棉为什么够不到低频；按频段与占地方选择四种做法的起点；把陷阱放在压力最大的位置；用尾巴长短而不是音量变化判断吸声是否生效。下面的厚度与频段都是起点，不是保证，先把这条立住，后面才不会把"贴满棉"当成处理低频。

## 吸声看波长，不看面积

贴满五厘米吸音棉，五十赫兹照样轰；墙角摆两块成品小方盒，低频几乎没动。低频陷阱失效通常只有两个原因：厚度不够，位置不对。五十赫兹的波长接近七米，四分之一波长也有一米七。多孔材料要到厚度接近四分之一波长才明显起作用，十厘米的棉从三四百赫兹往下就迅速失效。墙角两面墙的压力叠在一起，同样厚度在那里最有效；留空腔等于加厚，二十到三十厘米的角落堆叠能下探到八九十赫兹。这说明低频陷阱不是按面积买够就行：同一块材料贴墙和离墙十厘米，低频吸收差出一大截；把薄棉贴满四面墙，只是在处理本来就不需要处理的高频。

## 四种做法与它们的频段

| 做法 | 典型厚度 | 起效范围 | 占地方 | 适合 |
|---|---|---|---|---|
| 多孔棉板 | 5–10 厘米 | 300 Hz 以上 | 小 | 中高频与颤动回声 |
| 厚棉加空腔 | 20–30 厘米 | 80–150 Hz | 中 | 墙角、后墙 |
| 膜或板共振 | 10–20 厘米 | 60–200 Hz | 中 | 前墙局部 |
| 亥姆霍兹 | 按调谐定 | 窄带 | 小 | 单一顽固峰 |

表里的范围是起点，不是保证。同一块材料贴墙与离墙十厘米，低频吸收差出一大截；厂家标称的吸声系数多在混响室测得，与墙角条件并不相同。选做法时先看问题落在哪一段：颤动回声与中高频用薄棉就够；八十到一百五十赫兹的堆积要靠厚棉加空腔；六十到二百赫兹的局部问题可以考虑膜或板共振；只有一个顽固峰时才考虑调谐式的亥姆霍兹。占地方也是成本：角落堆叠会吃掉房间面积，做之前先确认能接受。不要因为某一种做法听起来高级就选它，先看频段与位置。

## 位置：压力最大处

低频在刚性墙面压力最大、空气速度最小，所以陷阱要贴在墙角、墙与天花板的交线、以及音箱后方。四角全做比只做两只前角均匀；只能先做两处时，选音箱后方那两只，有余力再补听音位后方一只。房间接近正方形时模式挤在一起，角落处理要更厚。位置决定同样厚度的陷阱能吸掉多少低频：墙角同时是两面甚至三面墙的交汇，压力叠加，所以那里效率最高；墙与天花板的交线是另一处常被忽略的压力集中点。先做音箱后方两只，是因为激励最强的位置通常在前方；只做前角会让处理前后不对称，后墙传回来的能量没有对应吸收。近正方形房间模式密集，薄陷阱顾不过来，需要更厚或更多位置。

```image
{"src":"assets/images/prod-bass-traps.svg","alt":"低频陷阱的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bass Traps: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把低频处理写成固定流程。第一步，先确认问题确实在低频：用一条持续低音素材在房间里走一圈，找出哪个位置哪个音高变厚；如果只在中高频发亮，先处理反射而不是低频。第二步，按频段选做法：中高频用薄棉，八十到一百五十赫兹用厚棉加空腔，局部低中频可考虑共振结构，单一顽固峰才做调谐式；把厚度与频段都记成起点。第三步，选位置：先音箱后方两只前角，再墙与天花板交线，有余力补听音位后方；四角全做更均匀但占地方。第四步，安装时留出空腔，不要直接把厚棉压紧贴墙；留空等于加厚。第五步，处理前后播放同一段低音提琴或持续和弦，只听尾巴长短与音高是否变化：变短而音高不变才是吸声，靠均衡压低不算。第六步，用鼓组的底鼓与贝斯尾巴复核，确认能量衰减而不是某个频点被削。第七步，记录做法、厚度、位置与听到的变化，避免下一次重复试错。

## 具体案例

库里的四条都能核查到具体听感，但都不是处理前后的录音对照。赞美诗《Morgan》的持续和弦适合判断角落处理是否只吸走了中高频：处理前后播同一段和弦，先听整体亮度有没有变，再听尾巴是否真的变短；只变亮不变短，说明你做的是薄棉而不是低频陷阱。低音提琴低音区连续的那条，角落处理前后同一段旋律的厚度会变：用它盯住低音区的几个长音，比较尾巴的长短，而不是音量大小。低音声部停在长音上的那条也适合判断陷阱是否只吸中高频：长音给足时间听衰减，是最容易分辨的素材。86 BPM 的灵魂乐鼓组底鼓与贝斯的尾巴最能验证低频处理：听底鼓起音后贝斯是否还拖着一团，处理成功后两者都应收得更干净。这些参照只提供可播放的内容，不能替你测出自己房间的模式。

## 陷阱救不了的情形

一侧是轻质隔墙或玻璃，低频从墙里漏走，角落吸声改变不了漏声造成的谷。长宽比过于极端时模式稀疏，再厚的陷阱也填不平，只能改摆位或改用途。把陷阱当隔声材料是另一类错误：吸声降低室内混响，不阻止声音传给邻居。还有一种情形是听音位恰好落在低频谷里，此时再厚再多的陷阱也不如移动听音位有效；先检查位置，再决定要不要加材料。承认陷阱的边界很重要，否则会不断加厚、不断占地方，却解决不了根本不是吸声能解决的问题。

## 失败案例与排查

下面几种情形是低频陷阱常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 贴满五厘米棉五十赫兹照样轰 | 厚度够不到四分之一波长 | 改厚棉加空腔或换角落堆叠 |
| 处理后声音变亮但尾巴没短 | 只吸走了中高频 | 检查材料厚度与是否放在压力点 |
| 两个前角做完后左右仍有差异 | 后角没有对应处理 | 补听音位后方一只或做满四角 |
| 厚棉贴墙却没有下探 | 没有留空腔 | 让材料离墙，留出等效厚度 |
| 某个音仍然特别轰 | 单一顽固峰 | 考虑调谐结构或改摆位 |
| 低频有填不平的谷 | 隔墙或玻璃漏声 | 接受边界，改摆位或用途 |
| 陷阱做好后邻居仍听到声音 | 把吸声当隔声 | 区分混响控制与隔声处理 |
| 加了陷阱后房间太干 | 高频也被过量吸收 | 保留部分反射面，重听同一段 |

## 练习与验收标准

验收看动作，不看说法。第一，能用波长解释薄棉为什么够不到五十赫兹。第二，能按起点说出四种做法的频段与占地方。第三，能把陷阱放在音箱后方前角与墙顶交线，并解释为什么那里压力最大。第四，能用尾巴长短与音高是否变化判断吸声是否生效。第五，能说出至少两种陷阱救不了的情形。第六，能在表格八种症状里认出至少三种并给出动作。六项里独立做到五项，就可以把这套流程用到自己的房间；做不到的回到对应那一节。

```audiolab
{"type":"instrument","gm":"Electric Bass (finger)","synth":"plucked","phrase":["E1","G1","A1","B1"],"label":"低频处理前后的尾巴","label_en":"Low-end tails before and after treatment","hint":"先听每个音的尾巴长短，再回头看墙角做了什么；只有尾巴变短、音高没变，才是吸声而不是均衡。","hint_en":"Listen to how long each note rings, then look at what changed in the corners; only shorter tails at the same pitch mean absorption rather than EQ."}
```

## 相关条目

进一步对照：[[glossary:bass-trap]]、[[glossary:absorption]]、[[glossary:room-mode]]、[[glossary:room-treatment]]。
:::

::: en

```image
{"src":"assets/images/prod-bass-traps-en.svg","alt":"低频陷阱的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bass Traps: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a room with a low-end problem, usable corners and a passage with sustained low notes and a clear tail; no measurement gear is required, but you must be able to replay the same passage before and after treatment and hear whether the tail changed length without the pitch changing. By the end you should be able to explain with wavelength why thin foam cannot reach low frequencies; choose among four constructions by band and floor space as starting points; place traps where pressure peaks; and judge absorption by tail length rather than by level. The depths and ranges below are starting points, not promises — fix that idea first or covering the walls will keep being mistaken for low-frequency treatment.

## Absorption follows wavelength, not area

Five centimetres of foam on every surface, and 50 Hz still booms; two shop-bought corner blocks, and the bottom octave hardly moves. Bass traps fail for two reasons: not enough depth, or the wrong position. A 50 Hz wave is nearly seven metres long, so a quarter of it is about 1.7 metres. Porous material only works seriously when its depth approaches that quarter wavelength, and ten centimetres of fibre gives up below roughly 300–400 Hz. Corners stack the pressure of two walls, which is why the same thickness does more there; an air gap acts as extra depth, and 20–30 cm of corner fill reaches the 80–90 Hz region. This is why buying enough square metres is not the point: the same material against the wall and ten centimetres off it absorbs very differently, and foam on all four walls is only treating highs that did not need treating.

## Four constructions and the band each covers

| Type | Typical depth | Working range | Floor space | Best for |
|---|---|---|---|---|
| Porous panel | 5–10 cm | Above 300 Hz | Small | Midrange and flutter echo |
| Thick fill with gap | 20–30 cm | 80–150 Hz | Medium | Corners, rear wall |
| Membrane or panel | 10–20 cm | 60–200 Hz | Medium | Front wall, in patches |
| Helmholtz | Tuned | Narrow band | Small | One stubborn peak |

Those ranges are a starting point, not a promise. The same material against the wall and ten centimetres off it absorbs very differently at the bottom, and published coefficients come from reverberation chambers rather than a real corner. Choose by the band of the problem: flutter and highs need only thin foam; build-up around 80 to 150 Hz needs thick fill with a gap; local low-mid problems may suit membrane or panel absorbers; a tuned Helmholtz is for a single stubborn peak. Floor space is a real cost, so confirm you can spare it. Do not pick a construction because it sounds sophisticated — start from the band and the position.

## Put them where pressure peaks

At a rigid boundary the low-frequency pressure is highest and air velocity is lowest, so traps belong in corners, at wall-ceiling junctions and behind the speakers. Treating all four corners is more even than only the front pair; with room for two, take the ones behind the speakers and add one behind the listener. A near-square room crowds its modes together and needs thicker corner treatment. Position decides how much a given depth absorbs: a corner joins two or three walls so pressure adds up and efficiency is highest, and the wall-ceiling junction is another easily missed pressure point. Start with the two front corners behind the speakers because the strongest excitation is usually there; only treating the front leaves the returning energy from the rear unabsorbed and the result asymmetric. Near-square rooms crowd modes together, so thin traps are not enough.

## Executable steps

Make low-frequency treatment a fixed routine. First, confirm the problem really is low: walk around the room with a sustained bass passage and find where and at which pitch the sound thickens; if the trouble is bright highs, treat reflections rather than lows. Second, choose a construction by band: thin foam for mid and high frequencies, thick fill with a gap for 80 to 150 Hz, resonant panels for local low mids, tuned structures only for one stubborn peak; record the depths and ranges as starting points. Third, choose positions: the two front corners behind the speakers first, then wall-ceiling junctions, then behind the listener if there is room; four corners is more even but takes space. Fourth, leave an air gap when installing — do not press thick fill tight against the wall, since the gap acts as extra depth. Fifth, replay the same double bass or sustained chord before and after, listening only to tail length and whether pitch changed: shorter at the same pitch means absorption, while a level cut from EQ does not count. Sixth, confirm with a drum kit's kick and bass tails, checking that energy decays rather than one point being cut. Seventh, record the construction, depth, position and what you heard so the next attempt does not repeat the search.

## Concrete cases

The four references in the library have checkable cues, though none is a before-and-after recording. The hymn "Morgan" has sustained chords for judging whether corner work only removed mid and high frequencies: play the same chord before and after, check whether the overall brightness changed, then whether the tail really got shorter; brighter but not shorter means thin foam rather than a bass trap. The double-bass reference has continuous low notes, so the thickness of the same melodic line changes across treatment: follow a few long notes and compare tail length, not volume. The reference with a low voice holding a long note also suits checking whether traps only absorbed mids and highs, since a long note gives time to hear the decay. The 86 BPM soul kit has kick and bass tails that best verify low-end treatment: after the kick, check whether the bass still drags a mass behind it; successful treatment shortens both. These references supply playable material; they cannot measure the modes of your room.

## Where a trap cannot help

If one side is a stud wall or glazing, bass leaves through it, and corner absorption cannot fill the resulting dip. A very extreme length-to-width ratio spreads modes so thinly that no practical trap evens them out; change the layout or the room's use instead. Treating a trap as soundproofing is the other common error: absorption shortens the decay inside, it does not stop sound reaching the neighbours. Another case is a listening seat sitting in a low-frequency null, where moving the seat helps more than adding more material. Check position before adding depth, or you will keep making traps thicker and taking up more space without solving a problem absorption was never going to fix.

## Failure cases and troubleshooting

These are common detours with bass traps. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Foam everywhere, 50 Hz still booms | Depth nowhere near a quarter wavelength | Use thick fill with a gap or deeper corner stacking |
| Brighter after treatment but the tail did not shorten | Only mid and highs were absorbed | Check material depth and whether it sits at a pressure point |
| Front corners done but left and right still differ | Rear corners untreated | Add one behind the listener or treat all four corners |
| Thick fill against the wall reaches no lower | No air gap | Move the material off the wall to add effective depth |
| One note still booms | A single stubborn peak | Consider a tuned construction or change placement |
| A dip no trap can fill | Leakage through a stud wall or glazing | Accept the boundary and change layout or use |
| Neighbours still hear the music | Absorption mistaken for isolation | Separate reverberation control from soundproofing |
| Room too dry after treatment | Highs absorbed along with lows | Leave some reflective surface and replay the same passage |

## Practice and acceptance criteria

Judge actions, not claims. One: use wavelength to explain why thin foam cannot reach 50 Hz. Two: name the band and floor space of the four constructions as starting points. Three: place traps in the front corners behind the speakers and at wall-ceiling junctions, explaining why pressure peaks there. Four: judge absorption by tail length and whether pitch changed. Five: name at least two cases where a trap cannot help. Six: recognise at least three of the eight symptoms and give an action for each. Manage five of the six independently and the routine is ready for your room; revisit the relevant section for the rest.

```audiolab
{"type":"instrument","gm":"Electric Bass (finger)","synth":"plucked","phrase":["E1","G1","A1","B1"],"label":"Low-end tails before and after treatment","label_en":"Low-end tails before and after treatment","hint":"Listen to how long each note rings, then look at what changed in the corners; only shorter tails at the same pitch mean absorption rather than EQ.","hint_en":"Listen to how long each note rings, then look at what changed in the corners; only shorter tails at the same pitch mean absorption rather than EQ."}
```

## Related entries

See also: [[glossary:bass-trap]], [[glossary:absorption]], [[glossary:room-mode]], [[glossary:room-treatment]].
:::
