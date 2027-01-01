---
id: job-game-loop
site: prod
cat: D
order: 4
title: 游戏循环与交互层
title_en: Game Loops and Interactive Layers
summary: 能无缝循环、按状态分层的游戏音乐素材。
summary_en: Game music assets that loop without a seam, stack by state and arrive ready for the engine.
level: core
tags: [流程, 游戏音频, 循环, 分层]
tags_en: [workflow, game audio, looping, layers]
alias: [游戏循环, 交互音乐, game loop, 分层音乐]
links:
  - "[[glossary:stems]]"
  - "[[instrument:electronic-drums]]"
instances:
  - oga-000009 | 三十一秒的场景循环，长度与配器适合观察探索状态，是游戏素材的参照
  - oga-000013 | 三十三秒的复古战斗循环，节奏密度高，可对照战斗层怎样加厚
  - oga-000031 | 五十七秒的氛围循环，留白多，适合练接缝与低频处理
  - oga-000089 | 一分多钟的循环曲，段落稳定，可参考长循环怎样避免听觉疲劳
sources:
  - 游戏音乐的循环点、垂直分层与状态切换做法，参考游戏音频惯例。
  - 中间件导入、等长导出与命名惯例；游戏音频制作流程是主要依据。
tool_kind: guide
tool_vendor: —
tool_form: 流程
tool_platforms: [通用]
tool_price: 不适用
tool_jobs: [流程]
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="游戏循环与交互层">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">游戏循环与交互层</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">能无缝循环、按状态分层的游戏音乐素材。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">你要交的是什么</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">需求清单与输入</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">三步走</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">用到的工具与页面</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">验收标准</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">练习与验收标准</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
游戏音乐不是写完就交，而是要在引擎里被反复播放、被状态切换打断。这一页把交付物、输入、步骤、案例和排查连成闭环，让你从状态图走到中间件里的一次实际切换，交出去的每条素材都有明确用途。

## 读者前提与学习目标

读这一页需要你有 DAW、Wwise 或 FMOD 一类中间件，以及一张写着游戏状态的清单。你不需要先写完整首曲子，但要能听出循环接缝，并愿意把同一段听上十遍。读完应当能做到四件事：说清一组游戏音乐素材包含哪些文件和对应表；把需求拆成状态、循环长度、循环点、分层、提示音和命名规则等输入；按固定顺序画状态图、写循环、拆层、导出并进中间件试切；在交付前用清单核对接缝、相加、起点和采样数。这里的循环指可以无限重复而不被听出断点的片段，提示音则是一次性播放的短音，两者不能混做一版。

## 你要交的是什么

一组能在引擎里循环的音乐素材：探索循环 30–120 秒，战斗层可以叠在探索层上，另有胜利、失败与菜单提示音。提示音另做一版不带尾音的，方便程序硬切。交 48 kHz、24 bit WAV，循环点用采样数写清，附速度、调性、小节数与分层说明。文件名按场景、层与编号统一，导入 Wwise 或 FMOD 之后不用再猜哪条是哪条。

## 需求清单与输入

开工前先把状态与规格写在同一张表上。状态输入包括有哪些场景、每个状态是一条循环还是一条过渡、战斗层是叠在探索层上还是独立播放、胜利失败与菜单是否需要提示音。规格输入包括循环长度范围、帧率与采样率、循环点用采样数还是时间码、分层组数、是否要不带尾音的提示音版、命名规则、中间件版本、响度要求、状态与素材对应表的字段、截止日与联系人。还要问清玩家能否中途退出过场，这决定了过场音乐要不要收尾。缺状态图就不要写循环，缺命名规则就不要导出。报价与周期按项目另议，这里不给固定数字，也不承诺永久不变的条件。有拿不准的切换行为先和音频程序确认，不要用一句应该支持代替核对。

## 三步走

先画状态图：探索、战斗、胜利、失败、菜单，每个状态一条循环与一条过渡。第二步写循环：先定循环的呼吸，再定配器，别反过来；多渲染一小节尾巴，让混响与延迟跨过接缝，循环点落在小节线，戴耳机连听十遍不点头。第三步拆层：把鼓、低音、旋律、氛围分成可独立开关的组，全部从 0:00 等长导出，再进中间件试切，记录每次切换的听感。

