---
id: adsr-envelope
site: prod
cat: B3
title: 包络 ADSR
title_en: The ADSR Envelope
summary: 四个时间段，决定音头、持续与余音的形状。
summary_en: Four stages shape the attack, the sustain and the tail of every note.
level: standard
tags: [合成, 包络, ADSR, 动态]
tags_en: [synthesis, envelope, ADSR, dynamics]
alias: [ADSR, 包络, 起音衰减持续释放, envelope, attack decay sustain release]
links:
  - "[[glossary:timbre]]"
  - "[[glossary:velocity]]"
  - "[[instrument:organ]]"
  - "[[period:modern]]"
instances:
  - oga-000163 | 锯齿主音短句与长铺底并存，起音与释放的差别一耳可辨
  - oga-000143 | 管钟与拉杆风琴同曲，击发后的长衰减和持续音形成对照
  - oga-000195 | 尼龙弦吉他与闷音吉他交替，拨弦的起音与衰减长短不同
sources:
  - Gordon Reid, Sound On Sound Synth Secrets.
  - Curtis Roads, The Computer Music Tutorial.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 难在哪

同样的振荡器和滤波器，为什么一个像拨弦，一个像弦乐铺底？差别往往不在波形，而在包络的四个时间段。

## 读者前提与学习目标

开始前只需要分清两个词：时间是秒或毫秒，电平是大小。把这两件事分开，ADSR 就不难。你不需要先学复杂合成，只要知道声音有起有落就够。读完应做到四件事：准确说出四个阶段各自定义的是时间还是电平；把一个音量包络画成四段并标出按键与松键的时点；让同一个振荡器分别像拨弦和像风琴；用耳朵区分释放与混响。本节的毫秒数都是起点和示例，用来建立尺度感，不是固定设置。

## 它怎么工作

起音从零升到峰值，衰减从峰值落到持续电平，持续段在按键期间保持，释放从持续电平回到零。起音与衰减是时间，持续是电平，三者常被混为一谈。包络不只控制音量，也可以控制滤波器截止、音高或脉冲宽度；力度常被映射到包络量，于是弹得越重，音头越亮。真实乐器很少是直线变化，指数形状通常更自然。

## 旋钮与耳朵

起音几毫秒像拨弦与打击，几十到几百毫秒像弓弦与气声；衰减短则音头独立，长则与持续段连成一片；持续高像风琴，持续低像拨弦；释放长会让相邻音符叠在一起，释放短则收得干净。释放还会被复音数截断，尾音可能突然消失。

```image
{"src":"assets/images/prod-adsr-envelope.svg","alt":"包络 ADSR 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The ADSR Envelope: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 选一个音色中性的振荡器，先确认按键期间它自己不会衰减。
2. 把起音设到几毫秒这个起点，听它像拨弦还是打击。
3. 把衰减从短往长调，观察音头是先独立再融入持续段。
4. 把持续设为电平而不是时长，按住琴键确认它保持住。
5. 把释放从短往长调，注意相邻音符何时开始叠加。
6. 把同一条包络接到滤波器截止，用很小的量听音头变亮。
7. 加上力度映射，比较轻弹与重弹时音头亮度的差别。
8. 最后用长音与短句各听一遍，确认尾音没有被复音数截断。

## 耳朵要抓的点

先听锯齿主音与长铺底，注意前者起音快、释放短，后者两头都慢。再听管钟与风琴，前者一击之后一路衰减，后者按住多久就响多久。最后对比尼龙弦与闷音吉他，起音相同而衰减长度不同。

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"长起音与长释放的铺底","label_en":"A pad with a long attack and release","hint":"先听它的软起音，再想象起音 400 毫秒、释放 1.5 秒时，音符会怎样连成一片","hint_en":"Hear the soft attack, then imagine 400 ms of attack and 1.5 s of release blending the notes into one surface"}
```

## 具体案例

拿 oga-000163 做第一组对照：同一曲里锯齿主音短句与长铺底并存，主音起音快、释放短，铺底两头都慢，按可执行步骤逐项比较。第二组用 oga-000143，管钟与拉杆风琴同曲，管钟击发后一路衰减，风琴按住多久就响多久，这里最容易分清持续电平与衰减时间。第三组用 oga-000195，尼龙弦与闷音吉他交替，起音相近而衰减长度不同，适合专门听衰减一段。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 音头出现咔哒声 | 起音过短 | 把起音从几毫秒往十几毫秒加一点 |
| 按住声音一直掉 | 持续电平设太低 | 抬高持续，确认按键期间保持 |
| 松键后尾音突然没了 | 复音数不足截断释放 | 减少同时发声数或缩短释放 |
| 分不清是混响还是释放 | 把两个环节混在一起 | 关掉混响单独听松键后的衰减 |
| 重弹与轻弹一样亮 | 力度没有映射到包络量 | 加入力度到包络量的映射再听 |

## 容易弄错的

把持续当成一段时间，其实它是电平；把释放当成混响，其实它属于音符本身；以为起音越短越清楚，过短会让音头变成咔哒声。

## 练习与验收标准

练习一：用同一个振荡器做出拨弦与风琴两种音色，写出四个阶段各自的设置。验收标准是能指出持续是电平、其余三段是时间，且两种音色的差别确实来自包络。

