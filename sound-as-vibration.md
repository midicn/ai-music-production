---
id: sound-as-vibration
site: prod
cat: A5
title: 声音的物理性
title_en: What Sound Is
summary: 声音是介质中的压强波动，理解它才谈得上处理房间与监听。
summary_en: Sound is a pressure wave in a medium; separating source, room and ear is the first step in monitoring.
level: standard
tags: [声学, 声波, 压强, 介质, 监听基础]
tags_en: [acoustics, sound wave, pressure, medium, monitoring basics]
alias: [声音, 声波, 物理声学, sound, acoustics, vibration]
links:
  - "[[glossary:room-mode]]"
  - "[[glossary:monitoring]]"
  - "[[instrument:piano]]"
instances:
  - giantmidi-000171 | 管风琴前奏曲的钢琴改编，持续音与低音声部适合分辨音头、余响与房间反射（C1）
  - essen-000191 | 单声部民歌《高山调》，素材简单，适合先听清声源本身的振动（C1）
  - pdmx-000237 | 钢琴与低音的多轨爵士，用来对比单声源与合奏在房间里呈现的差别（C1）
sources:
  - Everest, F. Alton，Master Handbook of Acoustics（McGraw-Hill）— 声学基础与房间章节核对，未引用
  - Howard, David M. & Angus, Jamie，Acoustics and Psychoacoustics（Focal Press）— 听觉与频率章节核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题
我们常说「声音好听」，却很少分清是哪一环在发声。房间、话筒、音箱和耳朵都在改写同一个振动；不先拆开，调整只能靠猜。

## 物理或房间
声音是弹性介质中的压强扰动。声源推动空气，空气不随波跑到耳边，只在原位压缩与稀疏。20 °C 空气中声速约 343 米每秒；频率决定振动次数，振幅决定压强变化。没有介质就没有声音。

## 做法与判断
先做单变量测试：用拍手、扫频或独奏，依次改变声源位置、听音位置和音量，每次只动一项。判断标准不是更响，而是同一件事是否更清楚：低频收得住、中频不被掩蔽、高频不刺耳。记下可复现的位置与频率。

## 听什么
在房间里拍一次手，听直达声与反射声的间隔；再持续发一个元音，感受胸腔与头骨的传导。独奏一段旋律，注意音头、余响和噪声各占多少。换到耳机重复，差异就是房间与双耳加进来的部分。

