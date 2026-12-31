---
id: reason
site: prod
cat: C
order: 9
title: Reason
title_en: Reason
summary: 以机架式虚拟设备与控制电压布线为核心的 DAW，像一间可保存的录音棚。
summary_en: A DAW built on a rack of virtual devices and CV patching, like a studio you can save.
level: core
tags: [DAW, 机架, 合成器]
tags_en: [DAW, rack, synthesizer]
alias: [Reason, Reason Studios, 理由, 机架宿主]
links:
  - "[[glossary:daw]]"
  - "[[instrument:sequencer]]"
  - "[[glossary:sound-design]]"
instances:
  - groove-000002 | 86 BPM 的灵魂乐鼓循环，适合对照鼓机编程与摆动
  - groove-000839 | 75 BPM 的嘻哈律动，用来对照步进鼓格与低频处理
  - oga-000017 | 一分半的弹跳风格游戏配乐，可对照合成器音色与段落切换
  - groove-000000 | 半分钟的放克鼓循环，用来对照机架里的鼓组与效果链
sources:
  - 厂商公开的产品说明、平台与授权方式（2026-10 复核）。
  - 机架、组合器与控制电压的功能范围（官方文档）。
  - 插件格式与工程交换的限制，参考 DAW 文档。
updated: 2026-12-18
tool_kind: daw
tool_vendor: Reason Studios
tool_form: 桌面应用
tool_platforms: [Windows, macOS]
tool_price: 买断
tool_jobs: [编曲, 声音设计, 混音]
tool_verified: 2026-10-30
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要一个能加载设备的宿主环境、一台 MIDI 控制器或鼠标，以及一段自己写的鼓与贝斯动机；不需要先懂控制电压，但要能听出鼓的摆动与合成器音色的变化。读完应当会做四件事：说清机架与组合器各解决什么问题；判断一段工作该用机架设备还是现成音源；用一条起点流程完成"搭机—编程—布线—导出"；在表格里认出编辑深度、交换、生态与可读性这几类失败并给出动作。写到的步进、旋钮与布线都是起点：先把这条立住，才不会把"能连线"误当成"能交付"。

## 适用工作

在机架里搭一套鼓机、贝斯与合成器，做完整伴奏。用鼓机设备编程鼓组，用合成器做音色，用组合器把整套设置存成一个预设。用控制电压布线做非常规调制，得到硬件式的随机与联动。混音并导出成品或分轨，把整套设备以插件形式放进别的宿主里使用。给一段说唱或电子曲做 beat，保留可改的鼓组与贝斯。用同一套组合器预设做现场演出，切换场景不必重建；把一整套机架存成模板，下一首只换鼓组与和弦。

适用场景的判据：作品以电子音色、鼓机编程与可保存的整套设置为主时，机架工作方式最顺；要录整支乐队、做精细音频编辑或走影视交换流程时，别的宿主更合适。选型看的是"你要的是设备还是轨道"，不是机架看起来像不像硬件。

## 原理

机架视图模拟硬件：设备上下堆叠，音频与控制信号走线，翻到背面接线。组合器把多个设备包成一个可保存的整体，旋钮可以映射到任意参数。控制电压是调制信号，能让一个设备的包络去推另一个设备的音高或滤波。自带混音台。整套设备可以作为插件运行在别的 DAW 里。鼓机可以按步进或实时录制。设备面板上的旋钮都能被组合器的宏接管，现场只动几个大旋钮。关键词是机架、控制电压、组合器、鼓机。

这套结构决定了两件事：组合器是"可保存的整体"，所以现场与复用靠它，而不是靠复制轨道；控制电压是调制信号，所以要先懂"一个信号去推另一个参数"才用得上。设备越堆越多，工程越难读，命名与分组必须从第一件设备就开始做。

