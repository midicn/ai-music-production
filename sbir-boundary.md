---
id: sbir-boundary
site: prod
cat: A5
title: 边界干涉 SBIR
title_en: Boundary Interference (SBIR)
summary: 后墙与台面把低频抵消出一段深谷，先算频率再挪箱子。
summary_en: A wall or console behind the speaker cancels part of the low end; work out the frequency before moving anything.
level: core
tags: [边界干涉, SBIR, 低频, 摆位, 梳状滤波]
tags_en: [SBIR, boundary interference, low end, placement, comb filtering]
alias: [边界干涉, 音箱后墙, 低频抵消, speaker boundary interference, SBIR]
order: 390
links:
  - "[[glossary:comb-filtering]]"
  - "[[glossary:nearfield-monitor]]"
  - "[[glossary:room-mode]]"
  - "[[instrument:double-bass]]"
instances:
  - pdmx-000801 | 低音提琴低音区连续下行，挪动音箱后能听出被后墙吃掉的那一段（C1）
  - pdmx-000237 | 钢琴与贝斯的爵士，贝斯线慢，便于逐音比较近墙与离墙的差别（C1）
  - cyberhymnal-000527 | 赞美诗的低音声部持续发声，适合听边界干涉造成的空洞（C1）
sources:
  - Everest, F. Alton，Master Handbook of Acoustics（McGraw-Hill）— 扬声器边界干涉与低频抵消
  - Newell, Philip，Recording Studio Design（Focal Press）— 控制室低频与扬声器嵌入
  - Toole, Floyd，Sound Reproduction（Focal Press）— 房间边界与低频响应
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你有一对近场监听音箱，能在听音位播放一段低音，也能把音箱前后挪动十几厘米再听一次。不需要先学房间声学，但要先接受一个前提：低频在某一段塌下去，问题可能不在音箱单元，而在音箱背后的边界。读完你应该能用电波速度除以四倍距离估算第一个深谷的频率，分清后墙、侧墙、地面与台面各管哪一段，说明为什么先挪再吸最后才均衡，并能判断一个凹陷是不是边界干涉——移动音箱后谷跟着移动，才是它。你还要知道这里的低音提琴演示只提供音符素材，不能替代在真实房间里前后挪箱的对照。

## 距离决定谷的位置

音箱到后墙的距离 d 带来 2d 的路径差，第一个深谷落在声速除以四倍距离处：一米约 86 Hz，半米约 172 Hz，两米约 43 Hz。近墙摆放把谷推到中低频，远处摆放把谷压到更低、更难处理的位置。墙角会叠加侧墙与地面的反射，谷不止一个。

这个估算来自路径差的相位关系：直达声先到，墙反射晚到，两者的路程差约为 2d。当这个差接近半个波长时，两路信号在听音位相减，形成深谷；因此谷的频率约等于声速除以四倍距离。声速按常温空气约每秒 343 米计算，一米距离对应约 86 Hz，半米翻倍到约 172 Hz，两米则降到约 43 Hz。规律是距离越近谷越高，越容易落在人声与贝斯常用的中低频；距离越远谷越低，越接近房间模式与低频陷阱的工作范围，处理成本反而更高。墙角处还会叠加侧墙与地面的反射，于是不止一个谷，曲线上出现多个凹陷。

## 四处边界各管一段

| 边界 | 典型距离 | 首个深谷 | 听感 | 先做什么 |
|---|---|---|---|---|
| 后墙 | 0.3–1 米 | 86–286 Hz | 人声发薄、贝斯少一截 | 挪箱或嵌入 |
| 侧墙 | 0.6–1.5 米 | 57–143 Hz | 左右不对称、中央偏移 | 对称摆位 |
| 地面 | 1–1.2 米 | 70–86 Hz | 低频发闷、脚下发虚 | 支架与减震 |
| 台面 | 0.2–0.4 米 | 215–430 Hz | 中低频空洞 | 倾斜台面 |

四处的距离不同，谷所在的频段也不同，先判断是哪一处出问题，比盲目吸声有效。后墙距离通常在几十厘米到一米之间，谷落在 86 到 286 Hz，听感是人声发薄、贝斯少一层，处理顺序是挪箱或嵌入墙体。侧墙距离更长一些，谷在 57 到 143 Hz，左右距离不等会造成不对称、中央声像偏移，先做对称摆位。地面到高音单元的高度约一米出头，谷在 70 到 86 Hz，听感是低频发闷、脚下发虚，用支架与减震处理。台面距离最短，谷反而在 215 到 430 Hz，中低频出现空洞，倾斜台面往往比堆吸声棉更直接。

## 先挪，再吸，最后才均衡

