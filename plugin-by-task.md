---
id: plugin-by-task
site: prod
cat: C
order: 50
title: 按任务选插件
title_en: Choosing Plug-ins by Task
summary: 先按任务分工，再补原厂做不到的一件，避免囤插件。
summary_en: Split plug-ins by task, then add only what the stock set cannot do, instead of collecting them.
level: core
tags: [插件, 选型, EQ, 混响]
tags_en: [plug-ins, selection, EQ, reverb]
alias: [按任务选插件, 插件怎么选, 混音插件, plug-ins by task]
links:
  - "[[glossary:eq]]"
  - "[[glossary:compressor]]"
  - "[[glossary:reverb]]"
instances:
  - pdmx-000007 | 编制完整的交响曲，声部多、频段挤，是 EQ 取舍的参照
  - openscore-000005 | 人声随钢琴起伏，动态大，是压缩控制的参照
  - cyberhymnal-000000 | 管风琴长音，尾音与空间分不开，是混响处理的参照
  - atepp-001116 | 标注为转制的钢琴录音，嘶声与踏板噪声分层，是修复插件的参照
sources:
  - 均衡、压缩与混响的参数分工；音频工程教材是主要依据。
  - 插件的授权、格式与过采样做法——依据来自厂商公开文档。
  - "https://en.wikipedia.org/wiki/Special:Search?search=Choosing%20Plug-ins%20by%20Task · 在线核验入口（Wikipedia 检索页，延伸查证用）"
tool_kind: guide
tool_vendor: —
tool_form: 流程
tool_platforms: [通用]
tool_price: 不适用
tool_jobs: [选型, 混音]
tool_verified: 2026-10-30
updated: 2026-12-18
---

::: zh
插件不是越多越好。先按任务列清单：修频率、控动态、造空间、救素材。原厂能做的先用原厂，第三方只在原厂做不到的那一处补。

## 读者前提与学习目标

你需要一首自己混到一半的曲子、宿主自带的原厂插件，以及一副能反复听同一段的监听；不需要先买任何第三方工具，但要能指出当前最刺耳的一处问题。读完应当会做四件事：说清"任务分工"比"插件清单"先行的理由；判断某个问题是插件能解还是素材问题；用一条起点流程做完一次 A/B 并记录结论；在表格里认出囤积、订阅、格式与预设照抄这几类失败并给出动作。写到的插件名与使用顺序都是示例：先把这条立住，才不会把"装了更多"误当成"混得更好"。

## 要判断什么

看三件事。这件事原厂能不能做，能就不买。它吃多少 CPU 与延迟，实时监听时能不能开。授权与格式是否匹配你的宿主，AAX、AU 与 VST3 不通用。

把这三件事写成顺序：先问任务，再问代价，最后问兼容。跳过第一问就会囤插件，跳过第二问就会在实时监听时卡住，跳过第三问就会买回来发现格式不对。选型不是比较参数表，而是确认"这一处原厂真的做不到"。

## 选择表

EQ 用宿主原厂做削减，共振用 Pro-Q 的动态均衡，母带用线性相位；压缩用原厂做控制，染色压缩按素材挑，总线用慢启动；混响保留一个算法混响与一个卷积，Valhalla 混响适合做板式与长尾；饱和与延迟用 Soundtoys 一类；修复用 RX 的频谱工具或 Audition 的频谱显示；母带用 Ozone 的线性相位与限幅。

这张表是示例分工，不是采购清单：每一行都先在原厂里试一次，试不出来才换成表中工具。pdmx-000007 这类编制饱满的交响曲适合练 EQ 取舍，openscore-000005 这类动态大的人声适合练压缩，cyberhymnal-000000 这类长音适合练混响，atepp-001116 这类带嘶声的录音适合练修复。

## 三种情形

播客对白：Audition 做降噪与响度，RX 补单点修复，压缩只做温和控制。流行混音：原厂 EQ 与压缩打底，一套染色压缩加一个板式混响，总线限幅最后。影视音乐：卷积混响匹配画面空间，动态 EQ 处理与对白的频段冲突。

三种情形都从原厂起步，差别只出现在原厂做不到的那一处：对白差在单点修复，流行差在染色与板式，影视差在卷积空间与动态 EQ。把差别写在纸上，就知道该补的是哪一件。