```image
{"src":"assets/images/prod-job-game-loop.svg","alt":"游戏循环与交互层的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Game Loops and Interactive Layers: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把三步走拆成可重复的动作。第一步，画状态图，给每个状态写一条循环与一条过渡，并标出谁能叠加、谁要互斥；把这张表当作后面所有导出的依据。第二步，写循环前先定呼吸：速度、律动和小节数先定，再挑配器；多渲染一小节尾巴，让混响与延迟跨过接缝，循环点落在小节线，用采样数记下位置。第三步，戴耳机连听十遍，每次都在接缝处停一下，听有没有被顶住或断掉；不对就改尾巴长度或循环点，不靠提高音量遮掩。第四步，拆成鼓、低音、旋律、氛围四组，每组单独听也要成立；全部从 0:00 等长导出，采样率一致。第五步，进中间件试切：按状态图逐条切换，记录从探索到战斗用了几拍、有没有音量跳变，超过一拍就回到过渡段重做。第六步，按场景、层与编号统一命名，附上状态与素材对应表，写清每条循环配哪个场景。每一步只核一件事，问题才能定位到具体环节。

## 用到的工具与页面

DAW 加 Wwise 或 FMOD 就够，这里的游戏音频导论、循环与片段两页先读。用电子鼓与合成器做层，先保证每一层单独听也成立。战斗层不要靠加音量，要靠加密度与高频。如果引擎支持，给每条循环再加一个可切换的过渡段，切换就不会硬切。需要交给音频程序时，按 Stems 交付的命名规则做，并附一张状态与素材对应表，写清哪条循环配哪个场景。

## 具体案例

四条可播素材对应循环的四个核对点。三十一秒的场景循环（oga-000009）长度与配器适合观察探索状态，可对照自己的循环是否给了玩家足够的呼吸空间。三十三秒的复古战斗循环（oga-000013）节奏密度高，适合听战斗层怎样靠密度与高频加厚，而不是靠推高音量。五十七秒的氛围循环（oga-000031）留白多，适合练接缝与低频处理，检查每次回头低频有没有断。一分多钟的循环曲（oga-000089）段落稳定，可参考长循环怎样避免听觉疲劳。这些素材是可回放的参照，不代表可以照抄其节奏或旋律；每条素材仍要按自己的状态图核对用途。

## 验收标准

循环接缝在十次重复里听不出；各层相加不削波；从探索切战斗不超过一拍；循环长度是完整小节；所有文件等长、同采样率；循环点在采样级对齐，说明里注明采样率；引擎里导入后速度与调性正确；没有直流偏移与突然的音量跳变；提示音短到不打断操作。

```audiolab
{"type":"rhythm","sig":"4/4","bpm":120,"pattern":"q q e e q","cycles":2,"label":"循环接缝落在哪里","label_en":"Where the loop seam sits","hint":"听两遍，第二遍开头有没有被上一遍的尾巴顶住","hint_en":"Hear two passes; does the second downbeat collide with the tail of the first"}
```

## 失败案例与排查

下面按现象、被忽略的环节和下一步动作排列，测试反馈到了就逐行对照。

| 现象 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 每次回头都断一下 | 循环点切在混响尾巴上 | 多渲染一小节，把循环点移到小节线 |
| 叠起来相位打架 | 层与层不同步 | 全部从 0:00 等长导出，再逐组对齐 |
| 战斗只是变响 | 把探索层直接调大 | 加密度与高频，另做一层可开关的素材 |
| 程序对不上素材 | 文件按导出顺序命名 | 按场景、层与编号统一命名并附对应表 |
| 节拍器一进就漂 | 循环长度不是整小节 | 改成完整小节数，重设循环点采样数 |
| 无法按状态切换 | 只交了混合版 | 拆成可独立开关的组，全部等长导出 |
| 玩家听第二遍就腻 | 循环做成一次性成品 | 在循环内安排细微变化，保持呼吸一致 |
| 玩家中途退出过场，音乐悬在半空 | 过场写成线性成品 | 给过场加可退出的收尾段 |
| 切换时有音量跳变 | 没有过渡段 | 补一条可切换的过渡段再试一次 |

## 练习与验收标准

按下面的顺序练，每项能独立做到再进入下一项。第一，拿到一句需求，能列出状态、循环长度、循环点、分层、提示音、命名规则、中间件版本、采样率、对应表字段与截止日十项，缺项会主动问。第二，能画出状态图，标明哪些状态叠加、哪些互斥。第三，能做出十次重复听不出接缝的循环，并用采样数写出循环点。第四，能把素材拆成可独立开关的组，相加不削波，且每组单独听也成立。第五，能在中间件里从探索切到战斗，不超过一拍且没有音量跳变。第六，能按场景、层与编号命名，并附一张状态与素材对应表，让程序不用猜。六项里独立做到五项，这套流程能用于下一批素材；做不到的回到对应那一步重做一次。

## 权利与交付清单

交付前把权利与文件分列清点。自己写的循环与配器由自己署名；用到的采样、音色或他人旋律先确认约定用途是否覆盖游戏内的反复播放与分发，并在说明里列出来源与核对记录，不要把授权状态不清楚的素材混进循环。若素材会随游戏发行或出现在宣传视频里，按实际媒介核对授权范围与期限，并保留核对结果。文件清单包括各状态循环、可叠加的层、过渡段、带尾音与不带尾音两版提示音、状态与素材对应表，以及写明采样率、速度、调性、小节数和循环点采样数的说明。目录只保留当前版本，旧版移到别处。有不清楚的地方先和音频程序或权利人确认，不要用一句应该支持代替核对。

## 常见返工原因

循环点切在混响尾巴上，每次回头都断；层与层不同步，叠起来相位打架；战斗层只是把探索层调响；文件按导出顺序命名，程序对不上；循环长度不是整小节，节拍器一进就漂；只交混合版，无法按状态切换；把循环做成一次性成品，玩家听第二遍就腻；把过场音乐写成线性成品，玩家中途退出就悬在半空。

## 相关条目

进一步对照：[[glossary:stems]]、[[instrument:electronic-drums]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Game Loops and Interactive Layers">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Game Loops and Interactive Layers</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Game music assets that loop without a seam, stack by state and arrive ready for the engine.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Prerequisites and learning goals</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What you have to hand over</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Requirements checklist and inputs</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Three steps</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Tools and pages</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Concrete cases</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Acceptance checks</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Practice and acceptance criteria</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
Game music is not finished when the last note is written: it will be replayed endlessly and interrupted by state changes inside an engine. This page closes the loop from deliverable and inputs to steps, cases and troubleshooting, from a state chart to a real switch in middleware, with a defined use for every asset you send.

```image
{"src":"assets/images/prod-job-game-loop-en.svg","alt":"游戏循环与交互层的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Game Loops and Interactive Layers: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a DAW, middleware such as Wwise or FMOD, and a list of the game's states. You do not need a complete piece before starting, but you must be able to hear a loop seam and be willing to listen to the same ten repeats. By the end you should be able to list the files and asset map a game music delivery contains, turn a brief into inputs such as states, loop length, loop point, layers, stings and naming, follow a fixed order from state chart to loop, layers, export and a middleware switch, and check seams, sums, start points and sample counts before delivery. A loop here is a passage that can repeat forever without an audible break; a sting is a one-shot sound. They cannot be made as the same version.

## What you have to hand over

A set of music assets that loop inside the engine: an exploration loop of thirty to one hundred twenty seconds, a combat layer that stacks on top of it, plus victory, failure and menu stings. Deliver 48 kHz, 24 bit WAV, loop points written in samples, with tempo, key, bar count and a layer map. Name files by scene, layer and number so nobody has to guess after import into Wwise or FMOD.

## Requirements checklist and inputs

Put states and specification on one sheet before starting. State inputs are which scenes exist, whether each state gets a loop or a transition, whether combat stacks on exploration or plays alone, and whether victory, failure and menu need stings. Specification inputs are loop length, frame rate and sample rate, whether loop points are written in samples or timecode, the number of layer groups, whether stings need a no-tail version, the naming scheme, the middleware version, loudness, the fields of the state-to-asset table, the deadline and a contact. Also ask whether a player can leave a cutscene early, since that decides whether it needs an exit. Do not write loops without a state chart and do not export without a naming rule. Price and turnaround are agreed per project; no fixed figures are given here and no terms are promised as permanent. Confirm any uncertain switching behaviour with the audio programmer instead of saying it should work.

## Three steps

Draw the state chart first: explore, combat, victory, failure, menu. Give each state one loop and one transition. Second, write the loop: render an extra bar so reverb and delay cross the seam, place the loop point on a bar line, and listen ten times on headphones without flinching. Third, split the layers: drums, bass, melody and atmosphere become groups that can be muted independently. Export everything from 0:00 at equal length, then test the switches in middleware and note how each one feels.

## Executable steps

Break the three steps into repeatable actions. First, draw the state chart and give each state one loop and one transition, marking which states stack and which are exclusive; that chart drives every export that follows. Second, set the breath before choosing instruments: fix tempo, groove and bar count first; render an extra bar so reverb and delay cross the seam, place the loop point on a bar line and record its position in samples. Third, listen ten times on headphones and stop at the seam each time to hear whether the tail collides with the return; if it does, change tail length or loop point rather than masking it with volume. Fourth, split into drums, bass, melody and atmosphere, each standing up on its own, and export all groups from 0:00 at equal length and one sample rate. Fifth, test switches in middleware against the chart: note how many beats explore-to-combat takes and whether level jumps; if it exceeds one beat, rebuild the transition. Sixth, name files by scene, layer and number, and attach a state-to-asset table saying which loop serves which scene. One check per step keeps faults local.

## Tools and pages

A DAW plus Wwise or FMOD is enough. Read the site pages Introduction to Game Audio and Loops and Clips first. Build layers from electronic drums and synths, and make sure each layer stands up when heard alone. Do not make combat louder; make it denser and brighter. When handing over to an audio programmer, follow the naming rules in Delivering Stems and include a state-to-asset table showing which loop belongs to which scene.

## Concrete cases

Four playable references map to four loop checks. A thirty-one-second scene loop (oga-000009) has a length and instrumentation suited to the exploration state, useful for checking whether your loop leaves the player enough room to breathe. A thirty-three-second retro combat loop (oga-000013) is rhythmically dense, showing how a combat layer thickens through density and high frequencies rather than a raised fader. A fifty-seven-second ambient loop (oga-000031) has space in it, which makes it good for practising seams and low-end treatment — check whether the bass breaks on every return. A loop over a minute long (oga-000089) holds a steady section and shows how a long loop avoids listening fatigue. These are replayable references, not rhythms or melodies to copy; every asset still has to be checked against your own state chart.

## Acceptance checks

The seam is inaudible across ten repeats. Layers sum without clipping. Switching from explore to combat takes no more than one beat. Loop length is a whole number of bars. All files share length and sample rate. Tempo and key are correct after import. There is no DC offset and no sudden level jump. Stings are short enough not to interrupt control.

```audiolab
{"type":"rhythm","sig":"4/4","bpm":120,"pattern":"q q e e q","cycles":2,"label":"循环接缝落在哪里","label_en":"Where the loop seam sits","hint":"听两遍，第二遍开头有没有被上一遍的尾巴顶住","hint_en":"Hear two passes; does the second downbeat collide with the tail of the first"}
```

## Failure cases and troubleshooting

Arranged by symptom, overlooked link and next action, so test feedback can be matched row by row.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Every return breaks | The loop point cuts a reverb tail | Render an extra bar and move the loop point to a bar line |
| Layers fight each other in phase | Layers are not aligned | Export all from 0:00 at equal length and align group by group |
| Combat only gets louder | The exploration fader was raised | Add density and high frequencies as a separate switchable layer |
| The programmer cannot match assets | Files are named by export order | Name by scene, layer and number and attach the asset table |
| The loop drifts against the click | Its length is not a whole number of bars | Use a whole bar count and reset the loop point in samples |
| States cannot switch | Only a mixed version was delivered | Split into independently switchable groups at equal length |
| The player tires of the second listen | The loop was made as a one-off piece | Add small internal variation while keeping the same breath |
| Music hangs when a cutscene is exited early | The cutscene is a linear track | Give it an exitable ending section |
| Level jumps on switching | No transition was provided | Add a switchable transition and test again |

## Practice and acceptance criteria

Practise in this order and do not move on until each item stands on its own. First, given one line of brief, list ten items: states, loop length, loop point, layers, stings, naming, middleware version, sample rate, asset table fields and deadline; ask about anything missing. Second, draw a state chart marking which states stack and which are exclusive. Third, make a loop whose seam is inaudible across ten repeats and write its loop point in samples. Fourth, split the material into independently switchable groups that sum without clipping and stand up individually. Fifth, switch from explore to combat in middleware within one beat and without a level jump. Sixth, name files by scene, layer and number and attach a state-to-asset table that leaves the programmer nothing to guess. Manage five of the six independently and the routine is ready for the next batch; revisit the matching step for the rest.

## Rights and delivery checklist

Clear rights and files in separate columns before delivery. You sign loops and arrangements you wrote; for samples, sound libraries or someone else's melody, confirm the agreed use covers repeated playback and distribution inside the game, list sources and verification records in the note, and keep material with unclear authorisation out of the loops. If the assets ship with the game or appear in promotional video, check the licence against the actual media and term and keep the result. The file list includes loops for each state, stackable layers, transitions, stings with and without tails, the state-to-asset table and a note stating sample rate, tempo, key, bar count and loop points in samples. Keep only the current version in the folder and move older ones elsewhere. Confirm anything unclear with the audio programmer or the rights holder instead of saying it should work.

## Why work gets sent back

The loop point cuts a reverb tail, so every return breaks. Layers are not aligned and phase against each other. Combat is just the exploration layer turned up. Files are named by export order and the programmer cannot match them. The loop is not a whole bar and drifts against the click. Only a mixed version is delivered, so states cannot switch. A cutscene is written as a linear track, leaving it hanging when the player exits early.

## Related entries

See also: [[glossary:stems]], [[instrument:electronic-drums]].
:::
