---
id: piano-miking
site: prod
cat: A4
order: 362
title: 钢琴拾音
title_en: Piano Miking
summary: 盖板决定宽度与亮度，两支话筒的间距决定单声道里还剩多少
summary_en: The lid sets width and brightness; the spacing of two mics decides what survives in mono.
level: core
tags: [钢琴, 拾音, 立体声, 相位, 盖板]
tags_en: [piano, miking, stereo, phase, lid]
alias: [钢琴拾音, 钢琴录音, 三角钢琴录音, 钢琴话筒, piano miking, piano recording]
links:
  - "[[instrument:piano]]"
  - "[[glossary:stereo-technique]]"
  - "[[glossary:phase]]"
  - "[[glossary:room-treatment]]"
instances:
  - atepp-000075 | 斯克里亚宾《幻想奏鸣曲》慢乐章，低音与高音琶音同现，两支话筒的平衡一耳朵可辨（C1）
  - giantmidi-003263 | 萨蒂《裸体歌舞》整体很轻，踏板与房间尾巴比音符更响（C1）
  - pdmx-000263 | 李斯特《超技练习曲》强奏多，低频与盖板反射容易让近点话筒过载（C1）
sources:
  - Eargle, The Microphone Book, 3rd ed., piano chapters
  - Everest, Master Handbook of Acoustics, low-frequency treatment in small rooms
  - DPA Microphones, 钢琴拾音指南（厂商文档）
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 先定盖板，再谈话筒

钢琴的声音有一半从盖板反射出来。全开最亮、最宽，也把天花板与墙面的毛病一起收进来；短撑让中频更实，适合流行伴奏；闭盖能隔离，音色却发闷，只能拆前挡板或把话筒伸进琴腹补救。先问这次要不要隔离，再定盖板，然后才轮得到话筒。

| 盖板 | 音色 | 隔离 | 话筒落点 |
|---|---|---|---|
| 全开 | 亮、宽、尾巴长 | 差 | 弦上方 20–30 厘米 |
| 短撑 | 中频实、宽度中等 | 中 | 偏中高音区，避开弦槌 |
| 闭盖 | 暗、近、缺空气 | 好 | 拆前挡板，或贴近音板 |

## 两支话筒的间距账

间隔摆法把高低音区各交给一支话筒，宽度最自然，代价是中间可能空。两支相距六十到一百厘米，录完按单声道听一遍。声速约每秒三百四十米，一毫秒差三十四厘米；间距越大，单声道折叠时中频掉得越早。XY 同点交叉最稳，宽度窄；ORTF 相距十七厘米、夹角一百一十度，介于两者之间。话筒别正对弦槌那一排，起音会尖；偏十到二十度，锤头、琴弦与音板的比例自己会回来。

## 房间和机械声也是素材

开盖的琴把声音往斜上方抛，天花板、侧墙和地板会一起进话筒。琴离墙半米以上，低频不会在琴腹下面积成一片；地毯、毛毡和琴凳上的布能压住踏板与衣服的杂音。独奏录音里，踏板抬起、制音器落下的声音属于演奏；给流行歌伴奏，同样的声音就是噪声，换摆位比降噪插件直接。

## 双话筒反而更糟的时候

