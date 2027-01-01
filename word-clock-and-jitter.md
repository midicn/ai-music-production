---
id: word-clock-and-jitter
site: prod
cat: B5
title: 字时钟与抖动
title_en: Word Clock and Jitter
summary: 数字设备共享一个时钟，抖动让采样点前后挪，高频先变刺。
summary_en: Digital boxes share one clock, and jitter nudges sample points in time until the top end turns harsh.
level: standard
tags: [字时钟, 抖动, 同步, 转换器]
tags_en: [word clock, jitter, synchronisation, converter]
alias: [字时钟, 时钟同步, 抖动, word clock, jitter]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:latency]]"
  - "[[glossary:monitoring]]"
instances:
  - groove-000001 | 105 BPM 放克鼓组，踩镲的金属尾音最能暴露时钟抖动（C1）
  - atepp-000121 | 德彪西练习曲，弱奏的高音区在抖动下会失去稳定的位置感（C1）
  - cyberhymnal-008314 | 管风琴赞美诗，多路话筒合轨时时钟不齐会让声像变虚（C1）
sources:
  - 时钟分配与抖动对转换的影响，参考音频接口厂商技术文档。
  - AES11 数字音频参考时钟的用途；公开标准说明是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能把两台以上数字设备连起来，知道主时钟与从时钟的区别，也能在放克鼓组的踩镲上听金属尾音是否发干。不需要先学锁相环设计，但要知道采样点必须等间隔，时钟决定间隔，抖动让间隔忽长忽短。读完你应该能说明：为什么多设备必须约定谁定节拍；抖动为什么先让高频变刺；以及在踩镲、弱奏高音与管风琴合轨上，靠什么对照判断问题是线、主时钟还是设备本身。

## 卡住的地方

两台以上数字设备连在一起，就必须商量谁定节拍。各自用自己的晶振，采样点会一点点错开，合起来声音发虚；如果时钟本身不稳，采样点在时间上前后抖，转换时就多出不该有的边带。

两类问题常被混在一起：不同步与抖动。不同步是各设备用自己的晶振，采样点逐渐错开，合起来声像发虚、甚至出现爆音；抖动是时钟本身不稳，采样点在时间上前后移动，转换时产生不该有的边带。前者关乎"谁跟谁"，后者关乎"时钟稳不稳"。把它们分开，排查才有方向：先解决同步关系，再怀疑抖动。

## 原理

采样是等间隔取点，间隔由时钟决定。时钟抖动指相邻采样点的时间偏差，几十皮秒到几纳秒不等。转换器在重建波形时把时间误差折算成幅度误差，频率越高误差越大，所以高频最先变刺。多设备系统中，从设备要用锁相环跟踪主时钟，锁相环的带宽决定它滤掉多少抖动、又跟随多少漂移。字时钟用 BNC 线传方波，AES11 规定了参考时钟的规范。S/PDIF 与 ADAT 的光纤信号里也带时钟，但用专门的时钟线通常更稳。

抖动之所以先伤高频，是因为转换器把时间误差折算成幅度误差，而频率越高，同样的时间偏差造成的幅度误差越大。几十皮秒到几纳秒的偏差听起来轻微，但多轨叠加时会开始显得不干净。多设备系统里，从设备用锁相环跟踪主时钟：带宽窄，滤掉更多抖动但跟随漂移差；带宽宽，跟随漂移好但放进更多抖动。字时钟用 BNC 传方波，AES11 规定参考时钟；S/PDIF 与 ADAT 也带时钟，但专用时钟线通常更稳。这些数值是起点示例，具体表现要看设备实现。

## 参数与做法

一台设备当主时钟，其余全部跟随它，不要互相跟。BNC 线用 75 欧姆规格，分支分配比菊花链稳。接长线时注意终端匹配。USB 与雷电接口的时钟由主机或接口内部产生，多接口并联时要确认谁在主导。把转换器放在主时钟一侧，别让便宜的声卡决定全系统的时基。怀疑抖动时，先换一根线、换一个主时钟，再怀疑设备。

做法的核心是"单一权威"：一台设备当主时钟，其余都跟随它，不要互相跟。BNC 线用七十五欧姆规格，分支分配比菊花链稳，长线注意终端匹配。USB 与雷电接口的时钟由主机或接口内部产生，多接口并联时要确认谁在主导。把转换器放在主时钟一侧，别让便宜的声卡决定全系统时基。怀疑抖动时的排查顺序尤其重要：先换一根线、再换一个主时钟，最后才怀疑设备——按这个顺序，成本最低、最可逆的检查先做。

## 耳朵要抓的点

