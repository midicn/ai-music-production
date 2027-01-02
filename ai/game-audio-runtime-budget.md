---
id: "game-audio-runtime-budget"
site: "ai"
cat: "F"
title: "游戏音频运行时预算"
title_en: "Game Audio Runtime Budget"
summary: "用声音数、内存与 CPU 预算表，控制引擎内音频运行时开销。"
summary_en: "Use voice, memory and CPU budgets to control audio runtime cost inside the engine."
level: standard
tags: ["游戏音频", "运行时", "预算", "清单", "性能"]
tags_en: ["game audio", "runtime", "budget", "checklist", "performance"]
alias: ["音频运行时预算", "游戏音频性能", "runtime audio budget"]
order: 289
links: []
example_mode: "references"
instances: []
example_basis: "本页交付对象是预算表与实测流程，不用曲目试听作证据，改用声音数、内存、CPU 与延迟的记录项及自绘游戏音频流程图说明如何验收。"
sources:
  - https://www.fmod.com/docs/2.04/studio/glossary.html
  - https://www.audiokinetic.com/
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
updated: 2027-01-02
reviewed_on: 2026-11-29
next_review: 2027-05-28
freshness: current
source_level: B
content_type: article
---

::: zh
## 运行时预算的构成

预算表至少覆盖五类：同时发声数、内存占用、CPU 开销、触发到出声的延迟、存储与带宽。每类写数值上限、测量条件、测量工具和超限时动作。上限不是从别的项目抄来的常数，而是按目标设备、目标场景和项目内容实测后协商出来的约束。

声音数是并发播放的音频实例数，包括音乐层、环境层、界面音、语音和特效。内存包括常驻样本、流式缓冲和效果链工作区。CPU 开销包括解码、混音、效果处理和中间件本身。延迟指事件触发到可听输出之间的时间。存储与带宽关系到安装体积和加载峰值。

五类要一起看。降低声音数通常会减少 CPU，但可能让分层变薄；提前加载样本会降低首次触发延迟，却会抬高内存峰值。预算表的作用是让这些取舍有记录可查，而不是靠某个人的记忆。

## 上手操作

第一步，确定目标场景。选三到五个最重的场景，例如大规模战斗、密集脚步、多语音对话、开放区域环境。每个场景写清玩法条件、预期同时发生的音频事件和持续时间。只测轻场景会得出过于乐观的预算。

第二步，定义记录字段。每个场景记录设备型号、系统版本、构建版本、目标帧率、同时发声数、内存峰值、CPU 占用、音频线程耗时、触发延迟、掉帧次数和是否出现爆音。字段缺一项，这次测量不能进预算结论。

第三步，测量基线。在目标设备上跑每个场景至少三轮，记录中位数与最大值。三轮不是固定标准，但次数要写进记录；不同天、不同构建的结果不能混进同一张表。

第四步，分配额度。按场景把总预算拆给各系统。例如战斗场景的声音数上限分给音乐层、环境层、脚步、语音和特效各多少，写进表。分配要留出余量给临时事件，不能把上限用满。

第五步，设超限动作。每个预算项写清超过上限时发生什么：哪个层被优先削减、哪类声音被降级、是否触发告警。没有超限动作的预算表只是愿望清单。

第六步，真机验收。用同一构建在目标设备复测三到五个场景，逐项对照预算表。任何一项超限先定位再交付。

## 声音数、内存与 CPU

声音数要按层拆分，而不是写一个总数。音乐层、环境层、界面音、语音、特效各占多少，写清优先级：超限先砍哪一层。同时定义同一声音的多个实例是否合并，重复触发是否抢占最老实例。

内存分常驻与流式。常驻样本只放短促且频繁的声音，例如界面音和脚步；长音乐与环境采用流式。记录常驻字节数、流式缓冲大小和峰值发生时的场景，避免只看平均值。

CPU 记录总占用和音频线程耗时两个值。总占用受其他系统影响，音频线程耗时更能定位问题。若达到预算上限，先检查是否发生采样率重采样、是否启用了不必要的实时效果、是否有大量同时发声；不要用降低整体音质掩盖局部问题。

