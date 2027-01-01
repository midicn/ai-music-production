---
id: wwise
site: prod
cat: C
order: 44
title: Wwise（游戏音频中间件）
title_en: Wwise
summary: 面向游戏与交互媒体的音频中间件，把素材接成状态、事件与可调的混音。
summary_en: Game audio middleware that turns finished assets into events, states and a mix that responds to play.
level: standard
tags: [游戏音频, 中间件, 交互音乐, 实现]
tags_en: [game audio, middleware, interactive music, implementation]
alias: [Wwise, Audiokinetic Wwise, 游戏音频中间件, Wwise 集成]
links:
  - "[[glossary:sound-design]]"
  - "[[glossary:stems]]"
  - "[[instrument:drum-kit]]"
instances:
  - oga-000004 | 分层战斗曲，节奏密度高，是状态切换与循环点的参照
  - oga-000009 | 短循环的海滩环境曲，适合对照探索状态的淡入淡出，是场景循环的参照
  - oga-000011 | Boss 战音乐，段落清楚，可对照分段与转场的写法，是 Boss 音乐的参照
  - oga-000053 | 不到两秒的 fanfare，是奖励提示与 stinger 的参照
  - oga-000045 | 两分多钟的管弦片段，可对照叙事段落怎样被切成可触发的小节，是长段配乐的参照
sources:
  - Wwise 的 Event、Actor-Mixer 与 Interactive Music 结构——依据来自Audiokinetic 公开文档。
  - 状态、开关与 RTPC 的分工，对照游戏音频实现资料整理。
tool_kind: middleware
tool_vendor: Audiokinetic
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
Wwise 不是用来写音乐的，它解决的是另一件事：同一批素材，怎样随玩家的位置、血量与选择，变成不同的音乐与音效。作曲在 DAW 完成，Wwise 负责它们何时响、怎样叠、怎样收。

## 适用工作

把探索与战斗两条循环接成随状态切换的系统，切换点落在小节线上。为 Boss 战做分段音乐，血量变化时转场而不打断节拍。把脚步声的随机容器接到材质开关上，草地与石板各有一套。给对白设优先级与并发上限，避免三个人同时说话。在真机上跑 Profiler，找出爆音、声部超限与 CPU 峰值。

## 原理

Event 是最小触发单位，内部挂容器与音源。Actor-Mixer 组织总线、衰减与效果；State、Switch 与 RTPC 分别处理离散状态、分类切换与连续参数。Interactive Music 用 segment、stinger 与 transition 拼出可变的音乐结构。集成到 Unity 或 Unreal 由官方插件与代码完成，运行时加载 SoundBank。

## 边界

- 不是作曲工具，音乐与音效仍在 DAW 里做完再导入，循环点也要在 DAW 里定。
- 必须有人写集成与事件调用，纯音频人无法独立上线，和程序员的接口要提前约定。
- Wwise 版本与引擎插件版本要锁死，升级一方就要做一轮回归。
- 授权按项目规模分档，条款要按当前官方页面核对，不能沿用旧项目的理解。
- 素材本身不好，中间件不会补救；混音问题在总线里调，不要在容器里堆效果。

## 替代

FMOD 在中小项目上更快，学习曲线更短；Unity 内置音频与 MetaSounds 在原型阶段够用。与 DAW 的分工是固定的：DAW 出素材、循环点与初始混音，Wwise 负责触发、混合与真机验证。

## 上手

先学 Event 与容器、State 与 Switch 与 RTPC 的区别、Profiler 真机连接。读这里的游戏音频导论、交互音乐与自适应音频、游戏循环与交互层，用一个两层循环走完导入到真机。

## 读者前提与学习目标

读前你需要能在 DAW 里做完素材与循环点，也知道 stinger 与状态切换大致指什么；不熟悉时先读这里的游戏音频导论与游戏循环两篇。学完这篇，你应该能回答：什么项目值得上 Wwise、什么时候 FMOD 或引擎内置音频就够；怎么把一个两层循环从导入走到真机验证；以及 DAW 与中间件之间那条分工线为什么不能省。文中数值都是起点或示例。

