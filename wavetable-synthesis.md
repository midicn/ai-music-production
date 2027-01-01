---
id: wavetable-synthesis
site: prod
cat: B3
title: 波表合成
title_en: Wavetable Synthesis
summary: 一张单周期波表，让音色在演奏中滑动。
summary_en: A table of single-cycle waves lets the timbre slide while you play.
level: standard
tags: [合成, 波表, 扫描, 数字音色]
tags_en: [synthesis, wavetable, scanning, digital timbre]
alias: [波表合成, 波表, 扫描合成, wavetable, wavetable synthesis]
links:
  - "[[glossary:timbre]]"
  - "[[instrument:wavetable-synthesis]]"
  - "[[instrument:software-synth]]"
  - "[[period:modern]]"
instances:
  - oga-000142 | 场景音乐里主音与铺底多次换色，像波表在不同帧之间移动
  - oga-000116 | 洞穴场景用 charang 主音与金属铺底，音色明暗随段落滑动
  - oga-000163 | 锯齿主音配扫频铺底，适合听同一波形被连续塑形
sources:
  - Curtis Roads, The Computer Music Tutorial.
  - Udo Zölzer, DAFX.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 这件事难在哪

固定波形只能靠滤波器改明暗，能不能让波形本身在演奏中变形？波表合成把单周期波形排成表，让音色滑动。

## 读者前提与学习目标

先分清波表与录音：一段录音记的是几秒的时间，一张波表记的是一串单周期。知道这个区别，就能理解为什么波表不用拉长也能变音。读完应做到四件事：说清一帧与位置参数各指什么；判断一段音色的变化是连续滑动还是跳帧；用 LFO、包络或力度推动位置做出可听的变化；识别高音区混叠并知道该找哪个设置。本节提到的八小节与扫描幅度都是起点和示例，用来建立操作感，不是固定设置。

## 工作方式

波表存的不是几秒的录音，而是一组单周期波形，每帧只含一个周期。播放时按音高读出某一帧，再按位置参数在相邻帧之间插值。位置可由 LFO、包络或力度推动，按住的音会从柔和变尖，或从方波滑向金属。表必须限带，否则高音区会混叠。多个波表振荡器失谐叠加，还能得到更宽的立体声。

## 数值怎么变成声音

表的种类决定音色的起点，位置决定当前帧，扫描量与扫描速率决定运动幅度与快慢。慢扫像铺底在呼吸，快扫像有节奏的摆动，位置突变则有数字化的台阶感。失谐与齐奏让声音变宽，滤波器负责收掉过亮的高频。

