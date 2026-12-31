---
id: guitar-miking
site: prod
cat: A4
order: 361
title: 吉他拾音
title_en: Guitar Miking
summary: 电吉他先定音箱、房间与纸盆位置，木吉他先避开音孔
summary_en: For electric guitar, settle the amp, the room and the cone; for acoustic, move away from the soundhole.
level: core
tags: [吉他, 拾音, 音箱, 相位, 梳状滤波]
tags_en: [guitar, miking, amplifier, phase, comb filtering]
alias: [吉他拾音, 吉他录音, 音箱拾音, 木吉他录音, guitar miking, guitar recording]
links:
  - "[[instrument:electric-guitar]]"
  - "[[instrument:acoustic-guitar]]"
  - "[[glossary:phase]]"
  - "[[glossary:comb-filtering]]"
instances:
  - mutopia-001639 | 塔雷加《阿德丽塔》旋律与低音分得开，音孔与十二品的低频差别容易听出（C1）
  - mutopia-000060 | 《西班牙罗曼史》分解和弦连续，音孔话筒最容易把低音弦收成轰鸣（C1）
  - mutopia-001203 | 梅尔茨 A 小调练习曲句短、音区集中，适合固定摆位后比较三档距离（C1）
sources:
  - Bobby Owsinski，The Recording Engineer's Handbook（Bobby Owsinski Media Group）— 吉他音箱与木吉他录音
  - Eargle, John，The Microphone Book（Focal Press）— 纸盆位置与双话筒相位
  - Shure，Microphone Techniques for Recording（厂商文档）— 乐器摆位与相位
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
电吉他录成纸片，多半是话筒站在纸盆最亮的一圈上；木吉他轰成一团，多半是对着音孔。这两件事都发生在拧增益之前。

## 读者前提与学习目标

你需要一台能调出目标音色的音箱或一把状态良好的木吉他、一支可移动的话筒，以及一段能反复弹的乐句；电吉他还要有房间可摆音箱，木吉他最好有第二支话筒做立体声试验。读完应当会做四件事：先定声源再定点，而不是先挑话筒；按防尘帽中心、边缘、外圈三档起点找到合适音色；用一毫秒约三十四厘米的距离账判断双话筒梳状滤波；把木吉他从音孔移到十二品并说明低频变化。下面的距离与角度都是起点，不是要保证的音色，先把这条立住，后面才不会用均衡去补摆位造成的问题。

## 音箱与纸盆：先定声源，再定点

同一台音箱，音量从三成推到七成，纸盆的压缩与泛音会换一层，所以先让吉他手在房间里调到想要的动静，再摆话筒。话筒离网布二到五厘米，略偏轴十五到三十度，高频收一点，更接近耳朵在箱前听到的样子。

| 位置 | 距离 | 音色 | 风险 |
|---|---|---|---|
| 防尘帽中心 | 2–5 厘米 | 亮，齿感强 | 失真刺耳 |
| 防尘帽边缘 | 3–6 厘米 | 平衡，常见起点 | 受指向影响大 |
| 纸盆外圈 | 3–8 厘米 | 暗，厚度足 | 混音里发闷 |

表里的位置只对应一只纸盆，换音箱或纸盆尺寸都要重听。音箱摆位也属于房间：离墙半米以上，别塞进角落，墙角会堆低频，近墙的反射会糊掉起音。房间太硬，先搬音箱、挂厚布，再换话筒。偏轴角度是这里最容易被忽略的变量：正对纸盆时高频最亮，偏十五到三十度会收掉一部分刺耳的齿感，更接近站在箱前听到的声音；但偏得太多，吉他会在混音里失去存在感，所以每次只调一个变量，回听同一段 riff 再决定。

## 双话筒的距离账

两支话筒收同一声源，路程差造成梳状滤波。一毫秒约三十四厘米，两支差十厘米，第一个陷波就落在中高频。做法有三种：一近一远，远的压低；两支并排贴紧，当作一支用；或者录完在 DAW 里对齐波形。相位没查之前，不要用均衡去填那个陷波。两支型号不同时，先听音色差，再决定谁主谁辅。把距离账算清楚有个好处：你能预测陷波大概落在哪一段，而不是听到坑才去找它。十厘米对应第一个陷波在中高频，三十厘米就会推进中频；所以要么贴到几乎同一位置，要么拉开到一米以上让陷波密到听不出来，中间那段最危险。

## 木吉他的两个拾音点