延迟按事件类型分别测。一次性音效、状态切换音乐和流式加载的延迟机制不同，混在一起平均会掩盖问题。记录触发到出声的时间，并标注是否包含加载等待。

## 常见故障定位

失败一，用开发机代替目标设备。表现为开发机流畅而真机掉帧。排查方法是核对设备型号与系统版本是否写进记录；正确做法是目标设备复测独立成一步，开发机只用于初筛。

失败二，把平均值当峰值。表现为平均达标但偶发爆音。排查方法是在记录中同时看中位数与最大值；正确做法是把峰值写进预算表并设超限动作。

失败三，延迟里混入加载等待。表现为切换音乐时延迟忽高忽低。排查方法是拆分触发处理时间与加载等待时间分别记录；正确做法是预加载常用层并把加载等待单列。

失败四，预算用满没有余量。表现为临时事件加入后立即超限。排查方法是检查分配是否等于上限；正确做法是预留余量给临时事件，并在超限动作里写明优先削减顺序。

## 断网、长时与降级

若中间件依赖云端资源，预算表要写离线行为：哪些层降级到本地、降级后声音数与内存是否变化、是否触发告警。离线不是只测能不能出声，还要测降级后的性能是否仍在上限内。

长时运行要测连续三十分钟以上的场景循环，观察内存是否持续增长、同时发声数是否累积、状态切换是否残留旧层。长时间挂机后声音叠加，往往来自退出条件漏写，配合[游戏状态切换表](../game-state-transition-map/)一起排查。

故障切换也要有预算。服务端不可用时切到本地层数，切换瞬间的峰值可能超过平时上限。记录切换过程的最高声音数和峰值内存，确认降级路径本身不会引发卡顿。

## 练习：为一关做预算核算

选一个关卡，定义三个代表性场景，按字段表在目标设备各测三轮。先分配声音数、内存、CPU 与延迟额度，预留临时事件余量，并为每项写超限动作。

接着人为制造一次超限：增加角色数量或开启更多特效音，观察优先削减顺序是否按表执行。若实际行为与表不一致，修订表或实现后再测。再跑一次三十分钟长时循环，记录内存与发声数是否回到基线。

## 验收标准

通过标准是：目标场景与设备写进记录；声音数按层分配且有余量；内存区分常驻与流式；CPU 同时记录总占用与音频线程耗时；延迟按事件类型分列；每项有超限动作；峰值而非仅平均值参与判断；离线、长时与故障切换各有一条预算记录；目标设备复测独立成步。达到这些，运行时开销才从上线后补救变成可验收条目。相关交付对照见[游戏音频交付表](../game-audio-handoff-sheet/)与[交付与验收](../delivery-qc/)。
:::

::: en
## Components of a runtime budget

A budget table covers at least five categories: concurrent voices, memory, CPU cost, trigger-to-sound latency, and storage and bandwidth. Each category states a numeric ceiling, measurement conditions, the tool used and the action when the ceiling is exceeded. A ceiling is not a constant copied from another project; it is a constraint agreed after measurement on target devices in target scenarios.

Voice count is the number of concurrently playing audio instances, including music layers, ambience, UI, dialogue and effects. Memory covers resident samples, streaming buffers and effect workspaces. CPU cost covers decoding, mixing, effect processing and middleware itself. Latency is the time from event trigger to audible output. Storage and bandwidth affect install size and loading spikes.

Read the five together. Lowering voice count often reduces CPU but thins the layers; preloading samples reduces first-trigger latency but raises peak memory. The budget table makes these trade-offs reviewable rather than dependent on someone's memory.

## Walkthrough

Step one, choose target scenarios. Pick three to five heaviest cases such as large combat, dense footsteps, multi-voice dialogue and open-area ambience. For each, write gameplay conditions, expected concurrent audio events and duration. Measuring only light scenarios yields overly optimistic budgets.

Step two, define record fields. For each scenario log device model, OS version, build version, target frame rate, voice count, peak memory, CPU load, audio-thread time, trigger latency, frame drops and whether clipping occurred. A measurement missing a field does not enter the budget conclusion.