```image
{"src":"assets/images/prod-wavetable-synthesis.svg","alt":"波表合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Wavetable Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 选一张波表，先固定位置，听清楚起始帧的音色。
2. 确认表的限带设置已打开，避免高音区出现混叠。
3. 把位置参数交给一个慢速 LFO，观察音色是否在相邻帧之间连续滑动。
4. 把扫描量先给小一点，确认音高不随音色移动。
5. 换用包络推动位置，做出按住后由柔到尖的变化。
6. 再试力度推动，比较轻弹与重弹落在表的哪一侧。
7. 加第二个振荡器并轻微失谐，确认立体声变宽而不混乱。
8. 最后用滤波器收掉过亮的高频，再回听是否仍能听出滑动。

## 耳朵要抓的点

先听场景音乐里主音换色的段落，注意音色是连续滑动还是突然跳帧。再听洞穴场景的金属铺底，判断明亮度是否随段落推进。最后听扫频铺底，把注意力放在波形变化上，而不是滤波扫动。

```audiolab
{"type":"instrument","gm":"Pad 6 (metallic)","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"金属铺底的音色移动","label_en":"A metallic pad on the move","hint":"先听当前这一帧，再想象位置在八小节里从柔和滑到尖锐；亮度会变，但音高不动","hint_en":"Hear the current frame, then imagine the position sliding from soft to sharp over eight bars; brightness moves while pitch stays put"}
```

## 具体案例

用 oga-000142 做第一组：场景音乐里主音与铺底多次换色，像波表在不同帧之间移动，重点判断换色是滑动还是跳帧。第二组用 oga-000116，洞穴场景用 charang 主音与金属铺底，音色明暗随段落滑动，适合听位置是否跟着段落推进。第三组用 oga-000163，锯齿主音配扫频铺底，把注意力放在同一波形被连续塑形的部分，而不是滤波扫动。三首都来自本页实例列表，可以在库中核查；这里不虚构换色发生的具体小节编号或测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 音高跟着音色一起变 | 扫描量过大或误接到音高 | 减小扫描量，确认位置只控制帧 |
| 高音区有刺耳杂音 | 表没有限带 | 打开限带或换用已限带的表 |
| 音色一格一格跳 | 位置控制分辨率太低 | 改用连续 LFO 或包络推动位置 |
| 立体声反而更窄 | 两个振荡器同相叠加 | 轻微失谐或改变声像再听 |
| 换了表却没有变化 | 选错表的家族 | 固定位置试听各帧，再决定是否换表 |

## 容易弄错的

把波表当成采样，采样是一段长音频，波表只是一串单周期；以为波表只能做电子舞曲，它也能做安静的铺底；以为表越多越好，选错表再扫也只是在错的方向上移动。

## 练习与验收标准

练习一：固定一张波表的位置，只用 LFO 推动它，写出音色从柔到尖的变化过程。验收标准是能说明音高保持不动而帧在移动。

练习二：在 oga-000142 上判断主音换色是滑动还是跳帧，写出依据。验收标准是能举出连续过渡与突然跳变各自的一处听感证据。

练习三：找一处高音区混叠，只改限带与扫描量去修正。验收标准是能说明混叠来自表而不是滤波器，并给出修正前后的一句对比。

练习四：固定音高不动，只移动波表位置，写出音色从柔到尖过程中你听到的两处中间帧。验收标准是能说明波形在变而音高没变，并指出一处你判断为跳帧的地方。

## 相关条目

进一步对照：[[glossary:timbre]]、[[instrument:wavetable-synthesis]]、[[instrument:software-synth]]、[[period:modern]]。
:::

::: en

```image
{"src":"assets/images/prod-wavetable-synthesis-en.svg","alt":"波表合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Wavetable Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What makes it hard

A fixed waveform can only be reshaped by a filter, so can the wave morph? Wavetable synthesis lines up single-cycle waves and lets the timbre slide.

## Prerequisites and learning goals

First separate a wavetable from a recording: a recording captures seconds of time, a wavetable stores a series of single cycles. With that distinction in place, it is clear why a wavetable can change tone without being stretched. By the end you should be able to do four things: say what a frame and a position parameter each mean; judge whether a change slides continuously or jumps between frames; push position with an LFO, envelope or velocity to make an audible change; and spot aliasing in the high register and know which setting to check. The eight-bar span and scan amounts here are starting points and examples for building a working feel, not fixed settings.

## The working principle

A wavetable stores single-cycle waves, not seconds of audio; each frame holds one period. Playback reads one frame at the played pitch and interpolates between frames by position. Position can be pushed by an LFO, envelope or velocity, so a held note moves from soft to sharp, or from square toward metal. Tables must be band-limited or high notes alias. Several detuned wavetable oscillators widen the stereo image.

## From numbers to sound

The table sets the family, position the current frame, and scan amount and rate how far and fast it travels. A slow scan breathes, a fast one sways, and a hard jump steps digitally. Detune and unison widen the sound, while the filter trims an over-bright top.

## Executable steps

1. Pick a wavetable, hold position still, and hear the starting frame clearly.
2. Confirm band-limiting is enabled so the high register does not alias.
3. Assign position to a slow LFO and watch whether the tone slides between adjacent frames.
4. Keep the scan amount small at first and check that pitch does not move with tone colour.
5. Switch to an envelope on position so a held note moves from soft to sharp.
6. Try velocity next and compare which side of the table soft and hard playing land on.
7. Add a second oscillator slightly detuned and confirm the stereo image widens without becoming messy.
8. Trim the over-bright top with a filter, then re-listen to check the slide is still audible.

## What the ear should catch

Hear the passage where the lead changes colour and ask whether it slides or jumps. Then hear the metallic cave bed and judge whether brightness follows the section. Finally hear the sweeping pad and focus on the wave changing rather than on a filter sweep.

```audiolab
{"type":"instrument","gm":"Pad 6 (metallic)","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"A metallic pad on the move","label_en":"A metallic pad on the move","hint":"Hear the current frame, then imagine the position sliding from soft to sharp over eight bars; brightness moves while pitch stays put","hint_en":"Hear the current frame, then imagine the position sliding from soft to sharp over eight bars; brightness moves while pitch stays put"}
```

## A concrete case

Use oga-000142 for the first pair: the lead and the bed change colour repeatedly, like a wavetable moving between frames; focus on whether the change slides or jumps. The second is oga-000116, where a charang lead and a metallic bed share a cave scene and brightness follows the section, which suits checking whether position tracks the arrangement. The third is oga-000163, where a sawtooth lead sits with a sweeping bed; listen to the part where the same wave is shaped continuously rather than to a filter sweep. All three come from this page's instance list and can be checked in the library; no invented bar numbers or measurement figures are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Pitch moves along with the tone | Scan amount too large or routed to pitch | Reduce scan amount and confirm position controls frames only |
| Harsh noise in the high register | Table is not band-limited | Enable band-limiting or use a band-limited table |
| Tone steps from frame to frame | Position control resolution too low | Use a continuous LFO or envelope on position |
| Stereo image gets narrower | Two oscillators summed in phase | Detune slightly or change pan and listen again |
| Changing tables does nothing | Wrong table family chosen | Audition frames with position fixed before deciding to switch |

## Easy to get wrong

That a wavetable is a sample, when a sample is long audio and a wavetable is single cycles; that wavetables belong only to dance music, when they also make quiet beds; that more tables are better, when a wrong table scanned hard only moves the wrong way.

## Exercises and acceptance criteria

Exercise one: hold one table still and push it with an LFO only, then write down the change from soft to sharp. The acceptance criterion is being able to say that pitch stays put while frames move.

Exercise two: decide on oga-000142 whether the lead's colour change slides or jumps and give your evidence. The acceptance criterion is citing one audible example of a continuous transition and one of a sudden jump.

Exercise three: find a spot with high-register aliasing and fix it using band-limiting and scan amount only. The acceptance criterion is explaining that aliasing comes from the table rather than the filter, plus one sentence of comparison before and after.

Exercise four: hold pitch still and move only the wavetable position, writing down two intermediate frames you hear on the way from soft to sharp. The acceptance criterion is saying that the wave changes while pitch does not, and pointing to one place you judge as a frame jump.

## Related entries

See also: [[glossary:timbre]], [[instrument:wavetable-synthesis]], [[instrument:software-synth]], [[period:modern]].
:::
