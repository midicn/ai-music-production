---
id: game-cinematic
site: prod
cat: A9
order: 466
title: 游戏过场
title_en: Game Cinematics
summary: 过场音乐要跟镜头与交互状态对齐，并在进入可玩段时干净退出。
summary_en: Cinematic music must follow the cut and the interaction state, then exit cleanly into gameplay.
level: standard
tags: [游戏, 过场, 配乐, 交互, 交付]
tags_en: [games, cinematics, scoring, interaction, delivery]
alias: [游戏过场, 过场动画配乐, 游戏过场音乐, game cinematic, cutscene music]
links:
  - "[[glossary:cue]]"
  - "[[glossary:stems]]"
  - "[[glossary:texture]]"
  - "[[glossary:sound-design]]"
instances:
  - oga-000324 | 近六分钟的 the ritual，合唱、弦乐与钢琴交替，适合观察过场里主题如何先出现再变形
  - oga-000045 | 四分多钟的 elegy for the summer of 4096，合成弦乐与钢琴铺底，适合做长镜头的情感段
  - oga-000298 | 摇滚乐队、弦乐与合唱同场，速度从 120 提到 150，适合做过场高潮的加码
sources:
  - Marks, Aaron，The Complete Guide to Game Audio（Focal Press）— 过场、循环与状态切换章节。
  - Collins, Karen，Game Sound（MIT Press）— 游戏叙事与音乐功能章节。
  - AES（Audio Engineering Society）关于游戏音频与交互音乐的公开论文 — 过场与可玩段衔接的做法核对。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="游戏过场">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">游戏过场</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">过场音乐要跟镜头与交互状态对齐，并在进入可玩段时干净退出。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">过场不是电影片段</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">音乐与交互状态对齐</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">段落与交付</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">会坏在哪里</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">是什么：先划清边界</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么：机制与取舍</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">怎么听出来：逐项核查</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
游戏过场看起来像电影，制作却要按交互状态组织。音乐可能在镜头结束前就被跳过，也可能因为玩家按键而提前退出。

## 过场不是电影片段

过场有确定的镜头，却没有确定的观看时长。玩家可以跳过，平台可能加载延迟，镜头还会被 QTE 或对话选项打断。音乐要写成可进出：开头有清晰的进入点，中段有可循环的铺垫，结尾有可硬切的收束。不要写只有完整听完才成立的长句。过场的音频文件按状态命名，引擎才能按事件取用；可跳过版与完整版要共用同一个起点。

## 音乐与交互状态对齐

先和关卡设计确认状态：过场进入、可跳过、QTE、对话选择、回到可玩。每个状态对应一个音乐段或一个参数，状态表要交给音频程序，而不是只留在作曲的工程里。进入可玩段时，音乐要么在强拍收束，要么用短淡化退出，不能拖在半空中。若过场与可玩段共用主题，保留同一个动机，但把配器与密度换掉，玩家才会感到世界连续、控制权已交回。

## 段落与交付