Step three, measure the baseline. Run each scenario at least three times on target devices and record median and maximum. Three is not a fixed standard but the count must be written down; results from different days or builds must not be merged into one table.

Step four, allocate allowances. Split the total budget across systems for each scenario. For example, assign how many of the combat voice limit go to music, ambience, footsteps, dialogue and effects. Leave room for temporary events; never allocate the full ceiling.

Step five, set over-limit actions. For each item state what happens when the ceiling is passed: which layer is cut first, which sounds degrade, whether an alert fires. A budget without over-limit actions is a wish list.

Step six, accept on hardware. Retest the same build on target devices across three to five scenarios and check each item against the table. Locate any over-limit item before delivery.

## Voice count, memory and CPU

Break voice count down by layer rather than writing one total. State how many instances music, ambience, UI, dialogue and effects each take, and the priority: which layer gets cut first when the ceiling is reached. Define whether multiple instances of the same sound merge and whether repeated triggers steal the oldest instance.

Split memory into resident and streaming. Keep only short, frequent sounds resident, such as UI and footsteps; stream long music and ambience. Record resident bytes, streaming buffer size and the scenario at peak, not just the average.

Record both total CPU load and audio-thread time. Total load is affected by other systems; audio-thread time localises the problem. If the ceiling is reached, first check for sample-rate conversion, unnecessary real-time effects and excessive concurrent voices; do not mask a local fault by degrading overall quality.

Measure latency per event type. One-shot effects, state-change music and streaming loads have different mechanisms, and averaging them together hides problems. Record trigger-to-sound time and mark whether loading wait is included.

## Troubleshooting

Failure one, using a development machine instead of the target device. Symptom: smooth on desktop, frame drops on phone. Check whether device model and OS version appear in the record; the fix is an independent retest on target hardware, with the development machine used only for screening.

Failure two, treating the average as the peak. Symptom: averages pass but occasional clipping occurs. Check median and maximum together in the record; the fix is to put the peak into the budget table with an over-limit action.

Failure three, mixing loading wait into latency. Symptom: state-change latency swings high and low. Check whether trigger processing and loading wait are recorded separately; the fix is to preload common layers and list loading wait separately.

Failure four, allocating the full ceiling. Symptom: a temporary event immediately exceeds the limit. Check whether allocation equals the ceiling; the fix is to reserve room for temporary events and state cut priority in the over-limit action.

## Offline, long sessions and degradation

If middleware depends on cloud resources, the budget table must state offline behaviour: which layers fall back to local versions, whether voice count and memory change after fallback, and whether an alert fires. Offline testing is not only about sound appearing; the degraded state must also stay within ceilings.

Long sessions need a continuous run of thirty minutes or more through a scenario loop, watching for growing memory, accumulating voices and leftover layers after state changes. Stacked sound after idle play usually traces to missing exit conditions; check it together with the [game state transition map](../game-state-transition-map/).

Failover needs its own budget entry. When a service becomes unavailable, switching to local layers can create a peak above the normal ceiling. Record the highest voice count and peak memory during the switch and confirm the fallback path itself does not cause stutter.

## Exercise: budget one level

Choose a level with three representative scenarios and measure each three times on target hardware using the field list. Allocate voice, memory, CPU and latency allowances with room for temporary events and an over-limit action for each item.

Next force one over-limit case by adding characters or more effects and see whether the cut priority follows the table. If actual behaviour differs, revise the table or implementation and measure again. Then run a thirty-minute loop and record whether memory and voice count return to baseline.

## Acceptance criteria

Pass when target scenarios and devices are written into records; voice count is allocated by layer with spare room; memory distinguishes resident from streaming; CPU records both total load and audio-thread time; latency is split by event type; each item has an over-limit action; peaks rather than only averages take part in judgement; offline, long-session and failover each have a budget entry; and hardware retest stands as its own step. At that point runtime cost moves from post-release rescue to an acceptable item. See the [game audio handoff sheet](../game-audio-handoff-sheet/) and [delivery and acceptance](../delivery-qc/).
:::
