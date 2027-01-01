---
id: articulation-switching
site: prod
cat: B4
order: 492
title: 奏法切换的工程做法
title_en: Articulation Switching in Practice
summary: 键位、控制器还是映射表，选错一条，换奏法就会吃掉音头。
summary_en: Keyswitch, controller or mapping table: choose badly and every articulation change eats the attack.
level: core
tags: [奏法, 键位切换, 采样器, 工作流]
tags_en: [articulation, keyswitch, sampler, workflow]
alias: [奏法切换, 键位切换, 控制器切换, keyswitch, UACC, articulation map]
links:
  - "[[glossary:staccato]]"
  - "[[glossary:sampler]]"
  - "[[instrument:violin]]"
instances:
  - musicnet-000097 | 贝多芬第八弦乐四重奏第一乐章，分弓与连弓在同一主题里来回换
  - pdmx-000070 | 巴伯《弦乐柔板》，长连奏里偶尔的换弓最考验切换是否干净
  - musicnet-000248 | 坎比尼木管五重奏，五件管乐各有吐音与连音，切换逻辑不能只按弦乐写
sources:
  - Spitfire Audio 的 UACC 说明（官方文档），统一控制器切换奏法的约定。
  - Steinberg Cubase 的 Expression Maps 文档（官方文档）。
  - Elaine Gould, Behind Bars, Faber，奏法与记谱的对应。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="奏法切换的工程做法">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">奏法切换的工程做法</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">键位、控制器还是映射表，选错一条，换奏法就会吃掉音头。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">换的不只是音色</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">五条切换路径</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">切换要跟着乐句走</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">延迟与追发</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">切碎了会怎样</text>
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
同一个音，拉、弹、吐、滑是四件事。采样库把每件事录成一组样本，剩下的问题是：演奏时用什么动作告诉它换组。

## 换的不只是音色

按下 C4 时，库要决定放连奏、断奏还是泛音。这个决定发生在音符之前，而不是录完之后；等句子录完再改，音头已经错了。切换系统把演奏意图提前送到采样器，所以它既影响音色，也影响时间。切换点落在长音中间，前半句和后半句会像两件乐器。

## 五条切换路径

| 路径 | 怎么送 | 适合 | 风险 |
|---|---|---|---|
| 键位 | 在演奏音域下方按一个音 | 单人操作、录音 | 低音区被占用，忘按会沿用上一组 |
| CC32 / UACC | 控制器值对应奏法 | 统一多套库 | 不同库的值表不同，换库要重映射 |
| Program Change | 按通道换音色 | 多通道模板 | 通道膨胀，混响与声像要另配 |
| 映射表 | DAW 把记号翻成键位或 CC | 制谱同步、影视配乐 | 换宿主重做，导出 MIDI 丢映射 |
| 一奏法一轨 | 每轨固定音色 | 分轨交付、后期替换 | 轨道多，连奏跨轨困难 |

键位最直接，也最容易忘。控制器把整套库收进一个通道，代价是值表难搬。映射表让谱面记号直接驱动音色，离开这套工程就留在宿主里。

## 切换要跟着乐句走

切换点放在换气、换弓、休止附近，别落在长音中间。一个连音线内反复换奏法，采样器来不及释放前一组，会出现两层音头。写谱时把奏法写在音符上，演奏时把它当呼吸的一部分；后期补键位，往往补不出原来的语气。

## 延迟与追发

采样库换组要预读，第一声可能晚几毫秒到几十毫秒。模板里给整套乐器加负延迟，能把听感拉回拍点，但实时演奏会变得别扭，录音时先关掉。播放从中途开始时，DAW 要追发当前奏法；没有 chase 的宿主会从默认音色开始，头一小节听起来像换了一件乐器。循环段落回到开头，也要检查键位是否被重置。

## 切碎了会怎样