木吉他不要对着音孔。音孔收的是空腔共鸣，低频轰；对准十二品，距离十五到二十五厘米，略偏琴颈，手指与琴弦的细节更清楚。想要立体声，用一对小振膜做 XY，或把间距拉到三十到五十厘米，先查单声道兼容。右手位置、指甲长度、椅子吱呀声，比话筒型号更能改变结果。音孔位置还会随着琴体大小移动，换一把琴就要重新找那个低频最少的点；十二品附近兼顾了指板噪声与琴体共鸣，是多数情况下的起点，但也不是必须遵守的位置。做立体声时，XY 的两支话筒尽量贴近同一位置以避开路程差；用 AB 拉开间距时，先把两轨合成单声道听一遍，确认没有中频被抵消。

```image
{"src":"assets/images/prod-guitar-miking.svg","alt":"吉他拾音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Guitar Miking: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把流程写成固定顺序。第一步，电吉他先让演奏者调到想要的音量与失真，木吉他先检查弦的状态与右手位置；声源没定好之前不动话筒。第二步，按起点摆位：音箱话筒离网布二到五厘米、偏轴十五到三十度，从防尘帽边缘开始；木吉他对准十二品、距离十五到二十五厘米、略偏琴颈。第三步，录同一段四小节，独听目标声，确认齿感与轰鸣都在可接受范围；每次只改距离或角度之一。第四步，若需要第二支话筒，先算距离账：要么并排贴紧，要么拉开一米以上，避开十到三十厘米这个最容易出现陷波的区间。第五步，合听两支，先查极性再谈比例；型号不同时先听音色差，决定谁主谁辅。第六步，做木吉他立体声时用 XY 或三十到五十厘米的 AB，合成单声道确认不塌陷。第七步，把音箱与墙的距离、房间的硬软也当作变量试一遍，再回到均衡微调。

## 具体案例

库里的三条都是可核查的吉他素材，可以自己按起点摆位做对照。塔雷加《阿德丽塔》旋律与低音分得开，音孔与十二品的低频差别容易听出：把话筒先放在音孔正前方十几厘米，再移到十二品同等距离，比较低音弦是否从轰鸣变清楚。梅尔茨 A 小调练习曲句短、音区集中，适合固定摆位后比较三档距离：在十五、二十、二十五厘米各录一遍，听指甲与琴弦的比例如何随距离变化。《西班牙罗曼史》分解和弦连续，音孔话筒最容易把低音弦收成轰鸣：用这条专门检查低频，先确认是哪几根弦在轰，再决定移动话筒还是改变演奏者的右手位置。这些曲目只提供可演奏的内容，不代表你的吉他或房间会有相同的低频问题。

## 哪里会坏

话筒贴住网布，近讲效应把声音变厚，箱体震动也收成隆隆声。电吉他同时走 DI 和话筒，两轨之间的延迟要用耳朵对，不要只看波形；对齐到采样点，反而可能丢掉一点自然的厚度。房间很小、音箱很响时，近点话筒会把墙面反射一起收进来，听起来像蒙了一层；这时换话筒位置只是在几种妥协里挑一个，先加临时吸声或换个房间更有效。还有一种常见情况是失真开得过大，纸盆本身已经失真，话筒无论放哪里都只能录到失真的纸盆；此时先让演奏者收一点增益，再谈摆位。木吉他方面，椅子吱呀、衣服摩擦和指甲碰品丝的声音会被近距离话筒放大，这些声音来自演奏习惯，换话筒型号解决不了。

## 失败案例与排查

下面几种情形是吉他拾音常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 失真刺耳、齿感强 | 话筒正对防尘帽中心 | 移到边缘并偏轴十五到三十度 |
| 声音发闷、混音里出不来 | 话筒在纸盆外圈太靠边 | 移向防尘帽边缘，再比较高频 |
| 中高频有一个坑 | 双话筒路程差造成梳状滤波 | 并排贴紧或拉开一米以上，不要先加均衡 |
| 木吉他一弹就轰 | 话筒对着音孔 | 移到十二品、略偏琴颈，再看低频 |
| DI 与话筒合听有金属感 | 两轨延迟未用耳朵对齐 | 先查极性，再微调时间，不必对齐到采样点 |
| 声音像蒙了一层 | 近点话筒收到墙面反射 | 加临时吸声或换房间，不要只换话筒 |
| 立体声单听正常、合单声道塌陷 | AB 间距造成中频抵消 | 改用 XY，或缩小间距后重测 |
| 换了话筒还是隆隆响 | 箱体震动或房间低频 | 检查减震与音箱离墙距离 |

## 练习与验收标准

验收看动作，不看说法。第一，能说明为什么先定声源再定点，并举出一个具体动作。第二，能按三档起点摆出防尘帽中心、边缘与外圈，并说出各自的风险。第三，能用一毫秒约三十四厘米算出十厘米路程差会把第一个陷波放在哪一段。第四，能把木吉他从音孔移到十二品，并解释低频为什么减少。第五，能在表格八种症状里认出至少三种并给出动作。第六，能说明为什么立体声要先做单声道兼容检查。六项里独立做到五项，就可以把这套流程用到自己的录音；做不到的回到对应那一节。

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (steel)","synth":"plucked","phrase":["E3","B3","E4","G#4","B4","E4"],"label":"十二品与音孔之间的音色","label_en":"Tone between the 12th fret and the soundhole","hint":"先听起音里的指甲与琴弦，再想话筒移向音孔后低频会多出什么","hint_en":"Hear nail and string in the attack, then imagine the low end as the mic moves to the soundhole"}
```

