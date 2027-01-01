---
id: game-audio-introduction
site: prod
cat: A9
title: 游戏音频导论
title_en: Introduction to Game Audio
summary: 游戏音乐不是一条固定音轨，而是被玩家行为触发与拼接的素材系统。
summary_en: Game music is not one fixed track but a system of assets triggered and reassembled by what the player does.
level: standard
tags: [游戏音频, 循环, 触发, 状态, 中间件]
tags_en: [game audio, looping, triggers, states, middleware]
alias: [游戏音频, 游戏音乐, game audio, game music]
links:
  - "[[glossary:sound-design]]"
  - "[[glossary:stems]]"
  - "[[instrument:drum-kit]]"
instances:
  - oga-000001 | 游戏小镇曲 adventure-begins，循环长度与配器适合作为场景音乐的例子
  - oga-000053 | 不到两秒的 fanfare，可听短促的奖励提示音怎样写成完整乐句
  - oga-000004 | 战斗曲 battle 01，节奏密度高，适合观察战斗状态与探索状态的区别
sources:
  - Marks, Aaron，The Complete Guide to Game Audio（Focal Press）— 循环与状态切换章节核对，未引用
  - Collins, Karen，Game Sound（MIT Press）— 游戏音乐的历史与功能核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="游戏音频导论">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">游戏音频导论</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">游戏音乐不是一条固定音轨，而是被玩家行为触发与拼接的素材系统。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">问题</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">交互或流程</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">做法与判断</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">听什么</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">常见误解</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">是什么：先划清边界</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么：机制与取舍</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
游戏里的音乐不是按分钟播放的成品，而是一组可以被触发、循环、叠加的素材。玩家走到哪里、打到哪里，决定听到什么。

## 问题

线性配乐有确定的开头与结尾，游戏没有。同一段音乐可能被听三十秒，也可能十分钟；玩家还会暂停、死亡、重开。音乐必须在这种情况下成立。

## 交互或流程

常见结构是场景循环、战斗层与提示音。循环要无缝接回开头，战斗层在开战时淡入，提示音短到不打断操作。音频中间件按状态切换素材，作曲阶段就要把循环点与过渡写清楚。

## 做法与判断

先画状态图，列出探索、战斗、胜利、失败与菜单。为每个状态定一条循环与一条过渡，循环长度取三十秒到两分钟。判断标准是切回探索时是否突兀，若突兀，问题通常在过渡而不是循环本身。

## 听什么

听小镇曲的循环怎样留下重复空间，听战斗曲的鼓与低音怎样拉高节奏密度，听两秒的 fanfare 怎样完成起承转合。演示用铜管吹一个三音上行，听它作为奖励提示是否够短。

```audiolab
{"type":"instrument","gm":"Brass Section","synth":"brass","phrase":["C4","E4","G4"],"label":"两秒内完成的提示","label_en":"A cue that resolves in two seconds","hint":"奖励音要短到不打断操作，又要听得出结束","hint_en":"A reward sting must be short enough not to interrupt, yet sound finished"}
```

## 常见误解

游戏音乐不是电影配乐的缩短版，它要能被切断与重组。循环也不等于简单重复，接缝处常需要单独处理。另一点，音效与音乐由同一套总线管理，响度与动态要一起规划。

## 读者前提与学习目标

这一篇面向刚开始做游戏音频的人。你不需要先掌握某款中间件，但要接受一个前提：音乐不是按分钟播放的成品，而是被玩家行为触发、循环、拼接的素材。读完应能画出探索、战斗、胜利、失败、菜单的状态图，能为每个状态定循环与过渡，并能用切回探索是否突兀判断过渡质量。目标是让音乐在被切断和重组时仍然成立。

## 是什么：先划清边界

游戏音乐不是电影配乐的缩短版。线性配乐有确定的开头与结尾，游戏没有：同一段可能被听三十秒，也可能十分钟，玩家还会暂停、死亡、重开。常见结构是场景循环、战斗层与提示音。循环要无缝接回开头，战斗层在开战时淡入，提示音短到不打断操作。边界在于能否被切断与重组：只有完整听完才成立的段落，不属于游戏音乐。音效与音乐由同一套总线管理，响度与动态要一起规划。

## 为什么：机制与取舍

玩家的行动决定音乐何时开始、何时结束，这是交互音乐的根本约束。状态切换若不提前写好，运行时只能硬切，听起来就是断裂。循环长度取三十秒到两分钟，是因为太短会听出重复，太长会占用资源且难以过渡。判断标准是切回探索时是否突兀：若突兀，问题通常在过渡而不是循环本身。取舍是明确的：宁可多写一条过渡，也不要把所有状态塞进一个长循环。

