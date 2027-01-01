---
id: fmod
site: prod
cat: C
order: 45
title: FMOD（游戏音频中间件）
title_en: FMOD
summary: 以事件与参数驱动的游戏音频中间件，小团队上手快，集成直接。
summary_en: Event-driven game audio middleware with a short path from asset to running game, especially for small teams.
level: standard
tags: [游戏音频, 中间件, 交互音乐, 实现]
tags_en: [game audio, middleware, interactive music, implementation]
alias: [FMOD, FMOD Studio, Firelight FMOD, 游戏音频中间件]
links:
  - "[[glossary:sound-design]]"
  - "[[glossary:automation]]"
  - "[[instrument:drum-kit]]"
instances:
  - oga-000018 | 场景循环曲，长度与配器适合做区域音乐，是场景音乐的参照
  - oga-000021 | 洞穴环境曲，动态平缓，适合对照参数驱动的环境层，是环境音乐的参照
  - oga-000002 | 行动段配乐，节奏密集，可对照快节奏事件的切换，是行动段配乐的参照
  - oga-000024 | 追逐曲，段落推进明显，适合对照强度参数，是追逐段落的参照
  - oga-000088 | 二十多秒的循环，是循环点与过渡的参照
sources:
  - FMOD Studio 的 Event、参数、Snapshot 与 Live Update，对照Firelight 公开文档整理。
  - 运行时的 bank 加载与引擎集成（官方集成文档）。
tool_kind: middleware
tool_vendor: Firelight Technologies
tool_form: 桌面应用
tool_platforms: [macOS, Windows]
tool_price: 按量
tool_jobs: [游戏音频, 交互音乐, 声音设计, 实现]
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="FMOD（游戏音频中间件）">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">FMOD（游戏音频中间件）</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">以事件与参数驱动的游戏音频中间件，小团队上手快，集成直接。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">它能完成什么</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">它怎么工作</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">边界与坑</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">替代与搭配</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">上手路径</text>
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
FMOD 的路线是把复杂度压到能在一周内跑通：素材导入、事件搭好、参数一挂，游戏里就能听见。对独立团队，这比功能表上的深度更重要。

## 它能完成什么

一周内把三层战斗音乐接进 Unity 原型，开战、受伤与胜利各有层次。用参数控制城市昼夜的配器，白天加弦乐，夜里换合成铺底。给载具做随速度变化的引擎声，音高与滤波一起走。用 snapshot 做水下与室内的整体滤波与混响。在编辑器里连上运行中的游戏，边玩边调混音。

## 它怎么工作

Event 里放音轨与乐器，参数驱动音高、音量、效果与音轨的启停。Snapshot 叠加全局的总线状态，进出水下时一次切换。Live Update 让编辑器回连运行中的游戏，改完立刻能听。运行时由 API 加载 bank，再按事件路径播放；内置效果、3D 衰减与声部管理都在中间件里完成。

## 边界与坑

- 大型项目的状态与总线治理不如 Wwise 细，需要自建命名、分层与文档。
- bank 与引擎插件版本要锁，升级一方就要回归测试。
- 编辑器只跑 Windows 与 macOS，Linux 只作为运行时目标。
- 授权按项目规模分档，免费档有条件，条款要按当前官方页面核对。
- 不是 DAW，长时间线与复杂编曲仍要回宿主完成。
- 调试依赖游戏端日志，编辑器里看不到全部运行时问题。

## 替代与搭配

Wwise 适合复杂状态与多平台大团队；Unity 内置音频够原型与小型项目；MetaSounds 是 Unreal 的原生路线。与 DAW 的分工同 Wwise：宿主出素材与循环点，FMOD 做事件、混合与真机验证。音乐需要出谱时，交给 Dorico 或 Sibelius 定稿，再按段落切进事件。

## 上手路径

先学 Event 与参数、Snapshot、bank 构建与 Live Update。读这里的游戏音频导论、交互音乐与自适应音频、游戏循环与交互层，用一个昼夜切换的场景走完导进到真机。

## 读者前提与学习目标

读前你需要知道 Event、参数与 bank 是什么，也要能听出分层音乐里哪一层在随强度进入；如果还没接触过游戏音频，先读「游戏音频导论」。学完这篇，你应该能回答：什么规模的项目值得上中间件；Event 与 DAW 时间线的区别在哪；以及怎么用一个昼夜场景验证从导入到真机的链路。文中时长与层级数都是起点或示例。

