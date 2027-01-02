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
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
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

## 为什么这些判据成立
声音是弹性介质中的压强扰动，空气只在原位压缩与稀疏，并不随波跑到耳边，所以把声音想成空气流到耳朵的模型从根上就是错的，顺着它调监听必然找错对象。20 °C 空气中声速约 343 米每秒，频率决定每秒振动次数、振幅决定压强变化的大小，这两把尺子分别对应音高与力度，混在一起谈就会把音色问题误判为音量问题。没有介质就没有声音，这一条决定了耳机、音箱与房间不是可选项，而是声链中的一环。单变量测试之所以必要，是因为声源位置、听音位置与音量会同时改变直达声与反射声的比例；一次只动一项，才能把听感变化归因到具体环节。判断标准定为更清楚而不是更响，是因为响度会掩盖掩蔽与齿音等问题；低频收得住、中频不被掩蔽、高频不刺耳，三项同时成立才说明调整有效。记录可复现的位置与频率，是为了把一次偶然的好听变成可以再次达到的结果。

```image
{"src":"assets/images/prod-sound-as-vibration.svg","alt":"声音的物理性的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for What Sound Is: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作
1. 先在安静房间里拍一次手，听直达声与第一次反射之间的间隔，记下间隔长短与房间大小的关系。
2. 持续发一个元音，感受胸腔与头骨的传导，分清楚哪一部分是空气传来、哪一部分是身体传导。
3. 独奏一段旋律，把音头、余响与噪声分开记，注意低音余响更长、高音衰减更快。
4. 只改声源位置，重录或重听一次，比较直达声与反射声的比例是否变化。
5. 只改听音位置，再听一次，确认低频是否收得住、中频是否被掩蔽。
6. 只改音量，听同一段在两种音量下的差异，确认响度没有掩盖问题。
7. 换到耳机重复以上步骤，差异就是房间与双耳加进来的部分；回到本页 audiolab，从低到高听同一件乐器，把频率与共鸣造成的差别说清楚。

## 常见故障定位
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 把空气当成从声源流向耳朵 | 混淆介质振动与介质迁移 | 回到压强扰动模型，看空气是否只在原位压缩与稀疏 |
| 只看音量就判断调整有效 | 响度掩盖了掩蔽与齿音 | 改用更清楚三判据，逐项听低频、中频与高频 |
| 同时改多处后不知道哪一处起效 | 变量没有分开 | 一次只动声源、听音位置或音量中的一项 |
| 把 0 dB 当成无声 | 把分贝当绝对刻度 | 分清比值与绝对值，0 dB 不等于没有声音 |
| 耳机与音箱听感差别说不清 | 忽略房间与双耳的加入 | 同一素材在两种回放下各听一次，把差异逐条写下来 |
| 把采样台阶当成主要问题 | 盯住波形而不是听感 | 先查混叠、削波与监听环境 |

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

## Walkthrough
1. Clap once in a quiet room and listen for the gap between the direct sound and the first reflection; note how that gap relates to the size of the room.
2. Sustain a vowel and feel conduction through the chest and skull, separating what arrives through air from what arrives through the body.
3. Play a solo line and note attack, tail and noise separately; the low notes ring longer and the high notes decay faster.
4. Change only the source position and listen again, comparing the direct-to-reflected ratio.
5. Change only the listening position and listen again, checking whether the low end holds and the mids stay unmasked.
6. Change only the level and listen to the same passage twice, confirming that loudness has not hidden a problem.
7. Repeat on headphones; the difference is what the room and two ears add. Return to the audiolab on this page, listen from low to high on one instrument, and state the difference caused by frequency and resonance.

## Troubleshooting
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
