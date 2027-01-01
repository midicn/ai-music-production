---
id: freeze-and-render
site: prod
cat: A1
title: 冻结与渲染
title_en: Freeze and Render
summary: 把耗 CPU 的轨道先算成音频，换回流畅编辑与稳定导出。
summary_en: Turning heavy tracks into audio ahead of time, and knowing when a frozen file can still be changed and when a render cannot.
level: standard
tags: [DAW, 冻结, 渲染, 工作流]
tags_en: [DAW, freeze, render, workflow]
alias: [冻结, 渲染, 离线导出, freeze, render, bounce]
links:
  - "[[glossary:daw]]"
  - "[[glossary:bit-depth]]"
  - "[[glossary:stems]]"
instances:
  - atepp-002441 | 哥德堡变奏曲的钢琴演奏，插件链长时可先冻结再继续编辑
  - oga-000033 | 五分钟的游戏配乐，冻结后便于继续叠加新层
  - pdmx-000550 | 多声部协奏曲，渲染分轨前要确认各声部的依赖
sources:
  - 冻结与离线渲染的差别（DAW 文档）。
  - 导出位深、余量与尾音检查的做法，参考数字音频工程教材。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="冻结与渲染">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">冻结与渲染</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">把耗 CPU 的轨道先算成音频，换回流畅编辑与稳定导出。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">难在哪</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">原理与做法</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">参数与取舍</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">耳朵要抓的点</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">容易弄错的</text>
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
冻结是把轨道先算成音频、暂时关掉插件；渲染是把声音正式导出。两者都用磁盘换 CPU，但一个可逆，一个不可逆。

## 难在哪

大型采样库与效果链会让工程卡顿，尤其在录音或加轨时。冻结让已经定型的轨道停止实时计算，等需要改再解冻。

## 原理与做法

冻结会离线渲染整条轨，包括插件与自动化，然后旁路原来的链路。渲染则把结果写成新文件，可能是一首成品，也可能是一组分轨。冻结要考虑侧链与总线依赖，别把还在被别人用的轨道冻掉。

## 参数与取舍

冻结前确认侧链源、自动化与发送。渲染留出余量，别贴着零 dB。导出后核对长度、尾音与采样率一致。需要反复改的轨道先别冻。

## 耳朵要抓的点

冻结前后做 A/B，差别应在噪声底与尾音，不该在音乐性。若一冻就变薄，检查是否有插件在冻结时被跳过。

```audiolab
{"type":"instrument","gm":"Harpsichord","synth":"plucked","phrase":["C4","E4","G4","C5"],"label":"冻结前的羽管键琴","label_en":"A harpsichord before freezing","hint":"听瞬态与尾音，冻结后应保持一致","hint_en":"Hear the attack and tail; freezing should preserve both"}
```

## 容易弄错的

冻结不会降低音质，它只是提前算好。渲染之后工程也不是不能改，原工程还在，只是成品文件不再回写。

## 读者前提与学习目标

这一篇面向用 DAW 做长项目的人。你不需要懂插件内部算法，但要能分清暂时不算了和正式导出了。读完应能判断一条轨道何时该冻结、何时该渲染，能在冻结前检查侧链与发送依赖，并能在导出后核对长度、尾音与采样率。目标是换来流畅编辑和稳定交付，而不是把工程变成一堆无法回退的文件。

## 是什么：先划清边界

冻结是把轨道离线算成音频、暂时旁路插件与自动化；渲染是把结果正式写成新文件。两者都用磁盘换 CPU，但方向相反：冻结可逆，解冻就回到原链；渲染不可逆的是那个成品文件，原工程仍在。冻结保留轨道在工程里的位置，渲染产生的是交付物，可能是整首成品，也可能是一组分轨。边界在于还需不需要改：需要改的冻起来，不需要改的渲出去。把渲染当成更高级的冻结，或者把冻结当成先导一版，都会让流程失去可逆性。

## 为什么：机制与取舍

大采样库与长效果链会让工程卡顿，尤其在录音或加轨时。冻结让已定型的轨道停止实时计算，把 CPU 让给正在编辑的部分。之所以要检查侧链与总线依赖，是因为被别的轨道取用的轨道一旦冻结，发送关系可能被旁路，声音会在无声中改变。渲染之所以要留余量，是因为成品文件不再回写，贴着零 dB 导出等于没有修正余地。取舍是明确的：用磁盘空间换实时性能，用提前决策换稳定交付。