```image
{"src":"assets/images/prod-fmod.svg","alt":"FMOD（游戏音频中间件）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for FMOD: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先在一个小场景里定义参数（如强度或昼夜），起点取 0 到 1 的连续量。
2. 把素材导入并搭成 Event，参数驱动音高、音量、效果与音轨启停。
3. 用 Snapshot 叠加全局总线状态，进出水下或室内时一次切换。
4. 在编辑器里连上运行中的游戏，用 Live Update 边玩边调。
5. 构建 bank 并由 API 按事件路径播放，确认 3D 衰减与声部管理在中间件里完成。
6. 锁定 bank 与引擎插件版本，升级一方就要回归测试。
7. 在真机上核对日志，编辑器里看不到全部运行时问题。

## 具体案例

用库里的 oga-000018（场景循环曲）做区域音乐：把循环导入 Event，用参数控制配器随昼夜变化，判断标准是切换时没有断点。用 oga-000021（洞穴环境曲）对照参数驱动的环境层：动态平缓，适合验证参数曲线是否平滑。用 oga-000002（行动段配乐）对照快节奏事件切换：节奏密集，检验层与层之间的对齐。用 oga-000024（追逐曲）验证强度参数：段落推进明显，参数升高时应先加打击层。用 oga-000088（二十多秒的循环）核对循环点与过渡。五首都列在实例的清单里。

## 怎么听出来：参数与听感的对应

| 参数动作 | 听感变化 | 验证办法 |
|---|---|---|
| 参数升高 | 新层进入、配器变厚 | 在真机上缓慢推动参数 |
| Snapshot 切换 | 整体滤波与混响改变 | 进出场景时对比 |
| 循环点对齐 | 首尾没有咔嗒 | 连听两遍 |
| 3D 衰减 | 距离越远越闷、越小 | 在游戏里走动 |
| Live Update | 改动即时可听 | 断开连接前后对比 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 大项目状态混乱 | 治理不如 Wwise 细 | 自建命名、分层与文档 |
| 升级后声音不对 | bank 与插件版本不一致 | 锁定版本并回归测试 |
| Linux 上打不开编辑器 | 只支持运行时 | 在 Windows 或 macOS 上制作 |
| 授权条款不清楚 | 按项目规模分档 | 按当前官方页面核对 |
| 编辑器里正常、游戏里没有 | 运行时问题 | 查游戏端日志 |

## 练习与验收标准

练习一：用 oga-000018 做一个昼夜切换场景。验收：参数推到两端时配器不同，中间没有断点。练习二：用 oga-000024 做强度分层。验收：参数升高时打击层先进入，且切换不突兀。练习三：用 oga-000088 核对循环点。验收：连听两遍听不到咔嗒。三项通过，才算把导入到真机的链路跑通。


## 四问自检：是什么、为什么、怎么听出来、哪里容易错

收尾时用四句话自检。是什么——这页解决的是哪一类具体工作，而不是一张功能清单；为什么——判据来自工作流、参数与听感的对应，不是名字或价格；怎么听出来——用实例里的真实曲目做等响 A/B，先对齐响度再判断；哪里容易错——版本、授权、交接与主观响度差是最常见的翻车点。四句都写得出来，才算把判据学会。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q e e q e e q q","bpm":110,"label":"随强度参数变化的脉冲","label_en":"A pulse that follows an intensity parameter","hint":"先听这个节奏型，再想参数升高时哪一层先加进来","hint_en":"Hear the pattern, then decide which layer enters first as the parameter rises"}
```

## 相关条目