```image
{"src":"assets/images/prod-reason.svg","alt":"Reason 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Reason: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，在 groove-000002 这类灵魂乐鼓循环上，用鼓机设备做一段十六步图案，起点把摆动设成中等，听律动是否贴近原曲。第二步，在 groove-000839 这类嘻哈律动上试步进鼓格，起点把重音放在第二与第四拍，听低频处理是否压住底鼓。第三步，用一台合成器做一条贝斯，起点把滤波截止放在中档，听音头是否清楚。第四步，把鼓机与合成器包进组合器，起点只映射四个常用旋钮，试转动每一个，听参数是否跟着变。第五步，接一条控制电压，起点让一个设备的包络去推另一个设备的滤波，听音色是否随节奏变化；太强就退回来。第六步，在 oga-000017 这类游戏配乐上试段落切换，起点只换鼓组与和弦，看组合器预设是否还能用。第七步，在 groove-000000 这类放克鼓循环上检查机架里的鼓组与效果链，起点给每件设备命名，确认增益结构没有过载。第八步，导出成品与分轨各一份，确认路径正确。每步只改一处，改完回听一次。

## 具体案例

库里的四条都能作为核查参照，但都不是 Reason 工程文件。groove-000002 是 86 BPM 的灵魂乐鼓循环：用它对照鼓机编程与摆动，起点用中等摆动，听律动是否贴近。groove-000839 是 75 BPM 的嘻哈律动：用它对照步进鼓格与低频，起点把重音放在二四拍，听底鼓是否清楚。oga-000017 是一分半的弹跳风格游戏配乐：用它对照合成器音色与段落切换，起点只换鼓组与和弦，看组合器预设是否还能用。groove-000000 是半分钟的放克鼓循环：用它对照机架里的鼓组与效果链，起点给设备命名，确认没有过载。这些曲目提供可听参照，不能替你判断自己的设备链是否合理。

## 怎么听出来

把验证集中在三个听点上。第一听摆动：把十六步图案在"直"与中等摆动之间切，起点听重音位置是否从机械变得有推力；摆动过多会让律动拖沓。第二听映射：转动组合器的每一个宏旋钮，起点只映射四个常用参数，听被控参数是否响应；没响应说明映射没接上。第三听调制：接上控制电压后，起点只让包络推滤波，听音色变化是否贴着节奏；变化太乱就降低调制的量。三处都听清了，再判断这套机架能不能进交付。

## 边界与坑

- 音频编辑与 comping 深度不如 Pro Tools、Cubase，录整支乐队不是强项。
- 没有记谱、视频配乐与 AAF，影视流程要换工具。
- 插件生态以自家格式为主，换宿主后只有插件形式能带走设备。
- 机架隐喻对新手不直观，控制电压要先懂调制才用得上。
- 授权有永久与订阅两条线，升级策略要先看清。
- 自带音源偏电子，管弦与真实乐器要另配采样库。
- 机架设备越堆越多时，工程会变得难读，命名与分组要一开始就做。
- 采样与音色引用外部库时，归档要把库一起带上。
- 判断要不要用机架，先看交付物是设备预设还是音频文件，而不是看它好不好玩。

## 失败案例与排查

下面几种情形在机架式工作流里最常见。左列是遇到的现象，中列是被忽略的环节，右列是可执行的核查动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 鼓听起来很机械 | 摆动没设或设得不对 | 起点用中等摆动，再听重音是否自然 |
| 组合器旋钮没反应 | 参数没映射 | 起点只映射四个常用旋钮，逐个试转 |
| 调制让音色乱跳 | 控制电压量太大 | 降低调制的量，再听一次 |
| 设备链增益过载 | 起点没检查增益结构 | 给设备命名并逐级核对电平 |
| 工程越做越难读 | 没有命名与分组 | 从第一件设备起就命名，按功能分组 |
| 换宿主后设备不见了 | 自家格式不通用 | 以插件形式带走，或交分轨 |
| 影视流程卡住 | 没有记谱、视频与 AAF | 换用别的宿主做这一段 |
| 换机器后音色丢失 | 外部采样库没归档 | 把库与工程一起打包 |

## 替代与搭配

要更大生态的电子制作，Ableton Live 或 FL Studio 更常见；要传统录音混音，Studio One 或 Pro Tools 更顺；要模块化，Bitwig 更彻底。取舍判据：要可保存的整套设备与调制布线，留在 Reason；要更大的电子生态，看 Ableton Live 或 FL Studio；要传统录音混音，看 Studio One 或 Pro Tools；要更彻底的模块化，看 Bitwig。搭配 MIDI 控制器、外部硬件与插件宿主；控制电压接硬件需要专门的接口。

## 上手路径

先学三件事：机架与走线、鼓机的图案编程、组合器与控制电压。配合「减法合成」「采样器的结构」「参数自动化」读。把这三件事当成一条验证链：能搭起一条设备链、能编出一段鼓、能把设置存成预设，才算真正上手。

## 练习与验收标准

验收看动作，不看说法。第一，能说清机架与组合器各解决什么问题。第二，能编出一段带摆动的十六步鼓。第三，能把四个常用参数映射进组合器。第四，能用一条控制电压推动滤波并控制其量。第五，能导出成品与分轨。第六，能在表格八种情形里认出至少三种并给出动作。六项里做到五项，就可以把 Reason 用进自己的电子制作；做不到的回到对应那一节。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s","bpm":96,"label":"96 BPM 的十六步鼓格","label_en":"A sixteen-step drum grid at 96 BPM","hint":"先听每一格的位置，再想哪一步挪动会让律动变懒","hint_en":"Hear where each step sits, then imagine moving one to loosen the groove"}
```