| 过场段落 | 音乐任务 | 交付要点 |
| --- | --- | --- |
| 冷开场 | 建立世界与主题 | 前 3 秒内可辨认的动机 |
| 对话/铺垫 | 不抢台词 | 长音、少换和声、可循环 |
| 高潮/QTE | 推到位 | 强拍落点与画面动作对齐 |
| 退出到可玩 | 交回控制 | 强拍收束或 0.5 到 1 秒淡化 |
| 可跳过版本 | 不留下残响 | 独立的短版与干净尾音 |

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"vocal","phrase":["D3","A3","D4","F4","E4","D4"],"label":"过场主题的第一次出现","label_en":"First statement of the cinematic theme","hint":"注意合唱进来时，弦乐是否让出了中频","hint_en":"Hear whether the strings clear the midrange when the choir enters"}
```

## 会坏在哪里

过场音乐不能依赖玩家一定看完。跳过、加载失败、语言版本不同都会改变时长；只写一个完整版，等于把风险留给引擎。也不要把过场当成预告片：预告片靠三幕与 hit point，过场靠叙事状态与可退出。若音乐在可玩段还在继续，玩家会分不清何时该操作。过场越接近电影，越要提前确认跳过点与混音优先级。

## 读者前提与学习目标

这一篇面向已经做过场景循环、要接过场的人。你不需要电影配乐的全部经验，但要接受一个前提：过场有确定的镜头，却没有确定的观看时长。读完应能和关卡设计确认状态表，写出可进可出的音乐段，并交付可跳过版与完整版共用的起点。目标是音乐在进入可玩段时干净退出，玩家不会分不清何时该操作。

## 是什么：先划清边界

过场不是电影片段。电影有固定时长，过场没有：玩家可以跳过，平台可能加载延迟，镜头还会被 QTE 或对话选项打断。音乐要写成可进出——开头有清晰进入点，中段有可循环铺垫，结尾有可硬切收束。不要写只有完整听完才成立的长句。边界在于是否依赖玩家看完：只要音乐假定玩家一定听到结尾，它就不适合过场。音频文件按状态命名，引擎才能按事件取用。

## 为什么：机制与取舍

跳过、加载失败、语言版本不同都会改变时长，只写一个完整版等于把风险留给引擎。状态表必须交给音频程序，而不是留在作曲的工程里，因为切换发生在运行时。进入可玩段时音乐要么在强拍收束，要么用短淡化退出，不能拖在半空。若过场与可玩段共用主题，保留动机但换掉配器与密度，玩家才会感到世界连续、控制权已交回。取舍是：宁可多写一条可跳过版，也不要赌玩家一定看完。

```image
{"src":"assets/images/prod-game-cinematic.svg","alt":"游戏过场的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Game Cinematics: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 和关卡设计确认状态：过场进入、可跳过、QTE、对话选择、回到可玩。
2. 为每个状态指定一个音乐段或一个参数，写成状态表交给音频程序。
3. 开头写三秒内可辨认的动机，中段写可循环的长音铺垫，结尾写强拍收束。
4. 为可跳过版做独立短版，与完整版共用起点，尾音干净不残留。
5. 进入可玩段时选择强拍收束或零点五到一秒淡化，不做半空悬置。
6. 按状态名导出文件，实测跳过与加载延迟两种情形。

## 具体案例

设想一段过场：冷开场的合唱与弦乐在三秒内给出主题，对话段用少换和声的长音让出台词，QTE 处铜管在强拍落点与画面动作对齐，退出时收在下一小节的强拍。合唱进来时弦乐让出中频，主题才浮得出来。若玩家在对话段跳过，引擎切到可跳过版，从同一个起点进入短收束，不留残响。对照《the ritual》里合唱、弦乐与钢琴交替，主题先出现再变形；对照《elegy for the summer of 4096》的合成弦乐与钢琴铺底，适合长镜头情感段。

## 怎么听出来：逐项核查

听过场音乐按四步走。第一遍听进入点：主题是否在三秒内可辨认，而不是慢慢铺出来。第二遍听对话段：长音是否让出台词，中频有没有被占满。第三遍听落点：QTE 的强拍是否与画面动作对齐。第四遍专门听退出：从过场切到可玩段时，是收在强拍还是短淡化，有没有拖在半空。再单独听可跳过版，确认尾音干净且与完整版起点一致。四步都通过，才算可交付。

## 失败案例与排查

| 症状 | 可能原因 | 排查与补救 |
| --- | --- | --- |
| 玩家跳过后留残响 | 可跳过版尾音不干净 | 做独立短版，共用起点，修干净尾音 |
| 切到可玩段很突兀 | 音乐悬在半空 | 强拍收束或短淡化，重做退出点 |
| 对话听不清 | 中频被配器占满 | 对话段改长音、少换和声 |
| 主题认不出来 | 开头进入点不清晰 | 三秒内给出可辨认动机 |
| 音乐延续到可玩段 | 状态表没交给程序 | 补状态表，按事件取用素材 |

## 练习与验收标准

取一段自制过场，写出状态表、四段音乐与可跳过短版，然后模拟完整观看、中途跳过与加载延迟三种情形。验收标准：主题三秒内可辨认；对话段不抢台词；QTE 落点与画面一致；退出收在强拍或一秒内淡化；可跳过版尾音干净且与完整版同起点。若某项失败，先改状态表与退出点，再加配器。练习测的是交互可靠性，不是配乐华丽程度。

## 相关条目

进一步对照：[[glossary:cue]]、[[glossary:stems]]、[[glossary:texture]]、[[glossary:sound-design]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Game Cinematics">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Game Cinematics</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Cinematic music must follow the cut and the interaction state, then exit cleanly into gameplay.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Not a film scene</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Align with interaction states</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Sections and delivery</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Where it goes wrong</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Who this is for and what you will learn</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What it is: drawing the boundary</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why it works: mechanism and trade-offs</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Actionable steps</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How to hear it: a checklist</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
A game cinematic looks like film, but it is built around interaction states. The music may be skipped before the shot ends, or cut short when the player presses a button.

## Not a film scene

A cinematic has fixed shots but no fixed viewing time. Players skip, platforms load late, and QTE prompts or dialogue choices interrupt the cut. Write music that can enter and leave: a clear entry, a loopable middle and an ending that can hard-cut. Avoid long phrases that only work if heard to the end. Name the audio files by state so the engine can fetch them by event, and give the skippable and full versions the same starting point.

## Align with interaction states

Confirm the states with level design: cinematic in, skippable, QTE, dialogue choice, return to play. Each state maps to a section or a parameter, and the state table has to reach the audio programmer, not stay in the composer's session. On the return to play, the music either resolves on a strong beat or fades out in under a second; it cannot hang in mid-air. If the cinematic and gameplay share a theme, keep the motive but change orchestration and density, so the world feels continuous and control has changed hands.

## Sections and delivery

| Cinematic section | Musical job | Delivery point |
| --- | --- | --- |
| Cold open | Establish world and theme | A motive recognisable within 3 seconds |
| Dialogue / setup | Stay out of the lines | Long tones, few chord changes, loopable |
| Climax / QTE | Land the hit | Strong beat aligned to the action |
| Exit to play | Hand back control | Strong-beat close or 0.5 to 1 second fade |
| Skippable version | Leave no tail | A separate short version with a clean ending |

```audiolab
{"type": "instrument", "gm": "Choir Aahs", "synth": "vocal", "phrase": ["D3", "A3", "D4", "F4", "E4", "D4"], "label": "First statement of the cinematic theme", "label_en": "First statement of the cinematic theme", "hint": "注意合唱进来时，弦乐是否让出了中频", "hint_en": "Hear whether the strings clear the midrange when the choir enters"}
```

## Where it goes wrong

Cinematic music cannot assume the player watches to the end. Skipping, failed loading and different language versions all change the duration; one full-length version leaves the risk to the engine. Nor is a cinematic a trailer: trailers run on three acts and hit points, cinematics on narrative states and exit points. If the music continues into gameplay, the player cannot tell when to take control. The closer a cinematic gets to film, the earlier the skip points and mix priority must be agreed.

## Who this is for and what you will learn

This is for people who have done scene loops and are taking on a cinematic. You need not bring full film-scoring experience, but you must accept one premise: a cinematic has fixed shots but no fixed viewing time. By the end you should confirm a state table with level design, write music that can enter and leave, and deliver a skippable version sharing a start with the full one. The aim is a clean exit into gameplay, so the player always knows when to take control.

## What it is: drawing the boundary

A cinematic is not a film scene. Film has a fixed duration; a cinematic does not — players skip, platforms load late, and QTE prompts or dialogue choices interrupt the cut. Music must enter and leave: a clear entry, a loopable middle and an ending that can hard-cut. Avoid long phrases that only work if heard whole. The boundary is whether the music assumes the player watches to the end: if so, it does not belong. Files are named by state so the engine can fetch them by event.

## Why it works: mechanism and trade-offs

Skipping, failed loading and different language versions all change duration; one full-length version leaves the risk to the engine. The state table must reach the audio programmer, because switching happens at runtime. On return to play, music either resolves on a strong beat or fades out in under a second — it cannot hang in mid-air. If a theme is shared with gameplay, keep the motive but change orchestration and density, so the world stays continuous and control changes hands. The trade-off: write one more skippable version rather than bet on the player watching through.

## Actionable steps

1. Confirm states with level design: cinematic in, skippable, QTE, dialogue choice, return to play.
2. Map each state to a section or a parameter and hand the state table to the audio programmer.
3. Write a motive recognisable within three seconds, a loopable long-tone bed for the middle, and a strong-beat close.
4. Make a separate short skippable version sharing the full version's start, with a clean tail.
5. On exit, resolve on a strong beat or fade within half a second to one second; never hang in mid-air.
6. Export files named by state and test both skipping and loading delays.

## A concrete case

Imagine a cinematic: a choir and strings state the theme within three seconds, a dialogue bed uses few chord changes to stay out of the lines, brass lands on a strong beat at the QTE, and the music closes on the next bar's downbeat. When the choir enters, the strings clear the midrange so the theme can surface. If the player skips during dialogue, the engine switches to the skippable version, entering from the same start into a short close with no tail. Compare the ritual, where choir, strings and piano alternate and the theme appears then transforms; compare elegy for the summer of 4096, whose synthetic strings and piano bed suit a long emotional shot.

```image
{"src":"assets/images/prod-game-cinematic-en.svg","alt":"游戏过场的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Game Cinematics: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: a checklist

Four passes. Pass one, entry: is the theme recognisable within three seconds rather than slowly emerging. Pass two, dialogue: do long tones stay out of the lines without filling the midrange. Pass three, landing: does the QTE's strong beat align with the action. Pass four, exit: does the move to gameplay resolve on a beat or fade briefly, never hanging. Then hear the skippable version alone, confirming a clean tail and a shared start. Only when all four pass is the piece deliverable.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check and fix |
| --- | --- | --- |
| Tail remains after a skip | Skippable version's tail is not clean | Make a separate short version sharing the start, fix the tail |
| Abrupt return to play | Music hangs in mid-air | Resolve on a strong beat or fade briefly, rebuild the exit |
| Dialogue unintelligible | Midrange filled by scoring | Use long tones and fewer chord changes in dialogue |
| Theme unrecognisable | No clear entry point | State a recognisable motive within three seconds |
| Music continues into gameplay | State table never reached the programmer | Add the table and fetch assets by event |

## Exercises and acceptance criteria

Take a self-made cinematic, write a state table, four sections and a skippable short version, then simulate full viewing, mid-way skip and loading delay. Acceptance criteria: the theme is recognisable within three seconds; dialogue stays clear; QTE landing matches the picture; the exit resolves on a beat or fades within a second; the skippable tail is clean and shares the full version's start. If any item fails, fix the state table and exit point before adding more scoring. The exercise tests interaction reliability, not orchestral richness.

## Related entries

See also: [[glossary:cue]], [[glossary:stems]], [[glossary:texture]], [[glossary:sound-design]].
:::
