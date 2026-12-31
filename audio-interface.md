---
id: audio-interface
site: prod
cat: B5
title: 音频接口
title_en: Audio Interface
summary: 接口决定几路进出、多低延迟、转换够不够稳，话筒前级别忘了算。
summary_en: The interface sets how many channels you get, how low latency goes and how stable conversion is; don't forget preamp gain.
level: core
tags: [音频接口, 声卡, 话放, 驱动]
tags_en: [audio interface, sound card, preamp, driver]
alias: [声卡, 音频接口, 录音接口, audio interface]
links:
  - "[[glossary:latency]]"
  - "[[glossary:monitoring]]"
  - "[[glossary:daw]]"
instances:
  - musicnet-000067 | 贝多芬第十五弦乐四重奏，四件乐器分轨录制时要算清输入通道与话筒数量（C1）
  - groove-000002 | 86 BPM 灵魂乐鼓组，边录边监听时接口延迟决定鼓手跟不跟得上（C1）
  - thesession-015842 | 爱尔兰传统曲调，单支话筒或线路输入就能录，通道数不是越多越好（C1）
sources:
  - 接口的通道、话放与监听通路，参考厂商公开规格。
  - 缓冲与延迟的换算关系；数字音频惯例是主要依据。
  - "https://en.wikipedia.org/wiki/Special:Search?search=Audio%20Interface · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
选接口时，人们容易被参数表上的通道数和采样率吸引，真正决定录音能否顺利完成的却是话放余量、监听延迟和驱动稳定性这三件不起眼的事。把这三件事想清楚，再回头看参数，选择会简单很多。

## 读者前提与学习目标

读这一条之前，最好已经知道采样率和位深各管什么，也明白话筒输出的是毫伏级弱信号。不必会自己设计电路，但要能分清模拟信号和数字信号的区别。读完应能做到三件事：数清一次录音同时需要几路输入；说出直接监听与经电脑监听的差别；在驱动稳定性、话放增益和通道数之间做出不后悔的取舍。这三件事对应 [[glossary:latency]] 与 [[glossary:monitoring]] 两个基础概念，遇到术语可回查。

## 要解决的事

接口是电脑与声音世界之间的门。它要解决四件事：把话筒信号放大到可用电平、把模拟信号转成数字、把数字信号送回去变成声音、让这一切在演奏者察觉不到的延迟内完成。买错接口，通常是通道不够、话放太弱或驱动不稳，而不是参数表不好看。

这四件事里最容易被忽略的是最后一件。延迟不写在显眼的位置，却直接决定演奏者能不能跟上节拍。一个通道够用但监听迟疑的接口，录出来的演奏往往比通道更多却跟手的接口更差。反过来，通道很多但话放底噪大，弱音轨会被噪声盖住，后期无法补救。所以判断接口好坏，要从这次要用它做什么出发，而不是从规格表的排名出发。

## 它怎么工作

话筒输出是毫伏级信号，需要话放放大几十 dB 才到转换器的合适区间。转换器前面有抗混叠滤波，后面有重建滤波。接口与电脑之间走 USB、雷电或 PCIe，驱动决定缓冲大小与延迟。直接监听把输入信号在接口内部直接送到输出，绕开电脑，延迟接近零但听不到插件效果。回环通道把输出再送回输入，用于录制系统声音或直播。

需要补一句的是增益和余量的关系：增益给得太少，信号贴近本底噪声；给得太多，瞬态峰值会撞上转换器的上限而削波。录音时留出峰值余量，比事后靠提升音量补救更可靠。抗混叠滤波在采样前限制带宽，重建滤波在还原时抹掉采样镜像，两者都在转换器内部完成，通常不需要用户干预，但理解它们的存在能解释为什么提高标称采样率并不能补回已经丢失的信息。

