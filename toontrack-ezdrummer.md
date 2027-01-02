---
id: toontrack-ezdrummer
site: prod
cat: C
title: EZdrummer 鼓音源
title_en: Toontrack EZdrummer
summary: 打开就能用的鼓音源，律动多、混音成品化，深度调整要让位给 Superior。
summary_en: A drum instrument that works on open, rich in grooves and mix-ready, while deep editing belongs to Superior.
level: standard
tags: [鼓, 采样库, 编曲, 律动]
tags_en: [drums, sample library, arranging, groove]
alias: [EZdrummer, Toontrack, EZX, 鼓音源, 虚拟鼓]
order: 29
tool_kind: instrument
tool_vendor: Toontrack
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [编曲, 录音, 现场演出]
tool_verified: 2026-10-30
links:
  - "[[instrument:drum-kit]]"
  - "[[glossary:velocity]]"
  - "[[glossary:sampler]]"
instances:
  - groove-000000 | 138 BPM 的放克鼓组，是这类音源最常被要求快速交付的律动；这是该工具常见产出的参照（C1）
  - groove-000002 | 86 BPM 的灵魂乐律动，用来对照慢速下 ghost note 与开镲的细节；这是该工具常见产出的参照（C1）
  - groove-000014 | 116 BPM 的爵士放克，含大量过门与变化，适合检验 groove 编辑的灵活度；这是该工具常见产出的参照（C1）
  - groove-000007 | 65 BPM 的摇滚律动，动态跨度大，能听出预设混音对强弱的压缩程度；这是该工具常见产出的参照（C1）
sources:
  - 产品定位、核心库与扩展包结构（厂商公开页面）。
  - 授权与许可转移方式，参考厂商授权说明。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 它能完成什么

给 demo 快速配一套能听的鼓，不必自己编每一击。用 groove 浏览器按风格与 BPM 找律动，拖进工程再改。用 Tap2Find 敲一段节奏，让它找相近的律动。用 Bandmate 按参考曲找鼓组。用 Song Track 排主歌、副歌与过门。它也能给现场演出当鼓机。做广告与短视频时，它能在半小时内交出可用鼓轨。用电鼓演奏自己的节奏。把鼓分轨导出给混音。

## 它怎么工作

采样鼓加预制混音：每套鼓自带 room、压缩与 EQ 的成品感，打开就能用。核心库十几 GB，装完即可用，加载通常在几秒内；采样按鼓件与力度分层。混音预设可以整体换，也能只换某个鼓件。MIDI 律动按风格、拍号与复杂度组织，可整体移调到工程，拖拽后仍保留原律动的力度与装饰音。鼓件通过 keyswitch 与 CC4 控制开镲，电鼓可映射。多输出能把底鼓、军鼓、room 分开。

## 边界与坑

第一，声音已经混过：想换军鼓、调 bleed、重做 room，得上 Superior Drummer 3。第二，麦克风与泄漏控制有限，做精细鼓混音会不够。第三，groove 直接用会太标准，要改力度与微时序，否则和 loop 一样死。第四，风格靠 EZX 扩展，核心库覆盖有限，每个扩展几 GB，核心库的军鼓与镲片选择比扩展少。第五，授权绑定账户，转售要走厂商的许可转移流程。第六，电鼓的 hi-hat 与边击支持不如高端模块细。第七，它不做鼓替换与音高检测，对齐原始录音要别的工具，别指望它当采样器。第八，界面信息密度高，第一次找功能会慢。

## 替代与搭配

要深度混音与采样替换，换 Superior Drummer 3；要更宽的多风格覆盖，换 Addictive Drums；要电子鼓机，换 Battery 或硬件；只做编程鼓，买 Battery 加采样更自由；要管弦打击乐，另找专用打击乐库。它常与总线压缩、并行失真搭配，把 demo 鼓做出冲击。

## 上手路径

先学 groove 搜索与拖拽、多输出、力度与微时序调整。先拿一首 8 小节的样曲试完整个流程，再读这里的鼓组、力度、微时序与律动三篇。

## 上手操作

1. 先确认授权方式与核心库安装，并给后续 EZX 扩展留出磁盘空间。
2. 用 Tap2Find 或按风格与 BPM 搜索找到律动，拖进八小节工程。
3. 先改力度与微时序，别把搜索到的 groove 原样交出去。
4. 用 Song Track 排主歌、副歌与过门，确认段落衔接。
5. 打开多输出，把底鼓、军鼓与 room 分开，方便后面混音。
6. 用总线压缩与并行失真做冲击，起点取少量，再等响 A/B。
7. 需要换军鼓、调泄漏或重做 room 时，转到 SD3，而不是在这里硬调。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 改力度（起点） | 不再机械 | 同一段听两遍 |
| 微时序后移 | 律动更松 | 与网格对照 |
| 多输出分开 room | 混音空间可控 | 逐路 solo 对比 |
| 总线压缩少量 | 冲击更靠前 | 等响 A/B |
| 换 EZX 扩展 | 风格更贴题 | 两库 A/B |

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 鼓轨太标准像 loop | 直接用 groove 没改 | 改力度与微时序 |
| 想换军鼓却做不到 | 成品混音的限制 | 转到 SD3 |
| 房间与泄漏不够细 | 麦克风控制有限 | 用多输出或转 SD3 |
| 风格覆盖不够 | 核心库有限 | 加 EZX 扩展或换库 |
| 换机后打不开 | 授权绑定账户 | 按官方转移流程处理 |
| 电鼓 hi-hat 不细 | 模块支持有限 | 换高端模块或重做映射 |

