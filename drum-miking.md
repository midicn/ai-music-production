---
id: drum-miking
site: prod
cat: A4
order: 360
title: 鼓组拾音
title_en: Drum Kit Miking
summary: 鼓组录得脏，先查鼓皮、相位与串音，再换话筒
summary_en: A dirty drum sound is usually tuning, phase and bleed before it is the microphone.
level: core
tags: [鼓组, 拾音, 相位, 串音, 房间话筒]
tags_en: [drums, miking, phase, bleed, room mic]
alias: [鼓组拾音, 鼓录音, 架子鼓录音, 鼓话筒摆位, drum miking, drum recording]
links:
  - "[[instrument:drum-kit]]"
  - "[[instrument:snare-drum]]"
  - "[[instrument:bass-drum]]"
  - "[[instrument:cymbals]]"
  - "[[glossary:phase-check]]"
  - "[[glossary:polar-pattern]]"
instances:
  - groove-000010 | 放克鼓组节奏参照，不包含近讲话筒串音或相位记录（C1） | Funk-drum rhythm without close-mic spill or phase recordings (C1)
  - groove-000281 | 爵士三拍鼓型的ride声部参照，不是镲片话筒测试（C1） | Jazz-triple-meter ride part, not a cymbal-microphone test (C1)
  - groove-000684 | 6/8鼓型的配器参照，没有近点与房间话筒的对照（C1） | A 6/8 drum arrangement without close and room microphone comparisons (C1)
sources:
  - "https://www.shure.com/en-US/docs/education/Microphone-Techniques-for-Recording"
  - Eargle, John，The Microphone Book（Focal Press）— 鼓与打击乐拾音
  - Bartlett, Bruce，Practical Recording Techniques（Focal Press）— 鼓组摆位与串音
  - Mike Senior，Recording Secrets for the Small Studio（Focal Press）— 小房间鼓录音
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要一套可以正常调音的鼓、一间能容忍一定音量的房间，以及足够多的话筒架和独立轨道；不需要成套高价话筒，但要能分别独听每一支话筒，并在合听时听出相位是否抵消。读完应当会做四件事：在碰话筒之前先判断问题属于鼓、房间还是拾音链；按底鼓、军鼓、镲片、通鼓、头顶、房间的顺序逐件摆位；用独听与合听确认极性和时间关系；说清什么时候少放话筒反而更好。下面的距离都是试验起点，不是标准答案，先把这条立住，后面才不会把换话筒当成万能解。

## 先让鼓组自己成立

先检查鼓的调音、响弦、硬件杂响和演奏平衡，再选择话筒。录一小段正常力度的表演，确认问题来自乐器、房间还是拾音链；不要用固定的换鼓皮或换设备顺序代替实际检查。张紧鼓皮会改变音高与衰减，松一圈可能就少了那个轰轰的尾音；响弦贴得太紧会把军鼓变成沙沙声，太松又失去响应。硬件螺丝、踏板、镲片支架在重击时都会响，这些声音一旦进话筒，后期没有任何均衡能去掉。让鼓手在录音位上以演出力度打一遍，你在房间不同位置听，先找到这套鼓本身最好听的状态，再决定话筒往哪里放。

## 逐件摆位，一支话筒一件活

| 位置 | 距离与角度 | 常见毛病 |
|---|---|---|
| 底鼓 | 开孔内 2–5 厘米，偏鼓心 | 气流扑麦、踏板噪声 |
| 军鼓上 | 鼓皮上方 3–5 厘米，指向鼓心偏边 | 太近只剩鼓皮，没有鼓腔 |
| 军鼓下 | 响弦下 5–8 厘米 | 底鼓串音、响弦沙沙声 |
| 踩镲 | 上方 10–15 厘米，朝外 | 军鼓串音 |
| 通鼓 | 鼓皮上方 3–5 厘米 | 相邻鼓与镲片串音 |
| 头顶 | 镲片上方 40–60 厘米，左右对称 | 高度不一，相位打架 |
| 房间 | 2–4 米，离地 2 米以上 | 角落低频堆积 |

