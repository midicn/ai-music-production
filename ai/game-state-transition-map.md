---
id: "game-state-transition-map"
site: "ai"
cat: "F"
title: "游戏状态切换表"
title_en: "Game State Transition Map"
summary: "用状态与切换条件表，让音频在玩法状态间可预测地切换。"
summary_en: "Map states and transition conditions so game audio switches predictably between gameplay states."
level: standard
tags: ["游戏音频", "状态切换", "中间件", "清单", "验收"]
tags_en: ["game audio", "state switching", "middleware", "checklist", "acceptance"]
alias: ["状态切换表", "游戏音频状态", "state transition map"]
order: 287
links: []
example_mode: "references"
instances: []
example_basis: "本页交付对象是状态表与引擎验收流程，不用曲目试听作证据，改用可核查的状态字段、切换条件、参数表与自绘流程图说明如何落地。"
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.fmod.com/docs/2.04/studio/glossary.html
  - https://www.audiokinetic.com/
updated: 2027-01-02
reviewed_on: 2026-11-29
next_review: 2027-05-28
freshness: current
source_level: B
content_type: article
---

::: zh
## 为什么需要状态切换表

没有状态表时，切换逻辑散落在代码、中间件工程和设计师记忆里。一旦有人改了触发条件，其他人无法判断这是有意调整还是 bug。状态表把隐性约定变成可审查的契约：每一行是一个状态，每一列是进入条件、退出条件、播放内容、参数和过渡方式。

它同时是验收基准。测试时发现战斗进入菜单后音乐没停，可以先查表里菜单状态的退出条件是否写了战斗音乐必须结束，再判断是实现问题还是表本身漏写。没有这张表，争论只能靠反复试听，很难收敛。

## 上手操作

第一步，列出状态。从玩法流程草图里抽出互斥的音频状态，例如探索、战斗、过场、暂停、菜单、结算。每个状态必须有明确边界：什么时刻算进入，什么时刻算退出。避免把两个会同时成立的情况写成两个状态，那应该是分层参数。

第二步，填写进入与退出条件。条件写成引擎能读取的事件或变量阈值，而不是自然语言描述。例如进入战斗写成事件 combat_enter 触发，退出写成 combat_exit 且延迟两秒。条件不能互相矛盾，两个状态不能对同一事件都声明独占进入。

第三步，填写播放内容。每个状态列出音乐层、环境层、界面音和是否允许叠加；标注循环起点与尾音处理方式。素材不足时先标缺口，不要用一个临时素材掩盖缺失。

第四步，填写参数与过渡。写清进度参数、强度参数、淡入淡出时长、是否等待小节线、切换时是否保留尾音。过渡时长是设计决定，不是默认值；写进表里才能被复现。

第五步，逐行走查。拿着表在引擎里逐个触发状态，记录实际行为与表是否一致。不一致时先改表或改实现，再继续下一行。

## 状态字段与切换条件

建议每张表固定八列：状态名、进入条件、退出条件、播放内容、循环与尾音、参数、过渡、权利与版本记录。少一列，交付时就多一处要口头解释。

进入条件要区分事件触发与阈值触发。事件触发适合一次性节点，例如拾取道具；阈值触发适合连续量，例如敌人数量大于零进入战斗。两种触发混用时，写明优先级以及同时触发谁覆盖谁。

退出条件要考虑最坏情况。玩家可能在过场中途暂停，也可能在战斗中直接退出到菜单。表必须为这些跳跃写清尾巴如何处理：是立刻淡出、留尾音，还是切到静音再进入新状态。漏写退出条件，是长时运行后声音叠加的主要来源。

参数变化要可测。写强度从零到一对应哪段素材、音量曲线是线性还是对数，并给出在引擎里读取的变量名。参数只写“逐渐变大”无法验收。

## 常见故障定位

失败一，两个状态同时成立。表现为进入战斗后环境层仍在且音量翻倍。排查方法是在表里找同一事件的独占声明；正确做法是把并行内容改成层级参数，而不是新增状态。

失败二，尾音被硬切。表现为退出战斗时音乐在半拍断开。排查方法是检查退出条件是否允许等待小节线或保留尾音；正确做法是在过渡列写明淡出时长和尾巴处理。

失败三，暂停恢复状态错误。表现为恢复后回到探索而不是战斗。排查方法是看表是否要求保存进入暂停前的状态快照；正确做法是增加快照字段并在恢复时读取。

失败四，展示版通过但引擎失败。表现为独立试听时切换自然，集成后延迟明显。排查方法是用引擎实测触发到出声的时间；正确做法是把延迟阈值写进验收记录，不接受只看展示版结论。相关对照可参照[游戏循环接缝审计](../game-loop-seam-audit/)。

## 与中间件和引擎的对接

状态表要映射到中间件里的事件、参数和总线，映射关系写成第二张对照表：状态名对应哪个事件、哪个参数、哪条总线、哪个素材版本。这样换素材或换中间件时，只改映射不改玩法逻辑。

对接时先做一个空跑版本：用占位音验证所有进入与退出条件是否触发正确，再替换正式素材。占位音只用于验证流程，不能作为音质或版权证据。条件验证通过后，再逐状态填入正式资产并记录版本号。

断网和长时运行也要在表中留位置。若中间件依赖云端资源，写明离线时降级到哪个本地层；若长时间挂机可能累积状态，写明定期重置或清理的规则。这些条目不写进表，集成后就只能靠现场救火。

## 练习：为一个关卡画状态表

选一段有两到三种玩法的关卡，列出全部音频状态，按八列填满状态表。至少设计一个中途暂停、一个战斗直接退菜单的跳跃路径，并为每条路径写明尾音和参数快照的处理方式。