```image
{"src":"assets/images/prod-audio-interface.svg","alt":"音频接口的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audio Interface: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 列出这次录音同时工作的声源：几支话筒、几件线路输入的乐器、是否要回环录系统声。
2. 按声源数量确定最低输入通道数，再往上留一路余量作为起点。
3. 检查每个输入的增益范围是否覆盖话筒灵敏度，电容话筒还要确认有 48 V 幻象电源。
4. 确认驱动在所用系统与 DAW 组合下能长期稳定工作，先做一次连续几小时的试录比看参数更有效。
5. 用实际演奏测试直接监听是否跟手，再决定依赖接口监听还是软件监听。
6. 笔记本供电时检查 USB 总线电流是否够，总线供电不足常表现为随机爆音而不是明确的报错。

## 参数与做法

先数同时要用的输入：录鼓至少八路，录人声一两路就够。看话放增益范围与是否带幻象电源，电容话筒需要 48 V。看有没有独立音量旋钮的直接监听。确认驱动在所用系统上长期稳定，这比多两个通道重要。笔记本供电时注意 USB 总线电流是否够。留出扩展余地，但不必为想象中的需求买单。

这里的八路和一两路是常见工作量下的起点，不是硬规定：近距拾音的鼓组可能每支鼓都要一路，而一支兼顾立体声的话筒只需要两路。把余量理解成为下一次同类录音留，而不是为将来可能做的一切留，能省下不少预算。参数表里还有一项常被忽略：输出通道数。要给乐手分路监听时，输出不够就得额外接耳机分配器，这比多两路输入更容易在录音现场出问题。另外，标注为组合输入的接口往往每路只能二选一：走话筒就占用话放，走线路就绕过话放，规划通道时要把这个限制算进去。

## 具体案例

以 musicnet-000067 的弦乐四重奏为例，四件乐器分轨录制时要算清输入通道与话筒数量：每件乐器至少一路，若还想留一支房间话筒收取整体空间，输入数就要往上加。这类素材把通道数够不够的问题摆得很清楚，少一路就有一件乐器失去独立轨道。

groove-000002 是 86 BPM 的灵魂乐鼓组，边录边监听时接口延迟决定鼓手跟不跟得上。可以用它做一次对照：先用接口内部直接监听录一遍，再经软件监听录一遍，比较鼓手进入的果断程度。thesession-015842 是爱尔兰传统曲调，单支话筒或线路输入就能录，正好说明通道数不是越多越好，多出来的通道在这里只会增加接线和底噪。这三个例子都是曲库里真实存在的曲目，可按 ID 检索核对。

## 耳朵要抓的点

在四重奏分轨里听四件乐器是否都干净、有没有串音，在灵魂乐鼓组里边打边听延迟是否跟手，在单支话筒的传统曲调里听话放噪声是否可闻。接口本身不改音色，但话放与转换的余量会决定录音能不能推到该有的响度。

串音通常来自话筒摆位太近或通道间串扰，换到接口层面则可能是输入阻抗不匹配。判断底噪是否可闻，要在一段停顿处把监听音量推高听，而不是在正常音量下凭印象。下面这段木吉他走的是线路输入，不需要话放放大，正好用来听信号进接口后是否仍然干净。

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["D4","F#4","A4","D5","A4","F#4","D4","A3"],"label":"线路输入的木吉他","label_en":"A guitar on a line input","hint":"这类信号不需要话放放大，听它进接口后是否仍然干净","hint_en":"This needs no preamp gain; listen for whether it stays clean through the interface"}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 监听有明显延迟，演奏跟不上 | 监听路径是否绕经电脑、缓冲是否过大 | 改用接口内部直接监听，或减小缓冲 |
| 弱音轨底噪明显 | 话放增益是否给得太低、话筒是否离得太远 | 提高增益到合适区间，调整话筒距离 |
| 峰值频繁撞顶 | 增益是否过高、是否缺少峰值余量 | 降低增益，留出余量后重录 |
| 随机爆音无明确报错 | USB 总线电流、驱动版本、后台负载 | 更换供电口，更新驱动，关闭后台程序 |
| 电容话筒无声 | 幻象电源是否打开、话筒是否需要 48 V | 打开接口对应通道的 48 V |
| 录进来的声音只剩系统声，没有乐手 | 输入通道选错、回环与输入混淆 | 核对输入映射，区分回环通道 |

## 练习与验收标准

选一段自己熟悉的素材，做三个小练习。第一，只用一支话筒录一段人声，把增益从偏低逐步推到峰值留有余量的位置，各听一遍停顿处的底噪，找出能听清又不撞顶的起点。第二，用同一段演奏分别走直接监听和软件监听，记录能否跟上节拍，判断这条路径是否适合实时录音。第三，把一次录音的输入通道数正好用满，再尝试加一支房间话筒，看是否必须升级接口。

验收标准是：能说出自己这次录音所需的最低通道数与余量；能解释为什么某个接口在别人那里稳定而在这里不稳；能在不改声学环境的前提下，靠增益与监听路径的判断把一次录音做干净。做到这三点，接口选择就从看参数变成了看需求。
:::

::: en
Choosing an interface, people are drawn to channel counts and sample rates on the spec sheet. What actually decides whether a session succeeds is the quieter trio of preamp headroom, monitoring latency and driver stability. Settle those three first and the spec sheet becomes far easier to read.

```image
{"src":"assets/images/prod-audio-interface-en.svg","alt":"音频接口的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audio Interface: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, it helps to know what sample rate and bit depth each control, and that a microphone outputs a millivolt-level signal. You do not need to design circuits, but you should tell analogue and digital signals apart. By the end you should be able to do three things: count how many inputs one session needs at once; explain the difference between direct monitoring and monitoring through the computer; and make a sound trade among driver stability, preamp gain and channel count. The first two map to [[glossary:latency]] and [[glossary:monitoring]], which are worth revisiting for terminology.

## The problem to solve

The interface is the door between the computer and the sonic world. It has four jobs: raise microphone levels to something usable, turn analogue into digital, turn digital back into sound, and do all of it inside a delay the player cannot feel. Buying the wrong one usually means too few channels, a weak preamp or an unstable driver, not an ugly spec sheet.

The easiest of the four to overlook is the last. Latency is not printed in a prominent place, yet it decides whether a player can stay on the beat. An interface with enough channels but hesitant monitoring often yields a worse performance than one with fewer channels that feels immediate. Conversely, many channels with a noisy preamp bury quiet tracks in noise that cannot be fixed later. Judge an interface by what this session needs it to do, not by where it ranks on a spec sheet.

## How it works

A microphone puts out millivolts, so a preamp adds tens of dB before the converter sees a sensible level. The converter has an anti-aliasing filter in front and a reconstruction filter behind. The box talks to the computer over USB, Thunderbolt or PCIe, and the driver sets buffer size and latency. Direct monitoring sends the input straight to an output inside the interface, bypassing the computer, so latency is near zero but plug-ins are not heard. A loopback channel returns the output to an input for capturing system audio or streaming.

One more point concerns gain and headroom: too little gain leaves the signal near the noise floor; too much drives transient peaks into the converter's ceiling and clips them. Leaving peak headroom while recording is more reliable than trying to raise the level afterwards. The anti-alias filter limits bandwidth before sampling and the reconstruction filter removes sampling images on playback; both live inside the converter and rarely need user attention, but understanding them explains why raising the nominal sample rate cannot restore information already lost.

## Actionable steps

1. List the sources working at once: how many microphones, how many line-level instruments, and whether system audio must be looped back.
2. Set the minimum input count from the sources, then add one channel of headroom as a starting point.
3. Check that each input's gain range covers the microphone's sensitivity, and confirm 48 V phantom power for condensers.
4. Confirm the driver stays stable with your operating system and DAW; a continuous multi-hour trial is more informative than reading parameters.
5. Test direct monitoring with a real performance, then decide whether to rely on interface monitoring or software monitoring.
6. On a laptop, check that the USB bus can supply enough current; insufficient bus power often shows up as random dropouts rather than a clear error.

## Settings and practice

Count the inputs you will use at once: eight or more for a drum kit, one or two for a voice. Check preamp gain range and phantom power, since condenser microphones need 48 V. Look for an independent direct-monitor level. Confirm the driver is stable on your platform over the long run, which matters more than two extra channels. On a laptop, check that the USB bus can supply enough current. Leave room to grow, but do not pay for imagined needs.

The eight and the one-or-two are starting points for typical workloads, not hard rules: a close-miked kit may need one channel per drum, while one stereo microphone needs only two. Treat headroom as room for the next similar session, not for every project you might ever do, and you will save a great deal. One often-overlooked spec is output count: if players need separate monitor feeds, too few outputs force you to add a headphone distributor, which is more likely than extra inputs to cause trouble on the spot. Also note that combo inputs are usually either-or: a microphone uses the preamp, a line source bypasses it, and that limit must be counted when planning channels.

## Concrete cases

Take the string quartet musicnet-000067: recording four instruments to separate tracks means counting input channels and microphones carefully. Each instrument needs at least one channel, and a room microphone for the overall space adds to the count. This material makes the question of enough channels concrete, since one missing channel costs an instrument its own track.

groove-000002 is an 86 BPM soul kit; while playing and monitoring, the interface's latency decides whether the drummer can keep time. Use it for a comparison: record once with direct monitoring inside the interface and once through software monitoring, then compare how decisively the drummer enters. thesession-015842 is an Irish traditional tune that needs only one microphone or a line input, a neat demonstration that more channels are not automatically better — extra channels here add only cabling and noise. All three are real tracks in the library and can be checked by ID.

## What the ear catches

On the quartet tracks, listen for clean separation and crosstalk between instruments; on the soul kit, for whether playing along feels immediate; on the single-mic traditional tune, for audible preamp noise. The interface does not colour the sound by itself, but preamp and converter headroom decide how loud the recording can later go.

Crosstalk usually comes from microphones placed too close or from channel leakage; at the interface level it can also be an impedance mismatch. To judge whether noise is audible, raise the monitoring level during a pause rather than relying on an impression at normal volume. The nylon-string guitar below arrives on a line input and needs no preamp gain, which makes it a good check for whether the signal stays clean through the interface.

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["D4","F#4","A4","D5","A4","F#4","D4","A3"],"label":"A guitar on a line input","label_en":"A guitar on a line input","hint":"This needs no preamp gain; listen for whether it stays clean through the interface","hint_en":"This needs no preamp gain; listen for whether it stays clean through the interface"}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Audible monitoring delay, player cannot keep up | Whether monitoring routes through the computer, whether the buffer is large | Switch to direct monitoring inside the interface, or reduce the buffer |
| Audible noise on quiet tracks | Whether preamp gain is too low, whether the microphone is too far | Raise gain into a sensible range, move the microphone closer |
| Peaks hit the ceiling repeatedly | Whether gain is too high, whether peak headroom is missing | Lower gain, leave headroom and re-record |
| Random dropouts with no clear error | USB bus current, driver version, background load | Change power port, update driver, close background programs |
| Condenser microphone is silent | Whether phantom power is on, whether the mic needs 48 V | Enable 48 V on the interface's channel |
| Only system audio is recorded, no player | Wrong input selected, loopback confused with input | Check input mapping, distinguish loopback from inputs |

## Exercises and acceptance criteria

Take a passage you know well and run three short exercises. First, record a vocal with one microphone, moving gain from low to the point where peaks keep a margin, and listen to the noise in a pause each time to find a starting point that is clean without clipping. Second, run the same performance through direct monitoring and software monitoring, note whether you can keep time, and decide which path suits live recording. Third, fill the interface's inputs exactly, then try adding a room microphone and see whether an upgrade becomes necessary.

The acceptance criteria are these: you can state the minimum channel count and headroom your session needs; you can explain why an interface that is stable for someone else is not stable here; and, without touching the acoustic space, you can make one recording clean through gain and monitoring choices alone. Reach that point and interface choice stops being about spec sheets and starts being about needs.
:::