```image
{"src":"assets/images/prod-game-audio-introduction.svg","alt":"游戏音频导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Introduction to Game Audio: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 画状态图，列出探索、战斗、胜利、失败与菜单，以及状态间的触发事件。
2. 为每个状态定一条循环，长度取三十秒到两分钟，并标出无缝接点。
3. 为每条状态转换写一条过渡，明确淡入淡出时长与落拍位置。
4. 把提示音压到两秒以内，确保短到不打断操作，又有清楚的结束感。
5. 在中间件里按状态映射素材，把循环点与过渡参数写进工程文档。
6. 实测各状态切换，重点听切回探索是否突兀，再回头改过渡。

## 具体案例

设想一个小镇场景循环：配器留出重复空间，主题动机在三十二小节后回到起点，接缝处用长音掩盖。进入战斗时，鼓与低音层淡入，节奏密度拉高，探索层退出；战斗结束切回探索，若直接跳回循环开头会突兀，应写一条两小节的过渡把动态收下来。两秒的 fanfare 要在起承转合齐全的同时短到不挡操作，铜管三音上行就是一个起点。对照《培尔·金特》式的场景分段：戏剧配乐按场次安排材料，游戏把它改成按状态取用。

## 怎么听出来：逐项核查

听一段游戏音乐按四步走。第一遍听循环接缝：结尾接回开头是否无缝，有没有可察觉的跳变。第二遍听状态切换：战斗层是否淡入而非硬切，退出时是否收在强拍。第三遍听提示音：是否短到不打断操作，又听得出结束。第四遍做状态串接测试：探索到战斗到失败到重开到探索，听哪一处最突兀，把问题定位到过渡而不是循环。四步都通过，素材系统才算可用。

## 失败案例与排查

| 症状 | 可能原因 | 排查与补救 |
| --- | --- | --- |
| 循环接缝能听出来 | 接点没写无缝或长度太短 | 在接点用长音掩盖，延长循环 |
| 切回探索很突兀 | 缺过渡或没收在强拍 | 补一条过渡，落在强拍 |
| 提示音打断操作 | 长度超过两秒 | 压缩到两秒内，保留结束感 |
| 战斗层硬切进来 | 未按状态淡入 | 在中间件设置淡入，写进工程文档 |
| 状态间响度跳变 | 音乐与音效没共用总线规划 | 统一总线与响度目标，重新规划 |

## 练习与验收标准

为一个假想关卡画状态图，写一条三十二小节循环、两条过渡和一条两秒提示音，然后按状态串接测试。验收标准：循环接缝听不出跳变；每条过渡都收在预定位置；提示音两秒内完成且有结束感；串接测试中最突兀的一处能被定位到具体过渡。若某项失败，先改过渡再改循环。练习测的是系统思维，不是写出多好听的主题。

## 相关条目

进一步对照：[[glossary:sound-design]]、[[glossary:stems]]、[[instrument:drum-kit]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Introduction to Game Audio">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Introduction to Game Audio</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Game music is not one fixed track but a system of assets triggered and reassembled by what the</text>
  <text x="36" y="94" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">player does.</text>
  <line x1="36" y1="120" x2="884" y2="120" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="152" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="152" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">The problem</text>
  <rect x="36" y="177" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="177" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="200" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="200" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Interaction or workflow</text>
  <rect x="36" y="225" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="225" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="248" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="248" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Practice and judgement</text>
  <rect x="36" y="273" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="273" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="296" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="296" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What to listen for</text>
  <rect x="36" y="321" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="321" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="344" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="344" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Common misunderstandings</text>
  <rect x="36" y="369" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="369" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="392" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="392" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Who this is for and what you will learn</text>
  <rect x="36" y="417" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="417" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="440" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="440" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What it is: drawing the boundary</text>
  <rect x="36" y="465" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="465" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="488" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="488" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why it works: mechanism and trade-offs</text>
  <rect x="36" y="513" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="513" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="536" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="536" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Actionable steps</text>
  <rect x="36" y="561" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="561" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="584" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="584" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
Game music is not a finished track played by the minute. It is a set of assets triggered, looped and layered; where the player walks or fights decides what is heard.

## The problem

Linear scores have a clear beginning and end; games do not. The same piece may be heard for thirty seconds or ten minutes, and the player may pause, die or restart at any moment. The music must still work.

## Interaction or workflow

The usual structure is a scene loop, a combat layer and short stings. The loop returns seamlessly to its start, the combat layer fades in when fighting begins, and a sting is short enough not to interrupt control. Middleware switches these assets by state, so loop points and transitions must be written while composing.

## Practice and judgement

Draw a state chart: explore, combat, victory, failure, menu. Give each state a loop and a transition, with loops of thirty seconds to two minutes. The test is whether returning to explore feels abrupt. If so, the fault is usually the transition.

## What to listen for

Hear the town loop leave space for repetition, drums and bass raise the density in battle, and a two-second fanfare complete an arc. The demo is a three-note brass rise; is it short enough as a reward?

```audiolab
{"type": "instrument", "gm": "Brass Section", "synth": "brass", "phrase": ["C4", "E4", "G4"], "label": "A cue that resolves in two seconds", "label_en": "A cue that resolves in two seconds", "hint": "奖励音要短到不打断操作，又要听得出结束", "hint_en": "A reward sting must be short enough not to interrupt, yet sound finished"}
```

## Common misunderstandings

Game music is not a shortened film score; it must survive being cut and reassembled. A loop is not plain repetition, and its seam often needs separate work. Sound effects and music share buses, so loudness is planned together.

## Who this is for and what you will learn

This is for people new to game audio. You need not master a middleware first, but you must accept one premise: music is not a finished track played by the minute, but assets triggered, looped and reassembled by the player. By the end you should draw a state chart for explore, combat, victory, failure and menu, give each state a loop and a transition, and judge a transition by whether returning to explore feels abrupt. The aim is music that survives being cut and recombined.

## What it is: drawing the boundary

Game music is not a shortened film score. A linear score has a clear beginning and end; a game does not — the same passage may be heard for thirty seconds or ten minutes, and the player may pause, die or restart. The usual structure is a scene loop, a combat layer and short stings. The loop returns seamlessly, the combat layer fades in, and a sting is short enough not to interrupt control. The boundary is whether it can be cut and recombined: a passage that only works when heard whole does not belong. Effects and music share buses, so loudness is planned together.

## Why it works: mechanism and trade-offs

Player action decides when music starts and stops — that is the fundamental constraint of interactive music. Unwritten state switches become hard cuts at runtime, sounding like a break. Loop length of thirty seconds to two minutes is chosen because shorter loops expose repetition and longer ones waste resources and resist transitions. The test is whether returning to explore feels abrupt; if so, the fault is usually the transition. The trade-off is clear: write one more transition rather than cram all states into one long loop.

## Actionable steps

1. Draw a state chart with explore, combat, victory, failure and menu, plus the events that trigger each change.
2. Give each state a loop of thirty seconds to two minutes and mark the seamless join.
3. Write a transition for each change, specifying fade length and landing beat.
4. Keep stings under two seconds: short enough not to interrupt, clear enough to sound finished.
5. Map assets by state in the middleware and record loop points and transition parameters in the project document.
6. Test each switch in play, listening especially for an abrupt return to explore, then revise the transition.

## A concrete case

Imagine a town loop: the scoring leaves room for repetition and the motive returns at bar 32, with a long tone covering the seam. Entering combat fades in drums and bass, raises rhythmic density and removes the explore layer; returning should not jump straight back to the loop start, so a two-bar transition brings the level down. A two-second fanfare needs a complete arc while staying out of the player's way — a three-note brass rise is a starting point. Compare the scene-by-scene arrangement of incidental music: games turn it into assets fetched by state rather than by cue.

```image
{"src":"assets/images/prod-game-audio-introduction-en.svg","alt":"游戏音频导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Introduction to Game Audio: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: a checklist

Four passes. Pass one, the loop seam: does the ending join the start without a perceptible jump. Pass two, state changes: does the combat layer fade in rather than cut, and does the exit land on a strong beat. Pass three, stings: short enough not to interrupt, yet finished. Pass four, a chained run — explore, combat, failure, restart, explore — to find the most abrupt point and locate it in the transition rather than the loop. Only when all four pass is the asset system ready.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check and fix |
| --- | --- | --- |
| Loop seam audible | No seamless join, or loop too short | Cover the seam with a long tone, lengthen the loop |
| Return to explore feels abrupt | Missing transition or no strong-beat landing | Add a transition and land it on the beat |
| Sting interrupts play | Longer than two seconds | Compress under two seconds while keeping an ending |
| Combat layer cuts in | No state-based fade | Set a fade in the middleware and document it |
| Loudness jumps between states | Music and effects not planned on shared buses | Unify buses and loudness targets, replan |

## Exercises and acceptance criteria

Draw a state chart for a hypothetical level, write a 32-bar loop, two transitions and a two-second sting, then run the chained test. Acceptance criteria: the seam is inaudible; each transition lands where planned; the sting finishes within two seconds; the most abrupt point in the chain can be traced to a specific transition. If any item fails, fix the transition before the loop. The exercise tests systems thinking, not how attractive the theme sounds.

## Related entries

See also: [[glossary:sound-design]], [[glossary:stems]], [[instrument:drum-kit]].
:::