把音箱从后墙挪开，找一个谷不落在关键音区的距离；嵌入墙体能消掉后墙反射，但要求箱体与墙密封。墙角放厚吸声体对高频有效，低频需要足够厚的多孔材料或共振结构。均衡只能压峰，填谷等于给抵消频率加能量，越提越空。

顺序不能颠倒，原因是每一招的代价不同。挪动音箱不花材料，只改变距离与相位关系，因此先试；每次挪动十几厘米，回到听音位重听同一段低音，看谷有没有移动。嵌入墙体能从根本上消掉后墙反射，但要求箱体与墙密封，施工成本较高，适合固定控制室。吸声对高频容易、对低频难：墙角的薄海绵只管中高频，低频要靠足够厚的多孔材料或共振结构。均衡放在最后，而且只用来压峰，不能用来填谷——谷是直达声与反射声相减的结果，给这个频率加能量只会让相减更明显，越提越空。

## 什么时候不该先动墙

房间很小、听音距离不足一米时，直达声占主导，边界干涉的谷常被房间模式盖过，先处理模式更划算。已经嵌入墙体的主监听，后墙干涉基本消失，此时该查侧墙与台面。把每处凹陷都归给边界干涉也不对：分频、驻波、桌面反射都会在频响曲线上留下痕迹，移动音箱后谷跟着移动，才是边界干涉。

判断的钥匙是可重复性：移动音箱，谷的频率跟着变化，才说明它与边界距离有关；如果谷纹丝不动，更可能是房间模式、分频器在分频点附近的响应，或者桌面反射。小房间里听音距离不足一米，直达声比反射声强得多，边界干涉被房间模式盖过是常态，此时先处理模式更划算。已经嵌入墙体的主监听没有后墙反射，该查的是侧墙、地面与台面。还要注意，频响曲线上的凹陷本身不告诉原因，它只是结果；把每一处凹陷都贴上边界干涉的标签，会使后续处理全部跑偏。

```audiolab
{"type":"instrument","gm":"Contrabass","synth":"bowed","phrase":["E1","G1","A1","C2"],"label":"后墙抵消：低音逐个听","label_en":"Wall cancellation, one low note at a time","hint":"在听音位播这四个音，再把音箱前后挪十厘米复播；某个音变实或变空，就是抵消换了频率。","hint_en":"Play these four notes at the listening position, then shift the speakers ten centimetres and repeat; a note that fills in or hollows out marks the cancellation moving."}
```