```audiolab
{"type":"instrument","drum":"38","synth":"perc","phrase":["36","38","42","36","38","42","38","46"],"label":"一条预制鼓律动","label_en":"A mix-ready drum pattern","hint":"先听军鼓与踩镲的力度差，再想真人鼓手会怎么改","hint_en":"Hear the level difference between snare and hats, then ask how a drummer would change it"}
```

## 相关条目

进一步对照：[[instrument:drum-kit]]、[[glossary:velocity]]、[[glossary:sampler]]。
:::

::: en
## What it lets you finish

A demo gets a presentable drum part without writing every hit. The groove browser finds patterns by style and tempo, dragged in and edited. Tap2Find takes a tapped rhythm and returns close matches. Bandmate suggests kits from a reference track. Song Track lays out verses, choruses and fills. It can also serve as a live drum machine. Electronic drums can play parts live, and an ad can get a usable drum track within half an hour. Drum stems can be exported for mixing.

## How it works

Sampled drums with built-in processing: each kit arrives with room, compression and EQ already shaping a finished sound. The core library is around fifteen gigabytes and usually loads in seconds; samples are layered by drum and velocity. MIDI grooves are organised by style, meter and complexity and can be transposed to the project, and a dragged groove keeps its velocities and ornaments. The mix preset can be swapped as a whole or per drum. Articulations use keyswitches, open hi-hat follows CC4, and electronic kits can be mapped. Multiple outputs separate kick, snare and room.

## Limits and traps

The sound is already mixed: replacing a snare, adjusting bleed or rebuilding the room requires Superior Drummer 3. Microphone and leakage control are limited, which shows in detailed drum mixing. Grooves used as-is sound generic, so velocity and microtiming need editing or the part feels like a loop. Styles depend on EZX expansions, the core library is limited, core snare and cymbal choices are fewer than in the expansions, and each expansion takes a few gigabytes. Authorisation is account-bound, and resale must go through the vendor's transfer process. Electronic hi-hat and rim response are less detailed than on high-end modules. It does no drum replacement or pitch detection, so aligning an original recording needs another tool, and it should not be treated as a sampler. The interface is dense, which slows a first visit.

## Alternatives and pairings

For deep mixing and sample replacement, Superior Drummer 3; for broader multi-style coverage, Addictive Drums; for electronic drum machines, Battery or hardware; for pure programming, Battery with your own samples is freer; for orchestral percussion, a dedicated percussion library. It pairs with bus compression and parallel distortion to give demo drums impact.

## First three things to learn

Learn groove search and drag-and-drop, multiple outputs, and velocity with microtiming. Take one eight-bar song through the whole chain, then read the site's drum kit, velocity, and microtiming and groove entries.

## Walkthrough

1. Confirm the authorisation route and the core library installation, and leave disk space for later EZX expansions.
2. Find a groove with Tap2Find or by style and tempo, then drag it into an eight-bar session.
3. Edit velocity and microtiming first; do not hand over a searched groove untouched.
4. Lay out verses, choruses and fills on Song Track and check the transitions.
5. Enable multiple outputs so kick, snare and room can be mixed separately.
6. Add impact with bus compression and parallel distortion, starting small and checking at matched loudness.
7. When a snare swap, bleed change or rebuilt room is needed, move to SD3 rather than forcing it here.

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| Velocity edited (starting point) | Less mechanical | Hear the same part twice |
| Microtiming pushed back | Looser feel | Compare against the grid |
| Room on separate outputs | Mix space is controllable | Solo each output |
| Small bus compression | Impact moves forward | A/B at matched loudness |
| EZX expansion swapped | Style fits better | Compare the two libraries |

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Drums sound like a loop | Groove used as searched | Edit velocity and microtiming |
| Snare cannot be replaced | Limit of a mix-ready sound | Move to SD3 |
| Room and bleed not detailed enough | Limited microphone control | Use multiple outputs or move to SD3 |
| Style coverage runs out | Limited core library | Add an EZX or change library |
| Kit will not open on another machine | Licence tied to an account | Follow the official transfer process |
| Electronic hi-hat lacks detail | Limited module support | Use a higher-end module or remap |

## Exercises and acceptance criteria

Exercise one: find a groove for groove-000000 and turn it into an eight-bar test. Pass when velocity and microtiming stop it sounding like a loop. Exercise two: work on ghost notes and open hats on groove-000002. Pass when the slow detail stays clear and the feel remains played. Exercise three: set up multiple outputs and bus compression on groove-000007. Pass when the dynamic span survives and impact moves forward rather than just getting louder. All three mean a quick drum track has become usable material.

```audiolab
{"type":"instrument","drum":"38","synth":"perc","phrase":["36","38","42","36","38","42","38","46"],"label":"一条预制鼓律动","label_en":"A mix-ready drum pattern","hint":"先听军鼓与踩镲的力度差，再想真人鼓手会怎么改","hint_en":"Hear the level difference between snare and hats, then ask how a drummer would change it"}
```

### Related entries

See also: [[instrument:drum-kit]], [[glossary:velocity]], [[glossary:sampler]].
:::
