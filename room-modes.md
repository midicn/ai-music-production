---
id: room-modes
site: prod
cat: A5
title: 房间模式与驻波
title_en: Room Modes and Standing Waves
summary: 房间在低频形成驻波，几个音被抬高，另几个被抵消。
summary_en: Parallel walls trap low frequencies in standing waves, boosting some notes and cancelling others.
level: standard
tags: [驻波, 房间模式, 低频, 轴向模式, 声学处理]
tags_en: [standing waves, room modes, low end, axial modes, acoustic treatment]
alias: [驻波, 房间模式, 轴向模式, standing wave, room mode]
links:
  - "[[glossary:room-mode]]"
  - "[[glossary:bass-trap]]"
  - "[[glossary:room-treatment]]"
  - "[[instrument:double-bass]]"
instances:
  - cyberhymnal-000527 | 赞美诗《Veni Emmanuel》的低音声部，持续音适合暴露房间的轴向模式（C1）
  - pdmx-000801 | 低音提琴协奏曲的钢琴改编，低音区旋律清楚，能逐个音比较房间响应（C1）
  - pdmx-000237 | 钢琴与贝斯的爵士，低音线移动慢，便于听出某一音上的驻波（C1）
sources:
  - Everest, F. Alton，Master Handbook of Acoustics（McGraw-Hill）— 房间模式章节核对，未引用
  - Newell, Philip，Recording Studio Design（Focal Press）— 小房间低频处理章节核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题

低音在某几个音上轰头，换一个音又像被抽走；挪动三十厘米，结论全变。这不是音箱频响坏了，而是房间在固定频率上形成了驻波。

## 物理或房间

两片平行墙面之间会形成轴向驻波，频率为 n 乘声速除以两倍间距。四米长的房间，轴向模式约在 43、86、129 Hz。声源与听音位置落在压力腹点时最响，落在节点时最弱。房间越小，低频问题越集中在少数几个音上。

## 做法与判断

先量长宽高，算出三个方向的轴向模式并列表。把音箱与听音位从正中、从墙边挪开，避开明显节点；低频陷阱放在压力最大的墙角。用扫频确认峰与谷，窄而深的谷不要用均衡硬提，那是抵消。

## 听什么

播缓慢的低音扫频，或只用贝斯与底鼓的段落。某个音明显变厚、拖尾变长，记下频率；再前后左右移动头部，若响度变化很大，就是驻波。换到房间另一角，峰谷位置会移动。

## 常见误解

吸音棉不等于低频陷阱，薄棉对几十赫兹几乎无效。均衡可以压峰，却很难填谷。大房间也有模式，只是频率更低、分布更密。

```audiolab
{"type":"instrument","gm":"Contrabass","synth":"bowed","phrase":["E1","F1","G1","A1","B1","C2"],"label":"低音半音阶，逐个音听房间","label_en":"Low chromatic notes, one room at a time","hint":"在房间里播这几个低音，注意哪一个明显更响或拖尾更长；移动听音位置再听一遍。","hint_en":"Play these low notes in the room and notice which one is louder or rings longer; move your listening position and repeat."}
```

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道两片平行墙之间会有声音来回反射，也知道某些音在房间里特别响，不必先学波动方程。你要先分清三件事：驻波由房间尺寸决定，压力腹点最响、节点最弱，房间越小问题越集中在少数音上。学完应该能回答三个问题：低频轰头为什么不是音箱坏了，轴向模式怎么估算，以及怎样用扫频与移动头部找到驻波。下面的赫兹、米与厘米数只是起点和示例，用来建立尺度感，不是固定配方；真正的判断要回到你自己的房间。本节之后的所有判据都围绕三条线：峰谷是否随位置移动、窄谷是不是抵消、处理是否落在压力最大处。把音箱坏了换成房间在固定频率上形成驻波，是这一节最重要的转变。

## 为什么这些判据成立

两片平行墙面之间会形成轴向驻波，频率为 n 乘声速除以两倍间距；四米长的房间，轴向模式约在 43、86、129 Hz，这是由尺寸决定的，不是音箱的频响缺陷。声源与听音位置落在压力腹点时最响，落在节点时最弱，所以挪动三十厘米结论全变——位置改变了你处在波形的哪一段。房间越小，低频问题越集中在少数几个音上，因为模式更稀疏、间隔更大。先量长宽高、算出三个方向的轴向模式并列表，是为了知道该怀疑哪些频率；把音箱与听音位从正中、从墙边挪开，是为了避开明显节点；低频陷阱放在压力最大的墙角，是因为那里正是模态能量堆积处。用扫频确认峰与谷，是因为它能逐个频率激发房间；窄而深的谷不要用均衡硬提，那是抵消，硬提只会增加失真与邻近峰。吸音棉不等于低频陷阱，薄棉对几十赫兹几乎无效，因为长波长碰不到薄材料；均衡可以压峰，却很难填谷；大房间也有模式，只是频率更低、分布更密。这些判据之所以成立，是因为它们把轰头这种主观感受定位到了可估算、可验证的空间频率上。

