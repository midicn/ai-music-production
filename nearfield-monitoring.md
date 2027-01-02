---
id: nearfield-monitoring
site: prod
cat: A5
title: 近场监听
title_en: Nearfield Monitoring
summary: 近场箱贴近听，中频可信，低频要靠别的系统复核。
summary_en: Close speakers make the midrange trustworthy; low end needs another system to confirm.
level: standard
tags: [监听, 近场, 中频, 摆位, 校准]
tags_en: [monitoring, nearfield, midrange, placement, calibration]
alias: [近场监听, 近场音箱, 近场箱, nearfield monitoring, nearfield speaker]
links:
  - "[[glossary:nearfield-monitor]]"
  - "[[glossary:reference-monitor]]"
  - "[[glossary:monitoring]]"
  - "[[glossary:room-mode]]"
instances:
  - mutopia-000546 | 人声与钢琴集中在中频，近场最容易听出鼻音与掩蔽
  - groove-000000 | 放克鼓循环，瞬态与底鼓在小箱上是否立得住一听便知
  - oga-000057 | 钢琴与两种贝斯同场，可检查低频延伸与中低频厚度
sources:
  - Newell, Philip，Recording Studio Design（Focal Press）— 近场监听与房间关系章节核对，未引用
  - Toole, Floyd，Sound Reproduction（Focal Press）— 听音位置与低频边界增益章节核对，未引用
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 要解决的事

近场监听把音箱放在一米左右，听者主要听到直达声。它让中频判断更可靠，但小口径低频有限。问题是何时信它，何时换一套系统。

## 背后的逻辑

近场箱的直达声压过房间反射，因此受房间模式影响较小；分频点附近的中频相位简单，人声与乐器的轮廓清楚。代价在低频，五英寸单元在六十赫兹以下迅速衰减，混音者容易把低频推多。把高音单元与耳朵齐平，离墙留出距离，音量控制在七十五到八十 dB，避免等响曲线改变判断。

