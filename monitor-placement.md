---
id: monitor-placement
site: prod
cat: A5
title: 监听音箱摆放
title_en: Monitor Placement
summary: 摆位决定低频、声像与反射，先动音箱再动均衡。
summary_en: Placement sets low-end, imaging and reflections. Move the speakers before reaching for EQ.
level: standard
tags: [监听, 摆位, 声像, 边界增强, 梳状滤波]
tags_en: [monitoring, placement, imaging, boundary gain, comb filtering]
alias: [音箱摆位, 监听摆位, 听音位, speaker placement, monitor placement]
links:
  - "[[glossary:nearfield-monitor]]"
  - "[[glossary:monitoring]]"
  - "[[glossary:comb-filtering]]"
  - "[[instrument:piano]]"
instances:
  - essen-000191 | 单声部民歌，声源简单，最适合检查人声是否居中（C1）
  - pdmx-000237 | 钢琴与贝斯的多轨爵士，低音与钢琴的左右关系清楚（C1）
  - mutopia-000497 | 贝多芬第五交响曲，声部宽，用来检查声场宽度与对称（C1）
sources:
  - Toole, Floyd，Sound Reproduction（Focal Press）— 监听摆位与房间章节核对，未引用
  - Newell, Philip，Recording Studio Design（Focal Press）— 控制室几何章节核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要一对音箱、一个能安静坐下来的听音位，以及几段熟悉的单声道与立体声素材；不需要测量麦克风，但要能在同一段素材上来回切换，听出声像是否居中、低频是否突然变实。读完应当会做四件事：说清边界增强、梳状滤波与不对称各自怎么影响听感；把两箱摆成接近等边三角形并让高音单元与耳齐；用单声道人声与低音提琴做可核查的摆位判断；按先位置后均衡的顺序排查。下面的距离与角度都是起点，不是要背的定值，先把这条立住，后面才不会用均衡去补摆位问题。

## 问题

同样的音箱，放在桌上、贴墙、左右不对称，声像就会偏，低频不是多就是少。多数"音箱不好听"先出在摆位，而不是单元。贴墙时低频会被边界推高，离墙某个距离又会让直达声与反射相消，挖出一个坑；左右不对称让两箱到耳朵的路程不同，声像被拉向一侧。这些问题听起来像音箱的缺陷，实际是房间与几何在起作用。换一对更贵的音箱，往往只是把同一组问题换个频率重演。先把位置、高度和对称性做对，再讨论音箱本身的音色。

## 物理或房间

音箱靠近墙面会被边界增强，距墙距离还会与直达声抵消，形成梳状滤波。左右不对称让早期反射不同，声像向一侧拉。高音单元偏离耳高，高频会衰减。两箱与头成等边三角形时声像最稳；桌面反射会在中频挖谷。这些现象有共同的成因：音箱不是孤立发声，它和墙面、桌面、听音位一起组成一个系统。距墙距离改变的是低频的增益与抵消点；左右对称性改变的是两耳收到的时间差；高音单元的高度改变的是高频是否直达耳朵；桌面反射则在正前方叠出一段梳状谷。理解了这一点，摆位就不是玄学，而是调这几组关系。

## 做法与判断

把两箱放在对称位置，高音单元与耳齐，间距与听音距离接近等边三角形。离前墙留可调距离，避开已知抵消频率；轻微内倾，让轴线在听音位后方交叉。桌面与音箱之间做减震。先挪位置，再考虑均衡。对称是最优先的一条：先用卷尺量两只音箱到听音位的距离，确认两侧相等，再调高度。离前墙留一段可调距离，是为了让你能移动音箱去避开抵消点；一次性贴死在墙上，就没有调整余地。轻微内倾让轴线在听音位后方交叉，是为了兼顾声像聚焦与听音范围的宽度；过度内倾会让高频刺耳、声场变窄。减震垫解决的是箱体把振动传给桌面的问题，不是房间模式。