```image
{"src":"assets/images/prod-freeze-and-render.svg","alt":"冻结与渲染的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Freeze and Render: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 列出所有轨道，标出仍会改、已定型、被其他轨取用三种状态。
2. 对已定型且无依赖的轨道执行冻结，记录冻结前的插件链与自动化快照。
3. 检查侧链源、发送与总线，确认没有轨道仍在取用被冻轨的信号。
4. 渲染前设定采样率、位深与尾音长度，留出不超过零 dB 的余量。
5. 导出后核对文件长度、尾音是否完整、采样率是否与工程一致。
6. 需要反复改的轨道保持未冻结，或先复制一份再冻。

## 具体案例

设想一条用了大采样库的钢琴轨，插件链很长，录音时开始爆音。把它冻结后，CPU 让给正在录的人声，钢琴轨仍留在工程里，双击即可解冻修改。对照一首哥德堡变奏曲的多轨工程：若某条轨同时给混响总线发送，冻结它可能让送出信号被旁路，必须先把发送关系确认一遍。渲染的场景不同：五分钟的游戏配乐要交付分轨，先把鼓、贝斯、旋律分组导出，再核对每条的长度与尾音。若导出后才发现尾音被切，原工程还在，但成品文件要重新渲染。

## 怎么听出来：逐项核查

冻结前后做 A/B，重点听三处。第一处瞬态：羽管键琴的起音是否还在，不应变钝。第二处尾音：衰减长度是否一致，不应突然截断。第三处噪声底：是否多出底噪或变薄。三处的差别若出现在音乐性上，说明有插件在冻结时被跳过，回去检查链路。渲染后则换一套核查：整段长度是否等于工程长度，末次混响是否完整，采样率是否与工程设置一致。任何一处不符，先改设置再重导，不要在成品上修。

## 失败案例与排查

| 症状 | 可能原因 | 排查与补救 |
| --- | --- | --- |
| 冻结后声音变薄 | 有插件被旁路或跳过 | 对照冻结前快照，恢复插件链后重新冻结 |
| 侧链压缩失效 | 源轨被冻结，发送关系断开 | 解冻源轨，或先把侧链改为独立路由 |
| 导出尾音被切 | 尾音长度设置不足 | 延长尾音选项，重新渲染 |
| 成品峰值贴零 | 没留余量 | 降低输出增益，重新导出 |
| 采样率与工程不符 | 导出设置未同步 | 按工程采样率重设，重新渲染 |

## 练习与验收标准

找一个含三条以上插件链的工程，冻结其中一条，做冻结前后 A/B 并记录三处听感差异；再渲染一段三十秒的片段，核对长度、尾音与采样率。验收标准：A/B 中音乐性无差别；侧链与发送在冻结前后保持一致；成品长度与工程一致且峰值有余量；解冻后插件链与自动化完整恢复。若任一项失败，先查依赖与设置，再考虑工具问题。练习测的是流程可控，不是速度。

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:bit-depth]]、[[glossary:stems]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Freeze and Render">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Freeze and Render</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Turning heavy tracks into audio ahead of time, and knowing when a frozen file can still be</text>
  <text x="36" y="94" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">changed and when a render cannot.</text>
  <line x1="36" y1="120" x2="884" y2="120" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="152" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="152" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Where it gets hard</text>
  <rect x="36" y="177" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="177" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="200" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="200" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Principle and practice</text>
  <rect x="36" y="225" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="225" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="248" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="248" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Settings and trade-offs</text>
  <rect x="36" y="273" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="273" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="296" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="296" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What the ear catches</text>
  <rect x="36" y="321" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="321" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="344" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="344" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Easy to get wrong</text>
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
Freezing renders a track to audio and temporarily disables its plug-ins; rendering exports sound for good. Both trade disk for CPU, but one is reversible and the other is not.

## Where it gets hard

Large sample libraries and long effect chains make a project stutter, especially while recording or adding parts. Freezing stops the real-time calculation for tracks that are already settled, until you need to change them again.

## Principle and practice

Freezing renders the whole track offline, including plug-ins and automation, then bypasses the original chain. Rendering writes a new file, either a finished mix or a set of stems. Freezing must respect side-chain and bus dependencies, so do not freeze a track another track still feeds.

## Settings and trade-offs

Check side-chain sources, automation and sends before freezing. Leave headroom when rendering and do not sit at zero dB. After export, verify length, tail and sample rate. Keep tracks you still expect to revise unfrozen.

## What the ear catches

Compare before and after freezing. The difference should be noise floor and tail, not musicality. If freezing makes a track thin, look for a plug-in that was skipped.

```audiolab
{"type": "instrument", "gm": "Harpsichord", "synth": "plucked", "phrase": ["C4", "E4", "G4", "C5"], "label": "A harpsichord before freezing", "label_en": "A harpsichord before freezing", "hint": "听瞬态与尾音，冻结后应保持一致", "hint_en": "Hear the attack and tail; freezing should preserve both"}
```

## Easy to get wrong

Freezing does not reduce audio quality; it calculates ahead of time. Rendering does not make a project unchangeable either. The project remains, but the exported file no longer writes back.

## Who this is for and what you will learn

This is for anyone running long sessions in a DAW. You need not understand plug-in internals, but you must tell stopping calculation for now from exporting for good. By the end you should know when to freeze and when to render, check side-chain and send dependencies before freezing, and verify length, tail and sample rate after export. The aim is smooth editing and stable delivery, not a session turned into unrecoverable files.

## What it is: drawing the boundary

Freezing renders a track offline and temporarily bypasses its plug-ins and automation; rendering writes a new file for good. Both trade disk for CPU, but in opposite directions: freezing is reversible — unfreeze and the original chain returns; what is irreversible is the exported file, while the session remains. Freezing keeps the track in place; rendering produces a deliverable, either a full mix or a set of stems. The boundary is whether it still needs changes: freeze what will change, render what will not. Treating render as a better freeze, or freeze as a first export, removes reversibility from the workflow.

## Why it works: mechanism and trade-offs

Large sample libraries and long effect chains make a session stutter, especially while recording or adding parts. Freezing stops real-time calculation for settled tracks and gives the CPU back to the part being edited. Dependencies matter because a frozen track feeding another may have its sends bypassed, changing the sound silently. Rendering needs headroom because the file no longer writes back; exporting at zero dB leaves no room to correct. The trade-off is explicit: disk space for real-time performance, early decisions for stable delivery.

## Actionable steps

1. List all tracks and mark them as still changing, settled or feeding another track.
2. Freeze settled tracks with no dependencies, recording a snapshot of the plug-in chain and automation.
3. Check side-chain sources, sends and buses; confirm nothing still takes signal from the frozen track.
4. Before rendering, set sample rate, bit depth and tail length, leaving headroom below zero dB.
5. After export, verify file length, complete tail and sample rate against the session.
6. Keep tracks you expect to revise unfrozen, or duplicate them before freezing.

## A concrete case

Take a piano track with a large sample library and a long chain that starts crackling during recording. Freezing it returns CPU to the vocal being tracked; the piano stays in the session and can be unfrozen with a double-click. Contrast a multi-track Goldberg Variations session: if one track sends to a reverb bus, freezing it may bypass that send, so the routing must be confirmed first. Rendering is different: a five-minute game score is delivered as stems, so drums, bass and melody are exported in groups and their lengths and tails checked. If the tail is cut, the session still exists but the deliverable must be rendered again.

```image
{"src":"assets/images/prod-freeze-and-render-en.svg","alt":"冻结与渲染的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Freeze and Render: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: a checklist

A/B around the freeze and listen to three things. First, the transient: the harpsichord attack should not dull. Second, the tail: decay should not cut off early. Third, the noise floor: no new hiss or thinning. If the difference is musical rather than technical, a plug-in was skipped — inspect the chain. After rendering, switch checks: total length against the session, whether the last reverb tail is complete, and sample rate against project settings. Fix settings before re-exporting; never patch a finished file.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check and fix |
| --- | --- | --- |
| Sound thins after freeze | A plug-in was bypassed or skipped | Compare with the snapshot, restore the chain and refreeze |
| Side-chain compression stops working | Source track frozen, send disconnected | Unfreeze the source, or route the side-chain independently |
| Tail cut in export | Tail length set too short | Extend the tail option and render again |
| Peaked at zero dB | No headroom | Lower output gain and export again |
| Sample rate differs from session | Export settings not synced | Reset to project sample rate and render again |

## Exercises and acceptance criteria

Take a session with at least three plug-in chains, freeze one, A/B it and note differences in the three listening areas; then render a thirty-second excerpt and check length, tail and sample rate. Acceptance criteria: no musical difference in A/B; side-chain and sends unchanged across the freeze; deliverable length matches the session with headroom to spare; unfreezing restores the full chain and automation. If any item fails, inspect dependencies and settings before blaming the tool. The exercise tests a controllable process, not speed.

## Related entries

See also: [[glossary:daw]], [[glossary:bit-depth]], [[glossary:stems]].
:::