```image
{"src":"assets/images/prod-plugin-by-task.svg","alt":"按任务选插件的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Choosing Plug-ins by Task: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，在 pdmx-000007 上只用原厂 EQ 做一次削减，把最浑的低频削掉，听频段是否松开；这是"原厂够不够"的基线。第二步，在同一素材上试一个动态 EQ 作为起点，只处理那个反复出现的共振，做一次 A/B，写下它解决了什么。第三步，在 openscore-000005 上用原厂压缩做控制，起点用慢启动，听人声峰值是否被收住而语气还在。第四步，在 cyberhymnal-000000 上先用一个算法混响作为起点，再换卷积，听尾音与空间的差别；只保留更贴近素材的一种。第五步，在 atepp-001116 上打开频谱显示，起点只处理最明显的一条嘶声，听是否伤到钢琴的高频。第六步，每加一个插件就做一次 A/B 并记录：解决了什么、代价是什么；记录里写不出来的，就不该买。第七步，核对每个插件的格式与授权，在宿主里试一次离线导出，确认工程不依赖联网验证。

## 具体案例

库里的四条都能作为核查参照，但都不是某个插件的处理结果。pdmx-000007 是编制完整的交响曲：用它练 EQ 取舍，起点只用原厂削减最浑的频段，听密度是否下降。openscore-000005 是人声随钢琴起伏、动态大的歌曲：用它练压缩，起点用慢启动，听峰值收住后语气是否还在。cyberhymnal-000000 是管风琴长音：用它练混响，起点用算法混响，再换卷积，听尾音与空间如何分不开。atepp-001116 是标注为转制的钢琴录音：用它练修复，起点只处理最明显的一条嘶声，听高频有没有被削薄。这些曲目提供可听参照，不能替你判断自己宿主里原厂插件的能力。

## 怎么听出来

把验证集中在三个听点上。第一听 A/B：同一段素材在插件前后各听一遍，起点只改一个参数，听得出差别才说明这个插件有用；听不出就说明它在占 CPU。第二听副作用：降噪之后听高频是否被削薄，压缩之后听语气是否被压平，混响之后听尾音是否盖住旋律；副作用比主效果更容易被忽略。第三听离线：把工程离线导出一次，起点不联网，确认没有插件因为授权验证而失效。三处都听清了，再决定这件插件留不留。

## 边界与坑

- 插件囤积比缺插件更常见，同一任务三个插件只会让判断变慢。
- 订阅套装停订后工程打不开，重要工程要并轨或冻结。
- 授权管理器换机麻烦，出门前确认离线授权。
- 高采样与过采样吃 CPU，实时监听时先关。
- 预设不携带你的房间与素材，照抄只会更远。
- 格式锁定，AAX、AU 与 VST3 不能互换。
- 先记录"原厂做不到什么"，再打开插件商店，顺序反了就会买多。
- 判断要不要买，看半年后那条 A/B 记录，而不是看今天的演示效果。

## 失败案例与排查

下面几种情形在插件选型里最常见。左列是遇到的现象，中列是被忽略的环节，右列是可执行的核查动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 同一任务装了三个插件 | 没先试原厂能力 | 回到原厂做一次基线，再决定留哪个 |
| 实时监听时卡顿 | 过采样或高采样率吃 CPU | 监听时先关过采样，再看延迟 |
| 停订后工程打不开 | 工程依赖订阅插件 | 交付前并轨或冻结，交不依赖订阅的版本 |
| 换机后插件失效 | 授权管理器没确认离线授权 | 出门前完成离线授权 |
| A/B 听不出差别 | 改动太小或插件没起作用 | 只改一个参数，加大到能听出再判断 |
| 降噪后高频变薄 | 修得过头 | 起点只处理最明显的一条噪声，再听一次 |
| 照抄预设后更不对 | 预设不携带你的房间与素材 | 从原厂默认起步，按素材调 |
| 买回来发现格式不对 | 没先核对宿主格式 | 先确认 AAX、AU 或 VST3，再下单 |

## 替代与搭配

这里不列采购清单，只给分工：EQ 用宿主原厂做削减，Pro-Q 一类处理共振，母带用线性相位；压缩用原厂做控制，染色压缩按素材挑；混响一算法一卷积；修复用 RX 或 Audition 的频谱；母带用 Ozone 一类。取舍判据是"原厂能不能做到"：能就用原厂，不能才补第三方；同一任务只留一件。与 [[glossary:eq]]、[[glossary:compressor]]、[[glossary:reverb]] 三篇一起读，把参数理解补上，再来选工具。

## 上手路径

先只用原厂插件做完一首，再按最痛的一处补一个。每加一个插件，做一次 A/B 并记录它解决了什么。读这里的均衡器的三种形态、压缩器的五个参数、混响的空间感三页。把这句话当成流程：记录写得出来的留下，写不出来的退回去。

## 练习与验收标准

验收看动作，不看说法。第一，能说出"任务分工"先于"插件清单"的理由。第二，能在原厂插件上做出一次基线处理。第三，能用一次 A/B 说明某个插件到底解决了什么。第四，能指出一次副作用并修掉。第五，能核对格式与授权并完成离线导出。第六，能在表格八种情形里认出至少三种并给出动作。六项里做到五项，就可以按任务组织自己的插件；做不到的回到对应那一节。

```audiolab
{"type":"instrument","gm":"Cello","synth":"bowed","phrase":["C3","G3","D4","A4"],"label":"先听这段的中低频","label_en":"Hear the low mids first","hint":"听哪个音最浑，再想 EQ 要削的是音高还是共振","hint_en":"Hear which note muddies the line, then decide whether EQ should cut level or resonance"}
```
:::

::: en
More plug-ins is not better. List tasks first: fix frequency, control dynamics, create space, rescue material. Use the stock set where it works, and add a third-party tool only where it does not.

## Prerequisites and learning goals

You need a half-mixed song of your own, the stock plug-ins in your host and monitors that let you replay the same passage; you do not need to buy anything third-party first, but you must be able to point at the single most irritating problem in the mix. By the end you should be able to say why task division comes before a plug-in list; judge whether a problem belongs to a plug-in or to the source; run one starting A/B workflow and write down the conclusion; and recognise hoarding, subscriptions, formats and copied presets in the table and name an action for each. Tool names and orders below are examples. Fix that idea first or "installed more" will keep being mistaken for "mixed better".

## What you are deciding

Three questions. Can the stock plug-in do this job, and if so, do not buy. What CPU and latency does it cost, and can it run while monitoring? Does its licence and format match your host, since AAX, AU and VST3 do not interchange?

Put them in order: ask about the task first, then the cost, then compatibility. Skip the first and you hoard; skip the second and real-time monitoring stutters; skip the third and you buy the wrong format. Selection is not a comparison of parameter sheets but a confirmation that the stock set truly cannot do this one thing.

## The decision table

Cut with the host EQ; fix resonances with the dynamic EQ in Pro-Q; use linear phase for mastering. Control with the stock compressor, choose a coloured compressor by material, and use slow attack on the bus. Keep one algorithmic reverb and one convolution, with Valhalla for plates and long tails. Use something like Soundtoys for saturation and delay. Repair with the spectral tools in RX or the spectral display in Audition. Master with the linear-phase and limiting tools in Ozone.

This table is an example division of labour, not a shopping list: try each line in the stock set first and switch to the named tool only when that fails. A dense symphony like pdmx-000007 is good for EQ trade-offs, a dynamic vocal like openscore-000005 for compression, a long organ tone like cyberhymnal-000000 for reverb, and a transfer recording like atepp-001116 for repair.

## Three cases

Podcast dialogue: Audition for noise reduction and loudness, RX for single-event repair, and gentle compression only. A pop mix: stock EQ and compression as the base, one coloured compressor, one plate, and bus limiting last. Film music: convolution reverb to match the scene, and dynamic EQ where music fights dialogue.

All three start with the stock set; the difference appears only where the stock set fails — single-event repair for dialogue, colour and plate for pop, convolution space and dynamic EQ for film. Write the difference down and you will know which single tool to add.

## Executable steps

First, on pdmx-000007, use only the stock EQ for one cut: remove the muddiest low band and hear whether the spectrum opens; this is the baseline for "is stock enough". Second, try one dynamic EQ as a starting point on the same material, treating only the recurring resonance, run an A/B and write down what it solved. Third, on openscore-000005, control dynamics with the stock compressor at a slow attack as a starting point and hear whether peaks are caught without flattening the delivery. Fourth, on cyberhymnal-000000, start with one algorithmic reverb, then switch to convolution, and hear the difference in tail and space; keep only the one closer to the material. Fifth, open a spectral display on atepp-001116 and treat only the most obvious hiss line as a starting point, hearing whether the piano's top end suffers. Sixth, for every plug-in added, run an A/B and record what it solved and what it cost; if the record cannot be written, the plug-in should not have been bought. Seventh, check format and licence for each plug-in and do an offline export to confirm the project does not depend on online verification.

## Concrete cases

All four references work as checks, but none is the result of a particular plug-in. pdmx-000007 is a full symphony: use it for EQ trade-offs, starting with a stock cut on the muddiest band and hearing whether density drops. openscore-000005 is a song whose vocal rides over piano with wide dynamics: use it for compression, starting with slow attack and hearing whether the delivery survives peak control. cyberhymnal-000000 is a long organ tone: use it for reverb, starting with an algorithmic type, then switching to convolution and hearing how tail and space refuse to separate. atepp-001116 is a marked transfer recording: use it for repair, treating only the most obvious hiss line at a starting point and hearing whether the top end thins. These tracks provide playable references; they cannot tell you what the stock plug-ins in your own host can do.

## What to listen for

Place the check at three listening points. First the A/B: hear the same passage before and after, changing only one parameter at a starting point, and only keep a plug-in whose difference you can hear; if you cannot, it is using CPU for nothing. Second the side effect: after noise reduction listen for a thinned top end, after compression for a flattened delivery, after reverb for a tail that covers the melody; side effects are easier to miss than the main effect. Third offline: export the project once with no network at a starting point and confirm no plug-in fails on authorisation. Once all three are clear, decide whether the plug-in stays.

## Limits and traps

- Hoarding is more common than shortage; three plug-ins for one task slow the decision down.
- Stop a subscription bundle and projects stop opening; bounce or freeze what matters.
- Licence managers make machine changes painful; confirm offline authorisation before travelling.
- High sample rates and oversampling are CPU-heavy; switch them off while monitoring.
- Presets do not carry your room or your material; copying them moves you further away.
- Formats are locked: AAX, AU and VST3 are not interchangeable.
- Write down "what the stock set cannot do" before opening the plug-in store; reverse the order and you will overbuy.
- Decide whether to keep a plug-in by reading the A/B note six months later, not by today's demo.

## Failure cases and troubleshooting

These are the detours most common in plug-in selection. The left column is what you meet, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Three plug-ins for one task | Stock capability was never tested | Run one stock baseline, then decide which to keep |
| Real-time monitoring stutters | Oversampling or high sample rate | Turn off oversampling while monitoring and recheck latency |
| Project stops opening after a lapse | It depends on a subscription plug-in | Bounce or freeze before delivery |
| Plug-ins fail on another machine | Offline authorisation was not confirmed | Complete offline authorisation before travelling |
| A/B reveals no difference | Change too small or plug-in inactive | Move one parameter at a time until the difference is audible |
| Top end thins after noise reduction | Repair went too far | Treat only the most obvious hiss line at a starting point |
| A copied preset sounds worse | Presets carry neither your room nor your material | Start from stock defaults and adjust to the material |
| Bought plug-in has the wrong format | Host format was never checked | Confirm AAX, AU or VST3 before ordering |

## Alternatives and pairings

No shopping list here — only a division of labour: use the stock EQ for cuts, Pro-Q class for resonances, linear phase for mastering; stock compression for control, coloured compression by material; one algorithmic and one convolution reverb; RX or Audition's spectral display for repair; Ozone class for mastering. The criterion is "can the stock set do it": if it can, use stock; if it cannot, add one; keep only one tool per task. Read this alongside [[glossary:eq]], [[glossary:compressor]] and [[glossary:reverb]] to fill in the parameters before choosing tools.

```image
{"src":"assets/images/prod-plugin-by-task-en.svg","alt":"按任务选插件的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Choosing Plug-ins by Task: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to start

Finish one track with stock plug-ins only, then add one tool at the sorest point. With every addition, run an A/B and write down what it solved; read Three Shapes of EQ, Five Compressor Settings, and Space and Reverb alongside. Treat that sentence as a workflow: notes you can write down stay, ones you cannot go back.

## Practice and acceptance criteria

Judge actions, not claims. One: say why task division comes before a plug-in list. Two: make one baseline pass with stock plug-ins. Three: use one A/B to say what a plug-in actually solved. Four: point to one side effect and fix it. Five: check format and licence and complete an offline export. Six: recognise at least three of the eight situations in the table and give an action for each. Manage five of the six and your plug-ins are organised by task; revisit the relevant section for the rest.

```audiolab
{"type":"instrument","gm":"Cello","synth":"bowed","phrase":["C3","G3","D4","A4"],"label":"先听这段的中低频","label_en":"Hear the low mids first","hint":"听哪个音最浑，再想 EQ 要削的是音高还是共振","hint_en":"Hear which note muddies the line, then decide whether EQ should cut level or resonance"}
```
:::
