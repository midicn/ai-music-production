---
id: softube-console
site: prod
cat: C
order: 40
title: Softube Console
title_en: Softube Console
summary: 硬件控制器加通道条建模，把调音台的手感搬进电脑，但只给你一种台子的味道。
summary_en: A hardware controller plus channel-strip models that bring console feel into the box — with one console's flavour at a time.
level: standard
tags: [混音, 通道条, 控制器, 插件]
tags_en: [mixing, channel strip, controller, plug-in]
alias: [Softube, Console 1, 通道条, 调音台建模, SSL 4000]
tool_kind: hardware
tool_vendor: Softube
tool_form: 硬件
tool_platforms: [macOS, Windows]
tool_price: 硬件
tool_jobs: [混音, 录音, 母带]
links:
  - "[[glossary:compressor]]"
  - "[[glossary:mix-bus]]"
  - "[[glossary:gain-staging]]"
instances:
  - groove-000014 | 一一六拍的爵士放克鼓组，多个话筒要压成一套鼓，通道条的顺序最见功力
  - nottingham-000001 | 民间舞曲的三件乐器，声部少、动态真，适合检验通道条会不会把声音压死
  - musicnet-000001 | 无伴奏小提琴，单轨上的均衡与压缩决定琴腔是否自然
  - wikifonia-000255 | 一首慢歌的旋律，人声与伴奏的比例靠总线上的胶水感
sources:
  - 厂商公开的控制器功能、随附通道条与宿主支持说明，对照官方页面整理。
  - 通道条顺序与增益结构的通识（混音惯例）。
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 能替你做完什么

在每条轨上得到一套统一的均衡、压缩与饱和，混音时不必逐个插件拼。用硬件旋钮与推子操作，手感接近台子，长时间混音不容易烦。把鼓组压成一套，把贝斯与底鼓扣在一起。给总线加一点胶水感，让分轨听起来像一个整体。现场或录音时用它快速给出可听的粗混。把人声从干声修到能进混音的状态，一条通道条就够。

## 它怎么工作

控制器本身不处理声音，它通过插件与宿主通信，把旋钮动作映射到当前轨道上的通道条。通道条按经典台子的模块顺序排列：输入增益、高通、均衡、压缩、饱和与输出。轨道跟随让你选中哪条轨，控制器就切到哪条，不必手动翻页。不同型号的台子作为扩展包提供，音色取向与增益结构各不相同。面板上的表头显示增益衰减，压缩多少一眼能看出来。

## 哪里会坑你

- 它只给你一种台子的味道。做惯了会发现所有歌都往同一个方向走。
- 每个实例都吃处理器，几十条轨的工程要算清楚，必要时冻结。
- 轨道跟随只支持部分宿主，冷门 DAW 里会退化成手动映射。
- 控制器与插件版本绑定，升级不同步时会出现旋钮无响应。
- 它不是真实求和。总线上的宽度与深度，仍然来自编曲与混音决定。
- 扩展台子要另买，算总价时别只算控制器。
- 通道条不教你判断，参数都在你手上，抄别人的数字没有用。

## 换成什么

不想买控制器，UAD 与 SSL 自家的通道条插件能给出类似的声音；要更中性的选择，Waves 的通道条更便宜。搭配一台总线压缩与一首参照曲，能把它的染色控制在合适范围。

## 先学三件事

先学三件事：一条通道从输入到输出的顺序、增益结构、轨道跟随的设置。再拿一套鼓练手。配合读压缩器、混音总线、增益结构三条。

## 读者前提与学习目标

读前你需要知道均衡、压缩与饱和各自在单轨上做什么，也知道输入增益与输出补偿不是同一件事；轨道跟随这类宿主映射概念不清楚时，先看这里的增益结构与混音总线两篇。学完这篇，你应该能回答：什么情况下值得为手感买控制器，而不是只买插件；一条通道按什么顺序调才不会把鼓压死；以及怎么在一段鼓上验证一种台子的染色是否合用。文中数值都是起点或示例。

