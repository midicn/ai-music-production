---
id: job-live-set
site: prod
cat: D
order: 7
title: 电子现场
title_en: An Electronic Live Set
summary: 把电子现场的准备、冗余与响度做成可执行的清单。
summary_en: Prepare an electronic live set with printed audio, tested redundancy and a loudness plan that survives the room.
level: core
tags: [流程, 现场, 电子, 冗余]
tags_en: [workflow, live, electronic, redundancy]
alias: [电子现场, live set, 现场演出, 演出准备]
links:
  - "[[glossary:headroom]]"
  - "[[instrument:polysynth]]"
instances:
  - groove-000010 | 两分多钟的放克鼓型，可听一段律动怎样靠细微变化维持长度，是现场素材的参照
  - groove-000011 | 三分半的同速律动，适合练长段落的能量管理
  - oga-000089 | 一分多钟的循环曲，结构稳定，可参考现场如何留出切换空间
  - giantmidi-008518 | 五十秒的电子音乐练习，音色与织体偏电子，可对照现场音色的层次
sources:
  - 现场演出的工程准备、备份与试场做法；现场演出惯例是主要依据。
  - 主输出余量、真峰值与限制器的用法——依据来自现场扩声惯例。
tool_kind: guide
tool_vendor: —
tool_form: 流程
tool_platforms: [通用]
tool_price: 不适用
tool_jobs: [流程]
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 你要交的是什么

一场 30–45 分钟的电子现场：一套能在场地里跑完的工程、可独立播放的备份，以及一份给场地方的输出清单。场地方要的是能直接进调音台的信号，不是你的工程文件。交立体声主输出与分轨备份，48 kHz、24 bit；所有素材提前打印成音频，不依赖只装在你这台电脑上的插件。另附节目单、每首的起始场景、调性与响度目标。

## 三步走

先搭模板：主输出链、限制器、提示轨、节拍器与备用通道，固定采样率与缓冲区。第二步把每首整理成场景：前奏、主段、breakdown、回到主段，标好切换点；能打印的打印，不能打印的写清插件与预设；每首的结尾写成可循环的尾段，超时也能自然收。第三步试场：在场地的系统上放一遍，检查低频、相位与响度，留 6 dB 余量，再演练一次断电与换机。

## 用到的工具与页面

DAW 或现场宿主、控制器与限制器就够；这里的工程模板与响度表两页先读。别把限制器当音色，它只防削波。备份用另一台电脑加一个装满 WAV 的 U 盘，U 盘里的版本不依赖任何插件。带一副熟悉的耳机，场地监听不可信时用它核对。演出前把电脑的睡眠、通知与自动更新全部关掉，再把输出电平表调到能一眼看见的位置。

## 验收标准

整套节目能连续播放 30 分钟以上，没有空白；限制器前留 6 dB 余量，主输出峰值不超过 -1 dBTP；每首的切换点在节拍上；备份设备能在五分钟内接管；场地系统上低频不糊、相位不空；节目单与实际播放顺序一致；从第一首到最后一首，手不用离开控制器超过十秒；断电后能从头恢复。

```audiolab
{"type":"rhythm","sig":"4/4","bpm":128,"pattern":"q q q q","cycles":2,"label":"四拍循环能不能一直推","label_en":"Can a four-on-the-floor loop keep pushing","hint":"听第二遍，若没有新的层进来，现场就会平","hint_en":"Hear the second pass; without a new layer entering, the room goes flat"}
```

## 常见返工原因

工程依赖没装的插件，到场打开是静音；只带一台电脑，没有备份；限制器拉得太狠，鼓点没有起伏；采样率设错，速度整体偏；没有试场，低频在俱乐部里翻倍；节目单与工程不一致，台上找不到下一首；没给场地方输出清单，调音台找不到你的通道；把笔记本的自动更新留在演出时段。

## 读者前提与学习目标：这是什么

前提：你能把一首曲子拆成可切换的场景，知道限制器、真峰值与备援的含义。学完要能用一张演出清单判断电子现场是否可交付：素材全部打印成音频、切换点落在节拍上、备份能五分钟内接管。下文的分贝、分钟与采样率都是起点，具体值按场地调整。四要素对应四件事：是什么指现场交付的准备流程，为什么指场地系统与冗余的约束，怎么听出来靠本页 audiolab，哪里容易错在末尾表里逐条排查。

## 为什么这些判据成立

