---
id: superior-drummer
site: prod
cat: C
order: 20
title: 鼓采样器（Superior Drummer 一类）
title_en: Drum Samplers (Superior Drummer and Peers)
summary: 用 MIDI 指挥一套录好的鼓，房间与串音都在混音台里。
summary_en: Conduct a recorded kit from MIDI, with room mics and bleed on its own mixer.
level: standard
tags: [插件, 鼓组, 采样器, 编曲]
tags_en: [plugin, drums, sampler, arranging]
alias: [Superior Drummer, Toontrack, SD3, 鼓采样器, 虚拟鼓]
tool_kind: plugin
tool_vendor: Toontrack
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [编曲, 录音, 混音]
tool_verified: 2026-10-30
links:
  - "[[instrument:drum-kit]]"
  - "[[glossary:drum-machine]]"
  - "[[glossary:phase]]"
instances:
  - groove-000007 | 65 BPM 摇滚鼓组，速度慢，房间尾音与串音有时间展开（C1）。
  - groove-000000 | 138 BPM 放克鼓组，踩镲密集，适合看采样鼓在高频是否发假（C1）。
  - groove-000005 | 87 BPM 嘻哈鼓组，底鼓与军鼓留白多，房间麦的比例一听就变（C1）。
  - groove-000002 | 86 BPM 灵魂乐鼓组，律动偏后，适合检验 MIDI  groove 的人性化程度（C1）。
sources:
  - Toontrack 官方产品页的鼓组、混音台与 MIDI 库说明（公开资料）。
  - 多麦鼓录音与串音的常见处理，参考录音惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 适用工作

- 给一首 demo 配上像真鼓手打的鼓，不必进棚。
- 用 MIDI 改节奏与过门，比重新录一遍鼓快得多。
- 在插件内部调每支麦克风的电平与串音，做出房间感。
- 拿它替换或叠加真鼓录音，补军鼓与底鼓的力度。
- 给广告与短视频快速换风格，同一段 MIDI 换一套鼓。
- 用自带 groove 库找风格合适的律动，再改成自己的句子。

## 原理

每个鼓件按力度与演奏法录了多层样本，MIDI 音符触发对应层，力度与演奏法决定音色与音量。混音台里每支麦克风是独立通道：近场、头顶、房间与串音都能单独调，串音不是缺陷而是空间感的来源。鼓组可以整体换库，房间与麦克风配置跟着库走。内置的 groove 库给的是演奏数据，不是音频，所以速度、力度与编排都能继续改。鼓件位置与力度映射固定，电鼓触发要按映射表设。库越大，首次加载越慢，换一套库要留出加载时间。

## 边界

- 采样鼓的弱点在镲片与密集军鼓，快速连击容易听出重复，需要力度与人性化处理。
- 库很大，装几个 SDX 就占数百 GB；流式读取依赖 SSD，内存不足会爆音。
- 每个扩展库单独授权，换电脑要重新登记；工程交接要说明用了哪些库。
- 房间与串音的比例在不同库之间不通用，换库要重新调。
- 它是采样器，不能像合成鼓那样做出库外的新音色；要怪声得另加合成器。
- 插件的内部延迟与电子鼓触发有关，现场监听要算进去。

## 替代

EZdrummer 更轻、上手更快，同厂跨级可升级；BFD3 的鼓件与混音台更细；Steven Slate Drums 偏成品音色。它常与 Kontakt 分工：Kontakt 管管弦与键盘，鼓组留在鼓采样器里，混音时统一房间感。

## 上手

先学力度层与击打位置的差别，再学混音台里的麦克风比例，最后学 groove 的人性化。配合「鼓组」「鼓机」「相位」三篇读。

## 读者前提与学习目标

读前你需要知道力度层与轮替是怎么回事、近场与房间麦各管什么，也知道 MIDI groove 是演奏数据而不是音频；不清楚时先读这里的鼓组、鼓机与相位三篇。学完这篇，你应该能回答：什么时候用鼓采样器而不是更轻的 EZdrummer 或更细的 BFD3；怎么在一段鼓里验证房间比例与人性化是否合用；以及磁盘、SSD 与授权怎么算进预算。文中数值都是起点或示例。

