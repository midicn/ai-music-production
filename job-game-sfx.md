---
id: job-game-sfx
site: prod
cat: D
order: 521
title: 游戏音效
title_en: Game Sound Effects
summary: 按事件做短音效，控制长度、峰值与变体，交进引擎就能触发。
summary_en: Event-driven sound effects with controlled length, peak and variants, ready to trigger in the engine.
level: standard
tags: [流程, 游戏音频, 音效, 引擎]
tags_en: [workflow, game audio, sfx, engine]
alias: [游戏音效, 音效制作, SFX, game sfx]
links:
  - "[[glossary:sound-design]]"
  - "[[glossary:headroom]]"
  - "[[instrument:electronic-drums]]"
instances:
  - oga-000053 | 一秒八的 fanfare，十九个音，可听奖励提示怎样短到不打断操作
  - oga-000334 | 六秒的胜利短曲，句法完整，适合对照「提示」与「过场」的长度差别
  - oga-000283 | 四秒半的选单音，起音清楚，可参考 UI 音效的收尾
  - oga-000031 | 五十七秒、三十九个音的循环，留白多，可作环境底噪层的参照
sources:
  - Audiokinetic Wwise Help（官方文档）— 音频文件导入、Event 与 Sound SFX 的组织方式。
  - Marks, Aaron. The Complete Guide to Game Audio（Focal Press）— 事件、变体与交互音频实务。
  - Unity Asset Store Submission Guidelines — Audio 分类对峰值、切片与首尾静音的要求。
tool_kind: guide
tool_vendor: —
tool_form: 流程
tool_platforms: [通用]
tool_price: 不适用
tool_jobs: [流程]
tool_verified: 2026-10-31
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="游戏音效">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">游戏音效</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">按事件做短音效，控制长度、峰值与变体，交进引擎就能触发。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">先按事件分类，不按音色分类</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">长度与峰值按事件定</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">从素材到引擎的顺序</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">验收要在游戏里听</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败模式</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标：这是什么</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么这些判据成立</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤：怎么听出来</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查：哪里容易错</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## 先按事件分类，不按音色分类

游戏音效的最小单位是事件：玩家点了什么、打中了什么、踩到了什么。先列事件表，写清触发条件、同时可能响几条、一分钟会重复几次，再决定做几条变体。只做一条，玩家听十次就腻；做十条，包体和维护成本一起涨。判断标准是重复频率，不是音色好不好听。

## 长度与峰值按事件定

| 事件 | 常见长度 | 变体 | 关键处理 |
|---|---|---|---|
| UI 点击 | 60–200 毫秒 | 2–3 条 | 起音清楚，尾音短 |
| 奖励、升级 | 1–3 秒 | 1–2 条 | 句法完整，可留尾 |
| 武器、命中 | 200–600 毫秒 | 3–5 条 | 起音硬，低频收住 |
| 脚步 | 100–300 毫秒 | 4–8 条 | 与地面材质配套 |
| 环境层 | 20–60 秒循环 | 1–2 条 | 无缝，低频留余量 |

表里的长度是起点，不是标准。真正的上限由同屏叠加决定：十个命中同时响，单条再干净也会糊。峰值留 3–6 dB 余量，给引擎里的总线压缩和音乐留位置。

## 从素材到引擎的顺序

交 48 kHz、24 bit WAV 干声，循环另附无缝版与循环点位置。先做干声，不加混响；混响进引擎再做，否则同一个音效换到洞穴里就带着房间味。统一峰值与起点，切掉首尾多余静音，只留五到十毫秒防爆音。变体不要只随机音高，改起音、尾音和一点长度，听感才不会像玩具。循环音效首尾各留同样长的尾巴，交叉淡化后再进 Wwise 或 FMOD。命名按事件、材质、序号写，程序照表就能挂上。导入后先单独听，再叠对白、音乐和环境试三次。

## 验收要在游戏里听

