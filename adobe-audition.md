---
id: adobe-audition
site: prod
cat: C
order: 46
title: Audition（播客与对白后期）
title_en: Audition
summary: 以波形与频谱为核心的后期工具，擅长播客、对白清理与老录音修复。
summary_en: A waveform and spectrogram editor for podcast post, dialogue cleanup and restoration rather than music production.
level: standard
tags: [后期, 播客, 对白, 修复]
tags_en: [post-production, podcast, dialogue, restoration]
alias: [Audition, Adobe Audition, 播客后期, 对白修复]
links:
  - "[[glossary:de-esser]]"
  - "[[glossary:noise-floor]]"
  - "[[glossary:signal-to-noise]]"
instances:
  - atepp-001111 | 钢琴演奏转写为MIDI的音符，不包含原录音嘶声 | Piano-performance notes transcribed to MIDI without original recording hiss
  - cyberhymnal-000003 | 管风琴旋律参照，不保留原乐器机械噪声 | Organ-melody reference without original mechanical noise
  - mutopia-000001 | 人声与钢琴的谱面声部，不是真实口播录音 | Scored voice-and-piano parts rather than recorded speech
  - openscore-000005 | 声部强弱的音乐参照，压缩比较须另制音频 | A musical reference for part dynamics; compression comparison needs separate audio renders
sources:
  - "https://helpx.adobe.com/premiere/desktop/use-premiere-with-other-apps/working-with-other-adobe-applications/edit-premiere-sequences-in-audition.html"
  - Audition 的波形、频谱显示与 Match Loudness（Adobe 公开文档）。
  - 播客与对白的降噪、去齿音与响度做法，参考后期制作惯例。
tool_kind: plugin
tool_vendor: Adobe
tool_form: 桌面应用
tool_platforms: [macOS, Windows]
tool_price: 订阅
tool_jobs: [播客, 对白后期, 修复, 音频编辑]
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
Adobe Audition 提供波形编辑、多轨混音、频谱处理和音频后期。它可用于对白、播客、音乐编辑与交付；若任务主要依赖MIDI编曲和虚拟乐器，应先检查它是否满足该工作流，而不是把所有音乐制作都排除在外。

## 能替你做完什么

把一段四十分钟的双人对谈修到可发布，响度对齐平台要求。去掉空调嗡声、键盘敲击与椅子吱呀，同时保住说话的瞬态。把采访里的口水音与过长停顿修顺，剪掉口误而不留接缝。给视频做对白替换与音效铺底，再按场景导出。批量把三十条口播统一响度并导出 MP3。

## 读者前提与学习目标

开始前只需要分清三件事：波形编辑处理单个文件，多轨会话组织对白、音乐与效果，频谱显示让你看见噪声与瞬态。本节提到的分钟数、条数与流程都是起点和示例，用来建立尺度感，不是承诺的固定规格。读完应做到四件事：说清某段素材该在单文件还是多轨里修；说明一次降噪前后要核对什么伪影；把响度测量与交付规范对上；把同一小段素材走完导出与重新打开。本页没有真实带噪录音，修复结论必须在你自己的授权素材上验证。

## 它怎么工作

波形编辑适合处理单个文件，多轨会话组织对白、音乐和效果。Premiere 的序列可发送到 Audition 多轨会话，视频可通过 Dynamic Link 引用；音频修改如何返回，要按所选导出或链接混音流程确认，不能理解为两边所有剪辑与插件都双向实时同步。响度匹配也应先选定交付规范，再核对测量结果。

## 哪里会坑你

- 先验证所需的MIDI、乐器与工程交换方式
- 保存原始素材、会话和可独立打开的音频输出
- 频谱与降噪处理应逐段检查伪影
- 与其他软件交换时核对通道、起点和插件依赖
- 批处理前先试一份，并检查异常素材

