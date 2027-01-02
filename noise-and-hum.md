---
id: noise-and-hum
site: prod
cat: A4
title: 噪声与哼声
title_en: Noise and Hum
summary: 先区分宽带嘶声、工频及谐波，再逐段排查环境、电路与连接。
summary_en: Distinguish broadband hiss from mains-frequency components, then isolate environmental, circuit and connection causes.
level: standard
tags: [录音, 噪声, 接地]
tags_en: [recording, noise, grounding]
alias: [底噪, 哼声, 交流声, 嘶声, hum, hiss, noise]
links:
  - "[[glossary:noise-floor]]"
  - "[[glossary:signal-to-noise]]"
  - "[[instrument:organ]]"
instances:
  - cyberhymnal-001740 | 管风琴持续和弦可作背景素材；排查哼声需另录实际设备的静音与有声片段 | Sustained organ chords offer background material; diagnose hum with separate recordings of actual silent and active equipment
  - mutopia-000848 | 弱奏吉他可用于设计信号与底噪的混合练习，噪声需另行加入并记录电平 | Soft guitar can support signal/noise mixing practice; add noise separately and log its level
  - openscore-000667 | 声乐与伴奏可作降噪练习的音乐底稿，不能据 MIDI 判断房间噪声或电流声 | Voice and accompaniment provide a musical base for denoising practice, not evidence of room or electrical noise in the MIDI
sources:
  - Ballou, Handbook for Sound Engineers, grounding and shielding chapters
  - AES Convention paper on hum, ground loops and balanced interconnection
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题

嘶声、窄带嗡声、无线干扰和房间杂声可有不同来源。先看它是否随输入增益、线缆或设备连接变化，再判断应处理环境、布线、供电还是音频文件，不能只凭音色确定原因。

## 信号链

模拟电子噪声、话筒自噪声与环境声会随增益链一起进入录音。50或60 Hz及其谐波可能与供电或地环路有关，也可能来自电磁感应和机械振动。用频谱确认频率，逐段改变连接定位来源，不要把所有嗡声都诊断为地环路。

频率只是线索：50或60 Hz附近的峰可能来自供电，也可能来自灯光、变压器或机械振动，单看频谱不能定因。把增益推高时，模拟电子噪声与话筒自噪声会一起变大，而房间杂声在增益不变时也存在。逐级改变连接，是为了看噪声在哪一段出现或消失；只有当某一次改变让噪声跟着变化，才能把原因缩小到那一段。

## 摆位与参数

先降低监听音量，再按设备手册依次检查信号线、输入模式与增益。用已知良好的平衡线或隔离器验证音频路径，线缆布局远离强干扰源。不得通过断开电源保护地线来消嗡；涉及供电故障时应由合适人员处理。需要后期去嗡时先测频率，并保存未处理录音。

降低监听音量是第一步，因为切换与插拔时的瞬时冲击可能伤耳。用已知良好的平衡线或隔离器替换，是验证音频路径最直接的方法；线缆远离强干扰源，是为了减少感应。不能用断开保护地线来消嗡，这既危险又掩盖故障；供电问题应由合适人员处理。后期去嗡前先测频率，并保存未处理录音，否则无法回头检查是否损伤了有用低频。

```audiolab
{"type":"instrument","gm":"Contrabass","synth":"bowed","phrase":["G1","G1"],"label":"G1 音高参照","label_en":"A G1 pitch reference","hint":"G1约49 Hz，可帮助定位50 Hz附近；这段是低音乐器音，不是实际市电哼声，60 Hz及谐波需另测。","hint_en":"G1 is about 49 Hz, near 50 Hz. This is a bass-instrument tone, not recorded mains hum; measure 60 Hz and harmonics separately."}
```

