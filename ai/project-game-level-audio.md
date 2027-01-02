---
id: "project-game-level-audio"
site: "ai"
cat: "F"
title: "一个关卡的音频层"
title_en: "Audio Layers for One Game Level"
summary: "把循环、分层与状态切换做成引擎里可复验的九件资产"
summary_en: "Nine runtime assets for one level, with loops, layers and states a tester can reproduce in the engine."
level: standard
tags: ["游戏音频", "循环", "分层", "状态切换"]
tags_en: ["game audio", "loop", "layers", "state switching"]
alias: ["关卡音频", "游戏音频层", "中间件事件", "game audio layers"]
order: 310
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["循环制作", "事件映射", "运行时验收"]
tool_verified: "2026-11-29"
links: []
instances: []
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.fmod.com/docs/2.04/studio/glossary.html
  - https://www.audiokinetic.com/
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/
updated: 2027-01-02
example_mode: "references"
example_basis: "引擎里能不能用，证据是事件映射、循环接缝、离线与长时运行记录，不是展示版听感；本页用一条九十秒关卡的九件资产贯穿需求到验收，让第三方按同一份映射表复核。"
reviewed_on: 2026-11-29
next_review: 2027-05-28
freshness: current
source_level: B
content_type: article
---

::: zh
展示版听起来完整，不等于引擎里能用。关卡音频的失败通常发生在接缝、状态切换和长时运行：循环每 16 秒咔哒一声，战斗状态进来时低音层没跟上，跑完十遍后胜利音效叠在一起。本页用一个九十秒关卡把循环、分层、状态切换和运行时验收串成闭环，每件资产都有产出物与通过判据。

## 需求长什么样

可交付的需求要写清关卡时长、运行时资产数量、状态清单和验收条件。算例是 2D 平台游戏第三关第二段，单次通关 90 秒，共 3 个状态：探索、战斗、胜利；目标平台为桌面端，离线可玩。运行时资产共 9 件音频：一条 60 秒环境循环、三条各 16 秒的音乐层、一条 8 秒战斗打击乐层、一条 4 秒胜利短句、三个不超过 1.5 秒的交互音效。音乐与循环床按 48 kHz、24 bit 导出，目标 -18 LUFS 积分、真峰值不高于 -1 dBTP；交互音效峰值不高于 -3 dBFS。验收人在引擎里打勾，不在展示工程里打勾。

## 开工前的输入清单

- 关卡规格：时长 90 秒、速度 120 BPM、拍号 4/4、段落 8 小节；由此得每条音乐循环 16 秒；缺它则分层长度不一致。
- 状态清单：探索、战斗、胜利各进入与退出的条件；缺它则程序只能按文件名猜事件。
- 事件映射表模板：事件 ID、对应资产、状态参数、优先级；缺它则状态切换错位无法定位。
- 权利记录：环境采样与音乐素材的来源、许可、署名要求和核验日；缺它则通过试听也不能进包。
- 引擎测试环境：可离线运行、可录制输出、可重复触发；缺它则延迟与长时运行无法测量。

## 边界与约束

循环长度由速度决定：120 BPM、4/4 下一小节 2 秒，8 小节正好 16 秒；不在导出后靠拉伸凑长度。60 秒环境床在 90 秒关卡里播放 1.5 次，接缝出现在第 60 秒，只有一条；若关卡改为 150 秒则有两条接缝。所有切换通过中间件事件完成，不在运行时用成品音频硬切。目标响度 -18 LUFS 与峰值上限按本项目规格填写，核验日 2026-11-29；中间件条款与素材许可按当前版本核对，本页不构成法律意见。

## 上手操作