```image
{"src":"assets/images/prod-softube-console.svg","alt":"Softube Console 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Softube Console: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认宿主支持轨道跟随，再核对控制器与插件版本匹配，避免升级后旋钮失灵。
2. 拿一套鼓（groove-000014）起步，给每个话筒轨挂同一条通道条，别跨轨用不同设置。
3. 先定输入增益：让表头在强奏时留有余量，不要贴顶（起点做法）。
4. 按高通、均衡、压缩、饱和、输出的顺序逐块试，每块都做一次旁通对比。
5. 用表头看增益衰减，起点取少量，再听鼓是否还像一个整体。
6. 在总线上挂一条通道条做胶水，等响 A/B 后决定保留多少。
7. 把这套设置存成模板；工程轨数多时核算每个实例的开销，必要时冻结已定稿的轨。

## 具体案例

用 groove-000014（一一六拍的爵士放克鼓组）验证通道条顺序：多个话筒要压成一套鼓，先调近场与头顶的平衡，再决定压缩量。用 nottingham-000001（民间舞曲的三件乐器）检查动态：声部少、动态真，通道条最容易把这种真实感压平，压缩起点要轻。用 musicnet-000001（无伴奏小提琴）判断单轨处理：均衡与压缩直接决定琴腔是否自然， solo 前后各听一遍。用 wikifonia-000255（慢歌旋律）试总线胶水：人声与伴奏的比例在总线上调，不在每条轨上反复改。四首都在实例清单里，可逐条回放。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 输入增益降低 | 瞬态更松、余量更多 | 看表头不贴顶 |
| 压缩量加大（起点少量） | 动态更平均、鼓更紧 | 等响 A/B |
| 饱和驱动加大 | 谐波更多、声音更厚 | 单轨 solo 前后比 |
| 高通点提高 | 低频变薄、鼓更清楚 | 听底鼓是否丢力 |
| 总线胶水减弱 | 分轨更各自独立 | 静音总线再 A/B |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 所有歌一个味道 | 长期只用一种台子模型 | 换扩展台子或改用独立插件 |
| 旋钮无响应 | 控制器与插件版本不同步 | 对齐安装器版本 |
| 宿主里无法轨道跟随 | 该 DAW 不在支持列表 | 改用手动映射 |
| 低频糊成一团 | 驱动或压缩过头 | 退回起点，先重设输入增益 |
| 工程爆音 | 每条轨一个实例吃 CPU | 冻结已定稿轨或减实例 |
| 总线胶水太重 | 分轨动态被压平 | 减量或撤掉总线上的通道条 |

## 练习与验收标准

练习一：在 groove-000014 上给整套鼓挂通道条，验收：近场与头顶平衡后底鼓与军鼓都读得出来。练习二：在 nottingham-000001 上用轻压缩走一遍，验收：三件乐器的起音仍清楚，没有被压平。练习三：在 wikifonia-000255 上做总线胶水，验收：等响 A/B 时人声与伴奏的关系更集中，而不是整体变响。三项通过，才算把手感变成可用的混音结果。

```audiolab
{"type":"instrument","gm":"Electric Bass (finger)","synth":"plucked","phrase":["E1","E2","G2","B2","A2","G2","E2","B1"],"label":"通道条上的一条贝斯","label_en":"A bass through one channel strip","hint":"听压缩与饱和之后低频是否还跟得住，过头就只剩一团","hint_en":"Listen for whether the low end still tracks after compression and drive; push too far and it becomes one lump"}
```

## 相关条目

进一步对照：[[glossary:compressor]]、[[glossary:mix-bus]]、[[glossary:gain-staging]]。
:::

::: en
## What it finishes for you

Put one consistent EQ, compressor and saturation on every track instead of assembling plug-ins by hand. Work with hardware knobs and faders so long mixing sessions feel like a desk rather than a mouse. Glue a multi-mic kit into one drum sound and lock the bass to the kick. Add a little cohesion on the bus so the stems sound like one record. Print a listenable rough mix quickly during tracking or a live date.

## How it works

The controller makes no sound. It talks to the plug-in through the host and maps its knobs to the channel strip on the selected track. The strip follows a classic console order: input gain, high-pass, EQ, compression, drive and output. The meter shows gain reduction, so compression depth is visible at a glance. Track-follow switches the controller to whichever track you select, so there is no paging. Different console models arrive as add-on strips, each with its own voicing and gain structure.

## Where it bites

- It gives you one console's flavour at a time. Mix enough records and everything drifts the same way.
- Every instance costs processing. On a fifty-track session do the arithmetic and freeze where needed.
- Track-follow works only in supported hosts; an unusual DAW falls back to manual mapping.
- Controller and plug-in versions are tied together. Upgrade one without the other and knobs stop responding.
- It is not real summing. Width and depth on the bus still come from arrangement and mixing decisions.
- Extra consoles cost extra, so price the whole set rather than the controller alone.

## What to swap in

If the controller is not the point, channel strips from UAD and SSL itself give a similar sound; for something more neutral, Waves strips cost less. A bus compressor and one reference track keep the colour inside a sensible range.

## First three things

Learn the order of one channel from input to output, the gain structure, and how to set up track-follow. Then practise on a drum kit. Read the compressor, mix bus and gain staging entries alongside this one.

## Reader prerequisites and learning goals

Before reading, you should know what EQ, compression and saturation each do on a single track, and that input gain and output compensation are not the same thing. If track-follow is unfamiliar, read the gain-staging and mix-bus pages first. By the end you should be able to answer: when a hardware controller is worth buying over plug-ins alone; in what order a channel should be set so a kit does not get squashed; and how to judge on one drum loop whether this console's colour suits the material. All values are starting points or examples.

## Executable steps

1. Confirm the host supports track-follow, then match controller and plug-in versions so knobs keep responding after updates.
2. Start with one drum kit (groove-000014) and put the same strip on every microphone track rather than mixing settings across tracks.
3. Set input gain first: leave headroom on loud hits instead of pushing the meter to the top, as a starting practice.
4. Work through high-pass, EQ, compression, saturation and output in order, bypassing each block once to hear its effect.
5. Read gain reduction on the meter and take a modest amount as the starting point, then check whether the kit still reads as one.
6. Put one strip on the bus for glue, and decide how much to keep after an A/B at matched loudness.
7. Save the setup as a template; with many tracks, count the cost of every instance and freeze finished ones where needed.

## Concrete cases

Use groove-000014 (a 116 BPM jazz-funk kit) to test the channel order: several microphones have to become one kit, so balance close against overheads before deciding how much compression is needed. Use nottingham-000001 (three instruments in a folk dance) to check dynamics: few parts and real dynamics are exactly what a strip can flatten, so keep the starting compression light. Use musicnet-000001 (unaccompanied violin) for single-track work: EQ and compression decide whether the body sounds natural, so listen before and after in solo. Use wikifonia-000255 (a slow song's melody) for bus glue: the vocal-to-accompaniment ratio belongs on the bus, not in repeated per-track moves. All four tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-softube-console-en.svg","alt":"Softube Console 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Softube Console: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| Lower input gain | Looser transients, more headroom | Keep the meter off the top |
| More compression (start small) | Even dynamics, tighter kit | A/B at matched loudness |
| More saturation drive | More harmonics, thicker sound | Solo the track before and after |
| Higher high-pass point | Thinner low end, clearer kit | Check the kick still has weight |
| Less bus glue | Tracks stay more independent | Mute the bus and compare again |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Every song drifts the same way | Only one console model in use | Try an expansion console or separate plug-ins |
| Knobs stop responding | Controller and plug-in versions out of step | Align installer versions |
| No track-follow in the host | DAW is not supported | Fall back to manual mapping |
| Low end turns to mud | Too much drive or compression | Return to the starting point and reset input gain |
| Session crackles | An instance on every track costs CPU | Freeze finished tracks or reduce instances |
| Bus glue is too heavy | Track dynamics flattened | Reduce the amount or remove the bus strip |

## Exercises and acceptance criteria

Exercise one: put strips over the whole kit on groove-000014. Pass when kick and snare still read after the close and overhead balance. Exercise two: run a light-compression pass on nottingham-000001. Pass when the three instruments keep clear attacks. Exercise three: add bus glue on wikifonia-000255. Pass when an A/B at matched loudness makes the vocal and backing cohere instead of merely getting louder. All three mean the hardware feel has become a usable mix.

```audiolab
{"type":"instrument","gm":"Electric Bass (finger)","synth":"plucked","phrase":["E1","E2","G2","B2","A2","G2","E2","B1"],"label":"通道条上的一条贝斯","label_en":"A bass through one channel strip","hint":"听压缩与饱和之后低频是否还跟得住，过头就只剩一团","hint_en":"Listen for whether the low end still tracks after compression and drive; push too far and it becomes one lump"}
```

## Related entries

See also: [[glossary:compressor]], [[glossary:mix-bus]], [[glossary:gain-staging]].
:::