```image
{"src":"assets/images/prod-noise-and-hum.svg","alt":"噪声与哼声的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Noise and Hum: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 降低监听音量，再录一段安静输入与一段实际演奏，保存两份原始文件。
2. 用频谱确认噪声是宽带嘶声还是某个频率及其谐波，记录峰的位置。
3. 改变输入增益，比较噪声是否随之变大，区分增益链噪声与环境声。
4. 按设备手册依次检查信号线、输入模式与增益设置，每次只改一项。
5. 用已知良好的平衡线或隔离器替换，确认噪声是否消失或改变。
6. 把线缆远离强干扰源，重新录一段安静输入比较。
7. 若怀疑供电问题，交由合适人员处理，不断开保护地线。
8. 需要后期去嗡时按测得的频率处理，并确认有用低频没有被一起削掉。

## 听什么

记录安静输入与实际演奏两种状态，保持监听在安全范围，比较噪声是否随输入增益或某个连接改变。切换设备或插拔时先静音，避免瞬时冲击。最后检查修复是否损伤了有用低频，而非只看嗡声是否变小。

安静输入能告诉你环境里有什么，实际演奏能告诉你噪声是否影响素材。两种状态都要在安全音量下录，因为切换与插拔的瞬间可能很响。比较时要一次只改一个变量，否则无法知道是增益还是线缆起了作用。最后一步最容易被忽略：嗡声变小不代表修复成功，如果贝斯与底鼓也一起没了，代价可能更大。

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 嗡声随增益一起变大 | 增益链噪声或话筒自噪声 | 降低增益，记录噪声电平再判断 |
| 频谱有峰但换线不变 | 环境或机械振动，不是连接问题 | 检查房间与设备摆放，再测一次 |
| 插拔瞬间出现冲击声 | 切换时没有静音 | 先静音再切换，保持监听在安全范围 |
| 用断开保护地线消掉了嗡声 | 掩盖了供电故障，且有安全风险 | 恢复保护地线，交由合适人员处理 |
| 去嗡后贝斯也变薄 | 处理频率覆盖了有用低频 | 按实测频率收窄处理，对照原始文件 |
| 换参考曲后判断相反 | 用 MIDI 推断了房间噪声 | 另录实际设备的静音片段再判断 |

## 常见误解

- 噪声大不一定需要更换话筒
- 降噪和去嗡不能修复所有供电或布线故障
- 频谱峰值只是定位线索，不是单一成因的证明
- 保留测试条件和原始文件，便于重复排查

## 相关条目

进一步对照：[[glossary:noise-floor]]、[[glossary:signal-to-noise]]、[[instrument:organ]]。
:::

::: en
```image
{"src":"assets/images/prod-noise-and-hum-en.svg","alt":"噪声与哼声的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Noise and Hum: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Hiss, narrow-band hum, radio interference and room noise have different possible sources. Check changes with gain, cables and connections before choosing environmental, wiring, power or file processing; sound alone does not identify the cause.

## Signal chain

Electronic noise, microphone self-noise and environment enter through the gain chain. Mains-frequency hum and harmonics may involve power or ground loops, but also magnetic induction or mechanical vibration. Identify frequencies and change connections stage by stage rather than diagnosing every hum as a ground loop.

Frequency is only a clue: a peak near 50 or 60 hertz may come from power, lighting, a transformer or machinery, and the spectrum alone cannot decide. Raising gain grows analogue electronic noise and microphone self-noise, while room noise remains even when gain is unchanged. Changing connections one stage at a time shows where noise appears or disappears; only when a change makes the noise follow does the cause narrow to that stage.

## Placement and settings

Lower monitoring before checking cables, input mode and gain according to manuals. Test the audio path with known-good balanced connections or suitable isolation, away from strong interference. Do not defeat protective mains earth to remove hum; power faults need qualified attention. Measure frequencies before later de-hum and preserve the original.

Lowering the monitoring level comes first because switching and patching can produce painful transients. Replacing with a known-good balanced cable or isolator is the most direct way to verify the audio path, and routing cables away from strong interference reduces induction. Protective earth must not be lifted to remove hum; that is dangerous and hides a fault, and power issues need qualified attention. Measure frequencies before de-humming and keep the untreated file, or you cannot check later whether useful bass was lost.

```audiolab
{"type":"instrument","gm":"Contrabass","synth":"bowed","phrase":["G1","G1"],"label":"A G1 pitch reference","label_en":"A G1 pitch reference","hint":"G1 is about 49 Hz, near 50 Hz. This is a bass-instrument tone, not recorded mains hum; measure 60 Hz and harmonics separately.","hint_en":"G1 is about 49 Hz, near 50 Hz. This is a bass-instrument tone, not recorded mains hum; measure 60 Hz and harmonics separately."}
```

## Walkthrough

1. Lower the monitoring level, record a quiet input and a real performance, and save both originals.
2. Use a spectrum to tell broadband hiss from a frequency and its harmonics, then log the peaks.
3. Change input gain and note whether the noise grows, separating gain-chain noise from room sound.
4. Check signal cables, input mode and gain settings against the manual, changing one item at a time.
5. Substitute a known-good balanced cable or isolator and see whether the noise disappears or changes.
6. Route cables away from strong interference and record another quiet input to compare.
7. If power is suspected, hand it to qualified personnel and never lift protective earth.
8. If de-humming is needed, treat the measured frequency and confirm useful bass is not removed as well.

## What to listen for

Record quiet input and performance at safe monitoring levels, noting noise changes with gain or a connection. Mute before switching or connecting equipment to avoid transients. Finally check whether a repair removed wanted bass rather than judging only hum reduction.

Quiet input tells you what is in the room; a performance tells you whether noise affects the material. Both must be recorded at safe levels because switching and patching can be loud. Compare by changing one variable at a time, or you cannot tell whether gain or cable made the difference. The last step is the easiest to skip: less hum does not mean a successful repair if the bass and kick went with it.

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Hum grows with gain | Gain-chain noise or microphone self-noise | Lower gain and log the noise level before judging |
| A spectral peak but changing cables does nothing | Environment or mechanical vibration, not a connection | Inspect the room and equipment placement, then measure again |
| A transient when patching | No mute before switching | Mute before switching and keep monitoring at a safe level |
| Hum vanished after lifting protective earth | A power fault hidden, with a safety risk | Restore protective earth and hand it to qualified personnel |
| Bass became thin after de-humming | Treatment covered useful low frequencies | Narrow the treatment to the measured frequency and compare with the original |
| Judgement reverses after changing reference | Room noise inferred from MIDI | Record a silent passage from the actual equipment and decide again |

## Common misconceptions

- Noise does not automatically call for a new microphone
- Denoising/de-hum cannot repair every wiring or power fault
- Spectral peaks are clues, not proof of one cause
- Preserve test conditions and originals for repeatable diagnosis

## Exercises and acceptance criteria

Exercise one: record a quiet input and a performance, then use a spectrum to tell hiss from mains hum. The acceptance criterion is explaining why a peak's position is only a clue and why not every hum is a ground loop.

Exercise two: change gain and connections one at a time following the executable steps and log each change. The acceptance criterion is naming where noise appeared or disappeared and changing only one variable at a time.

Exercise three: design a signal/noise mixing exercise and compare before and after. The acceptance criterion is judging whether hum decreased and whether useful bass was damaged as well.

Exercise four: write a short instruction on why protective earth must not be lifted. The acceptance criterion is stating the risk and who should handle a power fault.

### Related entries

See also: [[glossary:noise-floor]], [[glossary:signal-to-noise]], [[instrument:organ]].
:::