场地方要的是能直接进调音台的信号，不是工程文件；所以所有素材提前打印成音频，不依赖只装在这台电脑上的插件。主输出与分轨备份、48 kHz、24 bit，加上节目单与每首起始场景、调性、响度目标，构成可交接的一套。限制器只防削波，不是音色工具；限制器前留 6 dB 余量、主输出峰值不超过 -1 dBTP，是为了应对场地系统的增益变化。模板固定采样率与缓冲区，避免速度整体偏。试场时在场地上放一遍，检查低频、相位与响度，是因为俱乐部里低频会翻倍。演练断电与换机，是因为备份只有在能接管时才有意义。

```image
{"src":"assets/images/prod-job-live-set.svg","alt":"电子现场的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for An Electronic Live Set: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先搭模板：主输出链、限制器、提示轨、节拍器与备用通道，固定采样率与缓冲区。
2. 把每首整理成场景：前奏、主段、breakdown、回到主段，标好切换点；能打印的打印，不能打印的写清插件与预设。
3. 每首结尾写成可循环尾段，超时也能自然收；切换点落在节拍上。
4. 试场：在场地的系统上放一遍，检查低频、相位与响度，留 6 dB 余量。
5. 演练断电与换机：备份另一台电脑加装满 WAV 的 U 盘，U 盘版本不依赖任何插件，五分钟内接管。
6. 听本页 audiolab 的四拍循环，听第二遍有没有新的层进来；若没有，现场就会平。

## 具体案例

示例一：模板与场景。起点写法是每首拆成四段并标切换点，前奏进主段时加一层打击，breakdown 撤掉低频，回到主段时恢复。示例二：试场发现低频翻倍。起点做法是把场地系统上的低频减一档，而不是改工程里的混音；记录场地设置。示例三：断电演练。主机关机后，备用电脑加 U 盘在五分钟内接上，从第一首的起始场景继续。三例的共同点是：可打印就打印，可演练就演练，交接只靠信号。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 到场打开是静音 | 工程依赖没装的插件 | 起点：全部打印成音频 |
| 没有备份 | 只带一台电脑 | 起点：备用电脑加 U 盘 |
| 鼓点没有起伏 | 限制器拉得太狠 | 起点：限制器前留 6 dB 余量 |
| 速度整体偏 | 采样率设错 | 起点：模板固定采样率与缓冲区 |
| 俱乐部低频翻倍 | 没有试场 | 起点：场地系统上放一遍并记录设置 |
| 台上找不到下一首 | 节目单与工程不一致 | 起点：节目单写清每首起始场景 |

## 练习与验收标准

练习一：把一套节目拆成场景表，标出每首的切换点与尾段。验收：切换点都落在节拍上，尾段可循环。练习二：写一页交接清单，包括主输出、分轨、节目单与响度目标。验收：场地方照单能直接接线。练习三：做一次断电演练并记录接管时间。验收：五分钟内从第一首恢复。三项全过，才说明你把电子现场当成了一张可核查的演出清单。

## 相关条目

进一步对照：[[glossary:headroom]]、[[instrument:polysynth]]。
:::

::: en

```image
{"src":"assets/images/prod-job-live-set-en.svg","alt":"电子现场的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for An Electronic Live Set: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What you have to hand over

A thirty-to-forty-five-minute electronic live set: a session that runs in the venue, an independent playback backup, and an output list for the venue. Deliver a stereo master output and stem backups at 48 kHz and 24 bit. Print every part to audio in advance; do not depend on plug-ins installed only on your laptop. Add a setlist, the opening scene of each track, keys and loudness targets.

## Three steps

Build a template first: master chain, limiter, cue track, click and a spare channel, with fixed sample rate and buffer. Second, turn each track into scenes: intro, main, breakdown, return, with switch points marked. Print what can be printed; for what cannot, write down the plug-in and preset. Third, test in the room: play the set through the venue system, check low end, phase and loudness, leave 6 dB of headroom, then rehearse a power cut and a machine swap.

## Tools and pages

A DAW or live host, a controller and a limiter are enough. Read the site pages Session Templates and Loudness Metering first. Do not treat the limiter as a sound; it only prevents clipping. Back up on a second computer plus a USB drive full of WAV files, and make the USB version free of plug-ins. Before doors, disable sleep, notifications and automatic updates, and place the output meter where you can see it at a glance.

## Acceptance checks

The set plays continuously for at least thirty minutes with no silence. Leave 6 dB before the limiter; master peaks stay below -1 dBTP. Every switch lands on a beat. The backup can take over within five minutes. Low end is not muddy and phase is not hollow in the venue. The setlist matches the running order. After a power cut, the set can restart from the top.

```audiolab
{"type":"rhythm","sig":"4/4","bpm":128,"pattern":"q q q q","cycles":2,"label":"四拍循环能不能一直推","label_en":"Can a four-on-the-floor loop keep pushing","hint":"听第二遍，若没有新的层进来，现场就会平","hint_en":"Hear the second pass; without a new layer entering, the room goes flat"}
```

## Why work gets sent back

The session needs a plug-in that is not installed and opens silent. Only one laptop is brought, with no backup. The limiter is pushed so hard that the drums lose their shape. The sample rate is wrong and the whole set runs at the wrong speed. Nobody tested in the room and the bass doubles in the club. The setlist and the session disagree and the next track cannot be found. Automatic updates are left scheduled during the show.

## Prerequisites and learning goals: what this is

You can break a track into switchable scenes and you know what a limiter, true peak and redundancy mean. By the end you should use one show checklist to judge whether an electronic live set is deliverable: every part printed to audio, switch points on the beat, and a backup that takes over in five minutes. Decibels, minutes and sample rates below are starting points; set them to the venue. The four signals map to four questions: what the preparation path is, why the venue system and redundancy constrain it, how to hear it in the audiolab, and where it goes wrong in the table at the end.

## Why these criteria hold

The venue wants a signal it can send straight to the desk, not your session file; so print every part to audio in advance and do not depend on plug-ins installed only on your laptop. A stereo master and stem backups at 48 kHz and 24 bit, with a setlist, each track's opening scene, keys and loudness targets, form a handover package. The limiter only prevents clipping, it is not a sound; 6 dB before it and a master peak below -1 dBTP absorb gain changes in the venue system. A fixed sample rate and buffer in the template keep the whole set at the right speed. Testing in the room means hearing the set through the venue system, because bass doubles in a club. Rehearse a power cut and a machine swap, because a backup only matters if it can take over.

## Executable steps: how to hear it

1. Build a template first: master chain, limiter, cue track, click and a spare channel, with sample rate and buffer fixed.
2. Turn each track into scenes: intro, main, breakdown, return, with switch points marked; print what can be printed and write down plug-ins and presets for the rest.
3. Write a loopable tail for every track so an overrun still closes naturally, with switch points on the beat.
4. Test in the room: play the set through the venue system and check low end, phase and loudness, leaving 6 dB of headroom.
5. Rehearse a power cut and a machine swap: back up on a second computer plus a USB drive full of WAV files with no plug-in dependency, taking over within five minutes.
6. Hear the audiolab's four-on-the-floor loop: listen to the second pass for a new layer, because without one the room goes flat.

## A concrete case

Case one, template and scenes. Starting point: split each track into four scenes with marked switch points; add a percussion layer entering the main section, pull the low end in the breakdown and restore it on the return. Case two, bass doubling in the room. Starting point: pull the low end down a notch on the venue system rather than rewriting the mix, and record the setting. Case three, a power-cut rehearsal. With the main machine off, the backup computer and USB drive take over within five minutes and resume from the opening scene of the first track. All three share one rule: print what can be printed, rehearse what can be rehearsed, and hand over only signal.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Session opens silent at the venue | Uninstalled plug-in dependency | Starting point: print everything to audio |
| No backup | Only one laptop brought | Starting point: second computer plus a WAV drive |
| Drums lose their shape | Limiter pushed too hard | Starting point: leave 6 dB ahead of it |
| Whole set runs at the wrong speed | Sample rate set wrong | Starting point: fix rate and buffer in the template |
| Bass doubles in the club | No room test | Starting point: play through the venue system and log the settings |
| Next track cannot be found | Setlist and session disagree | Starting point: list the opening scene of each track |

## Exercises and acceptance criteria

Exercise one: split a set into a scene table with a switch point and a tail for each track. Pass: all switch points fall on beats and tails loop. Exercise two: write a one-page handover list with master, stems, setlist and loudness targets. Pass: the venue can wire from the list alone. Exercise three: run a power-cut rehearsal and log the takeover time. Pass: the first track resumes within five minutes. Pass all three and you are reading a live set as a checkable show checklist.

## Related entries

See also: [[glossary:headroom]], [[instrument:polysynth]].
:::
