---
id: audio-file-formats
site: prod
cat: B5
title: 音频文件格式
title_en: Audio File Formats
summary: 未压缩、无损、有损三类，在体积与兼容之间取舍。
summary_en: Uncompressed, lossless and lossy formats trade file size against compatibility and fidelity.
level: core
tags: [文件格式, 无损, 有损, 归档]
tags_en: [file formats, lossless, lossy, archiving]
alias: [音频格式, WAV, AIFF, FLAC, MP3, AAC, Opus]
links:
  - "[[glossary:bit-depth]]"
  - "[[glossary:sample-rate]]"
instances:
  - pdmx-000153 | 二十六分钟的管风琴托卡塔，未压缩 WAV 与无损压缩的体积差最直观（C1）
  - groove-000000 | 三十七秒鼓循环体积很小，格式选择对短素材几乎无所谓（C1）
  - atepp-000195 | 四分半的钢琴曲是常见单曲长度，格式与码率的取舍在这类时长上最典型（C1）
sources:
  - WAV、AIFF、FLAC 的容器与编码结构，参考格式公开规范。
  - 有损编码在低码率下的表现；公开听测资料是主要依据。
  - "https://en.wikipedia.org/wiki/Special:Search?search=Audio%20File%20Formats · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
同一段音乐存成 WAV、FLAC 还是 MP3，听起来可能一样，体积却相差好几倍。选择不是音质排名，而是先想清楚这份文件要拿去做什么：归档、交付、流媒体还是临时试听。用途定了，格式自然就定了一半。

## 读者前提与学习目标

读这一条前，应已知道位深和采样率决定一份 PCM 音频的数据量，也明白码率这个说法只出现在有损编码里。不必记牢每种容器的字段结构，但要能分清容器和编码是两件事。读完应能做到：说出未压缩、无损、有损三类的本质差别；按用途为一份文件选格式；解释为什么把有损文件转成 FLAC 不会变好。相关术语可回查 [[glossary:bit-depth]] 与 [[glossary:sample-rate]]。

## 问题

同一段音乐可以存成未压缩的 WAV 或 AIFF、无损的 FLAC，或有损的 MP3、AAC、Opus。选择是在体积、兼容与音质之间取舍。

取舍的关键在于用途不同，答案不同。归档要的是多年后还能逐位还原，交付要的是接收方能打开，流媒体要的是在给定带宽下听感最好，临时试听只要方便。把这四种需求混在一起谈，就会得出 WAV 最好或 MP3 够用这类脱离场景的结论。

## 原理

WAV 与 AIFF 是容器，里面装 PCM 样点，前者小端、后者大端。FLAC 用线性预测加熵编码，解压后与原始样点逐位相同，体积约减半。MP3 用心理声学模型丢掉被掩蔽的成分，AAC 在低码率下更稳，Opus 在低延迟与语音场景表现好。容器与编码是两件事。

心理声学模型会利用听觉掩蔽：强音附近的弱音听不见，就把它丢掉。这解释了为什么有损编码在低码率下先损失高频泛音和空间细节，也解释了为什么同一码率下不同素材表现不同。容器只是外壳，决定能装什么编码以及怎么组织元数据；改扩展名不会把里面的编码换掉。FLAC 的无损指的是解压后与原始样点逐位相同，所以体积减少而音质不变，这一条是判断两类格式的分界线。