- 同一事件连发十次，没有一条像复读
- 最响的命中不盖过对白与音乐
- 快速点击 UI，声音不糊成一片
- 脚步换地面时没有爆音
- 3D 移动时近处不炸、远处不凭空消失
- 循环接缝听不出来
- 文件名与事件表一一对应
- 包体在预算内

## 失败模式

把混响烘进文件，换场景就脏；变体只做音高随机，听感像玩具；峰值顶到零，叠加后削波；UI 音效拖到一秒，连点变噪音；环境循环只有十秒，玩家很快听出周期；命名靠 final2，程序找不到；音效和对白同频段，战斗时听不清台词；只交大文件，移动端包体超标。

```audiolab
{"type":"instrument","gm":"Taiko Drum","synth":"struck","phrase":["D2","D2","A2"],"label":"命中与收尾的三个音","label_en":"Three hits for impact and release","hint":"前两下短，第三下落低，听尾音多长才不拖进下一次触发","hint_en":"Keep the first two short and let the third fall; hear how long a tail can run before it muddies the next trigger"}
```

## 读者前提与学习目标：这是什么

前提：你能把一个玩法拆成触发事件，知道峰值、余量与变体的意思。学完要能用一张事件表交出进引擎就能触发的短音效：长度按事件定、峰值留余量、变体按重复频率做。下文的毫秒、分贝与条数都是起点，具体值按项目调整。四要素对应四件事：是什么指事件化的音效单位，为什么指叠加与重复频率的约束，怎么听出来靠本页 audiolab，哪里容易错在末尾表里逐条排查。

## 为什么这些判据成立

游戏音效的最小单位是事件：玩家点了什么、打中了什么、踩到了什么。先列事件表，写清触发条件、同时可能响几条、一分钟重复几次，再决定做几条变体；判断标准是重复频率，不是音色好不好听。只做一条，玩家听十次就腻；做十条，包体与维护成本一起涨。长度上限由同屏叠加决定：十个命中同时响，单条再干净也会糊，所以峰值留 3–6 dB 余量给总线压缩与音乐。混响要进引擎再做，烘进文件后换到洞穴就带着房间味。变体只随机音高会像玩具，改起音、尾音与一点长度才自然。