这里的频率与音量都是起点：不同口径的低频衰减点不同，判断依据是小箱上听不见的低频是否真的不存在。把高音单元与耳朵齐平，是为了让分频点附近的相位关系稳定；离墙留距，是为了减弱边界增益对低频的抬高。音量控制在起点区间，是因为等响曲线会让小音量下低频与高频都显得不足，从而诱导你做错误的补偿。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","E3","B3","D4"],"label":"钢琴的中低音区","label_en":"The piano's middle-low register","hint":"先听这几个音在小箱上的厚度，再换耳机，注意低频多出多少","hint_en":"Hear these notes on small speakers first, then on headphones, and notice how much low end appears"}
```

## 参数与取舍

先校准电平与摆位，再用熟悉的人声与钢琴检查中频。低频交给耳机或更大的系统复核，不要在小箱上做超低频决定。贴墙会抬高低频边界增益，桌面反射会染色中频，需要垫高或倾斜。单只音箱做单声道检查，能听出相位与掩蔽。

校准的顺序不能反：先把电平与摆位定下来，再判断素材，否则你分不清问题是出在音箱设置还是混音本身。熟悉的人声与钢琴是最好的参照，因为你记得它们平时是什么样。桌面反射会染色中频，所以垫高或倾斜音箱往往比换箱更有效。单声道检查能把相位问题暴露出来，因为两路叠加后抵消的部分会突然消失。

```image
{"src":"assets/images/prod-nearfield-monitoring.svg","alt":"近场监听的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Nearfield Monitoring: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 把两只音箱放到一米左右的起点距离，高音单元与耳朵齐平，形成等边三角形。
2. 让音箱离墙留出距离，避免边界增益把低频抬高。
3. 处理桌面反射：垫高或倾斜音箱，让高音单元不被桌面挡住。
4. 校准两轨电平，把工作音量控制在起点区间，避免等响曲线替你做决定。
5. 用熟悉的人声与钢琴检查中频，确认鼻音与掩蔽能被听出来。
6. 听鼓的瞬态与底鼓，确认小箱上是否立得住。
7. 把同一段换到耳机或更大的系统，确认低频是否被小箱低估。
8. 用单只音箱做一次单声道检查，确认相位与掩蔽问题。

## 耳朵要抓的点

人声是否站得住，钢琴中低音区是否浑浊，鼓的瞬态是否清楚。同一段素材换到耳机，若低频突然多出一截，说明近场箱的低频不可信。

人声站得住，意思是它在混音里有清楚的位置，不会被伴奏吃掉。钢琴中低音区浑浊，通常不是录音问题，而是小箱无法还原那一段的细节。鼓的瞬态清楚与否，决定了节奏能不能听出来。换到耳机后低频突然多出一截，就是近场箱低频不可信的直接证据；反过来在小箱上把低频推得很满，到耳机里往往会轰头。

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 在小箱上低频刚好，到耳机里轰头 | 小箱低频不可信，被过度补偿 | 在耳机或大系统上复核，降低低频量 |
| 中频发闷、有鼻音 | 桌面反射染色 | 垫高或倾斜音箱，让高音单元避开桌面 |
| 低频过厚、边界感强 | 音箱贴墙抬高边界增益 | 让音箱离墙留出距离再听 |
| 同一段在两边判断相反 | 没有先校准电平与摆位 | 回到第 1 到第 4 步重做设置 |
| 小音量下感觉低频与高频都不够 | 等响曲线在起作用 | 把音量回到起点区间再判断 |
| 单声道检查时某些音消失 | 相位抵消 | 检查摆位与接线极性，再回到立体声确认 |

## 容易弄错的

以为近场就是准确，贵的就是平的。近场只保证中频可信，低频与超低频必须另找参照。开大音量只会让等响曲线替你做决定。

## 相关条目

进一步对照：[[glossary:nearfield-monitor]]、[[glossary:reference-monitor]]、[[glossary:monitoring]]、[[glossary:room-mode]]。
:::

::: en
```image
{"src":"assets/images/prod-nearfield-monitoring-en.svg","alt":"近场监听的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Nearfield Monitoring: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

Nearfield monitoring places speakers about a metre away, so the listener hears mostly direct sound. That makes the midrange dependable, but small woofers run out of low end. The question is when to trust them and when to check on another system.

## The logic behind it

Direct sound outweighs room reflections at close range, so room modes matter less. Around the crossover, phase is simple and voices keep a clear outline. The cost is bass: a five-inch woofer falls away quickly below sixty hertz, and mixers tend to overdo the low end. Put the tweeter at ear height, leave space behind the cabinet, and work near seventy-five to eighty decibels so equal-loudness curves do not steer you.

The frequency and level figures are starting points: different woofers roll off at different points, and the test is whether bass inaudible on the small box is truly absent. Tweeters at ear height keep the phase around the crossover stable; space behind the cabinet reduces boundary gain lifting the bass. Working in a starting level range matters because equal-loudness curves make both bass and treble seem weak at low volume, tempting false compensation.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C3", "G3", "E3", "B3", "D4"], "label": "The piano's middle-low register", "label_en": "The piano's middle-low register", "hint": "先听这几个音在小箱上的厚度，再换耳机，注意低频多出多少", "hint_en": "Hear these notes on small speakers first, then on headphones, and notice how much low end appears"}
```

## Settings and trade-offs

Calibrate level and placement, then check the midrange on a familiar voice and piano. Confirm bass on headphones or a larger system; do not decide sub-bass on small boxes. A wall behind lifts the low boundary gain, and a desk colours the midrange, so raise or tilt the monitors. Use one speaker in mono to hear phase and masking.

The order cannot be reversed: fix level and placement before judging material, or you cannot tell whether the problem is the setup or the mix. A familiar voice and piano are the best references because you remember how they normally sound. Desk reflection colours the midrange, so raising or tilting the monitors often helps more than changing them. A mono check exposes phase problems because cancellation between the two channels suddenly becomes obvious.

## Walkthrough

1. Place the two speakers roughly a metre away as a starting point, tweeters at ear height in an equilateral triangle.
2. Leave space behind the cabinets so boundary gain does not lift the bass.
3. Deal with desk reflection by raising or tilting the monitors so the tweeter is not blocked.
4. Calibrate the two levels and keep the working level in a starting range so loudness curves do not decide for you.
5. Check the midrange on a familiar voice and piano, confirming nasal tone and masking can be heard.
6. Listen to drum transients and the kick, checking whether they hold up on the small box.
7. Move the same passage to headphones or a larger system and confirm whether the small box understated the bass.
8. Do one mono check on a single speaker for phase and masking problems.

## What the ear catches

Does the voice hold its place, does the piano's middle-low register turn muddy, do drum transients stay clear? Move the same passage to headphones; if bass suddenly appears, the nearfield's low end is not trustworthy.

A voice holds its place when it has a clear position in the mix and is not swallowed by accompaniment. A muddy piano middle-low is usually not a recording fault but a limit of what the small box can reproduce. Clear drum transients determine whether the rhythm can be followed. When bass suddenly appears on headphones, that is direct evidence the nearfield's low end is unreliable; conversely, bass pushed hard on the small box usually booms in headphones.

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Bass is just right on small boxes but booms in headphones | Small-box low end unreliable and over-compensated | Confirm on headphones or a larger system and reduce bass |
| Midrange sounds boxy or nasal | Desk reflection colouring | Raise or tilt the monitors so the tweeter clears the desk |
| Bass is thick with a strong boundary feel | Monitors close to a wall lifting boundary gain | Move them away from the wall and listen again |
| Judgements reverse between the two systems | Level and placement were not calibrated first | Redo steps 1 to 4 |
| Bass and treble seem weak at low volume | Equal-loudness curves at work | Return to the starting level range before judging |
| Some notes vanish in mono | Phase cancellation | Check placement and wiring polarity, then return to stereo |

## Common misconceptions

That nearfield means accurate, or that expensive means flat. Nearfield only guarantees the midrange; bass and sub-bass need another reference. Turning up the volume only lets the loudness curve decide.

## Exercises and acceptance criteria

Exercise one: set up and calibrate following steps 1 to 4, logging speaker distance, tweeter height and working level. The acceptance criterion is explaining why each step exists rather than copying numbers.

Exercise two: judge nasal tone and masking on mutopia-000546, then confirm on headphones. The acceptance criterion is naming the concrete signs of a trustworthy midrange and why bass cannot be judged on the small box alone.

Exercise three: compare small-box and headphone bass on oga-000057 and write down the difference. The acceptance criterion is saying which side is more reliable and where over-compensation shows up.

Exercise four: do a mono check. The acceptance criterion is hearing cancellation caused by phase and giving a placement or wiring direction to investigate.

### Related entries

See also: [[glossary:nearfield-monitor]], [[glossary:reference-monitor]], [[glossary:monitoring]], [[glossary:room-mode]].
:::