```image
{"src":"assets/images/prod-wwise.svg","alt":"Wwise（游戏音频中间件）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Wwise: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先在 DAW 里做完素材、循环点与初始混音，别把作曲搬进中间件。
2. 和程序员约定 Event 命名与调用接口，避免后期对不上号。
3. 导入两层循环，建 Event 与容器，用 State 接探索与战斗的切换。
4. 把切换点落在小节线上（起点做法），试听有没有打断拍子。
5. 脚步声接材质 Switch 与随机容器；对白设优先级与并发上限。
6. 锁死 Wwise 与引擎插件版本，改动一方就做一轮回归。
7. 把 Profiler 连到真机，查爆音、声部超限与 CPU 峰值。

## 具体案例

用 oga-000004（分层战斗曲，节奏密度高）对照状态切换与循环点，先确认切换不打断节拍。用 oga-000009（短循环的海滩环境曲）试探索状态的淡入淡出，听两层之间是否自然。用 oga-000011（Boss 战音乐，段落清楚）试分段与转场，把段落切成可触发的段。用 oga-000053（不到两秒的 fanfare）做奖励提示与 stinger。用 oga-000045（两分多钟的管弦片段）试把叙事段落切成可触发的小节。五首都在实例清单里，可逐条回放复核。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 切换点落在小节线 | 转场不打断节拍 | 听切换前后各两拍 |
| 淡入淡出加长（起点） | 状态变化更自然 | 真机 A/B |
| 脚步用随机容器 | 重复感减少 | 连听十步 |
| 对白并发上限降低 | 角色不抢话 | 让三人同时说话 |
| Profiler 查声部 | 不再爆音 | 看峰值与上限 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 切换时拍子断了 | 循环点没对齐 | 回 DAW 重定循环点 |
| 真机爆音或声部超限 | 并发没有限制 | 设上限并用 Profiler 查 |
| 升级后行为变了 | 版本没锁 | 锁版本并做回归 |
| 素材本身不好 | 中间件不补救 | 回 DAW 重做素材与混音 |
| 纯音频人无法上线 | 缺集成与事件调用 | 提前与程序员定接口 |
| 授权条款与旧项目不同 | 按项目规模分档 | 核对当前官方页面 |

## 练习与验收标准

练习一：在 oga-000004 上做两层循环的状态切换，验收：切换点落在小节线上，拍子不断。练习二：在 oga-000053 上做奖励 stinger，验收：提示音不与当前段落抢拍。练习三：在 oga-000011 上做 Boss 段落转场并连真机 Profiler，验收：没有爆音、声部超限与 CPU 峰值。三项通过，才算把两层循环从导入走到了真机。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e e e e e e e","bpm":140,"label":"战斗状态的密度","label_en":"The density of a combat state","hint":"先听八分脉冲，再想它怎样从探索段的稀疏淡入","hint_en":"Hear the eighth-note pulse, then imagine it fading in from a sparser exploration state"}
```

## 相关条目

进一步对照：[[glossary:sound-design]]、[[glossary:stems]]、[[instrument:drum-kit]]。
:::

::: en
Wwise is not for writing music. It answers a different question: how one set of assets becomes different music and sound as the player moves, loses health or chooses. Composition stays in the DAW; Wwise decides when it sounds, how it layers and how it ends.

## Jobs it covers

Join exploration and combat loops into a system that switches on state, with the switch landing on a bar line. Build segmented boss music that transitions on health without breaking the beat. Route footstep random containers through a material switch, with separate sets for grass and stone. Give dialogue a priority and a concurrency limit so three characters do not talk at once. Run the profiler on device to find clipping, voice limits and CPU peaks.

## How it works

An Event is the smallest trigger and holds containers and sources. The Actor-Mixer organises buses, attenuation and effects. State, Switch and RTPC handle discrete states, category changes and continuous parameters. Interactive Music assembles segments, stingers and transitions into a structure that can change. Integration into Unity or Unreal runs through official plug-ins and code, and the runtime loads SoundBanks. Authoring runs on Windows and macOS; on-device checks come back through the profiler.

## Limits