每两个音换一次奏法，听起来像演示库的清单，不像音乐。键位压进大提琴的 C 弦音域，低音声部就没法弹；控制器和颤音共用 CC1 时，换奏法会顺手改掉揉弦。最隐蔽的失败是导出：工程里听着对，导成 MIDI 给别人，映射表留在宿主里，收到的只是一串普通音符。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["A4","A4","A4","E4","E4","E4"],"label":"同一句的两种奏法","label_en":"One phrase, two articulations","hint":"前三个音连、后三个音断，切换点若压在音头上，会像换了乐器","hint_en":"Three connected notes, then three detached; a switch on the attack sounds like a different instrument"}
```

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道同一个音可以用不同方法演奏，也知道采样库把每种方法录成单独的一组样本。你不必先学采样器内核，但要区分两件事：音符决定响什么，切换决定用哪一组样本去响。学完应该能回答三个问题：奏法切换是什么，为什么它必须发生在音头之前，以及五条路径各自适合什么场合。下面的键位、CC32、负延迟都只是起点和示例，用来说明常见的做法，不是唯一配置；真正的切换点要跟着乐句走。本节之后的所有判据都围绕三条线：意图怎么送达采样器、切换点落在哪里、离开这套工程后还能不能复现。

## 为什么这些判据成立
按下 C4 时，库要决定放连奏、断奏还是泛音，这个决定发生在音符之前；等句子录完再改，音头已经错了，因为采样器在音头那一刻就已经选定了样本组。切换系统把演奏意图提前送到采样器，所以它既改变音色，也改变时间。五条路径各有权衡：键位最直接但占用低音区、容易忘按；控制器把整套库收进一个通道，代价是不同库的值表不同、换库要重映射；Program Change 适合多通道模板，但通道会膨胀、混响与声像要另配；映射表让谱面记号直接驱动音色，却留在宿主里、导出 MIDI 会丢；一奏法一轨适合分轨交付，但连奏跨轨很困难。切换点放在换气、换弓、休止附近，是因为采样器需要时间释放前一组；压在长音中间或连音线内反复切换，会出现两层音头。预读带来的延迟与追发问题，也都来自同一件事——切换必须先于音符到达。

```image
{"src":"assets/images/prod-articulation-switching.svg","alt":"奏法切换的工程做法的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Articulation Switching in Practice: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先在工程里定一条路径：起点是键位用于单人录音、CC32 或 UACC 用于多套库统一、映射表用于制谱同步；一次只试一条。
2. 在同一个音上做出连与断两组，起点是前三个音连、后三个音断，把切换放在两个音组之间而不是音头上。
3. 把切换点移动到换气或换弓处，起点是休止前一拍，听前后是否像同一件乐器。
4. 检查键位是否落在演奏音域之外，起点是把键位放在最低演奏音以下，避免占用大提琴的 C 弦音域。
5. 若使用控制器，起点是确认它没有被颤音等功能共用；避免换奏法时顺手改掉揉弦。
6. 检查延迟与追发：起点是录音时关掉负延迟，播放从中途开始时确认宿主是否追发当前奏法，循环回到开头时确认键位是否重置。
7. 做一次导出测试：起点是导成 MIDI 给另一个人，检查对方听到的是否只是普通音符；若如此，说明映射表留在了宿主里。
8. 回到本页 audiolab，听同一句的两种奏法，把切换点想成前三个与后三个之间；若切换压在音头上，你会听到像换了一件乐器。

## 具体案例
示例一：贝多芬第八弦乐四重奏第一乐章，分弓与连弓在同一主题里来回换；起点是只用键位切换，把切换点放在弓法改变的那一拍，听音头是否干净。示例二：巴伯《弦乐柔板》，长连奏里偶尔的换弓最考验切换是否干净；起点是只让一个换弓点落在长音中间，听前半句与后半句是否像两件乐器，再把它移到换气处重听。示例三：坎比尼木管五重奏，五件管乐各有吐音与连音，切换逻辑不能只按弦乐写；起点是为一件管乐单独设一套值表，不要直接套用弦乐的 UACC 表。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，毫秒与控制器号都只是起点，结论要来自你自己的工程测试。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 音头被吃掉 | 切换压在音头上 | 起点是把切换移到换气或换弓处 |
| 前半句与后半句像两件乐器 | 切换落在长音中间 | 起点是把切换放到休止附近 |
| 出现两层音头 | 连音线内反复切换 | 起点是先释放前一组，再决定是否保留该处切换 |
| 低音声部弹不出来 | 键位压进演奏音域 | 起点是把键位移到最低演奏音以下 |
| 换奏法时揉弦变了 | 控制器被多个功能共用 | 起点是给奏法换一个独立控制器 |
| 从中途播放时头小节不对 | 宿主没有追发当前奏法 | 起点是确认 chase 设置，再检查循环起点的键位 |
| 导出后映射丢失 | 映射表留在宿主里 | 起点是改为键位或控制器，或随工程一起交付 |

## 练习与验收标准
练习一：在同一音上做出连与断两组，把切换点分别放在音头上与换气处。验收：能说清哪一种保住了音头，并解释采样器为什么需要提前知道。练习二：分别为键位、CC32、映射表做一小节，写出各自的风险。验收：能指出换库或换宿主时哪一条路径会失效。练习三：把一段长连奏里的切换从长音中间移到换气处，比较前后。验收：能说明"像两件乐器"的原因，而不是只写"更顺"。练习四：把一个工程导成 MIDI 给另一台机器，检查奏法是否保留。验收：能说明映射表与键位在导出上的差别。四项全过，才说明你能把奏法切换当成可核查的工程决定。

## 相关条目

进一步对照：[[glossary:staccato]]、[[glossary:sampler]]、[[instrument:violin]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Articulation Switching in Practice">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Articulation Switching in Practice</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Keyswitch, controller or mapping table: choose badly and every articulation change eats the</text>
  <text x="36" y="94" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">attack.</text>
  <line x1="36" y1="120" x2="884" y2="120" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="152" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="152" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">More than timbre changes</text>
  <rect x="36" y="177" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="177" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="200" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="200" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Five routes</text>
  <rect x="36" y="225" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="225" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="248" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="248" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Switch with the phrase</text>
  <rect x="36" y="273" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="273" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="296" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="296" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Latency and chase</text>
  <rect x="36" y="321" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="321" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="344" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="344" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What breaks when it is chopped up</text>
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
One pitch can be bowed, plucked, tongued or slid. A sample library records each action as its own group, and the practical question is how the player tells it to switch.

```image
{"src":"assets/images/prod-articulation-switching-en.svg","alt":"奏法切换的工程做法的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Articulation Switching in Practice: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## More than timbre changes

Press C4 and the library must choose legato, staccato or harmonic. That choice happens before the note, not after the take; correct it later and the attack is already wrong. A switching system sends intent ahead of the note, so it shapes timing as well as tone. Put the switch in the middle of a long note and the phrase sounds like two instruments.

## Five routes

| Route | How it is sent | Fits | Risk |
|---|---|---|---|
| Keyswitch | A note below the playing range | One player, recording | Low range is occupied; forget it and the last group stays |
| CC32 / UACC | A controller value selects the group | Several libraries under one rule | Value tables differ; remap when the library changes |
| Program Change | A channel selects the patch | Multi-channel templates | Channel count grows; reverb and pan need separate work |
| Mapping table | The DAW translates marks into keys or CC | Score sync, film work | Rebuild in another host; MIDI export drops the map |
| One track per articulation | Each track holds one patch | Stem delivery, later replacement | Many tracks; legato across tracks is hard |

Keyswitches are direct and easy to forget. Controllers fit a whole library into one channel, at the cost of a template that is hard to move. A mapping table lets marks on the page drive the sound, but the relationship stays inside that project.

## Switch with the phrase

Place switches near breaths, bow changes and rests, not inside a sustained note. Change articulation repeatedly under one slur and the sampler cannot release the previous group, leaving two attacks. Write the articulation on the note and treat it as part of the breath; keyswitches added afterwards rarely recover the original phrasing.

## Latency and chase

A library pre-reads when it changes group, so the first note can arrive milliseconds late. Negative delay on the whole instrument pulls the sound back onto the beat, but it feels wrong under the fingers and should be off when recording. Start playback mid-phrase and the DAW must chase the current articulation; a host without chase begins on the default patch, and the first bar sounds like another instrument. After a loop, check that the keyswitch was reset.

## What breaks when it is chopped up

Changing articulation every two notes sounds like a library demo, not music. A keyswitch set too low covers the cello's C string; when articulation and vibrato share CC1, a switch also changes the vibrato. The quietest failure is export: the project plays correctly, but the MIDI file carries plain notes and the map stays in the host.

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["A4","A4","A4","E4","E4","E4"],"label":"One phrase, two articulations","label_en":"One phrase, two articulations","hint":"Three connected notes, then three detached; a switch on the attack sounds like a different instrument","hint_en":"Three connected notes, then three detached; a switch on the attack sounds like a different instrument"}
```

## Prerequisites and learning goals: what this is
Before reading, you only need to know that one pitch can be produced in several ways and that a sample library records each way as its own group. You need no sampler internals, but you must separate two things: the note decides what sounds, the switch decides which group sounds it. By the end you should answer three questions: what articulation switching is, why it must happen before the attack, and which of the five routes fits which situation. The keyswitch, CC32 and negative delay below are starting points and examples for common practice, not a unique configuration; real switch points follow the phrase. Every criterion that follows turns on three lines: how intent reaches the sampler, where the switch lands, and whether the result survives leaving the project.

## Why these criteria hold
Press C4 and the library must choose legato, staccato or harmonic, and that choice happens before the note. Fix it after the take and the attack is already wrong, because the sampler selected the group at that instant. A switching system sends intent ahead of the note, shaping tone and timing together. Each of the five routes trades something: a keyswitch is direct but occupies the low range and is easy to forget; a controller fits a library into one channel but value tables differ and must be remapped; Program Change suits multi-channel templates but grows the channel count and needs separate reverb and pan; a mapping table lets page marks drive the sound but stays in the host and is lost on MIDI export; one track per articulation suits stems but makes legato across tracks hard. Switches belong near breaths, bow changes and rests because the sampler needs time to release the previous group; a switch in a sustained note or repeated inside a slur leaves two attacks. Pre-read latency and chase both come from the same fact — the switch must arrive before the note.

## Executable steps: how to hear it
1. Fix one route in the project: start with keyswitch for a single player, CC32 or UACC for several libraries under one rule, a mapping table for score sync; try one at a time.
2. Make legato and staccato groups on the same pitch, starting with the first three notes connected and the last three detached, and place the switch between groups rather than on an attack.
3. Move the switch to a breath or bow change, starting one beat before a rest, and hear whether both sides still sound like one instrument.
4. Check that the keyswitch sits outside the playing range, starting below the lowest playable note so the cello's C string stays free.
5. If using a controller, start by confirming it is not shared with vibrato, so changing articulation does not also change the vibrato.
6. Check latency and chase: start with negative delay off when recording, confirm the host chases the current articulation when playback starts mid-phrase, and confirm the keyswitch resets when a loop returns to the top.
7. Run an export test: start by sending a MIDI file to someone else and check whether they hear plain notes; if so, the mapping table stayed in the host.
8. Return to the audiolab on this page and hear the two articulations in one phrase, picturing the switch between the first and last three notes; if it lands on the attack, you will hear a different instrument.

## A concrete case
Case one, the first movement of Beethoven's String Quartet No. 8, where separate and connected bows alternate within one theme: start with keyswitches and place each switch on the beat where the bowing changes, then hear whether the attack stays clean. Case two, Barber's Adagio for Strings, where an occasional bow change inside long legato is the hardest test: start by placing one switch in the middle of a long note and hear whether the two halves sound like different instruments, then move it to a breath and listen again. Case three, Cambini's wind quintet, where five winds each have their own tonguing and legato so the switching logic cannot be written for strings alone: start with a separate value table for one wind rather than copying the string UACC table. All three are in this page's instance list and can be re-listened to in the library; no figures beyond what can be heard are given here, and the milliseconds and controller numbers are starting points only. The conclusion must come from your own project test.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Attack eaten | Switch lands on the attack | Start by moving it to a breath or bow change |
| Two halves sound like different instruments | Switch sits inside a long note | Start by moving it near a rest |
| Two attacks appear | Articulation changes repeatedly under one slur | Start by releasing the old group before deciding whether to keep the change |
| Low line will not play | Keyswitch sits inside the playing range | Start by moving it below the lowest playable note |
| Vibrato changes with articulation | Controller shared by several functions | Start by giving articulation its own controller |
| First bar wrong when starting mid-phrase | Host does not chase the current articulation | Start by checking chase, then the keyswitch at the loop start |
| Map lost after export | Mapping table stayed in the host | Start with keyswitches or controllers, or deliver the project as well |

## Exercises and acceptance criteria
Exercise one: make legato and staccato on one note, placing the switch once on the attack and once at a breath. Pass: you can say which preserves the attack and why the sampler needs advance notice. Exercise two: make one bar each with keyswitch, CC32 and a mapping table, writing down each route's risk. Pass: you can name which route fails when the library or host changes. Exercise three: move a switch in a long legato passage from the middle of a note to a breath and compare. Pass: you can explain the "two instruments" effect rather than just writing "smoother". Exercise four: export a project to MIDI and open it on another machine to check whether articulation survives. Pass: you can explain the export difference between a mapping table and keyswitches. Pass all four and you can treat articulation switching as a checkable engineering decision.

## Related entries

See also: [[glossary:staccato]], [[glossary:sampler]], [[instrument:violin]].
:::
