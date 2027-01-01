---
id: kontakt
site: prod
cat: C
order: 19
title: Kontakt（采样器）
title_en: Kontakt (Sampler)
summary: 采样库的通用宿主，音色真假取决于库与演奏法。
summary_en: A common host for sample libraries, where realism depends on the library and its articulations.
level: standard
tags: [插件, 采样器, 采样库, 配器]
tags_en: [plugin, sampler, sample library, orchestration]
alias: [Kontakt, Native Instruments Kontakt, 采样器, Kontakt Player]
tool_kind: plugin
tool_vendor: Native Instruments
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [编曲, 影视配乐, 游戏音频]
tool_verified: 2026-10-30
links:
  - "[[instrument:samplers]]"
  - "[[glossary:sampler]]"
  - "[[glossary:midi-protocol]]"
instances:
  - musicnet-000020 | 巴赫第三无伴奏大提琴组曲前奏，单声部弓法变化细，采样库的连奏与换弓一测就露（C1）。
  - atepp-001202 | 肖邦《船歌》，弱奏层次与踏板共鸣都很细，是钢琴采样库最难装像的部分（C1）。
  - mutopia-000053 | 普雷托里乌斯《一支玫瑰》，早期乐器与声部写法朴素，音色选择比技巧更关键（C1）。
  - atepp-000195 | 德彪西《月光》，钢琴采样库的踏板共鸣与弱奏层次很难同时顾到（C1）。
  - musicnet-000067 | 贝多芬弦乐四重奏，四件独奏乐器各自换弓，采样库的独立声部能力受考验（C1）。
sources:
  - Native Instruments 官方产品页的采样引擎、脚本与授权说明，参考公开资料。
  - 采样库的演奏法、键位切换与磁盘流式读取；采样惯例是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Kontakt（采样器）">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Kontakt（采样器）</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">采样库的通用宿主，音色真假取决于库与演奏法。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">适用工作</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">原理</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">边界</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">替代</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">上手</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">怎么听出来：参数与听感的对应</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## 适用工作

- 用采样库把一段管弦乐谱弹成可听的 mockup。
- 给流行与影视配乐铺真实乐器：弦乐、铜管、木管、打击乐。
- 用键位切换演奏法，在同一条轨上做连奏、断奏与颤音。
- 把多个音色组成一个 multi，一次加载整套编制。
- 给写好的 MIDI 换音色，比较不同库对同一段落的适配。
- 用脚本做自定义的演奏逻辑，并把一套编制的键位与力度习惯固定下来，换曲目时少调一遍。

## 原理

采样器把录音切成音区与力度层，按键时按音高与力度选样本，再用包络、滤波与调制把衔接补平。Kontakt 的核心是库格式与脚本引擎：库作者把样本、映射、演奏法与界面打包，用户加载后通过键位或控制器切换。磁盘流式读取让大库不必全进内存，代价是首次发声的延迟与硬盘占用。多个音色可存成 multi，随工程一起调用。脚本能改响应曲线与演奏法逻辑，但脚本随库走，不通用。

## 边界

- 免费 Player 只能跑厂商授权的库，第三方库通常要完整版，买库前先确认兼容。
- 大库占硬盘与内存，流式读取依赖 SSD；机械盘上换音色会明显等待。
- 演奏法靠键位切换，写 MIDI 时要留出切换键，否则段落之间会串音。
- 各厂商的键位切换不同，同一编制里统一键位要额外花时间。
- 它是采样器不是合成器，做不出现有库之外的声音；要新音色得另找合成器。
- 库与宿主有版本要求，工程交给别人前要核对 Kontakt 版本与库授权。

## 替代

Decent Sampler 免费且轻，适合小库；UVI Falcon 的合成与采样混合更灵活；HALion 在 Steinberg 生态里更顺。它常与 Superior Drummer 这类专用鼓采样器分工：Kontakt 管管弦与键盘，鼓组交给专用工具。轻量工程可先试免费采样器，确认音色方向再换大库。

## 上手

先学音区与力度层的概念，再学演奏法切换，最后学 multi 与内存管理。配合「采样器」「MIDI 协议」「配器」三篇读。

## 读者前提与学习目标

读前你需要知道音区、力度层与键位切换各是什么，也要能听出采样连奏在换弓处的缝隙；如果还不熟悉采样器，先读「采样器」与「MIDI 协议」。学完这篇，你应该能回答：什么工作该用采样库、什么工作该用合成器；免费 Player 与完整版怎么判断；以及怎么用一条大提琴线验证连奏与力度层。文中设置都是起点或示例。

