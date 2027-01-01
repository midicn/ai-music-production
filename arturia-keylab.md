---
id: arturia-keylab
site: prod
cat: C
order: 39
title: Arturia KeyLab
title_en: Arturia KeyLab
summary: 带旋钮、推子与打击垫的 MIDI 键盘，配软音源好用，手感与真钢琴是两回事。
summary_en: A MIDI keyboard with knobs, faders and pads that works well with software instruments — its feel is not a piano's.
level: standard
tags: [MIDI 键盘, 控制器, 编曲, 软音源]
tags_en: [MIDI keyboard, controller, arranging, software instruments]
alias: [KeyLab, Arturia, 键盘, MIDI 控制器, Analog Lab]
tool_kind: hardware
tool_vendor: Arturia
tool_form: 硬件
tool_platforms: [macOS, Windows]
tool_price: 硬件
tool_jobs: [编曲, 演奏录入, 声音设计]
links:
  - "[[instrument:midi-controller]]"
  - "[[instrument:virtual-instruments]]"
  - "[[glossary:velocity]]"
instances:
  - wikifonia-000225 | 一首慢歌的旋律与和弦，用键盘铺垫最直接，力度层次决定伴奏是否死板
  - giantmidi-003673 | 钢琴独奏曲，用键盘录入时要靠力度与踏板才能接近真实演奏
  - oga-000004 | 游戏配乐的战斗段，合成器声部与鼓垫一起用，正好检验控制器的分工
  - mutopia-000046 | 四声部和声，用键盘弹进 DAW 再分轨，比鼠标点音符快得多
sources:
  - 厂商公开的键盘规格、控制器数量与随附软件说明——依据来自官方页面。
  - MIDI 力度、触后与控制器映射的通识，对照 MIDI 规范整理。
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 能替你做完什么

把钢琴、电钢与合成器声部弹进 DAW，不必用鼠标点音符。用旋钮与推子实时抓插件参数，做自动化时手上有感觉。用打击垫打鼓或触发片段，现场也能用。一键切换软音源预设，写歌时不必停下来找音色。用随附的软件音源先做出小样，再决定要不要买更贵的库。用琴键录入弦乐与管乐的旋律，再用控制器画表情。

## 读者前提与学习目标

开始前只需要分清两件事：键盘发的是 MIDI 数据，声音来自电脑里的软音源；手感、力度曲线与宿主映射是三个独立的变量。本节提到的通道、曲线与缓冲数字都是起点和示例，用来建立尺度感，不是固定规格。读完应做到四件事：说清施力与声音明暗之间经过了哪一层映射；用一条推子完成一次自动化；判断某个功能在不在你手上这台机器上；把延迟问题与键盘问题分开。你不需要先学完 MIDI 规范，只要知道音符、力度与控制变化是三种消息就够。

## 它怎么工作

键盘把按键、力度、触后与控制器变化编码成 MIDI 消息，经 USB 送进电脑，本身不发声。旋钮与推子可以映射到任意插件参数，映射关系存在控制软件里，也可以跟着工程走。打击垫发送音符或控制变化，部分型号还能输出电压信号去控制模块合成器。与主流 DAW 的集成靠脚本，走的是通用的控制协议，不是深度定制。这些脚本由厂商维护，系统升级后要跟着更新。

## 哪里会坑你

- 手感是半配重，弹钢琴声部时和真琴差得远，快速重复音与踏板细节会露馅。
- 触后与部分控制只在高端型号上有，买之前确认，别按图片猜。
- DAW 集成只覆盖主流几家，冷门宿主只能退回通用映射。
- 经集线器连接时偶发断连，录音中途掉线会留下半截音符。
- 随附软件要注册与授权，换电脑时要重新激活。
- 它不是音频接口，也不解决延迟；监听延迟仍取决于声卡与缓冲。
- 八十八键版本仍然不是击弦机，练琴不能靠它。