## 相关条目

进一步对照：[[glossary:daw]]、[[instrument:sequencer]]、[[glossary:sound-design]]。
:::

::: en

```image
{"src":"assets/images/prod-reason-en.svg","alt":"Reason 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Reason: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a host environment that loads devices, a MIDI controller or a mouse, and a drum-and-bass motif of your own; you do not need control voltage first, but you must be able to hear a drum's swing and a synth's timbral change. By the end you should be able to say what the rack and the Combinator each solve; judge whether a job wants rack devices or ready-made sounds; run one starting workflow from building a rack through programming, patching and export; and recognise editing depth, interchange, ecosystem and readability failures in the table and name an action for each. Steps, knobs and patches below are starting points. Fix that idea first or "you can patch it" will keep being mistaken for "it can be delivered".

## Jobs it covers

Build a drum machine, bass and synths in a rack and finish a whole backing track. Program drums on the drum devices, shape sounds on the synths, and store the whole setup as one Combinator preset. Patch control voltage for unconventional modulation and hardware-style randomness and linkage. Mix and export a master or stems, and run the entire rack as a plug-in inside another host. Produce a beat for a rap or electronic track and keep the drums and bass editable. Perform live with the same Combinator presets, switching scenes without rebuilding.

State the selection criterion: when the piece centres on electronic timbres, drum programming and a savable whole setup, the rack way is natural; when you need to track a full band, do fine audio editing or follow a film interchange flow, another host fits better. Choose by whether you want devices or tracks, not by how much the rack looks like hardware.

## How it works

The rack view imitates hardware: devices stack vertically, audio and control signals run between them, and the back panel is where you patch. A Combinator wraps several devices into one savable whole, with knobs mapped to any parameter. Control voltage is a modulation signal, so one device's envelope can push another device's pitch or filter. A mixer is built in. The rack can run as a plug-in inside another DAW. Drum devices take step input or real-time recording, and the panel knobs can be taken over by Combinator macros so live performance moves only a few large controls. Vocabulary: rack, CV, Combinator, drum machine.

That structure decides two things: the Combinator is a "savable whole", so reuse and live work depend on it rather than on copying tracks; control voltage is a modulation signal, so you must first understand "one signal pushing another parameter". As devices pile up, sessions become hard to read, so name and group from the very first device.

## Executable steps

First, program a sixteen-step pattern on a drum device using a soul groove like groove-000002, setting swing mid-range as a starting point and hearing whether the groove sits close to the reference. Second, try the step grid on a hip-hop groove like groove-000839, putting accents on beats two and four at a starting point and hearing whether the low end holds the kick. Third, make a bass on a synth, setting cutoff mid-range as a starting point and hearing whether the attack is clear. Fourth, wrap the drum machine and synth in a Combinator, mapping only four common knobs at a starting point and turning each to hear the parameter follow. Fifth, patch one control voltage so one device's envelope pushes another's filter at a starting point, and hear whether the timbre follows the beat; pull it back if it is too strong. Sixth, try section changes on a game cue like oga-000017, changing only drums and chords at a starting point and seeing whether the Combinator preset still works. Seventh, check the drum kit and effect chain on a funk loop like groove-000000, naming each device at a starting point and confirming the gain structure does not overload. Eighth, export a master and stems and check the paths. Change one thing at a time and play back after each.

## Concrete cases

All four references work as checks, but none is a Reason project. groove-000002 is an 86 BPM soul drum loop: use it for drum programming and swing, starting at mid swing and hearing whether the groove sits right. groove-000839 is a 75 BPM hip-hop groove: use it for the step grid and low end, starting accents on two and four and hearing whether the kick is clear. oga-000017 is a minute-and-a-half bouncy game cue: use it for synth timbres and section changes, changing only drums and chords at a starting point and seeing whether the Combinator preset survives. groove-000000 is a half-minute funk loop: use it for the rack's drum kit and effect chain, naming devices at a starting point and checking for overload. These tracks provide playable references; they cannot tell you whether your own device chain is sound.

## What to listen for

Place the check at three listening points. First the swing: switch a sixteen-step pattern between straight and mid swing at a starting point and hear whether the accents move from mechanical to pushed; too much swing makes the groove drag. Second the mapping: turn each Combinator macro, mapping only four common parameters at a starting point, and hear whether the target responds; no response means the mapping is not connected. Third the modulation: with CV connected, let an envelope push only the filter at a starting point and hear whether the timbral change follows the beat; if it is chaotic, lower the amount. Once all three are clear, decide whether the rack can enter delivery.

## Limits and traps

- Audio editing and comping are less deep than in Pro Tools or Cubase; tracking a full band is not the strength.
- There is no notation, video scoring or AAF, so film work means another tool.
- The plug-in ecosystem is centred on the company's own format, and moving hosts only carries devices in plug-in form.
- The rack metaphor is not obvious to beginners, and CV only makes sense once modulation does.
- Licensing comes in perpetual and subscription lines, so read the upgrade policy before committing.
- Built-in sounds lean electronic; orchestras and real instruments need outside libraries.
- As devices pile up, sessions become hard to read, so name and group from the start.
- Samples and sounds that reference external libraries must be archived with the session.
- Decide whether to use the rack by asking whether the deliverable is a device preset or an audio file, not by how much fun it is.

## Failure cases and troubleshooting

These are the detours most common in a rack workflow. The left column is what you meet, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Drums sound mechanical | Swing is off or set wrong | Start at mid swing and hear whether accents loosen |
| A Combinator knob does nothing | Parameter is not mapped | Map only four common knobs at a starting point and try each |
| Modulation makes the timbre jump | CV amount is too high | Lower the amount and listen again |
| The device chain overloads | Gain structure was not checked | Name devices and check levels stage by stage |
| The session gets harder to read | No naming or grouping | Name and group from the first device |
| Devices vanish in another host | The native format is not portable | Carry them as plug-ins or deliver stems |
| Film work stalls | No notation, video or AAF | Use another host for that part |
| Sounds are lost on another machine | External sample libraries were not archived | Package libraries with the session |

## Alternatives and pairings

For electronic production with a larger ecosystem, Ableton Live and FL Studio are more common. For traditional recording and mixing, Studio One or Pro Tools is smoother. For modular depth, Bitwig goes further. The trade-off: for a savable whole setup with modulation patching, stay with Reason; for a larger electronic ecosystem, look at Ableton Live or FL Studio; for traditional recording and mixing, look at Studio One or Pro Tools; for deeper modularity, look at Bitwig. Pair Reason with a MIDI controller, outboard gear and a plug-in host; CV to hardware needs a dedicated interface.

## First three things

Learn three things first: the rack and its cabling, pattern programming on the drum devices, and the Combinator with CV. Read the entries on subtractive synthesis, sampler architecture and parameter automation. Treat these three as one verification chain: build a device chain, program a drum pattern and save the setup as a preset.

## Practice and acceptance criteria

Judge actions, not claims. One: say what the rack and the Combinator each solve. Two: program a swung sixteen-step drum pattern. Three: map four common parameters into a Combinator. Four: use one CV connection to push a filter and control its amount. Five: export a master and stems. Six: recognise at least three of the eight situations in the table and give an action for each. Manage five of the six and Reason is ready for your electronic production; revisit the relevant section for the rest.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s","bpm":96,"label":"96 BPM 的十六步鼓格","label_en":"A sixteen-step drum grid at 96 BPM","hint":"先听每一格的位置，再想哪一步挪动会让律动变懒","hint_en":"Hear where each step sits, then imagine moving one to loosen the groove"}
```

## Related entries

See also: [[glossary:daw]], [[instrument:sequencer]], [[glossary:sound-design]].
:::