```image
{"src":"assets/images/prod-job-game-sfx.svg","alt":"游戏音效的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Game Sound Effects: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先列事件表：触发条件、同时响几条、一分钟重复几次，按重复频率决定变体条数。
2. 按事件定长度与变体：UI 点击 60–200 毫秒、奖励 1–3 秒、命中 200–600 毫秒、脚步 100–300 毫秒、环境 20–60 秒，都是起点。
3. 交 48 kHz、24 bit WAV 干声，循环另附无缝版与循环点位置，不加混响。
4. 统一峰值与起点，切掉首尾多余静音，只留五到十毫秒防爆音；峰值留 3–6 dB 余量。
5. 变体改起音、尾音与一点长度；循环首尾留同样长的尾巴，交叉淡化后导入 Wwise 或 FMOD。
6. 听本页 audiolab 的三下，前两下短、第三下落低，听尾音多长才不拖进下一次触发。

## 具体案例

示例一：UI 点击。起点写法是 60–200 毫秒、2–3 条变体，起音清楚、尾音短，快速连点不糊成一片。示例二：命中音效。200–600 毫秒、3–5 条变体，起音硬、低频收住，峰值留余量，十个同时响也不削波。示例三：环境循环。20–60 秒、1–2 条变体，首尾留同样长的尾巴，交叉淡化后接缝听不出来。三例的共同点是：按事件定长度，按重复频率定变体，混响留给引擎。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 换场景就脏 | 混响烘进文件 | 起点：交干声，混响进引擎做 |
| 变体像玩具 | 只随机音高 | 起点：改起音、尾音与一点长度 |
| 叠加后削波 | 峰值顶到零 | 起点：留 3–6 dB 余量 |
| 连点变噪音 | UI 音效拖到一秒 | 起点：缩到 60–200 毫秒 |
| 听出循环周期 | 环境循环太短 | 起点：延长到 20–60 秒并做交叉淡化 |
| 程序找不到文件 | 命名靠 final2 | 起点：按事件、材质、序号命名 |

## 练习与验收标准

练习一：为一个小关卡列事件表，写出触发条件与重复频率。验收：每条事件都有变体条数与长度起点。练习二：做三条命中变体，只改起音、尾音与长度。验收：三条听感不同且没有变调感。练习三：把一个循环导入引擎，在监听里找接缝。验收：接缝听不出来，峰值留有余量。三项全过，才说明你把游戏音效当成了一张可核查的事件表。

## 相关条目

进一步对照：[[glossary:sound-design]]、[[glossary:headroom]]、[[instrument:electronic-drums]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Game Sound Effects">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Game Sound Effects</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Event-driven sound effects with controlled length, peak and variants, ready to trigger in the</text>
  <text x="36" y="94" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">engine.</text>
  <line x1="36" y1="120" x2="884" y2="120" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="152" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="152" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Sort by event, not by timbre</text>
  <rect x="36" y="177" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="177" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="200" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="200" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Length and peak by event</text>
  <rect x="36" y="225" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="225" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="248" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="248" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">From source to engine</text>
  <rect x="36" y="273" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="273" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="296" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="296" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Check it inside the game</text>
  <rect x="36" y="321" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="321" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="344" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="344" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure modes</text>
  <rect x="36" y="369" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="369" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="392" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="392" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Prerequisites and learning goals: what this is</text>
  <rect x="36" y="417" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="417" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="440" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="440" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why these criteria hold</text>
  <rect x="36" y="465" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="465" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="488" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="488" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps: how to hear it</text>
  <rect x="36" y="513" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="513" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="536" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="536" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <rect x="36" y="561" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="561" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="584" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="584" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting: where it goes wrong</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
```image
{"src":"assets/images/prod-job-game-sfx-en.svg","alt":"游戏音效的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Game Sound Effects: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Sort by event, not by timbre

The smallest unit in game audio is the event: what the player clicked, hit or stepped on. Build an event list first, with the trigger condition, how many instances can sound at once and how often the event repeats in a minute, then decide how many variants to make. One variant tires after ten repeats; ten variants raise the package size and the maintenance cost. Repetition rate is the test, not whether the timbre sounds cool.

## Length and peak by event

| Event | Typical length | Variants | Key treatment |
|---|---|---|---|
| UI click | 60–200 ms | 2–3 | Clear attack, short tail |
| Reward, level-up | 1–3 s | 1–2 | Complete phrase, tail allowed |
| Weapon, impact | 200–600 ms | 3–5 | Hard attack, low end controlled |
| Footstep | 100–300 ms | 4–8 | Matched to floor material |
| Ambience | 20–60 s loop | 1–2 | Seamless, low end kept in reserve |

The lengths are starting points, not rules. The real ceiling comes from stacking: ten impacts at once turn any clean file into mud. Leave 3–6 dB of peak margin for bus compression and music in the engine.

## From source to engine

Deliver dry 48 kHz, 24 bit WAV files, with a seamless version and loop point for anything that loops. Work dry without reverb; add reverb in the engine, or the same effect carries the room into a cave. Match peaks and start points, trim excess silence and leave five to ten milliseconds to avoid a click. Do not randomize pitch alone; vary the attack, the tail and a little length so the variants do not sound like toys. For loops, leave an equal tail at both ends and crossfade before importing into Wwise or FMOD. Name by event, material and index so the programmer can attach it from the list. Audition each file alone, then with dialogue, music and ambience three times.

## Check it inside the game

- Ten repeats of the same event, none sounding like a copy
- The loudest impact does not cover dialogue or music
- Fast UI clicks do not blur into noise
- No pop when footsteps change surface
- In 3D, close sounds do not explode and distant ones do not vanish
- The loop seam is inaudible
- File names match the event list one to one
- The package fits the size budget

## Failure modes

Reverb baked into the file turns dirty in another space. Pitch-only variants sound like toys. Peaks at zero clip once stacked. A one-second UI sound becomes noise under fast clicking. A ten-second ambience loop reveals its period. Names like final2 cannot be found by the programmer. Effects share the dialogue band and lines disappear in combat. Only large files are delivered, and the mobile package goes over budget.

## Prerequisites and learning goals: what this is

You can break a mechanic into triggering events and you know peak, headroom and variants. By the end you should use one event table to deliver short effects ready to trigger in the engine: length set by event, peak with headroom, variants set by repetition rate. Milliseconds, decibels and counts below are starting points; set them to the project. The four signals map to four questions: what an event-based sound unit is, why stacking and repetition constrain it, how to hear it in the audiolab, and where it goes wrong in the table at the end.

## Why these criteria hold

The smallest unit in game audio is the event: what the player clicked, hit or stepped on. Build an event list with the trigger condition, how many instances sound at once and how often it repeats in a minute, then decide how many variants to make; the test is repetition rate, not whether the timbre sounds good. One variant tires after ten repeats; ten variants raise package size and maintenance cost. The real ceiling on length comes from stacking: ten impacts at once turn a clean file into mud, so leave 3–6 dB of headroom for bus compression and music. Add reverb in the engine, or a file baked with a room carries that room into a cave. Pitch-only variants sound like toys; varying attack, tail and a little length sounds natural.

## Executable steps: how to hear it

1. Build the event list: trigger condition, simultaneous count and repeats per minute, then set variant count from repetition rate.
2. Set length and variants by event: UI click 60–200 ms, reward 1–3 s, impact 200–600 ms, footstep 100–300 ms, ambience 20–60 s, all as starting points.
3. Deliver dry 48 kHz and 24 bit WAV; supply a seamless version and loop point for loops, with no reverb.
4. Match peaks and start points, trim excess silence and leave five to ten milliseconds against a click; keep 3–6 dB of headroom.
5. Vary attack, tail and a little length rather than pitch; leave equal tails on loops and crossfade before importing into Wwise or FMOD.
6. Hear the audiolab's three hits: the first two short, the third falling, and ask how long the tail can run before it muddies the next trigger.

## A concrete case

Case one, UI clicks. Starting point: 60–200 ms with 2–3 variants, a clear attack and a short tail so fast clicking does not blur. Case two, impact effects. 200–600 ms with 3–5 variants, a hard attack and controlled low end, with headroom so ten at once do not clip. Case three, an ambience loop. 20–60 seconds with 1–2 variants, equal tails at both ends and a crossfade so the seam is inaudible. All three share one rule: length by event, variants by repetition rate, and reverb left to the engine.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Dirty sound in another space | Reverb baked into the file | Starting point: deliver dry and add reverb in the engine |
| Variants sound like toys | Pitch randomised only | Starting point: vary attack, tail and a little length |
| Clipping when stacked | Peaks at zero | Starting point: leave 3–6 dB of headroom |
| Fast clicks turn to noise | One-second UI sound | Starting point: shorten to 60–200 ms |
| Loop period is audible | Ambience loop too short | Starting point: extend to 20–60 s and crossfade |
| Programmer cannot find files | Names like final2 | Starting point: name by event, material and index |

## Exercises and acceptance criteria

Exercise one: list an event table for a small level with trigger conditions and repeat rates. Pass: every event has a variant count and a starting length. Exercise two: make three impact variants changing only attack, tail and length. Pass: all three differ without a pitch-shift feel. Exercise three: import a loop into the engine and find its seam while listening. Pass: the seam is inaudible and headroom remains. Pass all three and you are reading game audio as a checkable event table.

## Related entries

See also: [[glossary:sound-design]], [[glossary:headroom]], [[instrument:electronic-drums]].
:::