进一步对照：[[glossary:sound-design]]、[[glossary:automation]]、[[instrument:drum-kit]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="FMOD">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">FMOD</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Event-driven game audio middleware with a short path from asset to running game, especially for</text>
  <text x="36" y="94" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">small teams.</text>
  <line x1="36" y1="120" x2="884" y2="120" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="152" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="152" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What it lets you finish</text>
  <rect x="36" y="177" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="177" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="200" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="200" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it works</text>
  <rect x="36" y="225" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="225" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="248" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="248" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Limits and traps</text>
  <rect x="36" y="273" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="273" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="296" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="296" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Alternatives and pairings</text>
  <rect x="36" y="321" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="321" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="344" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="344" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">First three things to learn</text>
  <rect x="36" y="369" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="369" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="392" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="392" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Reader prerequisites and learning goals</text>
  <rect x="36" y="417" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="417" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="440" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="440" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps</text>
  <rect x="36" y="465" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="465" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="488" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="488" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Concrete cases</text>
  <rect x="36" y="513" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="513" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="536" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="536" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How to hear it: mapping parameters to sound</text>
  <rect x="36" y="561" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="561" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="584" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="584" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
The FMOD route compresses complexity into something that runs within a week: import assets, build an event, attach a parameter, hear it in the game. For an independent team that matters more than depth on a feature chart.

## What it lets you finish

Get three layers of combat music into a Unity prototype in a week, with separate layers for engagement, damage and victory. Drive the orchestration of a town by time of day, adding strings by day and a synth bed at night. Build a vehicle engine that follows speed, with pitch and filtering moving together. Use snapshots for the overall filtering and reverb underwater and indoors. Connect the editor to a running build and mix while playing.

## How it works

Events hold tracks and instruments; parameters drive pitch, level, effects and whether a track plays. Snapshots stack global bus states, so entering water is one switch. Live Update reconnects the editor to a running game, and changes are audible immediately. At runtime the API loads banks and plays events by path; built-in effects, 3D attenuation and voice management happen inside the middleware.

## Limits and traps

- State and bus governance for very large projects is less detailed than Wwise, so naming, layering and documentation must be invented locally.
- Bank and engine plug-in versions must be locked; upgrading one side requires a regression pass.
- The editor runs only on Windows and macOS; Linux is a runtime target, not an authoring host.
- Licensing is tiered by project scale, the free tier has conditions, and the terms must be read on the current official page.
- It is not a DAW; long-form editing and complex arrangement still happen in a host.
- Debugging leans on game-side logs; the editor does not show every runtime problem.

## Alternatives and pairings

Wwise suits complex state logic and large multiplatform teams. Unity's built-in audio is enough for prototypes and small titles. MetaSounds is the native route in Unreal. The split with a DAW is the same as with Wwise: the host supplies assets and loop points, FMOD handles events, blending and device checks. When the music needs a score, finish it in Dorico or Sibelius and cut it into events by section.

## First three things to learn

Events and parameters, snapshots, and bank builds with Live Update. Then read Introduction to Game Audio, Interactive and Adaptive Music, and Game Loops and Interactive Layers, and take one day-night scene from import to device.

## Reader prerequisites and learning goals

Before reading, you should know what an event, a parameter and a bank are, and be able to hear which layer enters as intensity rises in layered music. If game audio is new, read the introduction to game audio first. By the end you should be able to answer: what scale of project justifies middleware; how an event differs from a DAW timeline; and how a day-night scene verifies the path from import to device. Durations and layer counts are starting points or examples.

## Executable steps

1. Define a parameter in one small scene — intensity or time of day, starting as a continuous 0 to 1 value.
2. Import assets and build an event; let the parameter drive pitch, level, effects and whether a track plays.
3. Stack global bus states with snapshots, so entering water or a room is one switch.
4. Connect the editor to a running game and mix while playing through Live Update.
5. Build banks and play events by path through the API; 3D attenuation and voice management happen inside the middleware.
6. Lock bank and engine plug-in versions; upgrading one side requires a regression pass.
7. Check game-side logs on device; the editor does not show every runtime problem.

## Concrete cases

Use oga-000018 (a scene loop) for area music: import the loop into an event, drive orchestration with a parameter for day and night, and listen for breaks at the switch. Use oga-000021 (a cave ambience) for parameter-driven layers: its calm dynamics suit a smooth parameter curve. Use oga-000002 (an action cue) for fast event switching: dense rhythm tests alignment between layers. Use oga-000024 (a chase cue) for the intensity parameter: with clear sections, raising it should bring a percussion layer in first. Use oga-000088 (a twenty-second loop) to check loop points and transitions. All five are in the instance list.

```image
{"src":"assets/images/prod-fmod-en.svg","alt":"FMOD（游戏音频中间件）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for FMOD: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Parameter action | What changes | How to verify |
|---|---|---|
| Parameter rises | A new layer enters, orchestration thickens | Push the parameter slowly on device |
| Snapshot switch | Overall filtering and reverb change | Compare entering and leaving the scene |
| Loop points aligned | No click at the seam | Listen twice through |
| 3D attenuation | Quieter and duller with distance | Walk around in the game |
| Live Update | Edits audible immediately | Compare before and after disconnecting |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| State logic messy in a large project | Governance is less detailed than Wwise | Invent naming, layering and documentation |
| Sound wrong after upgrade | Bank and plug-in versions mismatch | Lock versions and run a regression |
| Editor will not open on Linux | Runtime target only | Author on Windows or macOS |
| Licence terms unclear | Tiered by project scale | Read the current official page |
| Fine in editor, silent in game | Runtime issue | Check game-side logs |

## Exercises and acceptance criteria

Exercise one: build a day-night scene on oga-000018. Pass when the orchestration differs at both ends of the parameter with no break in between. Exercise two: build intensity layers on oga-000024. Pass when the percussion layer enters first and the switch is not abrupt. Exercise three: check the loop point on oga-000088. Pass when two consecutive plays reveal no click. All three mean the import-to-device path works.


## Self-check: what it is, why it works, how to hear it, where it goes wrong

Close with four sentences. What it is: the specific job this page helps with, not a feature list. Why it works: the criteria come from workflow, parameters and what you hear, not from names or prices. How to hear it: use the real tracks in the instance list for level-matched A/B. Where it goes wrong: versions, licensing, handoff and unequal loudness are the common failures. If all four can be written in your own words, the criteria are learned.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q e e q e e q q","bpm":110,"label":"A pulse that follows an intensity parameter","label_en":"A pulse that follows an intensity parameter","hint":"Hear the pattern, then decide which layer enters first as the parameter rises","hint_en":"Hear the pattern, then decide which layer enters first as the parameter rises"}
```

## Related entries

See also: [[glossary:sound-design]], [[glossary:automation]], [[instrument:drum-kit]].
:::