```image
{"src":"assets/images/prod-audio-file-formats.svg","alt":"音频文件格式的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audio File Formats: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先写清楚这份文件下一步给谁用、放在哪里、要保存多久。
2. 归档选 WAV 或 FLAC；交付按接收方书面要求输出，常见为 24 位 WAV。
3. 流媒体按平台指定格式上传，不自行猜测码率。
4. 试听用 256 kbps 以上的 AAC 或 Opus 作为起点，再按素材调整。
5. 先估算体积：时长乘以码率再除以八，得到大致的字节数，确认存储和带宽够用。
6. 转换后抽查文件属性与可播放性，中文场景还要抽查标签。

## 参数与做法

归档用 WAV 或 FLAC，交付用 24 位 WAV，流媒体按平台指定格式上传。试听用 256 kbps 以上的 AAC 或 Opus。不要反复转码有损文件，每转一次都会再丢一层。先算体积再选格式。

256 kbps 这个数字是起点，不是保证：复杂素材在同等码率下比简单素材更容易露出缺口。码率不是唯一变量，编码器版本和设置同样影响结果。反复转码之所以有害，是因为每次编码都会按新的心理声学判断再丢一次信息，丢失的部分不会回来。归档之所以推荐 WAV 或 FLAC，是因为它们要么不压缩要么无损压缩，多年后打开仍与今天一致；只留有损版本等于把选择的权力交给了当时的编码器。

## 具体案例

pdmx-000153 是二十六分钟的管风琴托卡塔，长时长把体积差异放得很大：未压缩 WAV 与无损 FLAC 的差别在这类素材上最直观，用来演示格式选择再合适不过，可按 ID 检索核对。

groove-000000 是三十七秒的鼓循环，体积本来就小，格式选择对短素材几乎无所谓；它提醒我们别在缓存和临时文件上纠结格式。atepp-000195 是四分半的钢琴曲，是常见单曲长度，格式与码率的取舍在这类时长上最典型：听感差异能听出来，体积又不至于失控。三段素材分别覆盖长、短、典型三种时长，都来自曲库真实条目。

## 听什么

在二十六分钟的管风琴托卡塔上比较未压缩与无损的体积，在三十七秒的鼓循环上听短素材的差异，在四分半的钢琴曲上听单曲长度的取舍。有损格式重点听镲片与高频泛音。

听有损文件时，先把电平匹配好，否则响一点的那一版会被误判为更清晰。镲片和高频泛音是最先被牺牲的部分，钢琴的弱奏尾音也容易露馅。下面这段长持续和弦用来说明三类的关系：未压缩与无损只差体积，有损则要听高频是否还在。

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"reed","phrase":["C3","G3","C4","E4","G4","C5"],"label":"长持续和弦","label_en":"A long sustained chord","hint":"同样的声音，未压缩与无损只差体积，有损则要听高频","hint_en":"Uncompressed and lossless differ only in size, while lossy asks you to hear the top"}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 改了扩展名但内容没变 | 实际编码是否跟着改变 | 用真正的编码器重新转换，别只改名 |
| 有损文件反复转码后越来越糊 | 转码次数、每次的码率 | 回到原始母版重新导出一次 |
| 归档只剩有损版本 | 源文件是否还在 | 找回无损源，重新归档 |
| 流媒体上传被拒或音质异常 | 平台指定格式与码率范围 | 按平台要求重新导出 |
| 同一码率下某素材明显更差 | 素材复杂度、编码器设置 | 提高码率起点，核对编码参数 |
| 以为文件小等于音质差 | 无损压缩与有损压缩的区别 | 确认是哪种压缩再判断 |

## 常见误解

WAV 音质一定比 FLAC 好，两者解压后完全相同。MP3 320 kbps 不等于无损。文件扩展名不决定音质，编码方式才决定。把有损文件转成 FLAC 不会恢复已经丢掉的信息。

还有一种误解是把容器当成编码，以为把 MP3 装进 WAV 容器就变成了无损，实际上里面的数据没有变化。也有人认为位深越高文件越大音质越好，却忽略了接收方格式要求和实际动态范围；位深和格式的选择应随用途走，而不是越高越安心。

## 练习与验收标准

做三个练习。第一，取一段三十秒素材，分别导出为 WAV、FLAC 和两种码率的有损格式，记录体积并蒙住自己比较听感，看看哪种差别真能听出来。第二，把一个有损文件连续转码三次，对比第一次和第三次，确认反复转码的代价。第三，为一首四分半的曲子分别设定归档、交付、流媒体三种用途，写出各自的格式与理由。

验收标准是：能解释为什么 FLAC 体积更小却音质不变；能说出至少两种场景下有损格式是可接受的；能在不知用途时先追问用途而不是直接给格式。做到这三点，格式选择就从背参数表回到了看需求。
:::

::: en
The same piece saved as WAV, FLAC or MP3 may sound identical while differing several times in size. The choice is not a quality ranking: start by asking what the file is for — archive, delivery, streaming or a quick audition. Once the purpose is clear, the format is half decided.

```image
{"src":"assets/images/prod-audio-file-formats-en.svg","alt":"音频文件格式的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audio File Formats: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that bit depth and sample rate determine the data volume of a PCM file, and that bitrate is a term belonging to lossy coding. You need not memorise every container field, but you should separate container from codec. By the end you should be able to: state the essential difference among uncompressed, lossless and lossy; choose a format for a stated purpose; and explain why converting a lossy file to FLAC gains nothing. Revisit [[glossary:bit-depth]] and [[glossary:sample-rate]] for terminology.

## The question

The same music can be stored as uncompressed WAV or AIFF, lossless FLAC, or lossy MP3, AAC and Opus. The choice trades file size against compatibility and fidelity.

The key is that different purposes have different answers. Archiving wants bit-exact recovery years later; delivery wants something the receiver can open; streaming wants the best perceived quality at a given bandwidth; a scratch audition only wants convenience. Mixing these four needs together produces conclusions like WAV is best or MP3 is enough that ignore the scenario entirely.

## How it works

WAV and AIFF are containers holding PCM samples, one little-endian and one big-endian. FLAC uses linear prediction and entropy coding, so it decompresses bit-for-bit and roughly halves the size. MP3 discards masked content; AAC holds up better at low rates, and Opus suits low latency and speech. Container and codec are separate things.

Psychoacoustic models exploit auditory masking: a weak sound near a strong one cannot be heard, so it is thrown away. This is why lossy coding loses high overtones and spatial detail first at low rates, and why the same bitrate behaves differently on different material. A container is only a shell deciding what codec it holds and how metadata is organised; renaming a file does not change the codec inside. FLAC's losslessness means it decompresses bit-for-bit to the original samples, so size falls while quality does not — that is the dividing line between the two families.

## Actionable steps

1. Write down who will use this file next, where it lives and how long it must survive.
2. Archive as WAV or FLAC; deliver to the receiver's written specification, commonly 24-bit WAV.
3. Upload to streaming platforms in the format they specify; do not guess the bitrate.
4. Audition at 256 kbps AAC or above as a starting point, then adjust for the material.
5. Estimate size first: duration times bitrate divided by eight gives a rough byte count; check storage and bandwidth.
6. After conversion, spot-check properties and playability, and check tags in Chinese-language contexts.

## Settings and practice

Archive as WAV or FLAC, deliver 24-bit WAV, and upload in the platform's requested format. Audition at 256 kbps AAC or above. Do not transcode lossy files repeatedly. Work out the size before choosing.

The 256 kbps figure is a starting point, not a guarantee: complex material breaks down sooner than simple material at the same rate. Bitrate is not the only variable; encoder version and settings matter too. Repeated transcoding hurts because each pass applies a fresh psychoacoustic judgement and discards another layer that never returns. Archiving favours WAV or FLAC because they are either uncompressed or losslessly compressed and will still match today's bits years later; keeping only a lossy version hands the choice to the encoder of that moment.

## Concrete cases

pdmx-000153 is a twenty-six-minute organ toccata, and the long duration magnifies the size difference: the gap between uncompressed WAV and lossless FLAC is clearest on material like this, which makes it ideal for demonstrating format choice. It can be checked by ID in the library.

groove-000000 is a thirty-seven-second drum loop, small to begin with, so format barely matters for short material — a reminder not to agonise over cache and scratch files. atepp-000195 is a four-and-a-half-minute piano piece, a typical single length where the format and bitrate trade is most representative: the difference is audible but the size stays manageable. The three cover long, short and typical durations and all come from real library entries.

## What to listen for

On a twenty-six-minute organ toccata, compare uncompressed and lossless size. On a thirty-seven-second drum loop, hear how little format matters. On a four-minute piano piece, hear the trade at a typical single length. For lossy files, listen to cymbals and high overtones.

Match levels before comparing lossy files, or the louder version will be mistaken for the clearer one. Cymbals and high overtones go first, and quiet piano decays often give it away too. The sustained chord below illustrates the relationship among the three families: uncompressed and lossless differ only in size, while lossy asks whether the top end survives.

```audiolab
{"type": "instrument", "gm": "Church Organ", "synth": "reed", "phrase": ["C3", "G3", "C4", "E4", "G4", "C5"], "label": "A long sustained chord", "label_en": "A long sustained chord", "hint": "同样的声音，未压缩与无损只差体积，有损则要听高频", "hint_en": "Uncompressed and lossless differ only in size, while lossy asks you to hear the top"}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Extension changed but content did not | Whether the actual codec changed | Re-encode with a real encoder; renaming is not conversion |
| Lossy file gets blurrier after repeated transcodes | Number of passes, bitrate each time | Go back to the master and export once |
| Only a lossy version remains in the archive | Whether the source still exists | Recover the lossless source and re-archive |
| Streaming upload rejected or odd quality | Platform's format and bitrate range | Re-export to the platform's requirement |
| One piece of material sounds much worse at the same bitrate | Material complexity, encoder settings | Raise the bitrate starting point, check parameters |
| Small file mistaken for poor quality | Lossless versus lossy compression | Identify the compression type before judging |

## Common misconceptions

WAV is not better than FLAC, since both decode identically. MP3 at 320 kbps is not lossless. A file extension does not set quality; the codec does. Converting a lossy file to FLAC restores nothing.

Another misconception treats the container as the codec, assuming that putting an MP3 inside a WAV container makes it lossless when the data is unchanged. Some also assume higher bit depth means bigger files and better sound, ignoring receiver requirements and real dynamic range; format and depth should follow purpose, not the comfort of using the largest number.

## Exercises and acceptance criteria

Run three exercises. First, take thirty seconds of material and export WAV, FLAC and two lossy bitrates; log sizes and compare blind to see which differences you can actually hear. Second, transcode a lossy file three times in a row and compare the first with the third to confirm the cost of repetition. Third, assign archive, delivery and streaming purposes to one four-and-a-half-minute piece and write the format and reason for each.

The acceptance criteria are these: you can explain why FLAC is smaller yet unchanged in quality; you can name at least two situations where a lossy format is acceptable; and when asked for a format without a stated purpose, you ask about the purpose first instead of naming one. Reach that point and format choice returns to needs rather than memorised spec tables.
:::