```image
{"src":"assets/images/prod-monitor-placement.svg","alt":"监听音箱摆放的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Monitor Placement: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把摆位写成固定流程。第一步，先把两箱放到大致对称的位置，间距与听音距离接近等边三角形，并用卷尺核对两侧距离相等。第二步，调高度：让高音单元与坐下的耳高齐平，必要时用垫材或支架，而不是靠倾斜箱体凑合。第三步，离前墙留出可调距离，从远离墙面的起点开始，逐次小幅前移，每次听低频是否突然变实或变松，找到最均匀的一点。第四步，轻微内倾两箱，让轴线在听音位后方交叉；每侧角度保持一致，回听单声道人声是否停在正中。第五步，处理桌面：在音箱与桌面之间做减震，并留意桌面前沿反射是否把中频挖谷。第六步，做可核查的听辨：单声道人声看是否居中，低音提琴移动头部看低频在哪一实锁定，交响素材看声场是否对称。第七步，只有位置、高度、对称与减震都确认之后，才考虑用均衡处理剩余问题，并记下最终距离与角度。

## 具体案例

库里的三条都能核查到具体听感，但都不是摆位测量记录。单声部民歌那条声源简单，最适合检查人声是否居中：播同一段，先正对两箱中点坐好，再把头向左或向右偏十几厘米，确认声像是否稳定停在正中；偏了先查对称与角度，不要急着调均衡。钢琴与贝斯的多轨爵士低频与声像都清楚：用它听低音提琴与钢琴的左右关系，慢慢移动头部，找出低频突然变实的那一点，再对照两箱的距墙距离。贝多芬第五交响曲声部宽，用来检查声场宽度与对称：听左右两端的声部是否等距展开，如果一侧更靠前，先量两侧到听音位的距离。这些参照只提供可播放的内容，不代表你的房间会有相同的反射与模式。

## 听什么

播单声道人声，应停在正中间；偏左或偏右，先查对称与角度。播低音提琴，慢慢移动头部，听低频是否突然变实。再听混响宽度，确认不是被侧墙拉宽。单声道人声是最好用的对称判据：它只有一个点，任何偏移都指向两箱的路程或角度差异。低音提琴在空间里移动头部时，会在某个位置突然变实，那是房间模式与直达声叠加的结果，说明你找到了可用的一点；再往前或往后几厘米，可能又变松。混响宽度容易误判：侧墙反射会把声场拉宽，听起来像混响很多，其实是第一次反射在起作用。三种听法按这个顺序做，先对称，再低频，最后宽度。

## 失败案例与排查

下面几种情形是监听摆位常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 单声道人声偏一侧 | 两箱到听音位距离不等 | 用卷尺核对对称，再查内倾角度是否一致 |
| 低频某个音特别轰 | 距墙距离激发抵消或增强 | 小幅前移或后移音箱，逐次回听 |
| 高频发暗 | 高音单元低于耳高 | 用垫材把高音单元抬到耳高 |
| 声像聚焦但声场很窄 | 内倾过度 | 减小内倾角度，让轴线在听音位后方交叉 |
| 中频有一段发空 | 桌面前沿反射 | 调整音箱高度或加吸声，不要先加均衡 |
| 箱体震动传到桌面 | 缺少减震 | 加减震垫或脚钉后再听 |
| 低频时实时松 | 听音位落在模式过渡区 | 移动头部或音箱寻找变实的一点 |
| 加均衡后声像反而变差 | 用均衡补了摆位问题 | 撤销均衡，回到对称与距离重新调 |

## 常见误解

近场音箱不能消除房间，只是提高直达声比例。音箱不是越大越好，房间与距离不匹配时更难整合。脚钉与垫材解决振动与高度，不是低频模式。还要补两条：等边三角形是起点，不是必须精确复制的几何；单声道居中也不等于所有频段都对称，低频仍要单独听。把这些分清，摆位才不会被当成设备问题。

## 练习与验收标准

验收看动作，不看说法。第一，能说清边界增强、梳状滤波与不对称各影响什么。第二，能把两箱摆到接近等边三角形并让高音单元与耳齐，用卷尺核对对称。第三，能通过小幅前移音箱找到低频更均匀的起点位置。第四，能用单声道人声判断居中，用低音提琴找出低频变实的那一点。第五，能说明为什么先挪位置再动均衡。第六，能在表格八种症状里认出至少三种并给出动作。六项里独立做到五项，就可以把这套流程用到自己的监听环境；做不到的回到对应那一节。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"单声道中心测试","label_en":"Mono centre test","hint":"播这条单声道短句，声音应稳定停在两只音箱中间；偏了先查对称与角度。","hint_en":"Play this mono phrase; it should stay centred between the speakers. If it pulls, check symmetry and angle first."}
```