接着做映射表，把每个状态对应到事件名、参数名和总线名。用占位音在引擎里走查全部路径，记录实际行为与表的差异；差异超过一处就修订表再走查一遍。

## 验收标准

通过标准是：状态互斥或明确标注为层级；每个进出条件都能被引擎读取；退出条件覆盖中途暂停与直接退出；过渡时长和尾音处理写明；参数给出变量名与可测范围；展示版与引擎实测的延迟都记录；映射表齐全；断网与长时运行有降级或重置条目。达到这些，状态切换才从听起来对变成可复现。更多流程见[游戏音频运行时预算](../game-audio-runtime-budget/)与[游戏音频交付表](../game-audio-handoff-sheet/)。
:::

::: en
## Why a state transition map is needed

Without a map, transition logic lives in code, middleware sessions and designers' memories. When someone changes a trigger, nobody can tell whether it was intentional or a bug. The map turns implicit agreement into a reviewable contract: one row per state, with columns for entry, exit, playback content, parameters and transition style.

It is also the acceptance baseline. If combat music fails to stop after entering the menu, check the sheet first for whether the menu row requires combat music to end, then decide between an implementation fault and a missing entry. Without the sheet, the argument can only be settled by repeated listening and rarely converges.

## Walkthrough

Step one, list the states. Extract mutually exclusive audio states from the flow sketch, such as exploration, combat, cutscene, pause, menu and results. Each state needs a clear boundary: when it counts as entered and when as exited. Avoid writing two simultaneously valid situations as two states; that should be a layering parameter.

Step two, fill entry and exit conditions. Write conditions as engine-readable events or variable thresholds, not prose. For example, enter combat on event combat_enter and exit on combat_exit with a two-second delay. Conditions must not contradict each other, and two states must not both claim exclusive entry on the same event.

Step three, fill playback content. For each state list music layers, ambience layers, UI sounds and whether overlap is allowed; mark loop start and tail handling. Where material is missing, flag the gap rather than hiding it behind a temporary asset.

Step four, fill parameters and transitions. State the progress and intensity parameters, fade durations, whether to wait for a bar line and whether tails are retained. Transition duration is a design decision, not a default; writing it down is what makes it reproducible.

Step five, walk the sheet row by row. Trigger each state in engine and record whether actual behaviour matches. On mismatch, fix the sheet or the implementation before moving to the next row.

## State fields and transition conditions

Fix eight columns on every map: state name, entry condition, exit condition, playback content, loop and tail, parameters, transition, and rights and version record. Omit one column and delivery gains another item that must be explained verbally.

Distinguish event triggers from threshold triggers. Events suit one-off nodes such as picking up an item; thresholds suit continuous quantities such as enemy count greater than zero. When both are used, write priority and which one overrides on simultaneous trigger.

Exit conditions must cover the worst case. A player may pause mid-cutscene or leave combat straight to menu. The sheet must say what happens to the tail: immediate fade, retained tail, or silence before the new state. Missing exit conditions are the main source of stacked sound after long sessions.

Parameter changes must be measurable. Specify which material the intensity value from zero to one maps to, whether the curve is linear or logarithmic and the variable name read in engine. A parameter described only as increasing gradually cannot be accepted.

## Troubleshooting

Failure one, two states valid at once. Symptom: after entering combat the ambience remains and level doubles. Check the sheet for exclusive declarations on the same event; the fix is to express parallel content as a layering parameter, not a new state.

Failure two, hard-cut tails. Symptom: music breaks mid-beat on combat exit. Check whether the exit condition allows waiting for a bar line or retaining the tail; the fix is to state fade duration and tail handling in the transition column.

Failure three, wrong state after resume. Symptom: resume returns to exploration instead of combat. Check whether the sheet requires a snapshot of the pre-pause state; the fix is a snapshot field read on resume.

Failure four, demo passes but engine fails. Symptom: transitions sound natural standalone but lag once integrated. Check trigger-to-sound time with an engine measurement; the fix is to record a latency threshold in acceptance and reject demo-only conclusions. See [game loop seam audit](../game-loop-seam-audit/) for a comparison method.

## Integration with middleware and engine

Map the sheet to events, parameters and buses in middleware with a second crosswalk table: state name to event, parameter, bus and material version. When material or middleware changes, update the crosswalk rather than gameplay logic.

Integrate with a silent run first: use placeholder sound to verify every entry and exit condition fires correctly, then substitute final assets. Placeholder audio validates flow only and is not evidence of quality or rights. After conditions pass, fill each state with final assets and record version numbers.

Reserve entries for offline operation and long sessions. If middleware depends on cloud resources, state which local layer serves as fallback; if idle sessions can accumulate state, state a periodic reset or cleanup rule. Left out of the sheet, these become on-site firefighting.

## Exercise: draw a map for one level

Choose a slice with two or three gameplay modes, list every audio state and fill all eight columns. Design at least one mid-pause interruption and one direct combat-to-menu jump, and state tail and parameter snapshot handling for each path.

Next build the crosswalk, mapping each state to an event name, parameter name and bus name. Walk all paths in engine with placeholder sound, record differences between actual behaviour and the sheet, and if more than one difference appears, revise the sheet and walk again.

## Acceptance criteria

Pass when states are mutually exclusive or explicitly marked as layers; every entry and exit condition is engine-readable; exit conditions cover mid-pause and direct exit; transition duration and tail handling are written; parameters give variable names and measurable ranges; demo and engine-measured latency are both recorded; the crosswalk is complete; and offline and long-session behaviour has fallback or reset entries. At that point switching moves from sounding right to being reproducible. See [game audio runtime budget](../game-audio-runtime-budget/) and [game audio handoff sheet](../game-audio-handoff-sheet/).
:::