在放克鼓组的踩镲上听金属尾音是否发干、发刺，在德彪西的弱奏高音上听音头是否稳定，在管风琴合轨时听声像是否聚得拢。抖动带来的变化通常很轻微，但当多轨叠加时会开始显得不干净。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":105,"label":"等间隔的十六分音符","label_en":"Even sixteenths","hint":"每一格都是等长的，时钟抖动就是让这些间隔忽长忽短","hint_en":"Every step should be equal; clock jitter makes those gaps wobble"}
```

这段等间隔的十六分音符只是节奏参照，没有接入任何设备。要核查抖动，必须在真实系统里对同一素材做不同时钟方案的录音：先换线、再换主时钟，比较踩镲尾音是否发干、德彪西弱奏高音是否稳定、管风琴合轨声像是否聚拢。节奏演示只能说明"间隔应当等长"，不能替代对实际转换器的测量与听辨。

```image
{"src":"assets/images/prod-word-clock-and-jitter.svg","alt":"字时钟与抖动的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Word Clock and Jitter: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 列出系统中所有数字设备，指定一台为主时钟，其余全部设为跟随。
2. 用七十五欧姆 BNC 线做分支分配，避免菊花链；长线检查终端匹配。
3. 确认转换器接在主时钟一侧，不让便宜声卡决定全系统时基。
4. 多接口并联时，确认谁在主导时钟，避免互相跟随。
5. 在同一素材上做时钟方案对照：先换线，再换主时钟，最后才考虑换设备。
6. 在踩镲、弱奏高音与合轨声像上逐一听辨，并在多轨叠加后复核是否变脏。

## 具体案例

场景一：放克鼓组的踩镲尾音发干发刺。可核查的做法是换一根 BNC 线重录同一段，匹配电平后比较尾音；若改善，问题在线材而非设备。判断依据是这次对照，不是指标表。

场景二：德彪西弱奏高音的位置感不稳。先确认主时钟是否唯一，再换一个主时钟做对照；每次只改一项，分清是同步关系还是抖动。

场景三：管风琴多路合轨后声像变虚。检查各路是否跟同一个主时钟，再确认转换器是否在主时钟一侧；若仍虚，才考虑设备本身的时钟质量。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 合轨声像发虚 | 是否只有一个主时钟 | 多设备各自为时钟 | 指定唯一主时钟，其余跟随 |
| 踩镲尾音发干发刺 | 线材与终端匹配 | BNC 线或长线匹配问题 | 换线、改分支分配，重录对照 |
| 弱奏高音位置不稳 | 主时钟是否稳定 | 抖动或锁相环带宽不当 | 换主时钟做对照，再查设备 |
| 出现爆音或逐渐错开 | 同步关系 | 设备互相跟随或未跟随 | 统一跟随唯一主时钟 |
| 换设备后仍不干净 | 是否试过换线与换主时钟 | 先怀疑了设备 | 按换线、换主时钟、换设备顺序排查 |

排查顺序建议为：先确认唯一主时钟，再确认线材与终端，然后确认转换器位置，最后才怀疑设备。低成本、可逆的检查先做，能避免把钱花在错误的环节上。

## 练习与验收标准

练习一：在两台以上数字设备的系统里指定唯一主时钟，并画出连接关系。验收标准是你能说明谁跟谁，并指出为什么不能互相跟随。

练习二：在同一素材上做换线与换主时钟两次对照。验收标准是你能指出踩镲尾音或高音稳定性在哪一次对照中改善，而不是笼统地说"变干净了"。

练习三：在管风琴合轨上检查声像聚拢程度。验收标准是你能说明声像变虚来自同步关系还是抖动，以及判断来自哪一次检查。

完成这三步后，面对时钟问题你应该先确认同步关系，再按换线、换主时钟、换设备的顺序排查。如果第一反应是换一台更贵的设备，回到排查表从唯一主时钟重新走一遍。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:latency]]、[[glossary:monitoring]]。
:::

::: en