## 相关条目

进一步对照：[[glossary:nearfield-monitor]]、[[glossary:monitoring]]、[[glossary:comb-filtering]]、[[instrument:piano]]。
:::

::: en

```image
{"src":"assets/images/prod-monitor-placement-en.svg","alt":"监听音箱摆放的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Monitor Placement: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a pair of speakers, a listening position where you can sit quietly, and a few familiar mono and stereo passages; no measurement microphone is required, but you must be able to switch between the same passage and hear whether the image is centred and whether the low end suddenly firms up. By the end you should be able to explain what boundary gain, comb filtering and asymmetry each do; set the pair close to an equilateral triangle with the tweeters at ear height; make checkable judgements with a mono voice and a double bass; and follow the order of placement before equalisation. The distances and angles below are starting points, not values to memorise — fix that idea first or EQ will keep being used to repair placement problems.

## The problem

The same speaker on a desk, against a wall or off-centre shifts the image and changes the bass. Most bad-speaker complaints start with placement. Near a wall the low end is pushed up, and at some distance from the wall direct and reflected sound cancel and dig a hole; asymmetry gives the two ears different paths and pulls the image aside. These sound like defects in the speakers when they are actually the room and the geometry at work. Buying a more expensive pair often just replays the same problems at different frequencies. Get the position, height and symmetry right before discussing the speakers' own tone.

## Physics or room

Near a wall the speaker gets boundary gain, and its distance to the wall can cancel direct sound and create comb filtering. Asymmetry makes early reflections differ and pulls the image sideways. A tweeter below ear height loses highs. An equilateral triangle stabilises the image; a desk reflection scoops the midrange. These share one cause: a speaker does not radiate alone but forms a system with the walls, the desk and the listening position. Distance to the wall changes low-end gain and the cancellation point; symmetry changes the time difference between ears; tweeter height decides whether highs arrive directly; the desk reflection adds a comb-shaped dip from the front. Once that is clear, placement stops being a mystery and becomes the tuning of these relationships.

## Practice and judgement

Place speakers symmetrically, tweeters at ear height, spacing close to the listening distance. Leave a gap to the front wall and avoid predicted cancellations; toe in so axes cross behind your head. Decouple speakers from the desk. Move before equalising. Symmetry comes first: measure both distances to the listening position and make them equal before adjusting height. Leave an adjustable gap to the front wall so you can move the speakers away from a cancellation point; gluing them to the wall leaves no room to correct anything. Toe in slightly so the axes cross behind the listening position, balancing focus against a workable listening area; too much toe-in makes the top hard and the stage narrow. Isolation pads stop cabinet vibration reaching the desk; they do not fix room modes.

## Executable steps

Make placement a fixed routine. First, put the pair roughly symmetrically, spacing close to the listening distance in an equilateral triangle, and measure both sides to confirm they are equal. Second, set height so the tweeters sit at seated ear height, using stands or pads rather than tilting the cabinets. Third, leave an adjustable gap from the front wall, start farther out and move the speakers forward in small steps, listening each time for the low end to firm or loosen until you find the most even point. Fourth, toe in both speakers slightly so the axes cross behind the listening position, keeping the angles equal, and listen to a mono voice to confirm it stays centred. Fifth, treat the desk with decoupling under the speakers and check whether the front edge is scooping the midrange. Sixth, run the checkable tests: mono voice for centre, double bass with head movements for the point where the low end locks in, orchestral material for symmetry of the stage. Seventh, only after position, height, symmetry and decoupling are settled should you consider EQ for what remains, and record the final distances and angles.

## Concrete cases

The three references in the library have checkable listening cues but are not placement measurements. The monophonic folk song has a simple source, ideal for checking whether a voice is centred: play the same passage while sitting centred, then move your head a little to either side and confirm the image stays between the speakers; if it pulls, check symmetry and angle before EQ. The jazz piano-and-bass track has clear low end and panning: use it to hear the relationship between bass and piano, move your head slowly to find where the low end locks in, and compare that with the speakers' distance to the wall. Beethoven's Fifth has a wide stage for checking symmetry: listen to whether the outer parts spread equally to both sides, and if one side seems forward, measure both distances to the listening position first. These references supply playable material; they do not prove your room has the same reflections and modes.

## What to listen for

Play mono voice; it should sit dead centre. If it pulls left or right, check symmetry and angle. On double bass, move your head and listen for the point where the low end locks in. Then judge reverb width, not just side-wall reflection. A mono voice is the best symmetry test because it is a single point: any shift points to a difference in path or angle between the two speakers. With double bass, moving your head will find a spot where the low end suddenly firms up as a mode and the direct sound add; a few centimetres further and it loosens again. Reverb width is easy to misjudge: side-wall reflections stretch the stage and can sound like a lot of reverb when it is really the first reflection at work. Run the three tests in this order — symmetry, low end, width.

## Failure cases and troubleshooting

These are common detours in monitor placement. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Mono voice pulls to one side | Distances to the listening position differ | Measure symmetry, then check toe-in angles |
| One bass note booms | Distance to wall excites a cancellation or boost | Move the speakers forward or back in small steps |
| High end sounds dark | Tweeters sit below ear height | Raise them to ear height with pads or stands |
| Focused image but a narrow stage | Too much toe-in | Reduce the angle so axes cross behind the listening position |
| A hole in the midrange | Desk front-edge reflection | Change speaker height or add absorption, not EQ first |
| Cabinet vibration on the desk | Missing decoupling | Add isolation pads or stands and listen again |
| Low end firms and loosens as you move | Listening position in a modal transition | Move your head or the speakers to find a firm point |
| EQ made imaging worse | EQ was used to fix placement | Undo it and return to symmetry and distance |

## Common misunderstandings

Nearfields do not remove the room, only raise the direct-to-reflected ratio. Bigger is not better when the room and distance do not suit it. Spikes and pads change vibration and height, not room modes. Two more: the equilateral triangle is a starting point, not geometry to copy exactly; and a centred mono image does not mean every band is symmetric — the low end needs its own check. Keep these separate and placement stops being treated as a gear problem.

## Practice and acceptance criteria

Judge actions, not claims. One: explain what boundary gain, comb filtering and asymmetry each do. Two: set the pair close to an equilateral triangle with tweeters at ear height and verify symmetry with a tape measure. Three: find a more even low-end starting position by moving the speakers forward in small steps. Four: judge centre with a mono voice and locate the firm low-end point with a double bass. Five: explain why position is moved before EQ. Six: recognise at least three of the eight symptoms and give an action for each. Manage five of the six independently and the routine is ready for your monitoring setup; revisit the relevant section for the rest.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"Mono centre test","label_en":"Mono centre test","hint":"Play this mono phrase; it should stay centred between the speakers. If it pulls, check symmetry and angle first.","hint_en":"Play this mono phrase; it should stay centred between the speakers. If it pulls, check symmetry and angle first."}
```

## Related entries

See also: [[glossary:nearfield-monitor]], [[glossary:monitoring]], [[glossary:comb-filtering]], [[instrument:piano]].
:::