小房间、琴靠墙、盖板全开，第二支话筒收到的多是两次反射，不是更多细节。单声道里变薄、低频左右跳、人声一进来钢琴就退，都是相位在作怪；加宽插件救不回来，只能移动话筒。独奏与古典需要琴体与空间，一支近点加一支两米外的房间话筒，往往比一对近点更有说服力。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["A1","E2","A2","E4","C#5","A5"],"label":"低音区与高音区的重量","label_en":"Weight from the bass to the top","hint":"先听低音的下潜与高音的起音，再想两支话筒各自偏向哪一边","hint_en":"Hear the bass weight and the treble attack, then picture which side each mic favours"}
```

## 读者前提与学习目标：这是什么

读这一节前，你只要知道三角钢琴的声音既来自琴弦也来自盖板反射，也知道两支话筒收到的同一演奏会在时间上略有差别。不必先学立体声拾音的全部体系，但要分清三件事：盖板决定亮度与宽度、话筒间距决定单声道折叠时掉多少中频、房间与机械声在不同任务里身份不同。学完应能回答三个问题：钢琴拾音是什么，为什么先定盖板再谈话筒，以及如何判断第二支话筒是在增加细节还是在增加反射。下文的二十到三十厘米、六十到一百厘米、十七厘米与一百一十度、十到二十度都是起点和示例，用来建立尺度感，不是固定设置；真正的判断来自你自己的单声道回听。

## 为什么这些判据成立

钢琴的声音有一半从盖板反射出来，所以盖板决定了亮度与宽度，也决定了房间被收进多少。全开最亮最宽，但天花板与墙面的毛病一起进来；短撑让中频更实，适合流行伴奏；闭盖能隔离却发闷，只能拆前挡板或把话筒伸进琴腹补救——先问要不要隔离再定盖板，是为了让后续所有话筒决定有一个前提。间隔摆法把高低音区各交给一支话筒，宽度最自然，但声速约每秒三百四十米、一毫秒差三十四厘米，两支相距六十到一百厘米就意味着单声道折叠时中频会按时间差掉下去，间距越大掉得越早。XY 同点交叉最稳但窄，ORTF 相距十七厘米、夹角一百一十度介于两者之间，是为了在稳定与宽度之间提供两个参照。话筒别正对弦槌那一排是因为起音会尖，偏十到二十度能让锤头、琴弦与音板的比例回来。琴离墙半米以上，是为了不让低频在琴腹下面积成一片；地毯、毛毡和布压住踏板杂音，是因为机械声在独奏里属于演奏、在伴奏里就是噪声。小房间、琴靠墙、盖板全开时，第二支话筒收到的多是两次反射，单声道变薄、低频左右跳、人声进来钢琴后退，都是相位在作怪，加宽插件救不回来，只能移动话筒。

```image
{"src":"assets/images/prod-piano-miking.svg","alt":"钢琴拾音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Piano Miking: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先问这次要不要隔离：起点是按任务选盖板——全开求亮与宽、短撑求中频实、闭盖求隔离，然后再谈落点。
2. 按盖板定落点：起点是全开时弦上方二十到三十厘米、短撑时偏中高音区并避开弦槌、闭盖时拆前挡板或贴近音板。
3. 决定摆法：起点是间隔摆法相距六十到一百厘米，或改用 XY 同点交叉、ORTF 相距十七厘米夹角一百一十度。
4. 做单声道检查：起点是录完立刻按单声道听一遍，听中频是否塌下去；间距越大越要早听。
5. 调整角度：起点是把话筒从正对弦槌偏开十到二十度，听锤头、琴弦与音板的比例是否回来。
6. 处理房间：起点是把琴离墙半米以上，再用地毯、毛毡和琴凳上的布压住踏板与衣服的杂音。
7. 判断机械声身份：起点是问这是独奏还是伴奏；独奏里踏板抬起与制音器落下属于演奏，伴奏里同样的声音就是噪声，换摆位比降噪插件直接。
8. 回到本页 audiolab，先听低音的下潜与高音的起音，再想两支话筒各自偏向哪一边；若单声道里变薄、低频左右跳，起点是移动话筒而不是加宽。

## 具体案例

示例一：atepp-000075，斯克里亚宾《幻想奏鸣曲》慢乐章，低音与高音琶音同现，两支话筒的平衡一耳朵可辨；起点是用间隔摆法录一遍，再按单声道听一遍，确认高音区与低音区都由话筒覆盖。示例二：giantmidi-003263，萨蒂《裸体歌舞》整体很轻，踏板与房间尾巴比音符更响；起点是把踏板抬起与制音器落下的声音当演奏读一遍，再判断它们在该任务里是不是噪声。示例三：pdmx-000263，李斯特《超技练习曲》强奏多，低频与盖板反射容易让近点话筒过载；起点是检查近点话筒的落点，必要时改用偏中高音区或缩短间距。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，厘米与角度都只是起点，结论要来自你自己的回听。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 单声道里中频塌下去 | 两支话筒间距过大 | 起点是缩小间距，或改用 XY 同点交叉 |
| 低频在琴腹下积成一片 | 琴靠墙太近 | 起点是把琴离墙半米以上 |
| 起音发尖 | 话筒正对弦槌那一排 | 起点是偏开十到二十度 |
| 踏板声在伴奏里很突出 | 机械声身份判断错了 | 起点是换摆位，而不是加降噪插件 |
| 第二支话筒只带来反射 | 小房间、琴靠墙、盖板全开 | 起点是移动话筒，或改用一支近点加一支两米外房间话筒 |
| 人声一进来钢琴就退 | 相位导致频段抵消 | 起点是单声道检查，移动话筒而不是加宽 |

## 练习与验收标准

练习一：在同一架琴上分别用全开、短撑、闭盖各录一小段。验收：能说出盖板如何改变亮度、宽度与隔离，并说明为什么先定盖板再谈话筒。练习二：用间隔摆法相距六十到一百厘米录一遍，再按单声道听。验收：能说出间距与时间差的关系，并解释为什么间距越大中频掉得越早。练习三：把话筒从正对弦槌偏到十到二十度。验收：能听出锤头、琴弦与音板比例的变化，而不是只说声音更柔和。练习四：在 giantmidi-003263 上分别按独奏与伴奏两种身份判断踏板声。验收：能说明同样的机械声为何在一种情况下属于演奏、在另一种情况下是噪声。四项全过，才说明你能把钢琴拾音当成可核查的录音决定。

## 相关条目

进一步对照：[[instrument:piano]]、[[glossary:stereo-technique]]、[[glossary:phase]]、[[glossary:room-treatment]]。
:::

::: en

```image
{"src":"assets/images/prod-piano-miking-en.svg","alt":"钢琴拾音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Piano Miking: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The lid comes first

Half of a grand piano's sound leaves through the lid. Fully open is brightest and widest, and it also gathers every flaw in the ceiling and the walls. Half stick tightens the midrange for pop backing; a closed lid gives isolation but sounds boxy, so remove the front panel or reach in over the soundboard. Decide how much isolation the session needs, set the lid, then choose microphones.

| Lid | Tone | Isolation | Mic position |
|---|---|---|---|
| Fully open | Bright, wide, long tail | Poor | 20–30 cm above the strings |
| Half stick | Solid midrange, medium width | Medium | Over the mid-treble, off the hammers |
| Closed | Dark, close, no air | Good | Front panel off, or near the soundboard |

## What the spacing costs

A spaced pair hands the bass and treble registers to separate mics. The width is natural, at the price of a possible hole in the middle. Start 60 to 100 cm apart and listen back in mono. Sound travels about 340 m per second, which is 34 cm per millisecond; the wider the pair, the earlier the midrange drops when the channels fold together. XY is stable but narrow, and ORTF at 17 cm and 110 degrees sits between the two. Keep the mics off the hammer row or the attack turns brittle; angle them 10 to 20 degrees and hammer, string and soundboard settle into balance.

## The room and the mechanism are part of the take

An open lid throws sound up and sideways, so ceiling, walls and floor all reach the microphones. Keep the piano half a metre or more from the wall and the low end stops pooling under the soundboard. Rugs, felt and a cloth on the bench mute pedals, dampers and clothing. On a solo recording the pedal lift and the damper fall belong to the performance; behind a pop vocal the same noises are clutter, and moving a mic beats any denoiser.

## When two mics make it worse

Small room, piano against a wall, lid wide open: the second mic mostly collects another reflection rather than more detail. Thinning in mono, low end that wanders between speakers, a piano that steps back as soon as the vocal enters — phase explains all of it, and a widener will not repair it. Only moving a mic will. For solo and classical work that needs body and air, one close mic plus a room mic two metres out usually says more than a close pair.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that a grand piano's sound comes from the strings and from lid reflections, and that two microphones capturing one performance differ slightly in arrival time. You need no full stereo system first, but you must separate three things: the lid sets brightness and width, mic spacing sets how much midrange survives mono folding, and room or mechanical sound changes identity with the task. By the end you should answer three questions: what piano miking is, why the lid is decided before the microphones, and how to tell whether a second mic adds detail or just reflections. The 20-to-30 cm, 60-to-100 cm, 17 cm and 110 degrees, and 10-to-20 degrees below are starting points and examples for a sense of scale, not fixed settings; the real judgement comes from your own mono listening.

## Why these criteria hold

Half of a grand piano's sound leaves through the lid, so the lid sets brightness and width and how much of the room enters. Fully open is brightest and widest but gathers ceiling and wall flaws; half stick tightens the midrange for pop backing; a closed lid isolates but sounds boxy, so the front panel comes off or the mic reaches over the soundboard — deciding isolation first gives every later mic decision a premise. A spaced pair gives bass and treble to separate mics with natural width, but sound travels about 340 m per second, or 34 cm per millisecond, so a 60-to-100 cm spacing means the midrange drops by the time difference when channels fold to mono; the wider the pair, the earlier it drops. XY at one point is stable but narrow, and ORTF at 17 cm and 110 degrees sits between, offering two references for stability against width. Mics must not face the hammer row because the attack turns brittle; angle them 10 to 20 degrees and hammer, string and soundboard settle into balance. Keeping the piano half a metre or more from the wall stops low end pooling under the soundboard, while rugs, felt and cloth mute pedal and clothing noise because mechanical sound belongs to a solo performance but is clutter behind a pop vocal. In a small room with the piano against the wall and the lid open, the second mic mostly collects another reflection; thinning in mono, wandering low end and a piano that retreats when the vocal enters are all phase, and a widener cannot repair them.

## Executable steps: how to hear it

1. Ask how much isolation the session needs first: start with the lid — fully open for brightness and width, half stick for a solid midrange, closed for isolation — then talk about positions.
2. Set the position from the lid: start with 20–30 cm above the strings when fully open, the mid-treble off the hammers for half stick, and the front panel off or near the soundboard when closed.
3. Choose the array: start with a spaced pair 60 to 100 cm apart, or switch to XY at one point or ORTF at 17 cm and 110 degrees.
4. Do a mono check: start by listening in mono immediately after recording for a collapsed midrange; the wider the pair, the sooner you should check.
5. Adjust the angle: start by turning the mics 10 to 20 degrees off the hammer row and hearing whether hammer, string and soundboard settle into balance.
6. Treat the room: start by keeping the piano half a metre or more from the wall, then use rugs, felt and a cloth on the bench for pedal and clothing noise.
7. Decide the identity of mechanical sound: start by asking whether this is a solo or an accompaniment; pedal lift and damper fall belong to a solo performance but are noise behind a vocal, where moving a mic beats any denoiser.
8. Return to the audiolab section above and hear the bass weight and treble attack, then picture which side each mic favours; if the mono version thins and the low end wanders, start by moving a mic rather than widening.

## A concrete case

Case one, atepp-000075, Scriabin's "Poème-fantaisie" slow movement, where low and high arpeggios appear together and the balance of two mics is obvious: start with a spaced pair, then listen in mono to confirm both registers are covered. Case two, giantmidi-003263, Satie's Gymnopédies, which are very light overall with pedal and room tail louder than the notes: start by reading the pedal lift and damper fall as part of the performance, then decide whether they are noise for this task. Case three, pdmx-000263, Liszt's Transcendental Études, with many loud passages where low end and lid reflections can overload a close mic: start by checking the close mic's position and move it to the mid-treble or reduce the spacing if needed. All three are in this page's instance list and can be re-listened to in the library; no figures beyond hearing are given here, and the centimetres and angles are starting points only. The conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Midrange collapses in mono | Spaced pair too wide | Start by narrowing the spacing or using XY at one point |
| Low end pools under the soundboard | Piano too close to the wall | Start by moving it half a metre or more away |
| Attack turns brittle | Mics face the hammer row | Start by angling them 10 to 20 degrees away |
| Pedal noise stands out in backing | Mechanical sound misjudged | Start by moving the mic rather than adding a denoiser |
| Second mic adds only reflections | Small room, piano against wall, lid fully open | Start by moving the mic, or use one close mic and a room mic two metres out |
| Piano retreats when the vocal enters | Phase cancellation in a band | Start with a mono check and move the mic rather than widening |

## Exercises and acceptance criteria

Exercise one: record a short passage on the same piano with the lid fully open, half stick and closed. Pass: you can say how the lid changes brightness, width and isolation, and why it is decided before the microphones. Exercise two: record with a spaced pair 60 to 100 cm apart and then listen in mono. Pass: you can relate spacing to time difference and explain why a wider pair drops more midrange. Exercise three: move the mics from facing the hammers to 10 to 20 degrees off axis. Pass: you can hear the change in the balance of hammer, string and soundboard rather than just saying it sounds softer. Exercise four: judge pedal sound in giantmidi-003263 both as a solo and as a backing. Pass: you can explain why the same mechanical sound belongs to the performance in one case and is noise in the other. Pass all four and you can treat piano miking as a checkable recording decision.

## Related entries

See also: [[instrument:piano]], [[glossary:stereo-technique]], [[glossary:phase]], [[glossary:room-treatment]].
:::