## 相关条目

进一步对照：[[instrument:electric-guitar]]、[[instrument:acoustic-guitar]]、[[glossary:phase]]、[[glossary:comb-filtering]]。
:::

::: en
A thin electric guitar usually comes from the mic sitting on the brightest ring of the cone; a boomy acoustic usually comes from aiming at the soundhole. Both happen before you touch the gain.

```image
{"src":"assets/images/prod-guitar-miking-en.svg","alt":"吉他拾音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Guitar Miking: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need an amp that can produce the sound you want or a guitar in good condition, a movable microphone and a phrase you can repeat; electric guitar also needs a room for the cab, and acoustic guitar benefits from a second microphone for stereo trials. By the end you should be able to fix the source before the point rather than choosing a microphone first; find a usable tone from the three starting positions at the dust cap centre, its edge and the outer cone; use the one-millisecond-is-roughly-34-cm rule to predict comb filtering from two microphones; and move an acoustic microphone from the soundhole to the 12th fret while explaining what happened to the low end. The distances and angles below are starting points, not tones to guarantee — fix that idea first or EQ will keep being used to repair placement problems.

## The amp and the cone: fix the source, then the point

Push the same amp from three to seven on the dial and the cone compression and overtones change character, so let the player find the sound in the room before you place a microphone. Put the mic 2 to 5 cm off the grille and 15 to 30 degrees off axis: the top end softens toward what an ear hears in front of the cab.

| Position | Distance | Tone | Risk |
|---|---|---|---|
| Dust cap centre | 2–5 cm | Bright, edgy | Harsh distortion |
| Edge of the cap | 3–6 cm | Balanced, usual start | Sensitive to angle |
| Outer cone | 3–8 cm | Dark and thick | Dull in the mix |

Those positions describe one cone. Change the speaker or its size and listen again. The cab is part of the room too: keep it at least half a metre off the wall and out of corners, where the low end piles up and nearby reflections smear the attack. In a hard room, move the cab or hang heavy cloth before changing microphones. Off-axis angle is the most easily forgotten variable here: straight on gives the brightest top, 15 to 30 degrees softens the edge toward what you hear standing in front of the cab, but too much angle removes the guitar's presence in the mix. Change one variable at a time and replay the same riff.

## The distance bill for two mics

Two mics on one source arrive at different times, and the difference produces comb filtering. One millisecond is roughly 34 cm, so a 10 cm gap puts the first notch in the upper midrange. Three options: a close mic plus a distant one turned down, two mics taped together as one, or align the waveforms after recording. Do not reach for EQ to fill that notch before checking polarity. If the two models differ, judge the tonal gap first and decide which one leads. Doing the distance arithmetic has a benefit: you can predict roughly where the notch falls instead of hunting for it after hearing it. Ten centimetres puts the first notch in the upper mids, thirty centimetres pushes it into the mids; so either place the mics almost coincident or more than a metre apart, where the notches crowd too closely to hear. The middle range is the dangerous one.

## Two points for acoustic guitar

Do not aim at the soundhole. It captures the cavity resonance and turns the low end to mud. Aim at the 12th fret from 15 to 25 cm, slightly toward the neck, and finger and string detail comes through. For width, use a small-diaphragm pair in XY, or space them 30 to 50 cm apart, then check mono. Right-hand position, nail length and a creaking chair change the result more than the mic model does. The soundhole also moves with body size, so a different guitar needs a new search for the point with the least bass. The 12th fret balances finger noise and body resonance and is a good starting point, not a rule. For stereo, keep an XY pair as close to one point as possible to avoid path differences; with AB spacing, fold both tracks to mono first and confirm nothing in the midrange cancels.

## Executable steps

Turn the routine into a fixed order. First, let the player dial in the volume and distortion for electric guitar, or check string condition and right-hand position for acoustic; do not touch the microphone until the source is settled. Second, set the starting position: mic 2 to 5 cm off the grille and 15 to 30 degrees off axis starting at the cap edge for electric guitar, or 15 to 25 cm at the 12th fret slightly toward the neck for acoustic. Third, record four bars, solo the wanted sound and confirm the edge and the boom are acceptable; change only distance or angle at each step. Fourth, if a second microphone is needed, do the arithmetic: either tape them together or separate them by more than a metre, avoiding the ten-to-thirty-centimetre band where notches are most likely. Fifth, listen to the pair, check polarity before setting the blend, and with different models decide which one leads. Sixth, for acoustic stereo use XY or 30 to 50 cm AB and fold to mono to confirm it holds. Seventh, try the cab's distance to the wall and the hardness of the room as variables before making any EQ correction.

## Concrete cases

The three references in the library are checkable guitar material for your own placement trials. Tarrega's "Adelita" separates melody from bass so the low-end difference between the soundhole and the 12th fret is easy to hear: put the microphone directly in front of the soundhole at around fifteen centimetres, then move it to the 12th fret at the same distance and compare whether the bass strings stop booming. Mertz's A-minor study has short phrases and a narrow register, suited to comparing three distances from one fixed position: record at fifteen, twenty and twenty-five centimetres and hear how the balance of nail and string changes. "Spanish Romance" has continuous arpeggios, where a soundhole microphone most easily turns the low strings into a rumble: use it to identify which strings are booming before deciding whether to move the microphone or change the player's right hand. These pieces supply playable material; they do not prove your guitar or room has the same low-end problem.

## Where it breaks

Push the mic against the grille cloth and proximity effect thickens the tone while cabinet vibration becomes rumble. When you track DI and mic together, align the two tracks by ear rather than by waveform alone; snapping them to the sample can cost a little natural weight. In a small room with a loud amp, the close mic collects wall reflections and the guitar sounds veiled; moving the mic only picks a different compromise, so add temporary absorption or change rooms first. Another common case is too much distortion: the cone itself is already distorting, so no microphone position will record anything but a distorted cone. Have the player back off the gain before discussing placement. On acoustic guitar, chair creaks, clothing rustle and nails hitting frets are amplified by a close microphone, and these come from playing habits, not from the microphone model.

## Failure cases and troubleshooting

These are common detours in guitar miking. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Harsh, edgy distortion | Microphone straight at the dust cap centre | Move to the cap edge, 15–30 degrees off axis |
| Dull and lost in the mix | Microphone too far toward the outer cone | Move back toward the cap edge and compare the top |
| A notch in the upper mids | Path difference between two microphones | Tape them together or separate by over a metre; do not add EQ first |
| Acoustic booms on every note | Microphone aimed at the soundhole | Move to the 12th fret, slightly toward the neck, and recheck the bass |
| Metallic edge when DI and mic combine | Delay between tracks unchecked by ear | Check polarity first, then nudge timing; do not snap to the sample |
| The sound is veiled | Close mic collecting wall reflections | Add temporary absorption or change rooms, not just microphones |
| Stereo fine but mono collapses | AB spacing cancelling the midrange | Switch to XY, or reduce the spacing and retest |
| Rumble persists after swapping mics | Cabinet vibration or room low end | Check decoupling and the cab's distance from the wall |

## Practice and acceptance criteria

Judge actions, not claims. One: explain why the source is fixed before the point, with a concrete action. Two: set the three starting positions at dust cap centre, edge and outer cone and name each one's risk. Three: use the roughly-34-cm-per-millisecond rule to say where the first notch from a ten-centimetre path difference falls. Four: move an acoustic microphone from the soundhole to the 12th fret and explain why the low end drops. Five: recognise at least three of the eight symptoms and give an action for each. Six: explain why a stereo pair must be checked in mono first. Manage five of the six independently and the routine is ready for your sessions; revisit the relevant section for the rest.

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (steel)","synth":"plucked","phrase":["E3","B3","E4","G#4","B4","E4"],"label":"十二品与音孔之间的音色","label_en":"Tone between the 12th fret and the soundhole","hint":"先听起音里的指甲与琴弦，再想话筒移向音孔后低频会多出什么","hint_en":"Hear nail and string in the attack, then imagine the low end as the mic moves to the soundhole"}
```

## Related entries

See also: [[instrument:electric-guitar]], [[instrument:acoustic-guitar]], [[glossary:phase]], [[glossary:comb-filtering]].
:::
