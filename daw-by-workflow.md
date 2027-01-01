---
id: daw-by-workflow
site: prod
cat: C
order: 47
title: 按工作流选 DAW
title_en: Choosing a DAW by Workflow
summary: 先看编辑模型与交付方式，再决定用哪类 DAW，而不是比功能表。
summary_en: Choose a DAW by its editing model and delivery path, not by counting features on a chart.
level: standard
tags: [DAW, 选型, 工作流, 对比]
tags_en: [DAW, selection, workflow, comparison]
alias: [按工作流选 DAW, DAW 怎么选, 宿主选择, DAW by workflow]
links:
  - "[[glossary:daw]]"
  - "[[glossary:midi-protocol]]"
  - "[[instrument:drum-kit]]"
instances:
  - groove-000005 | 嘻哈鼓循环，适合对照循环与场景的工作方式，是这类交付的参照
  - openscore-000018 | 人声与钢琴的小品，适合对照录音与 comping 的工作方式，是录音类交付的参照
  - oga-000045 | 两分多钟的管弦片段，适合对照画面与时间码的工作方式，是配乐类交付的参照
  - atepp-001114 | 标注为现场演奏的叙事曲，一次成型，适合对照现场工作方式，是现场类交付的参照
sources:
  - 各类 DAW 的编辑模型与时间线结构——依据来自软件文档。
  - 录音、配乐与现场流程的差异，对照音乐制作流程资料整理。
tool_kind: guide
tool_vendor: —
tool_form: 流程
tool_platforms: [通用]
tool_price: 不适用
tool_jobs: [选型, 对比]
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="按工作流选 DAW">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">按工作流选 DAW</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">先看编辑模型与交付方式，再决定用哪类 DAW，而不是比功能表。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">要判断什么</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">选择表</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">三种情形</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">边界与坑</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">怎么开始</text>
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
功能表已经趋同，真正拉开差距的是编辑模型：它假设你从循环开始，还是从一条录好的时间线开始。先定工作流，再看软件。

## 要判断什么

三件事。素材怎么进来，决定录音、步进还是循环。工程怎么被改，决定线性时间线、片段网格还是乐谱。成果怎么交出去，决定视频、分谱还是现场。

## 选择表

按循环与场景搭歌，用 Ableton Live 的会话视图、Bitwig Studio 的模块化设备、FL Studio 的模式与步进；按多轨录音与 comping 做，用 Pro Tools 的播放列表、Studio One 的拖放与和弦轨、Cubase 的 VST 与表达；按画面与时间码做，用 Cubase 的视频轨、Logic Pro 的配乐工具、Pro Tools 的后期交换；现场演出用 Ableton Live 的片段触发或 Bitwig Studio 的场景；以乐谱为中心时，用 Dorico 或 Sibelius 出谱，DAW 只做音频。

## 三种情形

卧室做电子：Ableton Live 先搭八小节循环，鼓与贝斯定住再加和声层，判断标准是循环能否撑过两分钟。乐队录音：Pro Tools 或 Studio One，先定 48 kHz 与缓冲，录完全套鼓再 comping，判断标准是切点听不出来。短片配乐：Cubase 加 Dorico 或 Sibelius，先做速度映射再写主题，判断标准是画面切点与重音对齐。

## 边界与坑

- 换宿主的成本在快捷键、模板与旧工程，不在功能；两周内别指望同速。
- 插件格式是硬门槛，Pro Tools 只认 AAX，Logic Pro 只认 AU，Cubase 以 VST3 为主。
- 订阅停掉就打不开旧工程；买断版的跨版本升级通常另计。
- 现场用笔记本要关自动更新，准备备用机与离线工程。
- 没有一款在四类工作上都最好，副宿主通常只为交换存在。

## 怎么开始

用一周做四件真事：八小节循环、一次多轨录音的 comping、三十秒画面、一次彩排。哪件最顺手就选那款。读这里的常见 DAW 对比与数字音频工作站两页。

## 读者前提与学习目标

读前你需要知道录音、循环与乐谱三种素材进入方式的区别，也要大致了解自己交付的是音频、分谱还是现场工程。如果连 DAW 是什么还不清楚，先读「数字音频工作站」。学完这篇，你应该能回答：自己的工作流属于哪一类；功能表趋同之后真正的取舍判据是什么；以及怎么用一周的四件真事验证一款 DAW 是否顺手。文中的设置与时长都是起点或示例，不是标准答案。