## 常见误解
声音不是空气从声源流到耳朵，而是压强波动。分贝不是音量旋钮刻度，0 dB 也不等于无声。采样点不会被听成台阶，真正要担心的是混叠、削波与监听环境。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C2","C4","G4","C5"],"label":"从低到高听同一件乐器的振动","label_en":"One instrument, low to high","hint":"注意低音的音头与余响更长，高音更快衰减；这不是音量变化，而是频率与乐器共鸣的差别。","hint_en":"Notice the longer attack and ring of the low notes; the high notes decay faster. This is frequency and resonance, not level."}
```

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道声音会经过空气传到耳朵，也会在房间里反弹后再到耳朵，不必先学波动方程。你要先分清三件事：声源在振动，介质把振动传开，耳朵和房间一起改写到达的声音。学完应该能回答三个问题：为什么声音不是空气从声源流到耳朵；怎样用单变量测试把声源、房间与听音位置分开；以及怎样从一次拍手或一段独奏里听出房间加进来的部分。下面的声速、温度与位置数字只是起点和示例，用来建立尺度感，不是固定配方；真正的判断要回到你自己的试听。本节之后的所有判据都围绕三条线：介质是否被分开看、变量是否一次只动一个、结论是否可复现。

## 为什么这些判据成立
声音是弹性介质中的压强扰动，空气只在原位压缩与稀疏，并不随波跑到耳边，所以把声音想成空气流到耳朵的模型从根上就是错的，顺着它调监听必然找错对象。20 °C 空气中声速约 343 米每秒，频率决定每秒振动次数、振幅决定压强变化的大小，这两把尺子分别对应音高与力度，混在一起谈就会把音色问题误判为音量问题。没有介质就没有声音，这一条决定了耳机、音箱与房间不是可选项，而是声链中的一环。单变量测试之所以必要，是因为声源位置、听音位置与音量会同时改变直达声与反射声的比例；一次只动一项，才能把听感变化归因到具体环节。判断标准定为更清楚而不是更响，是因为响度会掩盖掩蔽与齿音等问题；低频收得住、中频不被掩蔽、高频不刺耳，三项同时成立才说明调整有效。记录可复现的位置与频率，是为了把一次偶然的好听变成可以再次达到的结果。

```image
{"src":"assets/images/prod-sound-as-vibration.svg","alt":"声音的物理性的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for What Sound Is: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先在安静房间里拍一次手，听直达声与第一次反射之间的间隔，记下间隔长短与房间大小的关系。
2. 持续发一个元音，感受胸腔与头骨的传导，分清楚哪一部分是空气传来、哪一部分是身体传导。
3. 独奏一段旋律，把音头、余响与噪声分开记，注意低音余响更长、高音衰减更快。
4. 只改声源位置，重录或重听一次，比较直达声与反射声的比例是否变化。
5. 只改听音位置，再听一次，确认低频是否收得住、中频是否被掩蔽。
6. 只改音量，听同一段在两种音量下的差异，确认响度没有掩盖问题。
7. 换到耳机重复以上步骤，差异就是房间与双耳加进来的部分；回到本页 audiolab，从低到高听同一件乐器，把频率与共鸣造成的差别说清楚。

## 具体案例
示例一：essen-000191 是单声部民歌《高山调》，素材简单，适合先听清声源本身的振动；先记住它没有房间染色时的干净程度，再想象同一旋律在小房间里唱，听余响从哪里进来。示例二：giantmidi-000171 是管风琴前奏曲的钢琴改编，持续音与低音声部适合分辨音头、余响与房间反射；把低音音头的长度与高音衰减速度分开听，就能把乐器共鸣和房间混响分开。示例三：pdmx-000237 是钢琴与低音的多轨爵士，用来对比单声源与合奏在房间里呈现的差别；注意合奏时各声部的直达声与反射声叠在一起，中频更容易被掩蔽。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，声速与温度只是起点，结论必须来自你自己的试听。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 把空气当成从声源流向耳朵 | 混淆介质振动与介质迁移 | 回到压强扰动模型，看空气是否只在原位压缩与稀疏 |
| 只看音量就判断调整有效 | 响度掩盖了掩蔽与齿音 | 改用更清楚三判据，逐项听低频、中频与高频 |
| 同时改多处后不知道哪一处起效 | 变量没有分开 | 一次只动声源、听音位置或音量中的一项 |
| 把 0 dB 当成无声 | 把分贝当绝对刻度 | 分清比值与绝对值，0 dB 不等于没有声音 |
| 耳机与音箱听感差别说不清 | 忽略房间与双耳的加入 | 同一素材在两种回放下各听一次，把差异逐条写下来 |
| 把采样台阶当成主要问题 | 盯住波形而不是听感 | 先查混叠、削波与监听环境 |

## 练习与验收标准
练习一：在房间里拍手并描述直达声与反射声的间隔，再换到另一个位置重做。验收：能说清间隔如何随位置变化，而不是只写更响。练习二：用同一段独奏，分别记录音头、余响与噪声，并比较一高一低两个音。验收：能指出低音余响更长、高音衰减更快，且说明这是频率与共鸣而非音量。练习三：对同一素材做三次单变量测试。验收：每次只动一项，且能复现上次的结果。三项全过，才算把声源、介质、房间与耳朵分成了可以单独处理的环节。

## 相关条目

进一步对照：[[glossary:room-mode]]、[[glossary:monitoring]]、[[instrument:piano]]。
:::

::: en

```image
{"src":"assets/images/prod-sound-as-vibration-en.svg","alt":"声音的物理性的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for What Sound Is: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem
A good sound is rarely one thing. Room, microphone, speaker and ear all rewrite the same vibration; separate them or adjustments become guesswork.

## Physics or room
Sound is a pressure disturbance in an elastic medium. A source pushes air; the air oscillates in place rather than travelling to your ear. At 20 °C sound moves at about 343 m/s. Frequency sets cycles per second, amplitude the size of the pressure change. No medium, no sound.

## Practice and judgement
Run one-variable tests. With a clap, sweep or solo, change source position, listening position and level one at a time. Judge clarity, not loudness: does the low end hold, is the midrange masked, is the top harsh? Note what can be repeated.

## What to listen for
Clap once and hear the gap between direct sound and reflections. Sustain a vowel and feel conduction through chest and skull. Play a solo line and separate attack, tail and noise. Repeat on headphones.

## Common misunderstandings
Sound is a pressure wave, not air flowing to your ear. Decibels are ratios, and 0 dB is not silence. Sample steps are not heard as stairs; aliasing, clipping and the room are the real risks.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C2","C4","G4","C5"],"label":"One instrument, low to high","label_en":"One instrument, low to high","hint":"Notice the longer attack and ring of the low notes; the high notes decay faster. This is frequency and resonance, not level.","hint_en":"Notice the longer attack and ring of the low notes; the high notes decay faster. This is frequency and resonance, not level."}
```

## Prerequisites and learning goals: what this is
Before reading, you only need to know that sound reaches your ear through air and also bounces around the room before arriving again; no wave equation is required. Separate three things first: a source vibrates, the medium carries the vibration, and the ear together with the room rewrites what arrives. By the end you should answer three questions: why sound is not air flowing from the source to the ear; how a one-variable test separates source, room and listening position; and how to hear what the room has added from a single clap or a solo passage. The speed of sound, temperature and positions below are starting points and examples for a sense of scale, not fixed recipes; real judgement returns to your own listening. Every criterion that follows turns on three lines: whether the medium is treated separately, whether only one variable moves at a time, and whether the result can be repeated.

## Why these criteria hold
Sound is a pressure disturbance in an elastic medium: air compresses and rarefies in place and does not travel to your ear. The model of air flowing from source to listener is therefore wrong at its root, and tuning a monitoring system along those lines chases the wrong object. At 20 °C sound moves at about 343 m/s; frequency sets cycles per second and amplitude the size of the pressure change, and these two rulers correspond to pitch and force respectively. Mixing them makes a timbre problem look like a level problem. With no medium there is no sound, which makes headphones, speakers and the room parts of the chain rather than options. A one-variable test is necessary because source position, listening position and level all change the direct-to-reflected ratio at once; moving only one item lets you attribute a change in sound to a specific stage. The standard is clearer rather than louder, because loudness hides masking and harshness; the low end holding, the mids staying open and the top staying smooth must all hold together. Writing down repeatable positions and frequencies turns a lucky moment into a result you can reach again.

## Executable steps: how to hear it
1. Clap once in a quiet room and listen for the gap between the direct sound and the first reflection; note how that gap relates to the size of the room.
2. Sustain a vowel and feel conduction through the chest and skull, separating what arrives through air from what arrives through the body.
3. Play a solo line and note attack, tail and noise separately; the low notes ring longer and the high notes decay faster.
4. Change only the source position and listen again, comparing the direct-to-reflected ratio.
5. Change only the listening position and listen again, checking whether the low end holds and the mids stay unmasked.
6. Change only the level and listen to the same passage twice, confirming that loudness has not hidden a problem.
7. Repeat on headphones; the difference is what the room and two ears add. Return to the audiolab on this page, listen from low to high on one instrument, and state the difference caused by frequency and resonance.

## A concrete case
Case one, essen-000191: this single-voice folk song, "Gaoshan Diao", has simple material and suits hearing the source's own vibration first. Memorise how clean it sounds without room colouring, then imagine the same melody sung in a small room and hear where the tail enters. Case two, giantmidi-000171: this piano transcription of an organ prelude has sustained notes and a low line suited to separating attack, tail and room reflection; hear the length of the low attack against the decay of the high notes to separate instrument resonance from room reverb. Case three, pdmx-000237: this multi-track jazz with piano and bass compares a single source with an ensemble in a room; notice that in an ensemble the direct and reflected sounds of each part pile up, making the mids easier to mask. All three are in this page's instance list and can be re-listened to in the library; no measurement beyond what can be heard is given, the speed of sound and temperature are starting points only, and the conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Air treated as flowing from source to ear | Vibration of the medium confused with movement of the medium | Return to the pressure-disturbance model and check that air only compresses and rarefies in place |
| A change judged successful by loudness alone | Loudness masking and harshness | Use the three clarity checks and listen to low, mid and high in turn |
| Several things changed at once with no idea which worked | Variables not separated | Move only one of source, listening position or level at a time |
| 0 dB read as silence | Decibels treated as an absolute scale | Separate ratios from absolutes; 0 dB is not the absence of sound |
| Headphones and speakers impossible to compare | The room and two ears ignored | Play the same material on both and write the differences down one by one |
| Sample steps treated as the main problem | Watching the waveform instead of listening | Check aliasing, clipping and the monitoring environment first |

## Exercises and acceptance criteria
Exercise one: clap in a room, describe the gap between direct sound and reflections, then move to another position and repeat. Pass: you can say how the gap changes with position rather than only writing "louder". Exercise two: use the same solo passage to record attack, tail and noise separately, and compare one high and one low note. Pass: you can point out that the low note rings longer and the high note decays faster, and explain this as frequency and resonance rather than level. Exercise three: run three one-variable tests on the same material. Pass: you move only one item each time and can repeat the earlier result. Pass all three and you have separated source, medium, room and ear into stages you can handle one at a time.

## Related entries

See also: [[glossary:room-mode]], [[glossary:monitoring]], [[instrument:piano]].
:::