1. 冻结关卡规格：动作是把 90 秒、120 BPM、4/4、8 小节写进规格单并换算循环长度；产出是一行规格单；通过判据是 16 秒循环与 60 秒环境床的次数和接缝位置可算出。
2. 清点输入与权利：动作是逐项记录来源、许可、署名与核验日，缺项标为未确认；产出是权利记录；通过判据是无未确认项进入导出。
3. 制作环境床：动作是做一条 60 秒无缝循环并在首尾做 20 ms 交叉淡化；产出是环境床文件；通过判据是接缝在过零点、连续播放 90 秒无可闻咔哒。
4. 导出三条音乐层：动作是从同一时间线按 120 BPM、8 小节导出低音铺底、节奏脉冲、旋律动机；产出是三个各 16 秒的文件；通过判据是三者长度逐样本一致、48 kHz/24 bit。
5. 制作战斗层与胜利短句：动作是做 8 秒打击乐层与 4 秒胜利短句，各自独立成文件；产出是两个文件；通过判据是不依赖其他层也能正确进入与退出。
6. 建事件映射：动作是把九个音频挂到中间件事件，写明探索、战斗、胜利的进入条件与优先级；产出是事件映射表；通过判据是事件 ID 与文件名一一对应。
7. 引擎内状态验收：动作是在引擎里各触发一次三个状态，并人为移除战斗层；产出是三张状态记录；通过判据是切换正确、缺层时其余层继续播放。
8. 离线与长时运行：动作是断网跑满 90 秒，再连续跑 10 遍共 900 秒；产出是延迟与稳定性记录；通过判据是触发到出声不超过 50 ms、无静音、无短句叠加。

## 图示：从循环素材到运行时资产

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 输入类：关卡从 90 秒改成 150 秒，验收脚本只测前 90 秒。按新时长重算循环次数与接缝数，从两条接缝各录一段试听再签字。
- 输入类：事件映射表没随资产交付，程序按文件名猜事件，战斗状态进了胜利短句。把映射表与验收记录列为随包文件，事件 ID 与资产逐行对应。
- 工具类：三条音乐层导出时速度分别为 118、120、120 BPM，8 小节后相位漂移。回到同一工程同一时间线重导，锁定 120 BPM 与 16 秒，不用变速补齐。
- 工具类：循环首尾电平不等又没做 20 ms 交叉淡化，每 16 秒有咔哒。把接点移到过零点、做等电平衔接，再连续播放 90 秒复听。
- 权利类：环境采样来自许可不明的素材包。阻断进包，换用有记录的来源并写明核验日；展示版好听不能替代权利记录。
- 权利类：把中间件官网的功能描述当成当前版本的保证功能。按核验日核对所用版本，功能差异写进事件映射表的备注。
- 交付类：断网后音乐层静音，因为资产走在线流。改为本地打包，离线跑满 90 秒并留输出记录。
- 交付类：连续十遍后胜利短句叠加，因为语音实例没有释放。每次播放后释放实例，再跑满 900 秒确认无累积。

## 条目索引

[本站全部条目](../)
:::

::: en
A polished demo is not proof that the audio works in an engine. Level audio usually fails at seams, state switches and long runs: a click every 16 seconds, a bass layer that misses the combat transition, or a victory stinger stacked after ten loops. This page turns one 90-second level into a closed loop of loops, layers, state switching and runtime acceptance, with an output and a pass criterion for every asset.

## What the brief looks like

A deliverable brief states level duration, the number of runtime assets, the state list and the acceptance conditions. The worked example is section two of level three in a 2D platformer: one playthrough is 90 seconds with 3 states, exploration, combat and victory, on a desktop target that must work offline. There are 9 runtime audio assets: one 60-second ambient loop, three 16-second music layers, one 8-second combat percussion layer, one 4-second victory sting and three one-shot effects no longer than 1.5 seconds each. Music and loop beds are exported at 48 kHz and 24 bit, targeting -18 LUFS integrated with true peak no higher than -1 dBTP; one-shot effects peak no higher than -3 dBFS. The acceptor ticks boxes inside the engine, not in a showcase session.

## Input checklist before starting

- Level specification: 90 seconds at 120 BPM in 4/4 over 8 bars, which makes each music loop 16 seconds; without it layers will have inconsistent lengths.
- State list: entry and exit conditions for exploration, combat and victory; without it the programmer can only guess events from file names.
- Event map template: event ID, matching asset, state parameter and priority; without it a misrouted switch cannot be located.
- Rights record: source, licence, credit requirement and verification date for the ambient sample and music material; without it a file cannot enter the package even if it sounds right.
- Engine test setup: offline play, recordable output and repeatable triggers; without it latency and long-run behaviour cannot be measured.

## Boundaries and constraints

Loop length follows tempo: at 120 BPM in 4/4 one bar is 2 seconds, so 8 bars are exactly 16 seconds; do not stretch audio after export to make it fit. The 60-second ambient bed plays 1.5 times across a 90-second level, placing a single seam at second 60; at 150 seconds there would be two seams. All switching happens through middleware events, never by hard-cutting a finished mix at runtime. The -18 LUFS target and peak ceiling are filled in from this project specification with verification date 2026-11-29; middleware terms and material licences are checked against their current versions, and this page is not legal advice.