- It is not a composition tool. Music and sound are finished in a DAW and imported, and loop points are set there.
- Someone must write the integration and event calls; an audio person cannot ship alone, and the interface with programmers has to be agreed early.
- The Wwise version and the engine plug-in version must be locked; upgrading one forces a regression pass.
- Projects are made of binary work units, so multi-person work needs rules for check-out, naming and merging.
- Licensing is tiered by project scale, and the terms must be read on the current official page rather than carried over from an old project.
- Middleware does not rescue weak assets, and mix problems belong in the bus structure.

## Alternatives

FMOD is faster on small and mid-size projects and has a shorter learning curve. Unity's built-in audio and MetaSounds are enough for a prototype. The split with a DAW is fixed: the DAW supplies assets, loop points and a first mix; Wwise handles triggering, blending and device checks. For the music itself, finish the score in Dorico or Sibelius and cut it into segments here.

## First three things

Events and containers, the difference between State, Switch and RTPC, and connecting the profiler to a device. Then read Introduction to Game Audio, Interactive and Adaptive Music, and Game Loops and Interactive Layers, and take one two-layer loop from import to device.

## Reader prerequisites and learning goals

Before reading, you should be able to finish assets and loop points in a DAW, and know roughly what a stinger and a state change are. If not, read the Introduction to Game Audio and Game Loops pages first. By the end you should be able to answer: which projects justify Wwise and when FMOD or built-in engine audio is enough; how to take one two-layer loop from import to on-device verification; and why the line between DAW and middleware cannot be skipped. All values are starting points or examples.

## Executable steps

1. Finish assets, loop points and a first mix in the DAW; do not move composition into the middleware.
2. Agree Event names and the calling interface with programmers so parts match later.
3. Import the two-layer loop, build Events and containers, and connect exploration and combat with a State.
4. Land the switch on a bar line as a starting practice and listen for a broken beat.
5. Route footsteps through a material Switch and random container; give dialogue priorities and a concurrency limit.
6. Lock the Wwise and engine plug-in versions, and run a regression pass whenever one changes.
7. Connect the Profiler on device and check clipping, voice limits and CPU peaks.

## Concrete cases

Use oga-000004 (a layered combat cue with high rhythmic density) for state switches and loop points, checking first that the switch does not break the beat. Use oga-000009 (a short beach ambience loop) for exploration fades, listening for a natural cross between layers. Use oga-000011 (a boss cue with clear sections) for segmentation and transitions, cutting the score into triggerable segments. Use oga-000053 (a sub-two-second fanfare) for a reward stinger. Use oga-000045 (a two-minute orchestral passage) for cutting a narrative cue into triggerable bars. All five tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-wwise-en.svg","alt":"Wwise（游戏音频中间件）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Wwise: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| Switch on a bar line | Transition keeps the beat | Listen two beats either side |
| Longer crossfade (starting point) | Smoother state change | A/B on device |
| Random container for footsteps | Less repetition | Listen to ten steps in a row |
| Lower dialogue concurrency limit | Characters stop talking over each other | Make three speak at once |
| Profiler voice check | No clipping | Watch peaks against the limit |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Beat breaks at the switch | Loop points not aligned | Re-set loop points in the DAW |
| Clipping or voice overflow on device | Concurrency not limited | Set a limit and check with the Profiler |
| Behaviour changes after an upgrade | Versions not locked | Lock versions and run a regression |
| Assets themselves are weak | Middleware cannot rescue them | Rebuild assets and mix in the DAW |
| Audio-only contributor cannot ship | Missing integration and event calls | Agree the interface with programmers early |
| Licence terms differ from an old project | Tiered by project scale | Read the current official page |

## Exercises and acceptance criteria

Exercise one: build a state switch on two layers on oga-000004. Pass when the switch lands on a bar line and the beat holds. Exercise two: make a reward stinger on oga-000053. Pass when it does not clash with the current section. Exercise three: build a boss transition on oga-000011 and connect the Profiler on device. Pass when there is no clipping, voice overflow or CPU peak. All three mean one two-layer loop has made it from import to device.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e e e e e e e","bpm":140,"label":"The density of a combat state","label_en":"The density of a combat state","hint":"Hear the eighth-note pulse, then imagine it fading in from a sparser exploration state","hint_en":"Hear the eighth-note pulse, then imagine it fading in from a sparser exploration state"}
```

## Related entries

See also: [[glossary:sound-design]], [[glossary:stems]], [[instrument:drum-kit]].
:::