```image
{"src":"assets/images/prod-arturia-keylab.svg","alt":"Arturia KeyLab 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Arturia KeyLab: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 用 USB 连接键盘，确认它出现在宿主的 MIDI 输入里，先不要经过集线器。
2. 设定 MIDI 通道，在 DAW 里新建一条轨，弹几个音确认音符与力度都能收到。
3. 在控制软件里试力度曲线，用轻弹与重弹比较软音源音头的明暗变化。
4. 把一个旋钮或推子映射到插件参数，录一段自动化，确认回放时参数确实在动。
5. 用打击垫打一段鼓或触发片段，再试触后；没有反应的功能先查型号是否支持。
6. 检查 DAW 集成脚本是否覆盖你用的宿主，不覆盖就退回通用映射。
7. 录一条短轨并回放，如果音符断半截，先换直连再看系统延迟设置。
8. 最后换一个软音源预设，确认映射跟着工程走，而不是只存在某一台机器里。

## 换成什么

预算更低，Novation Launchkey 与 Akai MPK 系列都能完成同样的活；要更深度的宿主集成，Native Instruments 的键盘与自家软件配合更紧。搭配一台稳定接口与一块表情踏板，演奏表情会立刻好听一截。

## 具体案例

用本页四首实例做一次可核查的录入对照：wikifonia-000225 是一首慢歌的旋律与和弦，用键盘铺垫最直接，力度层次决定伴奏是否死板；giantmidi-003673 是钢琴独奏曲，用键盘录入时要靠力度与踏板才能接近真实演奏，也最容易暴露半配重手感的差距；oga-000004 是游戏配乐的战斗段，合成器声部与鼓垫一起用，正好检验控制器的分工；mutopia-000046 是四声部和声，弹进 DAW 再分轨比鼠标点音符快得多。逐首按上面的步骤试一遍，四首都列在本页实例里，可以在库中回听核查；这里不声称键盘能替代真钢琴的击弦机。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 录音中途音符断半截 | 经集线器连接偶发掉线 | 改直连，再录一条短轨确认 |
| 弹钢琴声部露馅 | 半配重手感与真琴不同 | 改用适配的音色，或换带击弦机的键盘 |
| 触后没有反应 | 该功能只在部分型号上 | 买前查型号，别按图片猜 |
| 宿主里只有通用映射 | 集成脚本不覆盖这个宿主 | 退回通用映射并手动保存映射表 |
| 换电脑后软件要重新激活 | 随附软件需注册与授权 | 提前记好账户并规划迁移 |
| 听起来拖拍 | 把监听延迟当成键盘问题 | 检查声卡与缓冲，不靠键盘解决 |
| 映射换机器后丢失 | 映射只存在本机控制软件里 | 确认映射随工程走，并另存一份备份 |

## 先学三件事

先学三件事：MIDI 通道与映射、力度曲线、DAW 的集成脚本。再练一次用推子写自动化，手感不对就先改曲线。配合读 MIDI 控制器、软音源、力度三条。

```audiolab
{"type":"instrument","gm":"Electric Piano 1","synth":"struck","phrase":["F3","A3","C4","E4","C4","A3","F3"],"label":"键盘弹出的电钢和弦","label_en":"An electric piano chord played on keys","hint":"听力度变化带来的明暗，键盘的力度曲线决定它好不好弹","hint_en":"Listen to how velocity changes the tone; the keybed's velocity curve decides how playable it feels"}
```
## 练习与验收标准

练习一：用 wikifonia-000225 录一条旋律，分别用轻弹与重弹各一遍。验收标准是能说明力度曲线怎么改变音头明暗。

练习二：在 giantmidi-003673 上比较键盘录入与原曲的踏板细节。验收标准是能指出哪一处是手感限制，不把限制当成演奏错误。

练习三：用 oga-000004 把鼓垫与合成器声部分开触发，再录一次自动化。验收标准是推子回放时参数确实变化，且两类触发不串。

练习四：为 mutopia-000046 建一份可换机打开的工程，检查映射是否保留。验收标准是能列出需要重新设置的项与原因。

## 相关条目

进一步对照：[[instrument:midi-controller]]、[[instrument:virtual-instruments]]、[[glossary:velocity]]。
:::

::: en

```image
{"src":"assets/images/prod-arturia-keylab-en.svg","alt":"Arturia KeyLab 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Arturia KeyLab: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What it finishes for you

Play piano, electric piano and synth parts into the DAW instead of clicking notes. Grab plug-in parameters with knobs and faders so automation has a feel under the hand. Hit pads for drums or clip triggering, live as well as in the studio. Switch software presets in one move and keep writing instead of hunting for a sound. Sketch with the bundled instruments before deciding whether to buy a bigger library.

## Prerequisites and learning goals

Before starting, separate two things: the keyboard sends MIDI data and the sound comes from software instruments in the computer; feel, velocity curve and host mapping are three separate variables. The channel, curve and buffer numbers here are starting points and examples for scale, not fixed specifications. By the end you should be able to do four things: say which mapping layer sits between touch and brightness; write one automation pass with a fader; judge whether a feature exists on your own model; and tell a latency problem from a keyboard problem. You do not need the MIDI spec first — knowing that notes, velocity and control changes are three message types is enough.

## How it works

The keyboard encodes keys, velocity, aftertouch and control changes as MIDI over USB and makes no sound itself. Knobs and faders map to any plug-in parameter, with the mapping stored in the control software or carried by the project. Pads send notes or control changes, and some models output control voltage for modular gear. Integration with major DAWs runs on scripts over common control protocols rather than deep custom code.

## Where it bites

- The action is semi-weighted. Piano parts expose the gap, especially fast repeated notes and pedal detail.
- Aftertouch and some controls appear only on the higher models; confirm before buying from a photo.
- DAW integration covers the mainstream few. An unusual host falls back to generic mapping.
- Connections through a hub occasionally drop, and a dropout mid-take leaves half a phrase.
- The pads feel shallow next to a dedicated drum controller, so finger drumming has a ceiling.
- The bundled software needs registration and reactivation when you change computers.
- It is not an audio interface and does not solve latency; monitoring still depends on the interface and buffer. The 88-key version is still not a hammer action and is no practice piano.

## Executable steps

1. Connect over USB, confirm the keyboard appears as a MIDI input, and avoid a hub at first.
2. Set the MIDI channel, create a track in the DAW, play a few notes, and confirm both notes and velocity arrive.
3. Try the velocity curve in the control software and compare attack brightness between soft and hard playing.
4. Map a knob or fader to a plug-in parameter, record a pass of automation, and confirm the parameter moves on playback.
5. Play a drum pattern on the pads or trigger clips, then try aftertouch; check the model before assuming a feature is present.
6. Check whether the DAW integration script covers your host; fall back to generic mapping if not.
7. Record a short take and play it back; if a note breaks off, try a direct connection and then check system latency settings.
8. Finally switch a software preset and confirm mappings travel with the project rather than living only on this machine.

## What to swap in

On a smaller budget the Novation Launchkey and Akai MPK ranges do the same work; for deeper host integration, Native Instruments keyboards pair more tightly with their own software. A stable interface and an expression pedal make performance feel better immediately.

## A concrete case

Use the four instances for a verifiable input comparison: wikifonia-000225 is a slow song's melody and harmony, where keyboard entry is most direct and velocity decides whether the accompaniment sounds stiff; giantmidi-003673 is a piano solo where velocity and pedal are needed to approach a real performance, exposing the gap of a semi-weighted action; oga-000004 is a game-score battle cue where synth parts and drum pads together test how the controls divide work; mutopia-000046 is four-part harmony where playing into the DAW and splitting tracks beats clicking notes. Work through the steps on each; all four are listed in this page's instances and can be re-listened to in the library. This entry does not claim the keyboard replaces a hammer action.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| A note breaks off mid-take | Intermittent drop through a hub | Connect directly and record a short take again |
| Piano parts expose the touch | Semi-weighted action differs from a real piano | Use a suitable patch or a keyboard with a hammer action |
| Aftertouch does nothing | The feature is only on some models | Check the model before buying instead of trusting a photo |
| Only generic mapping appears | The integration script does not cover this host | Fall back to generic mapping and save a mapping sheet |
| Software needs reactivation on another computer | Bundled software needs registration and authorisation | Keep account details and plan the migration |
| Playing feels late | Monitoring latency was read as a keyboard fault | Check the interface and buffer rather than the keyboard |
| Mapping is lost on another machine | It was stored only in local control software | Confirm it travels with the project and keep a backup |

## First three things

Learn MIDI channels and mapping, the velocity curve, and the DAW integration script. Then write one automation pass with a fader. Read the MIDI controller, software instruments and velocity entries alongside this one.

```audiolab
{"type":"instrument","gm":"Electric Piano 1","synth":"struck","phrase":["F3","A3","C4","E4","C4","A3","F3"],"label":"键盘弹出的电钢和弦","label_en":"An electric piano chord played on keys","hint":"听力度变化带来的明暗，键盘的力度曲线决定它好不好弹","hint_en":"Listen to how velocity changes the tone; the keybed's velocity curve decides how playable it feels"}
```
## Exercises and acceptance criteria

Exercise one: record a melody from wikifonia-000225 twice, playing softly and then harder. The acceptance criterion is explaining how the velocity curve changes attack brightness.

Exercise two: compare a keyboard take of giantmidi-003673 with the original's pedal detail. The acceptance criterion is naming which detail is a limit of the touch, not a performance error.

Exercise three: trigger pad and synth parts separately on oga-000004 and record one automation pass. The acceptance criterion is that the parameter moves on playback and the two trigger types do not cross.

Exercise four: prepare a project for mutopia-000046 that opens on another machine and check the mapping. The acceptance criterion is listing what must be reset and why.

## Related entries

See also: [[instrument:midi-controller]], [[instrument:virtual-instruments]], [[glossary:velocity]].
:::