## Walkthrough

1. Freeze the level specification: action, write 90 seconds, 120 BPM, 4/4 and 8 bars into the spec sheet and derive loop length; output, a one-line specification; pass, the loop counts and seam positions for the 16-second music and 60-second bed can be calculated.
2. Clear inputs and rights: action, record source, licence, credit and verification date for every item and mark gaps as unconfirmed; output, a rights record; pass, no unconfirmed item reaches export.
3. Build the ambient bed: action, make a 60-second seamless loop with a 20 ms crossfade at the join; output, the ambient file; pass, the join is at a zero crossing and 90 seconds of continuous playback has no audible click.
4. Export three music layers: action, export a bass pad, a rhythmic pulse and a melodic motif from the same 120 BPM, 8-bar timeline; output, three 16-second files; pass, all three are sample-identical in length and at 48 kHz/24 bit.
5. Build the combat layer and victory sting: action, make an 8-second percussion layer and a 4-second victory sting as separate files; output, two files; pass, each enters and exits correctly without relying on another layer.
6. Create the event map: action, attach all nine sounds to middleware events and state the entry conditions and priorities for exploration, combat and victory; output, an event map; pass, event IDs match file names one to one.
7. Verify states in the engine: action, trigger each of the three states once and deliberately remove the combat layer; output, three state records; pass, switching is correct and remaining layers keep playing when one is missing.
8. Test offline and over a long run: action, play offline for the full 90 seconds and then run 10 consecutive passes for 900 seconds; output, latency and stability records; pass, trigger-to-sound is no more than 50 ms with no silence and no stacked stings.

## Diagram: from loop assets to runtime assets

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: nine assets for a 90-second level

Section two of level three lasts 90 seconds at 120 BPM in 4/4 over 8 bars, so each music layer is exactly 16 seconds; the three layers are exported from the same timeline and match sample for sample. The 60-second ambient bed plays 1.5 times in the level and has a single seam at second 60, crossfaded over 20 ms at a zero crossing. The combat percussion layer is 8 seconds, the victory sting is 4 seconds, and the three one-shots are 1.2, 0.8 and 1.5 seconds. All nine sounds are at 48 kHz and 24 bit; music and loop beds are at -18 LUFS integrated with true peak no higher than -1 dBTP, and one-shots peak no higher than -3 dBFS. The event map attaches the nine assets to nine event IDs: exploration uses the ambient bed plus three music layers, combat keeps the bass pad while adding the percussion layer, and victory fades out the loop then plays the 4-second sting. Offline play for the full 90 seconds produces no silence; after ten passes and 900 seconds the sting has not stacked; removing the percussion layer leaves the bass pad playing. If the level grows to 150 seconds the ambient bed has two seams, and acceptance must run the new duration rather than reuse the first 90-second record.

## Troubleshooting

- Input: the level changes from 90 to 150 seconds while the acceptance script still measures only the first 90. Recalculate loop counts and seams for the new duration and record a listening sample at each of the two seams before signing.
- Input: the event map is not shipped with the assets and the programmer guesses events from file names, so the combat state triggers the victory sting. Make the map and the acceptance record part of the package, with event IDs matched to assets line by line.
- Tooling: the three music layers are exported at 118, 120 and 120 BPM and drift out of phase after 8 bars. Re-export from the same project and timeline, lock 120 BPM and 16 seconds, and do not patch the difference with time stretching.
- Tooling: the loop ends at a different level from where it starts and no 20 ms crossfade is applied, causing a click every 16 seconds. Move the join to a zero crossing, match levels at the ends, then replay 90 seconds and listen again.
- Rights: the ambient sample comes from a pack with an unclear licence. Block it from the package, replace it with a documented source and write the verification date; a good demo is not a rights record.
- Rights: a feature description on the middleware website is treated as guaranteed in the current version. Check the version actually used against the verification date and note any difference in the event map.
- Delivery: the music layers go silent offline because assets are streamed online. Package everything locally, run 90 seconds offline and keep the output record.
- Delivery: the victory sting stacks after ten passes because the voice instance is never released. Release the instance after each playback and run the full 900 seconds to confirm no accumulation.
:::