```image
{"src":"assets/images/prod-word-clock-and-jitter-en.svg","alt":"字时钟与抖动的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Word Clock and Jitter: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can connect two or more digital devices, tell a master clock from a slave, and hear whether the metallic tail of a hi-hat in a funk kit sounds dry. You do not need phase-locked-loop design, but you should know that samples must be equally spaced, the clock sets the spacing, and jitter makes the gaps wobble. By the end you should explain why multiple devices must agree on who keeps time, why jitter hits the top end first, and what comparison on a hi-hat, quiet high notes and combined organ tracks tells you about whether the fault is the cable, the master clock or the device itself.

## Where it snags

Once two or more digital devices are wired together, they have to agree on who keeps time. If each runs on its own crystal, sample points drift apart and the combined sound blurs. If the clock itself is unstable, sample points shift back and forth in time during conversion and produce sidebands that should not exist.

Two problems are often mixed together: lack of sync and jitter. Lack of sync means devices run on their own crystals and sample points drift apart, blurring the image or even causing clicks. Jitter means the clock itself is unstable and sample points move back and forth, producing sidebands during conversion. One is about "who follows whom", the other about "how steady the clock is". Separating them gives the investigation a direction: settle the sync relationship first, then suspect jitter.

## Principle

Sampling takes points at equal intervals set by the clock. Jitter is the timing error between neighbouring sample points, from tens of picoseconds to a few nanoseconds. A converter turns timing error into amplitude error while rebuilding the waveform, and the error grows with frequency, so the top end suffers first. In a multi-device system the slave tracks the master through a phase-locked loop whose bandwidth decides how much jitter it filters and how much drift it follows. Word clock travels as a square wave over BNC cable, and AES11 defines the reference-clock specification. S/PDIF and ADAT carry clock inside their optical signals, but a dedicated clock line is usually steadier.

Jitter damages the top end first because the converter turns timing error into amplitude error, and the same time deviation produces a larger amplitude error at higher frequencies. Tens of picoseconds to a few nanoseconds sound slight, but as tracks stack the result begins to feel unclean. In multi-device systems the slave follows the master through a phase-locked loop: narrow bandwidth filters more jitter but follows drift poorly; wide bandwidth follows drift well but lets in more jitter. Word clock travels over BNC as a square wave, with AES11 defining the reference; S/PDIF and ADAT also carry clock, but a dedicated clock line is usually steadier. These figures are starting examples; actual behaviour depends on the implementation.

## Settings and practice

Pick one master clock and have everything else follow it, never the reverse. Use 75-ohm BNC cable, and prefer a distribution amplifier over daisy-chaining. Watch termination on long runs. USB and Thunderbolt interfaces generate clock internally or from the host, so confirm who leads when several are patched together. Put the converter on the master side rather than letting the cheapest box set the system timebase. When jitter is suspected, swap the cable and the master before blaming a device.

The core practice is "a single authority": one device is master and everything else follows, never each other. Use seventy-five-ohm BNC cable, prefer a distribution amplifier over daisy-chaining, and watch termination on long runs. USB and Thunderbolt interfaces generate clock internally or from the host, so confirm who leads when several are patched together. Put the converter on the master side rather than letting the cheapest box set the system timebase. When jitter is suspected, the order matters: swap the cable, then the master, and only then suspect the device — cheapest and most reversible checks first.

## What the ear catches

On the funk kit, listen for a dry, brittle edge on the hi-hat tail; on the Debussy étude, for a shaky attack in quiet high notes; on the combined organ tracks, for an image that will not settle. Jitter is usually subtle, but it starts to sound unclean as tracks stack up.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":105,"label":"Even sixteenths","label_en":"Even sixteenths","hint":"Every step should be equal; clock jitter makes those gaps wobble","hint_en":"Every step should be equal; clock jitter makes those gaps wobble"}
```

These even sixteenths are a rhythmic reference only; no device is connected. To check jitter, record the same material in a real system under different clock arrangements: swap the cable first, then the master, and compare whether the hi-hat tail turns dry, the quiet high notes stay steady and the organ image settles. A rhythm demo can only show that gaps should be equal; it cannot replace listening to and measuring actual converters.

## Actionable steps

1. List every digital device in the system, designate one as master and set the rest to follow.
2. Use seventy-five-ohm BNC cable with a distribution amplifier rather than daisy-chaining; check termination on long runs.
3. Confirm the converter sits on the master side, so a cheap box does not set the system timebase.
4. With several interfaces patched together, confirm who leads rather than letting them follow each other.
5. Compare clock arrangements on the same material: swap the cable, then the master, then consider changing the device.
6. Listen on the hi-hat, quiet high notes and organ image, then recheck after tracks stack up.

## A concrete case

Case one: a funk kit's hi-hat tail sounds dry and brittle. A checkable approach is to swap the BNC cable and re-record the same passage, match levels and compare the tail; if it improves, the fault was the cable, not the device. The evidence is that comparison, not a specification sheet.

Case two: quiet high notes in Debussy feel unstable. Confirm there is only one master, then swap the master for comparison; change one thing at a time to tell sync problems from jitter.

Case three: the organ's combined tracks blur the image. Check that all paths follow the same master and that the converter is on the master side; only then consider the device's own clock quality.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| The combined image blurs | Whether there is only one master | Devices each on their own clock | Designate one master and have the rest follow |
| The hi-hat tail turns dry and brittle | Cable and termination | BNC cable or long-run matching | Swap the cable, use distribution, re-record for comparison |
| Quiet high notes feel unstable | Whether the master is stable | Jitter or poor PLL bandwidth | Swap the master for comparison, then inspect the device |
| Clicks or gradual drift appear | Sync relationship | Devices following each other or none following | Unify on a single master clock |
| Changing devices does not clean it up | Whether cable and master were tried | Blaming the device first | Follow cable, then master, then device order |

Check the single master first, then cable and termination, then converter position, and only then suspect the device. Cheap, reversible checks come first so money is not spent on the wrong link.

## Exercises and acceptance

Exercise one: in a system with two or more digital devices, designate a single master and draw the connections. You pass when you can say who follows whom and why devices must not follow each other.

Exercise two: on the same material, compare after swapping the cable and after swapping the master. You pass when you can say in which comparison the hi-hat tail or high-note stability improved, rather than saying generally "it got cleaner".

Exercise three: check image focus on combined organ tracks. You pass when you can say whether blur came from sync or jitter and name the check behind the judgement.

With these done, a clock problem should first prompt a check of the sync relationship, then the cable-master-device order. If your first move is to buy a more expensive device, go back to the check table and start from the single master clock.

## Related entries

See also: [[glossary:sample-rate]], [[glossary:latency]], [[glossary:monitoring]].
:::