练习二：在 oga-000143 上比较管钟与风琴，用文字描述击发后各自的变化。验收标准是能说清哪一个在持续下降、哪一个靠按键维持。

练习三：找一个尾音被截断的预设，只调释放与复音相关设置去修正。验收标准是能说明尾音是被截断还是自然结束，并给出修正前后的一句对比。

练习四：在同一音色上分别做出音头独立与音头融入持续两种效果，写出衰减时间的差别。验收标准是能用音头是否被单独听见作为判断依据，而不是只写毫秒数。

## 相关条目

进一步对照：[[glossary:timbre]]、[[glossary:velocity]]、[[instrument:organ]]、[[period:modern]]。
:::

::: en

```image
{"src":"assets/images/prod-adsr-envelope-en.svg","alt":"包络 ADSR 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The ADSR Envelope: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it gets hard

With the same oscillator and filter, why does one patch read as a pluck and another as a pad? Often it is not the waveform but the four envelope stages.

## Prerequisites and learning goals

Before starting, separate two words: time is measured in seconds or milliseconds, level is a size. Keep those apart and ADSR stops being confusing. You do not need advanced synthesis first; knowing that a sound has a beginning and an end is enough. By the end you should be able to do four things: state for each of the four stages whether it defines a time or a level; draw an amplitude envelope in four pieces and mark key-down and key-up; make one oscillator read as a pluck and as an organ; and tell release apart from reverb by ear. The millisecond values here are starting points and examples for getting a sense of scale, not fixed settings.

## How it works

Attack rises to peak, decay falls to sustain, sustain holds while the key is down, and release returns to zero when it lifts. Attack and decay are times, sustain is a level. It can also shape cutoff, pitch or pulse width. Velocity often maps to envelope amount, so a harder note opens brighter. Exponential shapes usually sound more natural than straight lines.

## Knobs and ears

An attack of a few milliseconds reads as a pluck or a hit; tens to hundreds of milliseconds read as a bow or breath. A short decay separates the attack, a long one joins it to sustain. High sustain reads as an organ, low as a pluck. A long release overlaps notes, a short one closes cleanly.

## Executable steps

1. Choose a neutral oscillator and confirm it does not decay on its own while the key is held.
2. Set attack to a few milliseconds as a starting point and hear whether it reads as a pluck or a hit.
3. Move decay from short to long and watch the attack go from separate to merged with sustain.
4. Set sustain as a level, not a duration, and hold the key to confirm it stays.
5. Move release from short to long and note when neighbouring notes begin to overlap.
6. Route the same envelope to filter cutoff with a small amount and hear the attack brighten.
7. Add velocity mapping and compare attack brightness between soft and hard playing.
8. Finish by listening to one long note and one short phrase, checking that the tail is not cut off by polyphony.

## What the ear should catch

Hear the saw lead and the long pad, noting the fast attack and short release of the first against the slow ends of the second. Then hear the tubular bells and the organ; one decays after a strike, the other sounds while held. Finally compare nylon and muted guitar, same attack, different decay length.

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"A pad with a long attack and release","label_en":"A pad with a long attack and release","hint":"Hear the soft attack, then imagine 400 ms of attack and 1.5 s of release blending the notes into one surface","hint_en":"Hear the soft attack, then imagine 400 ms of attack and 1.5 s of release blending the notes into one surface"}
```

## A concrete case

Use oga-000163 for the first comparison: the same piece holds a short sawtooth lead and a long pad, the first with a fast attack and short release, the second slow at both ends; work through the executable steps one by one. The second pair is oga-000143, where tubular bells and a drawbar organ share the piece: the bells keep decaying after a strike while the organ sounds as long as it is held, which makes sustain level easy to separate from decay time. The third is oga-000195, where nylon and muted guitar alternate with a similar attack but different decay length, ideal for listening to decay alone. All three are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The attack clicks | Attack too short | Move attack from a few milliseconds up toward ten or so |
| The sound keeps dropping while held | Sustain level set too low | Raise sustain and confirm the note holds while the key is down |
| The tail vanishes on key-up | Polyphony cuts release short | Reduce simultaneous voices or shorten release |
| Cannot tell reverb from release | Two stages mixed together | Turn off reverb and hear the post key-up decay alone |
| Hard and soft playing sound equally bright | Velocity not mapped to envelope amount | Add velocity-to-amount mapping and listen again |

## Easy to get wrong

That sustain is a length of time, when it is a level; that release is reverb, when it belongs to the note itself; that a shorter attack is always clearer, when too short clicks.

## Exercises and acceptance criteria

Exercise one: make a pluck and an organ from one oscillator and write down the setting of each stage. The acceptance criterion is being able to say that sustain is a level while the other three are times, and that the difference really comes from the envelope.

Exercise two: compare bells and organ on oga-000143 and describe in words what happens after each strike. The acceptance criterion is explaining which one keeps decaying and which one is held by the key.

Exercise three: find a preset whose tail is cut off and fix it using release and polyphony settings only. The acceptance criterion is stating whether the tail was truncated or ended naturally, plus one sentence of comparison before and after.

Exercise four: on one patch make two versions, one with a separate attack and one where the attack merges into sustain, and write down the difference in decay time. The acceptance criterion is using whether the attack is heard on its own as evidence, rather than only listing milliseconds.

## Related entries

See also: [[glossary:timbre]], [[glossary:velocity]], [[instrument:organ]], [[period:modern]].
:::