表中距离只能作为试验起点。移动话筒会同时改变目标声、串音、气流和乐器不同发声部位的比例；退远不保证减少串音。每次只改距离或角度之一，回听同样的鼓点，并为鼓槌和镲片留出安全空间。底鼓往开孔里伸得越多，低频越集中、攻击越重，也越容易收到踏板；军鼓上话筒指向鼓心偏边，是为了同时拿到鼓皮的攻击和鼓腔的体感；向下话筒主要收响弦的沙沙，它和底鼓共用低中频，最需要检查相位。踩镲话筒朝外、稍离军鼓，是为了避开那片最容易被串音占据的中高频；通鼓话筒离相邻鼓越近，串音越难靠门限解决。头顶的高度决定镲片与鼓皮的平衡，左右高度不一致会直接把立体声拉歪。

## 相位与门，先对齐再降噪

分别独听与合听近讲、头顶和房间话筒，检查极性及时间关系。波形移动对齐是一种编辑选择，可能改变原本需要的空间感，不应自动用于所有话筒。使用门限时检查是否截掉弱击或镲片尾音，释放时间按实际衰减设置，不套固定毫秒值。先做极性：把两支话筒的信号相加，若军鼓或底鼓反而变薄、低频消失，翻转其中一支再听。再做时间：近点先于头顶到达是自然现象，人工对齐会把这段距离信息抹掉；只有当串音明显干扰时才考虑调整，并保留未对齐的版本作对照。门限要按真实衰减设，鼓皮短、镲片长，同一套参数不可能同时适合两者；门开得太快或释放太短，弱击会消失，镲片的尾音会被切成一段一段。