```image
{"src":"assets/images/prod-daw-by-workflow.svg","alt":"按工作流选 DAW 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Choosing a DAW by Workflow: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 用一句话写清素材怎么进来、工程怎么被改、成果怎么交出去；写不出来就还没到选软件的阶段。
2. 按这句话把候选缩到两类：循环与场景类，或多轨录音与画面对齐类。
3. 核对插件格式：Pro Tools 只认 AAX、Logic Pro 只认 AU、Cubase 以 VST3 为主；手上的插件不支持就直接排除。
4. 用一周做四件真事：八小节循环、一次多轨 comping、三十秒画面、一次彩排。
5. 每件真事后记下哪一步最别扭，别只看完成没有。
6. 确认授权方式：订阅停掉会打不开旧工程，买断的跨版本升级通常另计。
7. 现场用途还要关自动更新、准备备用机与离线工程。

## 具体案例

用库里的 groove-000005（嘻哈鼓循环）对照循环与场景的工作方式：先在 Ableton Live 的会话视图里把八小节循环搭起来，判断标准是循环能否撑过两分钟。用 openscore-000018（人声与钢琴小品）对照录音与 comping：先定 48 kHz 与缓冲，录完再剪，判断标准是切点听不出来。用 oga-000045（两分多钟的管弦片段）对照画面对齐：先做速度映射再写主题，判断标准是画面切点与重音对齐。用 atepp-001114（标注为现场演奏的叙事曲）对照一次成型的现场工作方式。四首都在实例的清单里。

## 怎么听出来：参数与听感的对应

这里的听出来是听工作流是否顺手，判据落在交付物上：

| 工作流 | 要听与要看的判据 | 验证办法 |
|---|---|---|
| 循环式 | 八小节能否撑过两分钟 | 整段回放，不靠复制粘贴 |
| 录音式 | 剪辑点听不出来 | 蒙眼听 comp 前后 |
| 配乐式 | 画面切点与重音对齐 | 逐帧核对 |
| 现场式 | 触发不卡顿、可离线 | 彩排断网演练 |
| 以乐谱为中心 | 分谱可直接打印 | 导出 PDF 核对 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 换了宿主两个月还不顺手 | 成本在快捷键与模板 | 保留旧模板，别同时改工作流 |
| 插件在别的工程里消失 | 格式不兼容 | 换用宿主支持的格式 |
| 订阅停掉后旧工程打不开 | 授权绑定订阅 | 交付前导出音频或改买断 |
| 现场演到一半掉线 | 自动更新或网络问题 | 关更新、离线工程、备用机 |
| 四件真事里只有一件顺 | 选错了工作流类别 | 回到第一步重写那句话 |

## 练习与验收标准

练习一：用 groove-000005 在八小节里做出能撑两分钟的循环。验收：关掉重复段落仍能听出变化。练习二：用 openscore-000018 做一次 comp。验收：听不出剪点。练习三：用 oga-000045 对齐三十秒画面。验收：切点与重音同步。练习四：用 atepp-001114 做一次离线彩排。验收：断网也能完整跑完。四项里最顺的那款，就是该选的宿主。


## 四问自检：是什么、为什么、怎么听出来、哪里容易错

收尾时用四句话自检。是什么——这页解决的是哪一类具体工作，而不是一张功能清单；为什么——判据来自工作流、参数与听感的对应，不是名字或价格；怎么听出来——用实例里的真实曲目做等响 A/B，先对齐响度再判断；哪里容易错——版本、授权、交接与主观响度差是最常见的翻车点。四句都写得出来，才算把判据学会。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q e e q q e e","bpm":100,"label":"一个循环里的两种密度","label_en":"Two densities inside one loop","hint":"先听四拍，再想第二小节加进来的是鼓还是和声","hint_en":"Hear the four beats, then decide whether drums or harmony enter in the second bar"}
```

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:midi-protocol]]、[[instrument:drum-kit]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Choosing a DAW by Workflow">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Choosing a DAW by Workflow</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Choose a DAW by its editing model and delivery path, not by counting features on a chart.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What you are deciding</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">The decision table</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Three cases</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Limits and traps</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How to start</text>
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
Feature lists have converged. What separates DAWs is the editing model: whether it assumes you start from a loop or from a recorded timeline. Settle the workflow first, then look at software.

## What you are deciding

Three things. How material arrives decides recording, step entry or loops. How the project changes decides a linear timeline, a clip grid or a score. How the result leaves decides picture, parts or a stage. Write those three as one sentence and half the options disappear.

## The decision table

For songs built from loops and scenes, Ableton Live's Session view, Bitwig Studio's modular devices, FL Studio's patterns and step sequencer. For multitrack recording and comping, Pro Tools playlists, Studio One's drag-and-drop and chord track, Cubase's VST handling and expression. For picture and timecode, Cubase's video track, Logic Pro's scoring tools, Pro Tools for post exchange. For the stage, clip firing in Ableton Live or scenes in Bitwig Studio. When the score leads, write in Dorico or Sibelius and keep the DAW for audio.

## Three cases

A bedroom electronic track: one laptop and headphones, build an eight-bar loop in Ableton Live, fix drums and bass, then add harmony; the test is whether the loop survives two minutes. A band session: Pro Tools or Studio One, set 48 kHz and buffer size, track the kit, then comp; the test is that no edit is audible. A short film: Cubase plus Dorico or Sibelius, build the tempo map before the theme; the test is that cuts and accents land together.

## Limits and traps

- Switching hosts costs shortcuts, templates and old projects, not features; two weeks will not bring you back to speed.
- Plug-in format is a hard gate: Pro Tools takes AAX only, Logic Pro takes AU only, Cubase centres on VST3.
- Stop a subscription and old projects stop opening; perpetual licences usually charge for major upgrades.
- A laptop for live work needs automatic updates off, a spare machine and an offline copy of the project.
- No single DAW is best for electronic, recording, picture and stage; a second host usually exists only for exchange.

```image
{"src":"assets/images/prod-daw-by-workflow-en.svg","alt":"按工作流选 DAW 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Choosing a DAW by Workflow: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to start

Spend one week on four real tasks: an eight-bar loop, a multitrack comp, thirty seconds of picture, and one rehearsal. Pick the host that made the most of them natural, and bend it for the rest. Read Comparing DAWs and Digital Audio Workstation alongside.

## Reader prerequisites and learning goals

Before reading, you should know the difference between recording, loop and score as ways material arrives, and roughly whether you deliver audio, parts or a live project. If a DAW itself is new, read the Digital Audio Workstation page first. By the end you should be able to answer: which workflow category you belong to; what the real trade-off is once feature lists converge; and how one week of four real tasks tells you whether a host suits you. The settings and durations here are starting points or examples, not standard answers.

## Executable steps

1. Write one sentence saying how material arrives, how the project changes and how the result leaves; if you cannot, you are not ready to choose software.
2. Narrow candidates to two families: loops and scenes, or multitrack recording and picture alignment.
3. Check plug-in formats: Pro Tools takes AAX only, Logic Pro takes AU only, Cubase centres on VST3; drop anything you own that is unsupported.
4. Spend one week on four real tasks: an eight-bar loop, a multitrack comp, thirty seconds of picture and one rehearsal.
5. After each, note the step that felt most awkward, not just whether you finished.
6. Check licensing: a cancelled subscription stops old projects opening, and perpetual licences usually charge for major upgrades.
7. For stage use, disable automatic updates and keep a spare machine and an offline project.

## Concrete cases

Use groove-000005 (a hip-hop drum loop) for the loop-and-scene route: build an eight-bar loop in Ableton Live's Session view and ask whether it survives two minutes. Use openscore-000018 (voice and piano piece) for recording and comping: set 48 kHz and buffer, track, then edit, with the test that no cut is audible. Use oga-000045 (a two-minute orchestral passage) for picture: build the tempo map before the theme, with the test that cuts and accents land together. Use atepp-001114 (a ballade marked as live playing) for the one-take live route. All four are in the instance list.

## How to hear it: mapping parameters to sound

Here "hearing it" means hearing whether the workflow feels natural; the criteria land on the deliverable:

| Workflow | What to hear or see | How to verify |
|---|---|---|
| Loop-based | Whether eight bars survive two minutes | Play the whole passage without copy-paste |
| Recording | Edits are inaudible | Listen blind before and after the comp |
| Scoring | Cuts and accents align | Check frame by frame |
| Live | Triggers do not stutter and work offline | Rehearse with the network off |
| Score-led | Parts print directly | Check the exported PDF |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Still awkward after two months | The cost is shortcuts and templates | Keep old templates; do not change workflow at the same time |
| Plug-ins vanish in another project | Format incompatibility | Use a format the host supports |
| Old projects will not open after cancellation | Licence tied to subscription | Export audio before handoff or buy outright |
| Dropped out mid-show | Automatic update or network | Disable updates, use offline project and spare machine |
| Only one of four tasks felt natural | Wrong workflow family | Go back to step one and rewrite the sentence |

## Exercises and acceptance criteria

Exercise one: make an eight-bar loop from groove-000005 that survives two minutes. Pass when removing repeated sections still leaves audible change. Exercise two: comp openscore-000018 once. Pass when no cut is audible. Exercise three: align thirty seconds of picture on oga-000045. Pass when cuts and accents are synchronized. Exercise four: rehearse atepp-001114 offline. Pass when the whole take runs with the network off. The host that felt most natural in the most tasks is the one to choose.


## Self-check: what it is, why it works, how to hear it, where it goes wrong

Close with four sentences. What it is: the specific job this page helps with, not a feature list. Why it works: the criteria come from workflow, parameters and what you hear, not from names or prices. How to hear it: use the real tracks in the instance list for level-matched A/B. Where it goes wrong: versions, licensing, handoff and unequal loudness are the common failures. If all four can be written in your own words, the criteria are learned.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q e e q q e e","bpm":100,"label":"Two densities inside one loop","label_en":"Two densities inside one loop","hint":"Hear the four beats, then decide whether drums or harmony enter in the second bar","hint_en":"Hear the four beats, then decide whether drums or harmony enter in the second bar"}
```

## Related entries

See also: [[glossary:daw]], [[glossary:midi-protocol]], [[instrument:drum-kit]].
:::