```image
{"src":"assets/images/prod-superior-drummer.svg","alt":"鼓采样器（Superior Drummer 一类）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Drum Samplers (Superior Drummer and Peers): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认 SSD 空间与授权方式，只装当前项目要的 SDX，别一次装几套。
2. 挑一条 groove 拖进工程，先不做任何处理，听原始力度与装饰音。
3. 在混音台里从近场、头顶、房间、串音逐层调，起点先求平衡，再 solo 对比。
4. 用力度与人性化打散重复音，尤其是军鼓连击与踩镲。
5. 换库之后重新调房间比例，不要沿用上一套的数值。
6. 与真鼓叠加时补军鼓与底鼓的力度，注意相位和整体对齐。
7. 工程交接时列出用过的库与授权；电鼓现场要把插件延迟算进监听。

## 具体案例

用 groove-000007（65 BPM 摇滚鼓组）验证房间：速度慢，房间尾音与串音有时间展开，适合逐支麦克风调。用 groove-000000（138 BPM 放克鼓组）检查镲片与连击：踩镲密集，高频是否发假、军鼓是否机械一听就出来。用 groove-000005（87 BPM 嘻哈鼓组）试房间麦比例：底鼓与军鼓留白多，比例一变前后距离就变。用 groove-000002（86 BPM 灵魂乐鼓组）检验人性化：律动偏后，改力度与微时序后是否还像人弹的。四首都在实例清单里，可逐条回放复核。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 房间麦比例提高 | 鼓更远、空间更大 | 等响 A/B |
| 近场麦比例提高 | 更贴耳、细节更多 | 切 solo 对比 |
| 人性化幅度加大（起点少量） | 律动更松 | 同一段听两遍 |
| 力度层轮替 | 重复音不机械 | 听军鼓连击 |
| 换库后重调 | 房间感一致 | 两库 A/B |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 镲片听着假或重复 | 采样鼓的弱点 | 减重复、换库或用真镲 |
| 播放爆音 | 库大、内存不够 | 用 SSD，加内存，调流式设置 |
| 换库后房间感变了 | 比例不通用 | 在混音台重调 |
| 换机后打不开 | 扩展库单独授权 | 重新登记，交接列出库 |
| 鼓听起来像 loop | groove 没人性化 | 改力度与微时序 |
| 现场监听有延迟 | 插件延迟 | 算进监听设置 |

## 练习与验收标准

练习一：在 groove-000007 上调整房间麦比例，验收：鼓的前后距离能听出变化，串音不糊。练习二：在 groove-000000 上给军鼓连击做人性化，验收：重复音不再机械，踩镲高频不发假。练习三：在 groove-000002 上改一段 groove 的微时序，验收：律动仍偏后但更像真人。三项通过，才算把这套鼓接进编曲。

```audiolab
{"type":"instrument","drum":"36","phrase":["36","38","42","38","36","42","38"],"label":"一组基本鼓点","label_en":"A basic kit pattern","hint":"先听底鼓与军鼓的力度差，再想房间麦加多少会改变前后距离","hint_en":"Hear the level difference between kick and snare first, then imagine how much room mic changes the front-to-back distance"}
```

## 相关条目

进一步对照：[[instrument:drum-kit]]、[[glossary:drum-machine]]、[[glossary:phase]]。
:::

::: en
## Jobs it covers

- Give a demo drums that sound played rather than programmed, without a room.
- Edit grooves and fills in MIDI far faster than re-recording.
- Balance each microphone and its bleed inside the plugin to shape the room.
- Replace or reinforce a real kit, adding weight to snare and kick.
- Swap the whole kit under one MIDI part to change style quickly for an advert or a short video.
- Find a feel in the built-in groove library and rewrite it into your own part.

## How it works

Each piece is sampled in multiple velocity layers and articulations; a MIDI note triggers the matching layer, and velocity and articulation set tone and level. On the mixer, every microphone is a separate channel: close mics, overheads, room and bleed can be balanced independently, and bleed is the source of space, not a fault. A kit can be swapped wholesale, with rooms and microphone setups following the library. The built-in grooves are performance data, not audio, so tempo, dynamics and arrangement stay editable. Piece positions and velocity mappings are fixed, so electronic drum triggering follows the map. Larger libraries load slowly, so allow time when swapping kits.

## Limits

- Sampled drums are weakest on cymbals and dense snare work, where fast repeats expose repetition and need velocity and humanising.
- Libraries are large, and a few SDX packs run to hundreds of gigabytes; streaming needs an SSD, and insufficient RAM causes dropouts.
- Each expansion is licensed separately and must be registered again on a new machine; a session handover must list the libraries used.
- Room and bleed proportions do not carry between libraries, so a kit swap needs the mix rebuilt.
- It is a sampler and cannot invent sounds outside its libraries the way a synth can; unusual drums need another instrument.
- The plugin has latency that matters with electronic drums, so count it in live.

## Alternatives

EZdrummer is lighter and quicker to learn, with a crossgrade path from the same vendor. BFD3 goes deeper on kit pieces and mixer routing. Steven Slate Drums leans toward finished tones. The drum sampler usually divides work with Kontakt: Kontakt covers orchestra and keys, the kit stays here, and the mix unifies the room.

## First three things

Learn velocity layers and hit positions, then microphone balance on the mixer, then humanising a groove. Read the site's pages on the drum kit, drum machines and phase alongside it.

## Reader prerequisites and learning goals

Before reading, you should know how velocity layers and round robins work, what close and room microphones do, and that a MIDI groove is performance data rather than audio. If not, read the drum kit, drum machines and phase pages first. By the end you should be able to answer: when a drum sampler beats lighter EZdrummer or deeper BFD3; how to verify room balance and humanisation on one drum part; and how to budget disk, SSD and licences. All values are starting points or examples.

## Executable steps

1. Confirm SSD space and the authorisation route, and install only the SDX sets the project needs rather than several at once.
2. Drag in one groove and leave it untouched at first; hear the original velocities and ornaments.
3. On the mixer, work through close, overhead, room and bleed in order, balancing first as a starting point, then comparing in solo.
4. Break up repeated hits with velocity and humanisation, especially snare rolls and hi-hats.
5. After changing kits, rebuild the room balance instead of reusing the previous numbers.
6. When layering with a real kit, add weight to snare and kick and watch phase and alignment.
7. List the libraries and licences used on a handover; for live electronic drums, count the plug-in latency in monitoring.

## Concrete cases

Use groove-000007 (a 65 BPM rock kit) to test the room: the slow tempo leaves time for the tail and bleed to open up, so adjust one microphone at a time. Use groove-000000 (a 138 BPM funk kit) to check cymbals and repeated hits: dense hats expose false highs and mechanical snares immediately. Use groove-000005 (an 87 BPM hip-hop kit) for room-mic ratio: kick and snare have space, so a small change moves the front-to-back distance. Use groove-000002 (an 86 BPM soul kit) to test humanisation: the feel sits behind the beat, so check whether velocity and microtiming still feel played. All four tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-superior-drummer-en.svg","alt":"鼓采样器（Superior Drummer 一类）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Drum Samplers (Superior Drummer and Peers): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| More room microphones | Kit sits further back, bigger space | A/B at matched loudness |
| More close microphones | More intimate, more detail | Solo and compare |
| More humanisation (start small) | Looser, more played feel | Hear the same part twice |
| Velocity round robins | Repeats stop sounding mechanical | Listen to a snare roll |
| Rebalance after a kit swap | Consistent room feel | Compare the two kits |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Cymbals sound false or repeated | Weak point of sampled drums | Reduce repeats, change kit or use real cymbals |
| Playback dropouts | Large libraries, not enough RAM | SSD, more RAM, adjust streaming |
| Room feel changes after a kit swap | Ratios do not carry over | Rebuild the mixer balance |
| Kit will not open on another machine | Expansion licences are separate | Re-register and list libraries on handover |
| Drums sound like a loop | Groove not humanised | Edit velocity and microtiming |
| Latency in live monitoring | Plug-in delay | Include it in the monitoring setup |

## Exercises and acceptance criteria

Exercise one: adjust the room-mic ratio on groove-000007. Pass when front-to-back distance changes without a muddy bleed. Exercise two: humanise snare repetitions on groove-000000. Pass when repeats stop sounding mechanical and hat highs stay clean. Exercise three: edit microtiming on groove-000002. Pass when the feel stays behind the beat but sounds more played. All three mean the kit is usable in an arrangement.

```audiolab
{"type":"instrument","drum":"36","phrase":["36","38","42","38","36","42","38"],"label":"一组基本鼓点","label_en":"A basic kit pattern","hint":"先听底鼓与军鼓的力度差，再想房间麦加多少会改变前后距离","hint_en":"Hear the level difference between kick and snare first, then imagine how much room mic changes the front-to-back distance"}
```

## Related entries

See also: [[instrument:drum-kit]], [[glossary:drum-machine]], [[glossary:phase]].
:::