```image
{"src":"assets/images/prod-drum-miking.svg","alt":"鼓组拾音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Drum Kit Miking: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把整套流程写成固定顺序。第一步，让鼓手以演出力度打一遍，你在房间里听调音、响弦和硬件杂响，先修乐器。第二步，架好底鼓与军鼓上话筒，按起点距离摆位，录四小节正常力度的鼓点。第三步，独听底鼓与军鼓，确认目标声清楚、气流和踏板噪声在可接受范围；每步只改距离或角度之一。第四步，加军鼓下、踩镲和通鼓话筒，逐支独听，把串音最大的一支找出来，调整它的位置和指向。第五步，架头顶，用卷尺确认左右高度一致，合听后再微调其中一支的高度，直到立体声居中。第六步，做极性与时间检查：先翻转可疑话筒的极性，再决定要不要移动波形，保留移动前的版本。第七步，加房间话筒，匹配电平后合听，确认低频、军鼓位置和镲片没有变坏。最后，设门限并检查弱击与镲片尾音，按实际衰减调释放，再整段回放确认节奏没有起伏。

## 具体案例

库里的三条鼓组素材可以用来练判断，但都不是现成的话筒对照。放克鼓组节奏那条是节奏参照，不包含近讲话筒串音或相位记录：把它当节拍素材，自己用一套鼓以同样的律动录四小节，逐条独听近点，找出哪支话筒先收到别件的声音。爵士三拍鼓型的 ride 声部那条不是镲片话筒测试：用它练"少即是多"，只用一对头顶录同一段，听 ride 的泛音是否完整、军鼓是否还在正确位置，再决定是否值得加近点。6/8 鼓型的配器那条没有近点与房间话筒的对照：拿它练房间话筒的加入时机，先在近场录好，再退到两米以外录一条房间轨，音量从低往上推，找出房间开始帮忙而不是添乱的那一点。这些参照只提供节奏与配器，不能证明你的鼓或房间有同样的问题。

## 房间话筒不是备选

房间话筒的位置按房间、扩声和目标空间比例选择，不必固定在鼓手前方某个高度。加入时先匹配音量，听低频、军鼓位置和镲片是否改变；比较极性或微调时间时，保留未移动版本作为参照。把房间话筒推子从零慢慢抬起，通常先在桶状共鸣里听到底鼓的体积，再听到军鼓被拉到身后；如果在某一点低频开始糊、军鼓位置开始飘，就退回上一点。近场话筒负责精确，房间话筒负责把整套鼓放回一个空间；两者的比例决定这段录音听起来像在录音棚还是在现场。如果房间本身不好听，房间话筒只会把问题录得更清楚，这时该先处理房间或减少话筒数量。

## 失败案例与排查

下面几种情形是鼓组拾音常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 军鼓合听变薄、低频消失 | 近点与头顶极性相反 | 翻转其中一支的极性再合听 |
| 底鼓只有气流没有音高 | 话筒伸入开孔过深 | 退到开孔外缘，偏鼓心重新试 |
| 军鼓下话筒收到整个底鼓 | 与底鼓共用低中频且相位不利 | 独听后调整位置或翻转极性 |
| 镲片尾音被切成一段一段 | 门限释放太短 | 按实际衰减拉长释放，或关掉这支的门 |
| 弱击消失、节奏发飘 | 门限阈值过高 | 降低阈值，让弱击通过 |
| 立体声偏向一侧 | 头顶左右高度不一致 | 用卷尺对齐高度，再微调角度 |
| 串音随距离越退越多 | 房间反射被一并收进 | 换有吸声的位置或减支，不要继续后退 |
| 房间轨一推就糊 | 房间比例不合适 | 退回上一点电平，或改房间位置 |

## 什么时候不该加话筒

爵士、复古摇滚、小房间，一支话筒或一对头顶反而更完整，鼓手自己平衡力度，录音师只负责接住。反过来，鼓皮状态差、镲片太亮、房间又小又硬，多支话筒只会把问题放大：串音更多，相位更难对，混音时每一轨都要修。先处理鼓、房间和演奏，实在不行就用采样替换，别在相位上耗一整天。判断标准是每支新增话筒是否带来了近场与房间都无法提供的信息；如果说不出它负责哪一件活，就先撤掉它。少话筒也意味着后期更少的相位与门限问题，很多时候一对头顶加一支房间，已经足够把一套调好音的鼓录得完整。

## 练习与验收标准

验收看动作，不看说法。第一，能说出在碰话筒之前要检查的三类问题，并举出一个具体动作。第二，能按起点距离摆好底鼓、军鼓上、头顶和房间话筒，并解释每支负责哪一件活。第三，能用独听与合听判断极性，说明为什么波形对齐不是自动步骤。第四，能设一个按实际衰减调整的门限，并解释为什么弱击与镲片尾音要分别检查。第五，能在表格的八种症状里认出至少三种，并给出对应动作。第六，能说出至少两种应当减少话筒数量的情形。六项里独立做到五项，就可以把这套流程用到自己的录音；做不到的回到对应那一节。

```audiolab
{"type":"instrument","gm":"Melodic Tom","synth":"perc","phrase":["C2","G2","C2","D2","G2","C3"],"label":"鼓点音色参照","label_en":"Drum-hit timbre reference","hint":"合成鼓音不保留原始话筒距离或串音。实际摆位比较应录同一套鼓并保留各话筒的独立轨道。","hint_en":"Synthesized drums do not retain original mic distance or spill. Record the same kit with separate microphone tracks to compare placement."}
```

## 相关条目

进一步对照：[[instrument:drum-kit]]、[[instrument:snare-drum]]、[[instrument:bass-drum]]、[[instrument:cymbals]]、[[glossary:phase-check]]、[[glossary:polar-pattern]]。
:::

::: en

```image
{"src":"assets/images/prod-drum-miking-en.svg","alt":"鼓组拾音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Drum Kit Miking: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a kit that can be tuned properly, a room that tolerates some volume, and enough stands and separate tracks; a matched set of expensive microphones is not required, but you must be able to solo each microphone and hear in the sum whether phase is cancelling. By the end you should be able to decide, before touching a microphone, whether the problem lies in the kit, the room or the signal chain; place kick, snare, cymbals, toms, overheads and room in that order; check polarity and timing by soloing and summing; and say when fewer microphones are the better answer. The distances below are trial starting points, not fixed answers — fix that idea first or changing microphones will keep looking like the universal solution.

## Let the kit sound right first

Check tuning, snare wires, hardware rattles and performance balance before choosing microphones. Record a short passage at normal playing level to distinguish instrument, room and signal-chain problems rather than following a fixed replacement order. Tightening a head changes pitch and decay; slacken it a turn and the boomy tail may disappear. Snare wires set too tight turn the drum into a hiss, too loose and the response goes away. Lugs, pedals and cymbal stands all rattle under heavy hits, and once that reaches a microphone no equaliser can remove it. Have the drummer play one pass at performance level while you listen from different spots in the room, find the best the kit can sound on its own, and only then decide where the microphones go.

## One mic per job

| Position | Distance and angle | Usual trouble |
|---|---|---|
| Kick | 2–5 cm inside the port, off centre | Air blasts, pedal noise |
| Snare top | 3–5 cm above the head, aimed off centre | Too close loses the shell |
| Snare bottom | 5–8 cm under the wires | Kick bleed, wire hiss |
| Hi-hat | 10–15 cm above, angled outward | Snare bleed |
| Toms | 3–5 cm above the head | Neighbouring drums and cymbals |
| Overheads | 40–60 cm above the cymbals, symmetrical | Uneven height, phase fights |
| Room | 2–4 m out, 2 m up | Low-end pile-up in corners |

Distances in the table are trial starting points. Moving a microphone changes wanted sound, spill, airflow and the balance of radiating surfaces; moving farther away does not guarantee less spill. Change distance or angle separately, compare the same hits, and leave clearance for sticks and cymbals. Push the kick microphone deeper into the port and the low end gets more focused and the attack heavier, but the pedal gets louder too. Aim the snare top off centre to keep both the head's attack and the shell's body. The bottom microphone mostly catches wire hiss and shares the low mids with the kick, so it is the first one to check for phase. Angle the hi-hat mic outward and away from the snare to avoid the midrange most prone to bleed. The closer a tom mic is to its neighbour, the harder the spill is to solve with a gate. Overhead height sets the cymbal-to-drum balance, and uneven left-right height tilts the stereo image directly.

## Phase and gates, in that order

Listen separately and together to close, overhead and room microphones, checking polarity and timing. Waveform alignment is an editing choice that may alter wanted spatial character, not an automatic requirement. With gates, check quiet hits and cymbal tails; set release for actual decay rather than a fixed millisecond value. Start with polarity: sum two microphones, and if the snare or kick gets thinner and the bass disappears, flip one and listen again. Then timing: close microphones naturally arrive before overheads, and aligning them erases that distance information; only move waveforms when spill is clearly in the way, and keep the unaligned version. Set gates to the real decay — drum heads are short, cymbals long, and no single value suits both. A gate that opens too abruptly or releases too soon cuts quiet hits and chops cymbal tails into pieces.

## Executable steps

Turn the whole session into a fixed order. First, have the drummer play at performance level while you listen in the room for tuning, wires and hardware rattles, and fix the instrument. Second, set the kick and snare-top microphones at their starting distances and record four bars at normal level. Third, solo the kick and snare to confirm the wanted sound is clear and airflow and pedal noise are acceptable; change only distance or angle at each step. Fourth, add snare bottom, hi-hat and toms, solo each one in turn, find the microphone with the most spill and adjust its position and aiming. Fifth, put up the overheads, use a tape measure to match left and right height, then fine-tune one side until the stereo image is centred. Sixth, check polarity and timing: flip the suspect microphone first, then decide whether any waveform needs moving, keeping the original. Seventh, add the room microphone, match its level and listen for changes in bass, snare position and cymbals. Finally, set gates, watch for quiet hits and cymbal tails, adjust release to real decay, and play the whole section to confirm the groove stays even.

## Concrete cases

The three drum references in the library train judgement but are not ready-made microphone comparisons. The funk-drum rhythm reference is a groove reference without close-mic spill or phase recordings: use it as a timing source, record your own four bars with the same feel, solo each close mic in turn and find which one picks up another piece first. The jazz-triple-meter ride reference is not a cymbal-microphone test: use it to practise less-is-more, record the passage with a single overhead pair and hear whether the ride's overtones stay whole and the snare stays in place before deciding to add close mics. The 6/8 drum arrangement has no close and room microphone comparison: use it to practise when to bring in a room mic — record close first, then add a track from two metres or more, push its fader up slowly and find the point where the room helps rather than clutters. These references supply rhythm and arrangement only; they cannot prove your kit or room has the same fault.

## The room mic is not optional

Choose room-microphone position for the room, PA and desired ambience rather than one prescribed location. Add it at a controlled level and listen for changes in bass, snare position and cymbals. Keep an unshifted version while comparing polarity or timing adjustments. Bring the room fader up slowly: first you hear the kick's body grow, then the snare pulled behind the kit; if the low end turns muddy at some point and the snare starts to drift, go back to the previous setting. Close microphones provide precision, the room microphone puts the kit back into a space, and their ratio decides whether the recording sounds like a studio or a live room. If the room itself is unpleasant, the room microphone only records that more clearly — treat the room or reduce the microphone count first.

## Failure cases and troubleshooting

These are common detours in drum miking. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Snare thins out in the sum, bass vanishes | Close and overhead polarity oppose | Flip one microphone and listen again |
| Kick is all air, no pitch | Microphone too deep in the port | Pull back to the port edge, aim off centre and retry |
| Snare-bottom mic catches the whole kick | Shares low mids with the kick, poor phase | Solo, then reposition or flip polarity |
| Cymbal tails chopped into pieces | Gate release too short | Lengthen release to the real decay, or bypass the gate |
| Quiet hits disappear and the groove floats | Gate threshold too high | Lower the threshold so soft hits pass |
| Stereo image leans to one side | Overhead heights do not match | Match heights with a tape measure, then fine-tune the angle |
| Spill grows as you move back | Room reflections are being collected | Move to an absorbed spot or use fewer microphones |
| The room track muddies as it rises | Room proportions are working against you | Fall back to the previous level or change position |

## When not to add mics

Jazz, retro rock and small rooms often sound more complete with one mic or a single overhead pair. The drummer balances the kit and the engineer just captures it. The opposite is true when the heads are tired, the cymbals are harsh and the room is small and hard: more microphones only amplify the problem with more bleed, harder phase work and another track to fix at mixdown. Fix the kit, the room and the playing first; if that fails, replace the shells with samples rather than spending the day chasing phase. The test for each added microphone is whether it brings information the close and room sounds cannot supply. If you cannot say what job it does, take it away. Fewer microphones also mean fewer phase and gate problems later, and a good overhead pair plus one room track is often enough for a well-tuned kit.

## Practice and acceptance criteria

Judge actions, not claims. One: name the three categories to check before placing a microphone and give an action for each. Two: set kick, snare top, overheads and room at their starting distances and explain what job each one does. Three: judge polarity by soloing and summing and explain why waveform alignment is not automatic. Four: set a gate from real decay and explain why quiet hits and cymbal tails need separate checks. Five: recognise at least three of the eight symptoms in the table and give an action for each. Six: name at least two cases where fewer microphones are better. Manage five of the six independently and the routine is ready for your sessions; revisit the relevant section for the rest.

```audiolab
{"type":"instrument","gm":"Melodic Tom","synth":"perc","phrase":["C2","G2","C2","D2","G2","C3"],"label":"Drum-hit timbre reference","label_en":"Drum-hit timbre reference","hint":"Synthesized drums do not retain original mic distance or spill. Record the same kit with separate microphone tracks to compare placement.","hint_en":"Synthesized drums do not retain original mic distance or spill. Record the same kit with separate microphone tracks to compare placement."}
```

## Related entries

See also: [[instrument:drum-kit]], [[instrument:snare-drum]], [[instrument:bass-drum]], [[instrument:cymbals]], [[glossary:phase-check]], [[glossary:polar-pattern]].
:::