```image
{"src":"assets/images/prod-room-modes.svg","alt":"房间模式与驻波的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Room Modes and Standing Waves: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 量长宽高，起点是算出三个方向的轴向模式并列表，知道该怀疑哪些频率。
2. 播缓慢的低音扫频，或只用贝斯与底鼓的段落，起点是逐个音听，找出明显变厚、拖尾变长的音并记下频率。
3. 前后左右移动头部，起点是比较同一音在不同位置的响度；变化很大就是驻波。
4. 换到房间另一角，起点是确认峰谷位置是否会移动，验证这是房间而不是音源。
5. 把音箱与听音位从正中、从墙边挪开，起点是避开明显节点；低频陷阱放在压力最大的墙角。
6. 回到本页 audiolab，在房间里播几个低音，注意哪一个明显更响或拖尾更长；移动听音位置再听一遍。

## 具体案例

示例一：cyberhymnal-000527 是赞美诗《Veni Emmanuel》的低音声部，持续音适合暴露房间的轴向模式；用 audiolab 的低音半音阶逐个音听，找出哪个音最响。示例二：pdmx-000801 是低音提琴协奏曲的钢琴改编，低音区旋律清楚，能逐个音比较房间响应；把显示峰的那个音单独播，移动头部验证。示例三：pdmx-000237 是钢琴与贝斯的爵士，低音线移动慢，便于听出某一音上的驻波；重点听贝斯走音时某个音突然变厚。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，赫兹与米都只是起点，结论必须来自你自己的房间。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 某个音轰头 | 落在压力腹点 | 移动声源与听音位，避开节点 |
| 移动三十厘米结论全变 | 驻波的空间分布 | 在多个位置听，不要单点下结论 |
| 薄棉处理无效 | 碰不到几十赫兹长波长 | 改用厚陷阱或专门设计 |
| 硬提深谷后失真 | 谷是抵消而非峰 | 不填谷，回到摆位与陷阱 |
| 音箱被认为坏了 | 把房间模式当频响缺陷 | 换房间或位置验证峰谷是否移动 |
| 大房间也有轰头 | 模式更低更密 | 按尺寸重算模式，不要以为大房间免疫 |

## 练习与验收标准

练习一：量房间尺寸并算出三个方向的轴向模式，列出最低的三个频率。验收：能说明频率与间距的关系。练习二：用扫频找出轰头的音，并在三个位置比较响度。验收：能说明响度变化来自位置，而不是音源。练习三：比较薄棉与厚陷阱的处理思路，判断哪种对几十赫兹有效。验收：能说明为什么薄棉无效、均衡难填谷。三项全过，才说明你能把驻波当成可估算、可验证的空间问题，而不是音箱的毛病。

## 相关条目

进一步对照：[[glossary:room-mode]]、[[glossary:bass-trap]]、[[glossary:room-treatment]]、[[instrument:double-bass]]。
:::

::: en

```image
{"src":"assets/images/prod-room-modes-en.svg","alt":"房间模式与驻波的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Room Modes and Standing Waves: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

One bass note booms, the next seems hollow, and moving thirty centimetres changes the verdict. The speaker is not broken; the room has standing waves at fixed frequencies.

## Physics or room

Parallel walls form axial modes at n times sound speed divided by twice the spacing. A four-metre room has modes near 43, 86 and 129 Hz. Sound is loudest at pressure antinodes and weakest at nodes; small rooms crowd problems into fewer notes.

## Practice and judgement

Measure the room, calculate axial modes and list them. Move speakers and listener away from the centre and walls to avoid nodes; put bass traps where pressure peaks. Confirm by sweep, and never boost a deep null with EQ.

## What to listen for

Play a slow bass sweep, or only bass and kick. When one note thickens and rings longer, note the frequency; move your head. A large level change means a standing wave. Repeat in another corner.

## Common misunderstandings

Foam is not a bass trap; thin foam does almost nothing at tens of hertz. EQ can cut a peak but rarely fills a null. Large rooms have modes too, just lower and denser.

```audiolab
{"type":"instrument","gm":"Contrabass","synth":"bowed","phrase":["E1","F1","G1","A1","B1","C2"],"label":"Low chromatic notes, one room at a time","label_en":"Low chromatic notes, one room at a time","hint":"Play these low notes in the room and notice which one is louder or rings longer; move your listening position and repeat.","hint_en":"Play these low notes in the room and notice which one is louder or rings longer; move your listening position and repeat."}
```

## Prerequisites and learning goals: what this is

Before reading, you only need to know that sound bounces between two parallel walls and that some notes boom in a room; no wave equations are required. Separate three things first: modes follow the room's dimensions, pressure antinodes are loudest and nodes weakest, and small rooms crowd the problem into fewer notes. By the end you should answer three questions: why a booming bass is not a broken speaker, how axial modes are estimated, and how to find a standing wave with a sweep and a moving head. The hertz, metres and centimetres below are starting points and examples for a sense of scale, not fixed recipes; real judgement returns to your own room. Every criterion that follows turns on three lines: whether peaks and nulls move with position, whether a narrow null is cancellation, and whether treatment lands where pressure peaks. Replacing "the speaker is broken" with "the room forms standing waves at fixed frequencies" is the most important shift in this section.

## Why these criteria hold

Parallel walls form axial modes at n times sound speed divided by twice the spacing; a four-metre room has modes near 43, 86 and 129 Hz, set by the dimensions rather than by a speaker's response fault. Sound is loudest at pressure antinodes and weakest at nodes, so moving thirty centimetres changes the verdict because your position shifts along the wave. Small rooms crowd low-frequency problems into fewer notes because their modes are sparser and more widely spaced. Measuring length, width and height and listing axial modes in three directions lets you know which frequencies to suspect; moving speakers and listener away from the centre and walls avoids obvious nodes, and bass traps at the corners of highest pressure sit where modal energy collects. A sweep confirms peaks and nulls because it excites the room frequency by frequency; a narrow deep null must not be boosted with EQ because it is cancellation, and boosting only adds distortion and neighbouring peaks. Foam is not a bass trap and thin foam does almost nothing at tens of hertz because long wavelengths do not meet thin material; EQ can cut a peak but rarely fills a null, and large rooms have modes too, just lower and denser. These criteria hold because they locate the subjective sense of boom onto estimable, verifiable spatial frequencies.

## Executable steps: how to hear it

1. Measure length, width and height, starting by estimating axial modes in three directions and listing them so you know which frequencies to suspect.
2. Play a slow bass sweep, or only bass and kick, starting note by note to find the ones that thicken and ring longer, and note their frequencies.
3. Move your head back, forth and sideways, starting by comparing the same note's loudness at different positions; a large change means a standing wave.
4. Move to another corner of the room, starting by checking whether the peaks and nulls shift, confirming the room rather than the source is responsible.
5. Move speakers and the listening position away from the centre and walls, starting by avoiding obvious nodes, and put bass traps where pressure peaks.
6. Return to the audiolab on this page, play the low notes in the room and notice which one is louder or rings longer; then move your listening position and repeat.

## A concrete case

Case one, cyberhymnal-000527: the bass line of the hymn "Veni Emmanuel" has sustained notes ideal for exposing axial modes; use the audiolab's low chromatic notes to find which note is loudest. Case two, pdmx-000801: a piano transcription of a double-bass concerto with a clear low melody, letting you compare the room's response note by note; play the peaking note alone and move your head to verify. Case three, pdmx-000237: a piano-and-bass jazz piece with a slowly moving bass line, easy for hearing a standing wave on one note; listen for the moment the bass suddenly thickens. All three are in this page's instance list and can be re-listened to in the library; no figures beyond what can be heard are given, hertz and metres are starting points only, and the conclusion must come from your own room.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| One note booms | It sits at a pressure antinode | Move source and listening position away from nodes |
| Verdict changes after thirty centimetres | Spatial distribution of a standing wave | Listen at several positions rather than concluding from one |
| Thin foam does nothing | It cannot reach tens-of-hertz wavelengths | Use a thick trap or a dedicated design |
| Distortion after boosting a null | The null is cancellation, not a peak | Do not fill the null; return to placement and traps |
| Speaker blamed for the problem | A room mode mistaken for a response fault | Change room or position and see whether peaks and nulls move |
| A large room also booms | Modes are lower and denser there | Recalculate modes from the dimensions; large rooms are not immune |

## Exercises and acceptance criteria

Exercise one: measure the room, estimate axial modes in three directions and list the three lowest frequencies. Pass: you can explain the relation between frequency and spacing. Exercise two: use a sweep to find the booming note and compare its loudness at three positions. Pass: you can say the level change comes from position rather than the source. Exercise three: compare thin foam with a thick trap and decide which works at tens of hertz. Pass: you can explain why thin foam fails and why EQ rarely fills a null. Pass all three and you can treat standing waves as an estimable, verifiable spatial problem rather than a speaker fault.

## Related entries

See also: [[glossary:room-mode]], [[glossary:bass-trap]], [[glossary:room-treatment]], [[instrument:double-bass]].
:::