```image
{"src":"assets/images/prod-adobe-audition.svg","alt":"Audition（播客与对白后期）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audition: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先备份原始素材，把待修文件复制一份，所有处理都在副本上进行。
2. 在波形视图里标出要处理的区间，逐段试听并记录问题类型：嗡声、敲击、口水音还是停顿。
3. 切到频谱显示定位噪声的特征区域，先做小量降噪，再立刻关掉对比，听瞬态有没有被削平。
4. 用去齿音与剪辑处理口水音和口误，接缝处前后各留一点余量，再单独听接缝。
5. 在多轨会话里把对白、音乐与效果分轨，确认总线结构，再决定处理放在哪一层。
6. 先选定交付规范，再用 Match Loudness 对齐响度，核对测量结果而不是凭响亮程度判断。
7. 导出一小段，重新导入并核对格式、通道与起点，确认没有插件依赖丢失。
8. 批处理前先拿一条素材试跑，检查异常项，再对整批执行。

## 换成什么

选工具时比较实际任务：单文件修复、对白剪辑、多轨混音还是工程协作。把同一小段素材走完导入、处理、导出和重新打开，核对格式与交接成本，比直接按品牌判断谁更专业更可靠。

## 具体案例

本页四条实例都是音符、谱面或声部参照，并不带原始录音的嘶声、气口或机械噪声，因此不能直接当作降噪演示来听。可核查的做法是：用 atepp-001111 的钢琴转写音符确认后期工程里 MIDI 与音频各自的位置，用 cyberhymnal-000003 的管风琴旋律参照核对频谱上谐波与噪声的区别，用 mutopia-000001 的人声与钢琴声部确认多轨会话里声部如何摆放，用 openscore-000005 的强弱参照了解动态处理前要先定目标。随后换成一段你自己取得授权、带空调噪声的真实对白，按上面的步骤走完修复到导出；每段结论都以你实际听到的为准。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 降噪后说话发闷、瞬态变钝 | 降噪量过大或频段选错 | 退回小量，关掉前后对比，只改一个参数 |
| 频谱上像噪声的声音被一起削掉 | 把乐音谐波当噪声 | 换一段素材定位，逐段检查伪影 |
| 剪口能听出接缝 | 剪辑点贴得太紧、没有留余量 | 在接缝两侧留一点 room tone，再单独听 |
| 导出后重新打开位置不对 | 通道、起点或格式不一致 | 核对时间原点、采样率与声道数 |
| 两条软件里的修改没有同时出现 | 把导出或链接混音当成双向实时同步 | 按所选流程确认音频如何返回 |
| 批量里某几条结果异常 | 素材本身动态或噪声不同 | 先试一条，挑出异常素材单独处理 |
| 换机器后插件失效 | 会话依赖外部插件 | 保存原始素材、会话与可独立打开的音频输出 |

## 先学三件事

先学频谱显示与降噪、Match Loudness、多轨会话的总线。读这里的音频修复、播客片头、响度标准与真峰值，用一段带空调噪声的对白走完修复到导出。

```audiolab
{"type":"instrument","gm":"Voice Oohs","synth":"vocal","phrase":["C4","D4","E4","G4"],"label":"旋律与衰减素材","label_en":"Melody-and-decay material","hint":"合成音色没有原录音的气口、磁带嘶声或机械噪声。修复演示需要真实且获授权的带噪音频。","hint_en":"The synthesized timbre contains no original-recording breaths, tape hiss or mechanical noise. Restoration examples need real, authorised noisy audio."}
```
## 练习与验收标准

练习一：取一段带空调噪声的授权对白，做一次小量降噪并写出前后对比。验收标准是能说清瞬态有没有被削平，而不是只报告降噪档位。

练习二：在 mutopia-000001 的声部参照上搭一个多轨会话，确定处理放在哪一层。验收标准是能画出总线结构，并说明为什么不在总线上做全部处理。

练习三：选定一个交付规范，用 Match Loudness 对齐一段对白并核对测量结果。验收标准是能说明响度与响亮的区别，且导出后重新打开测量一致。

练习四：拿一条素材走完导入、处理、导出与重新打开四个环节。验收标准是能列出格式、通道与起点三项核对结果，并说明缺了哪一项会怎样影响交接。

## 相关条目

进一步对照：[[glossary:de-esser]]、[[glossary:noise-floor]]、[[glossary:signal-to-noise]]。
:::

::: en
Adobe Audition provides waveform editing, multitrack mixing, spectral tools and audio post-production. It can support dialogue, podcasts, music editing and delivery. For MIDI sequencing and virtual instruments, check workflow support rather than assuming all music production is outside its role.

```image
{"src":"assets/images/prod-adobe-audition-en.svg","alt":"Audition（播客与对白后期）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audition: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What it finishes for you

Clean a forty-minute two-person interview until it is publishable, with loudness matched to the platform. Remove air-conditioning hum, keyboard clicks and chair creaks while keeping speech transients. Smooth mouth noise and long pauses, and cut fluffs without audible seams. Replace dialogue and lay sound effects under picture, then export per scene. Batch thirty voice spots to one loudness target and export MP3.

## Prerequisites and learning goals

Before starting, separate three things: waveform editing works on a single file, a multitrack session organises dialogue, music and effects, and the spectrogram shows noise and transients. The minute counts, spot counts and workflows here are starting points and examples for scale, not guaranteed specifications. By the end you should be able to do four things: say whether a clip belongs in single-file editing or multitrack; state what to check for artefacts after denoising; match a loudness measurement to a delivery spec; and take one short passage through export and reopening. This page contains no real noisy recording, so any restoration conclusion must be verified on your own authorised material.

## How it works

Waveform editing handles individual files; multitrack sessions organise dialogue, music and effects. Premiere sequences can be sent to Audition, with video referenced through Dynamic Link. Confirm how audio returns through the selected export or linked-mix workflow rather than assuming all edits and plug-ins synchronise bidirectionally. Choose a delivery specification before loudness matching and verify the measurements.

## Where it bites

- Verify required MIDI, instrument and session-exchange workflows first
- Preserve source media, sessions and independently readable audio exports
- Check spectral and denoising artifacts section by section
- Confirm channels, time origin and plug-in dependencies when exchanging
- Test one file before batch processing and inspect outliers

## Executable steps

1. Back up the source and work on a copy; every process happens on the copy.
2. Mark the passage in waveform view and note the problem type section by section: hum, clicks, mouth noise or a long pause.
3. Switch to the spectrogram to locate the noise, apply a small reduction, then switch it off again and hear whether transients were blunted.
4. Use de-essing and editing for mouth noise and fluffs, leaving a little margin on each side of a cut, then listen to the seam alone.
5. In a multitrack session, separate dialogue, music and effects, confirm the bus structure, and decide at which layer to process.
6. Choose a delivery specification first, then match loudness and verify the measurement rather than judging by perceived loudness.
7. Export a short passage, reimport it, and check format, channels and time origin so no plug-in dependency has been lost.
8. Test one file before a batch run, inspect outliers, then process the whole batch.

## What to swap in

Compare tools for the actual task: file restoration, dialogue editing, multitrack mixing or collaboration. Run one small asset through import, processing, export and reopening, checking format and handoff cost rather than ranking professionalism by brand.

## A concrete case

All four instances on this page are note, score or part references; they carry no original-recording hiss, breaths or mechanical noise, so they cannot serve directly as denoising demonstrations. A verifiable approach is this: use the piano-to-MIDI notes of atepp-001111 to confirm where MIDI and audio sit in a post session; use the organ-melody reference of cyberhymnal-000003 to compare harmonics with noise in the spectrogram; use the scored voice-and-piano parts of mutopia-000001 to see how parts are arranged across a multitrack session; and use the dynamics reference of openscore-000005 to understand why a target must be set before dynamic processing. Then switch to a real, authorised dialogue clip with air-conditioning noise and work through the steps above; every conclusion rests on what you actually hear.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Speech turns dull after denoising and transients flatten | Too much reduction or the wrong band | Back off, A/B with the process off, and change one parameter |
| Musical harmonics are removed with the noise | A tone was mistaken for noise | Locate on a different passage and inspect artefacts section by section |
| A cut is audible | The edit is too tight with no margin | Leave a little room tone on both sides and listen to the seam alone |
| Position is wrong after reopening | Channel, time origin or format mismatch | Check time origin, sample rate and channel count |
| Edits do not appear in both applications | Export or linked mix was read as live two-way sync | Confirm how audio returns through the chosen workflow |
| A few batch items come out wrong | Their dynamics or noise differ from the rest | Trial one file first and process outliers separately |
| Plug-ins fail on another machine | The session depends on external plug-ins | Keep source media, the session and independently readable audio exports |

## First three things

The spectral display and noise reduction, Match Loudness, and bus structure in a multitrack session. Then read Audio Restoration, A Podcast Intro, and Loudness Standards and True Peak, and take one dialogue clip with air-conditioning noise from repair to export.

```audiolab
{"type":"instrument","gm":"Voice Oohs","synth":"vocal","phrase":["C4","D4","E4","G4"],"label":"Melody-and-decay material","label_en":"Melody-and-decay material","hint":"The synthesized timbre contains no original-recording breaths, tape hiss or mechanical noise. Restoration examples need real, authorised noisy audio.","hint_en":"The synthesized timbre contains no original-recording breaths, tape hiss or mechanical noise. Restoration examples need real, authorised noisy audio."}
```
## Exercises and acceptance criteria

Exercise one: take one authorised dialogue clip with air-conditioning noise, make a small reduction, and write the before/after comparison. The acceptance criterion is stating whether transients were blunted, not merely reporting a control setting.

Exercise two: build a multitrack session around the part reference of mutopia-000001 and decide where processing belongs. The acceptance criterion is drawing the bus structure and explaining why not everything is processed on the master.

Exercise three: choose a delivery spec, match the loudness of one dialogue passage, and verify the measurement. The acceptance criterion is explaining loudness versus perceived loudness and getting the same measurement after export and reopening.

Exercise four: take one asset through import, processing, export and reopening. The acceptance criterion is listing the checks for format, channels and time origin and stating what breaks when one is missing.

## Related entries

See also: [[glossary:de-esser]], [[glossary:noise-floor]], [[glossary:signal-to-noise]].
:::