```image
{"src":"assets/images/prod-sbir-boundary.svg","alt":"边界干涉 SBIR 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Boundary Interference (SBIR): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在听音位放一段低音连续下行的素材，记录哪几个音听起来明显变空。
2. 量出音箱到后墙、侧墙、地面与台面的距离，用声速除以四倍距离估算各处第一个深谷的频率。
3. 把音箱前后挪动十几厘米，回到同一点重听，确认谷是否跟着移动；移动才支持边界干涉的判断。
4. 谷若落在关键音区，继续微调距离，直到它避开常听的频段；记录最终距离。
5. 距离调不动时再考虑吸声：低频用足够厚的多孔材料或共振结构，墙角薄海绵只解决中高频。
6. 最后用均衡压峰，不对深谷做提升；处理后在同一点复听，与处理前逐段对照。

## 具体案例

场景一：人声发薄、贝斯少一层。量后墙距离，若在几十厘米到一米之间，用声速除以四倍距离估算谷是否落在 86 到 286 Hz；把音箱前后挪十几厘米复听，谷移动即可确认。

场景二：小房间里谷不随音箱移动。先怀疑房间模式而不是边界干涉，处理模式比挪箱更划算；同时检查听音距离是否不足一米，直射声是否占主导。

场景三：中低频出现空洞，但后墙距离已经很大。改查台面，台面距离短时谷落在 215 到 430 Hz，倾斜台面往往比增加吸声更有效。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 低频在某一段突然塌下去 | 谷是否随音箱移动 | 后墙或侧墙反射 | 挪动十几厘米复听，频率跟着动即可确认 |
| 左右不对称、中央偏移 | 两侧墙距离是否相等 | 侧墙边界干涉 | 做对称摆位，再回听音位核对 |
| 低频发闷、脚下发虚 | 音箱高度与地面距离 | 地面反射 | 用支架与减震，改变高度再听 |
| 中低频空洞但后墙距离很大 | 台面距离 | 台面谷落在较高频段 | 倾斜台面或改变摆放高度 |
| 谷不随音箱移动 | 房间模式与分频响应 | 把凹陷都归给边界干涉 | 先处理模式，或检查分频点 |
| 提了谷反而更空 | 均衡是否用于填谷 | 给相减频率加能量 | 只用均衡压峰，不用它填谷 |

排查顺序是：先量距离并算谷，再移动音箱验证谷是否跟随，然后决定挪、吸还是处理模式，最后才考虑均衡。谷不跟随移动时，所有针对边界的措施都不成立，应先换方向。

## 练习与验收标准

练习一：量出监听音箱到后墙的距离，用声速除以四倍距离算出第一个深谷频率，并在一段低音下行素材上找出对应的音。验收标准是你的估算与实际听感落在同一频段，而不是凭感觉猜距离。

练习二：把音箱前后挪动十几厘米，前后各听一次同一段低音。验收标准是你能指出哪个音变实、哪个变空，并说明谷移动是边界干涉的判据。

练习三：找一处不随移动而变化的凹陷，列出至少两种非边界原因。验收标准是你能说出房间模式、分频响应或桌面反射，并说明为什么此时挪墙不是优先项。

完成这三步后，遇到低频塌陷你应该先算频率、再移动验证、最后才谈处理。如果第一反应是打开均衡去提升那个凹陷，回到排查表从谷是否移动那一行重新开始。

## 相关条目

进一步对照：[[glossary:comb-filtering]]、[[glossary:nearfield-monitor]]、[[glossary:room-mode]]、[[instrument:double-bass]]。
:::

::: en

```image
{"src":"assets/images/prod-sbir-boundary-en.svg","alt":"边界干涉 SBIR 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Boundary Interference (SBIR): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you have a pair of nearfield monitors, can play a descending bass passage at the listening position, and can move the speakers ten or more centimetres and listen again. You do not need room acoustics, but you must accept one premise: a collapse in a narrow low-frequency band may come from the boundary behind the speakers, not the drivers. By the end you should estimate the first deep notch from the speed of sound divided by four times the distance, tell rear wall, side wall, floor and console apart, explain why you move first, absorb second and equalise last, and decide whether a dip is boundary interference by checking whether it travels with the speaker. You should also know that the double-bass example here supplies notes and cannot replace a real walk-and-listen comparison.

## Distance sets the notch

A gap of d metres puts the first deep notch near the speed of sound divided by four times the distance: about 86 Hz at one metre, 172 Hz at half a metre, 43 Hz at two metres. Close to the wall the notch lands in the low midrange; far out it drops lower, where treatment rarely reaches. Corners add the side wall and floor, so more than one notch appears.

The estimate comes from phase and path difference: the direct sound arrives first and the wall reflection later, with a path difference of roughly 2d. When that difference approaches half a wavelength, the two signals subtract at the listening position and a deep notch appears, so the notch frequency is about the speed of sound divided by four times the distance. With sound in ordinary air near 343 metres per second, one metre gives about 86 Hz, half a metre doubles it to about 172 Hz, and two metres drops it to about 43 Hz. Closer walls push the notch higher, into the low midrange where voices and bass often sit; farther walls drop it towards room modes and the range where bass traps work, which costs more to treat. Corners add side wall and floor reflections, so more than one notch appears in the curve.

## Four boundaries, four bands

| Boundary | Typical distance | First notch | What it sounds like | First move |
|---|---|---|---|---|
| Rear wall | 0.3–1 m | 86–286 Hz | Thin voice, bass loses a layer | Move or flush-mount |
| Side wall | 0.6–1.5 m | 57–143 Hz | Image pulls, left and right differ | Symmetrical layout |
| Floor | 1–1.2 m | 70–86 Hz | Woolly low end, no footing | Stands and decoupling |
| Console top | 0.2–0.4 m | 215–430 Hz | Hollow low midrange | Angle the surface |

The four boundaries sit at different distances and put notches in different bands, so identifying which one is active beats treating everything. The rear wall usually sits tens of centimetres to a metre away, putting the notch at 86 to 286 Hz, heard as a thin voice and a missing layer of bass; move the speaker or flush-mount it. Side walls are farther, giving 57 to 143 Hz, and unequal distances pull the image off centre; start with a symmetrical layout. The floor to the high driver is a little over a metre, giving 70 to 86 Hz, heard as woolly bass with no footing; use stands and decoupling. The console is closest, so its notch rises to 215 to 430 Hz and hollows the low midrange; angling the surface often beats adding absorption.

## Move first, absorb second, equalise last

Pull the speakers away from the wall until the notch misses the notes that matter; flush mounting removes the rear reflection but needs a sealed joint between cabinet and wall. Thick absorbers in the corners work on the top end; the bottom needs real depth or a resonant structure. EQ can cut a peak, but boosting a null feeds the cancellation and makes the hole wider.

The order matters because the costs differ. Moving speakers spends no material and only changes distance and phase, so it comes first; shift by ten or so centimetres, return to the same spot and listen to the same bass passage, checking whether the notch moved. Flush mounting removes the rear reflection at the source but needs a sealed joint and suits a fixed control room. Absorption is easy at high frequencies and hard at low ones: thin corner foam only handles the upper band, while the bottom needs real depth or a resonant structure. Equalisation comes last and only cuts peaks, never fills notches — a notch is direct sound minus reflection, so adding energy at that frequency feeds the subtraction and makes the hole wider.

## When the wall is not the first suspect

In a small room with less than a metre of listening distance the direct sound dominates, and modal behaviour usually outweighs boundary interference; treat the modes first. A flush-mounted main monitor has no rear-wall notch left, so look at the side walls and the console instead. Not every dip is boundary interference: crossover behaviour, standing waves and desk reflections all leave marks on the same curve. Move the speaker and watch whether the dip travels with it.

The key is repeatability: move the speaker and if the notch frequency follows, it depends on boundary distance; if the notch stays put, suspect a room mode, the crossover response near its point, or a desk reflection. In a small room with under a metre of listening distance, direct sound overwhelms reflection and boundary interference is often hidden by modes, so treating modes pays first. A flush-mounted main monitor has no rear reflection, leaving side walls, floor and console to check. A dip in a frequency curve only records a result, not a cause; labelling every dip as boundary interference sends every later step in the wrong direction.

```audiolab
{"type":"instrument","gm":"Contrabass","synth":"bowed","phrase":["E1","G1","A1","C2"],"label":"Wall cancellation, one low note at a time","label_en":"Wall cancellation, one low note at a time","hint":"Play these four notes at the listening position, then shift the speakers ten centimetres and repeat; a note that fills in or hollows out marks the cancellation moving.","hint_en":"Play these four notes at the listening position, then shift the speakers ten centimetres and repeat; a note that fills in or hollows out marks the cancellation moving."}
```

## Actionable steps

1. Play a descending bass passage at the listening position and note which notes sound clearly hollow.
2. Measure distances from the speakers to rear wall, side walls, floor and console, and estimate each first notch from the speed of sound divided by four times distance.
3. Move the speakers ten or so centimetres forward and back, listening again from the same spot to confirm the notch travels; travel supports the boundary diagnosis.
4. If the notch lands on a critical band, keep adjusting distance until it avoids frequently heard frequencies, and record the final distance.
5. When distance cannot change, consider absorption: use real depth or a resonant structure at low frequencies; thin corner foam only treats the upper band.
6. Use equalisation last and only to cut peaks; never boost a notch. Relisten from the same spot and compare section by section.

## A concrete case

Case one: the voice sounds thin and bass loses a layer. Measure the rear-wall distance; if it sits between tens of centimetres and a metre, estimate whether the notch falls at 86 to 286 Hz, then shift the speakers ten centimetres and listen again. A travelling notch confirms the diagnosis.

Case two: a small-room dip does not move with the speakers. Suspect a room mode rather than boundary interference; treating the mode beats moving the wall, and a listening distance under a metre explains why direct sound dominates.

Case three: a hollow low midrange with a large rear-wall distance. Check the console instead: a short console distance puts the notch at 215 to 430 Hz, and angling the surface often beats adding absorption.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Low end collapses in a narrow band | Whether the notch travels with the speakers | Rear or side wall reflection | Shift ten centimetres and confirm by listening |
| Image pulls off centre | Whether side wall distances match | Side wall interference | Make the layout symmetrical and recheck at the seat |
| Woolly bass, no footing | Speaker height and floor distance | Floor reflection | Use stands and decoupling, change height and listen |
| Hollow low midrange despite a large rear gap | Console distance | Console notch in a higher band | Angle the surface or change the height |
| A dip that does not move | Modes and crossover response | Labelling every dip as boundary interference | Treat modes first or check the crossover point |
| Boosting makes the hole wider | EQ used to fill a notch | Feeding energy into a cancellation | Use EQ only to cut peaks, never to fill notches |

Check distances and calculate the notch first, then move the speaker to verify travel, then decide among moving, absorbing and treating modes, and only then consider EQ. When the dip does not travel, every boundary-directed measure is invalid and you should change direction.

## Exercises and acceptance

Exercise one: measure the rear-wall distance of your monitors, compute the first notch from the speed of sound divided by four times distance, and locate the matching notes in a descending bass passage. You pass when your estimate and what you hear fall in the same band rather than coming from a guess.

Exercise two: move the speakers ten or so centimetres and listen to the same bass passage before and after. You pass when you can name a note that filled in and one that hollowed out, and explain why a travelling notch is the criterion.

Exercise three: find a dip that does not move and list at least two non-boundary causes. You pass when you can name a room mode, a crossover response or a desk reflection, and explain why moving the wall is not the priority.

With these done, a collapsed low band should first prompt a frequency calculation, then a movement test, and only then treatment. If your first move is to open an EQ and boost the dip, return to the check table and start at the "does it travel" row.

## Related entries

See also: [[glossary:comb-filtering]], [[glossary:nearfield-monitor]], [[glossary:room-mode]], [[instrument:double-bass]].
:::