```image
{"src":"assets/images/prod-kontakt.svg","alt":"Kontakt（采样器）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Kontakt (Sampler): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认库与 Kontakt 版本、授权方式，买库前核对 Player 是否支持。
2. 有一条旋律时先定音区与力度层，起点是让换层处听不出跳变。
3. 写 MIDI 时留出键位切换的位置，否则段落之间会串音。
4. 同一编制里统一各厂商的键位切换，起点是做一套模板，换曲目少调一遍。
5. 用 multi 一次加载整套编制，管理内存与磁盘流式读取，SSD 上更顺。
6. 用脚本固定响应曲线与演奏法习惯，注意脚本随库走、不通用。
7. 工程交给别人前核对 Kontakt 版本、库授权与键位模板。

## 具体案例

用库里的 musicnet-000020（巴赫第三无伴奏大提琴组曲前奏）测连奏与换弓：单声部弓法变化细，采样库的连奏一测就露。用 atepp-001202（肖邦《船歌》）测弱奏层次与踏板共鸣：这是钢琴采样库最难装像的部分。用 musicnet-000067（贝多芬弦乐四重奏）测独立声部能力：四件乐器各自换弓，合在一轨会露馅。用 atepp-000195（德彪西《月光》）同时测踏板与弱奏。四首都在实例的清单里。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 力度层增加 | 强弱过渡更平滑 | 听同一句的两遍 |
| 连奏采样 | 换弓缝隙变小 | 用大提琴线判断 |
| 键位切换留位 | 演奏法不串 | 检查 MIDI 轨道 |
| 流式预载 | 首次发声更快 | 换音色时计时 |
| 脚本统一 | 换曲目少调 | 对比模板前后 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 第三方库加载失败 | 免费 Player 不支持 | 确认授权或换完整版 |
| 换音色要等 | 机械盘与流式读取 | 用 SSD，减少同时加载 |
| 段落间串音 | MIDI 没留切换键 | 留出键位并重写 |
| 做不出现有库之外的声音 | 它是采样器不是合成器 | 另找合成器 |
| 别人打不开工程 | 版本或库授权不一致 | 交付前核对 |

## 练习与验收标准

练习一：用 musicnet-000020 做一条大提琴线，验收：换弓处听不到采样缝隙。练习二：用 atepp-001202 做弱奏层次，验收：力度层切换处没有跳变。练习三：用 musicnet-000067 做四件独立声部，验收：每件乐器各自换弓，合起来不串。三项通过，才算把采样库的演奏法学会。


## 四问自检：是什么、为什么、怎么听出来、哪里容易错

收尾时用四句话自检。是什么——这页解决的是哪一类具体工作，而不是一张功能清单；为什么——判据来自工作流、参数与听感的对应，不是名字或价格；怎么听出来——用实例里的真实曲目做等响 A/B，先对齐响度再判断；哪里容易错——版本、授权、交接与主观响度差是最常见的翻车点。四句都写得出来，才算把判据学会。

```audiolab
{"type":"instrument","gm":"Cello","synth":"bowed","phrase":["C3","G3","D4","A4","D4","G3"],"label":"一条待分句的大提琴线","label_en":"A cello line to phrase","hint":"先听换弓的缝隙，再想采样库的连奏要补哪一段","hint_en":"Hear the gaps between bow changes first, then imagine what a sampled legato has to fill"}
```

## 相关条目

进一步对照：[[instrument:samplers]]、[[glossary:sampler]]、[[glossary:midi-protocol]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Kontakt (Sampler)">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Kontakt (Sampler)</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">A common host for sample libraries, where realism depends on the library and its articulations.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Jobs it covers</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it works</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Limits</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Alternatives</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">First three things</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Reader prerequisites and learning goals</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Concrete cases</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How to hear it: mapping parameters to sound</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## Jobs it covers

- Play an orchestral score into an audible mockup with sampled instruments.
- Put real-sounding strings, brass, woodwind and percussion under pop and film cues.
- Switch articulations by key so one track can play legato, staccato and tremolo.
- Load a whole ensemble as a multi and recall it with the session.
- Write custom performance logic in script, and keep one set of key switches and velocity habits across a template so each new cue needs less setup.

## How it works

A sampler cuts recordings into key ranges and velocity layers, chooses a sample from pitch and velocity, and smooths the joins with envelopes, filters and modulation. Kontakt's centre is its library format and script engine: a library author packages samples, mappings, articulations and an interface, and the player switches between them by key or controller. Disk streaming keeps large libraries out of RAM, at the cost of first-note latency and drive space. Several instruments can be stored as a multi and recalled with the project. Scripts can change response curves and articulation logic, but a script belongs to its library and does not travel.

## Limits

- The free Player runs only vendor-authorised libraries; third-party libraries usually need the full version, so check compatibility before buying a library.
- Large libraries consume drive space and RAM, and streaming needs an SSD; on a mechanical drive, patch changes wait.
- Articulations are switched by keys, so MIDI must leave room for those keys or passages bleed into each other.
- It is a sampler, not a synthesizer; it cannot invent sounds outside its libraries, and new timbres require a synth.
- Key switches differ between vendors, so unifying them across one ensemble takes extra time.
- Libraries and hosts have version requirements, so confirm both before handing a session over.

## Alternatives

Decent Sampler is free and light for small libraries. UVI Falcon mixes sampling and synthesis more flexibly. HALion sits more naturally in a Steinberg workflow. Kontakt usually divides work with a dedicated drum sampler such as Superior Drummer: Kontakt covers orchestra and keys, the drum tool covers the kit. A light project can start with a free sampler to confirm the sound direction before moving to a large library.

## First three things

Learn key ranges and velocity layers, then articulation switching, then multis and memory management. Read the site's pages on samplers, the MIDI protocol and orchestration alongside it.

## Reader prerequisites and learning goals

Before reading, you should know what key ranges, velocity layers and key switches are, and be able to hear the gaps a sampled legato leaves at bow changes. If samplers are new, read the sampler and MIDI protocol pages first. By the end you should be able to answer: which jobs call for a sample library and which for a synth; how to judge the free Player against the full version; and how a cello line verifies legato and velocity layers. All settings are starting points or examples.

## Executable steps

1. Confirm the library and Kontakt versions and licence route; check Player support before buying a library.
2. For a melody, set key ranges and velocity layers first, starting where layer changes are inaudible.
3. Leave room for key switches when writing MIDI, or passages bleed into each other.
4. Unify key switches across vendors in one ensemble, starting with a template so each new cue needs less setup.
5. Load a whole ensemble as a multi and manage memory and disk streaming; SSDs behave better.
6. Use scripts to fix response curves and articulation habits, noting that a script belongs to its library and does not travel.
7. Before handoff, confirm the Kontakt version, library authorisation and key-switch template.

## Concrete cases

Use musicnet-000020 (Bach's Cello Suite No. 3 prelude) to test legato and bow changes: fine bowing in one line exposes a sampled legato at once. Use atepp-001202 (Chopin's Barcarolle) for quiet layers and pedal resonance: the hardest part for a piano library to emulate. Use musicnet-000067 (Beethoven's string quartet) for independent voices: four instruments changing bow on their own reveal a single-track setup. Use atepp-000195 (Debussy's Clair de Lune) to test pedal and quiet layers together. All four are in the instance list.

```image
{"src":"assets/images/prod-kontakt-en.svg","alt":"Kontakt（采样器）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Kontakt (Sampler): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| More velocity layers | Smoother dynamic transitions | Hear the same phrase twice |
| Legato samples | Smaller gaps at bow changes | Judge with a cello line |
| Key switches left in MIDI | Articulations do not bleed | Inspect the MIDI track |
| Streaming preload | Faster first note | Time a patch change |
| Unified script | Less setup per cue | Compare before and after the template |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Third-party library will not load | Free Player does not support it | Confirm authorisation or use the full version |
| Patch changes wait | Mechanical drive and streaming | Use an SSD; load fewer patches |
| Passages bleed into each other | No key-switch room in MIDI | Reserve keys and rewrite |
| Sounds outside the libraries are impossible | It is a sampler, not a synth | Use a synthesizer |
| Others cannot open the project | Version or library authorisation mismatch | Confirm before handoff |

## Exercises and acceptance criteria

Exercise one: make a cello line on musicnet-000020. Pass when bow changes show no sample gap. Exercise two: build quiet layers on atepp-001202. Pass when velocity-layer changes are inaudible. Exercise three: make four independent voices on musicnet-000067. Pass when each instrument changes bow on its own without bleeding. All three mean the library's articulations are under control.


## Self-check: what it is, why it works, how to hear it, where it goes wrong

Close with four sentences. What it is: the specific job this page helps with, not a feature list. Why it works: the criteria come from workflow, parameters and what you hear, not from names or prices. How to hear it: use the real tracks in the instance list for level-matched A/B. Where it goes wrong: versions, licensing, handoff and unequal loudness are the common failures. If all four can be written in your own words, the criteria are learned.

```audiolab
{"type":"instrument","gm":"Cello","synth":"bowed","phrase":["C3","G3","D4","A4","D4","G3"],"label":"一条待分句的大提琴线","label_en":"A cello line to phrase","hint":"先听换弓的缝隙，再想采样库的连奏要补哪一段","hint_en":"Hear the gaps between bow changes first, then imagine what a sampled legato has to fill"}
```

## Related entries

See also: [[instrument:samplers]], [[glossary:sampler]], [[glossary:midi-protocol]].
:::
