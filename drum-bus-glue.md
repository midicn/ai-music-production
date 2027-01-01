---
id: drum-bus-glue
site: prod
cat: A6
order: 434
title: 鼓总线胶合：压缩、饱和与并行
title_en: Drum Bus Glue: Compression, Saturation and Parallel
summary: 胶合让分开录的鼓件像一套乐器，同时保住每一下的起音。
summary_en: Glue makes separately recorded drums feel like one kit while preserving the attack of each hit.
level: core
tags: [混音, 鼓, 总线, 压缩, 饱和]
tags_en: [mixing, drums, bus, compression, saturation]
alias: [鼓总线, 鼓胶合, drum bus, drum glue]
links:
  - "[[glossary:bus]]"
  - "[[glossary:compressor]]"
  - "[[glossary:parallel-compression]]"
  - "[[instrument:drum-kit]]"
instances:
  - groove-000000 | 放克鼓点的源素材，不包含胶合处理前后对照 | Funk drum events without before-and-after glue processing
  - groove-000007 | 慢速鼓型的空隙参照，拖尾变化须另施压缩检验 | Gaps in a slow drum pattern; compressor tail changes need separate processing
  - oga-000004 | 高密度鼓组编排参照，未比较饱和与并行处理 | Dense drum arrangement without a saturation-versus-parallel-processing comparison
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook（Cengage）鼓总线压缩章节
  - Michael Stavrou, Mixing with Your Mind（Flux Research）鼓组与并行处理章节
  - Universal Audio, API 2500 Bus Compressor 官方使用说明
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="鼓总线胶合：压缩、饱和与并行">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">鼓总线胶合：压缩、饱和与并行</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">胶合让分开录的鼓件像一套乐器，同时保住每一下的起音。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">胶合与压扁的区别</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">三种工具</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">一个可复现的起点</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">顺序与增益</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">什么时候不用</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">容易弄错的</text>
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
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## 读者前提与学习目标

这一篇假设你能把鼓件分别送到一条鼓总线，知道压缩器的阈值、比率、启动与释放各管什么，也懂旁通与电平匹配的基本操作。不需要先研究某款经典总线压缩器的电路，但要能在同一段鼓音频上反复开关处理并录下比较结果。读完你应该能回答四件事：胶合与压扁在听感上差在哪里；总线压缩、饱和与并行分别解决什么问题；为什么并行支路要画清路由；什么时候应该什么都不加。更重要的是，你要能先判断鼓组缺的是峰值控制、持续部分还是音色，再选一种工具，而不是三种一起上。文中的比率、时间与混量是动手起点，不是所有鼓组通用的配方。

## 胶合与压扁的区别

鼓件分开录，起音时间、尾音长度、谐波都不同。胶合让它们共享一点包络与谐波，听起来像一个人在敲一套鼓；压扁则是每一下都被削到同一高度。前者保留军鼓的脆和底鼓的厚，后者让两者都变成墙。判断时旁通对比，听鼓组是否更像一件乐器，而不是只看压缩表动了多少。

把判断标准说得更具体：胶合之后，军鼓的脆仍在，底鼓的厚仍在，但它们的起音与衰减开始有一点共同的方向，像同一个房间里同一个人敲出来的。压扁则是强弱差别被磨平，镲片持续顶着、军鼓失去棱角、底鼓只剩闷响。旁通比较时要匹配电平，否则更响的那一版容易被误认为更胶合；也可以把注意力放在击打之间的空隙：空隙变干净是控制，空隙被填满就是密度处理，两者目标不同。压缩表动了多少不能回答鼓组是否像一件乐器。

## 三种工具

| 工具 | 作用 | 起点 | 过量 |
|---|---|---|---|
| 总线压缩 | 共享包络 | 2:1–4:1，启动 10–30 ms，释放 100–300 ms，1–3 dB | 军鼓失去起音，镲片抽吸 |
| 饱和 | 共享谐波 | 轻微驱动，并联混 5%–15% | 镲片刺、低频糊 |
| 并行压缩 | 补密度 | 快速压缩，混回 −12 至 −6 dB | 房间声变脏、瞬态重影 |

总线压缩会让多个鼓件共用检测和增益变化，饱和与并行处理则提供其他密度和音色选择。没有必要把三种都加上；先用旁通比较确定缺少的是峰值控制、持续部分还是音色，再选择一项。

表中数值是起点而非承诺。总线压缩的比率与启动决定了它会不会咬掉军鼓的起音，释放时间则决定镲片是否随着每次击打抽吸；如果释放太短，鼓组会在节拍之间忽大忽小。饱和提供的是共享谐波与轻微的动态压缩，驱动量过大时镲片先刺、低频先糊。并行压缩补的是持续部分的密度，但也会把房间声与串音一起抬起来。三者的目标不同：一个管峰值与包络，一个管谐波，一个管密度。先选出缺的那一项，只加一种，再判断是否需要第二种；一次全开会让你分不清是哪种工具造成了变化。

## 一个可复现的起点

让鼓组输入留出与后续设备相容的余量，记录处理前峰值和响度。先调阈值观察哪些击打触发，再听攻击与释放是否符合节奏。并行支路从静音开始逐渐加入，补偿总输出后比较；所需衰减和干湿比例不能由统一数字决定。

这里的可复现指的是每次改一个参数并留下记录。先把鼓组输入调到与后续设备相容的余量，记下处理前的峰值与短时响度；随后把阈值从高往低调，看哪几次击打开始触发，不要一开始就照抄别人的衰减量。启动与释放要跟着节奏走：慢歌里释放太短会听见镲片抽吸，快歌里释放太长会把下一击的起音压住。并行支路从静音开始，每次加一点就补偿总输出，确保比较的是质感而不是响度。把每次的参数与听感结论记下来，下一轮才有基线可回。

## 顺序与增益

画清信号流：原鼓轨可同时送主鼓总线与并行压缩支路；并行返回也可以送回鼓总线，只要没有再从返回点送回自身输入形成闭环。推子前或推子后发送取决于希望怎样跟随音量变化。检查插件延迟补偿和单声道合并，再决定EQ位于压缩前还是后。

路由是这一节的核心。画一张图，标出原鼓轨、主总线、并行支路的入口与返回点；并行返回可以并入鼓总线，但绝不能让总线的输出又回到它自己的输入，否则形成反馈闭环。推子前发送意味着并行支路不跟随鼓总线推子的音量变化，推子后发送则跟随；选择取决于你希望推总线时并行量是否一起变。还要检查插件延迟补偿：若并行支路引入延迟而宿主没有补偿，两路叠加会产生梳状滤波和瞬态重影。最后在单声道下合并听一次，确认宽度效果没有靠反相制造；EQ 放在压缩前还是后，取决于你想让检测器看到什么频谱，两边各有用途，不是固定顺序。

## 什么时候不用

若原素材已符合目标，可不再处理。并行压缩可能抬高房间声或串音，是否有用要在全组判断。若已经发生转换器或定点文件削波，后级压缩不能恢复被丢掉的波形；若只是浮点节点超过0 dBFS且未经过有界或非线性环节，降低增益可能仍能恢复余量。

"不用"是一个正当结论。原素材的起音、尾音与谐波已经符合目标时，加处理只会引入副作用；尤其在鼓组已经听起来像一套乐器时，再上总线压缩往往只是把动态磨平。并行压缩把房间声与串音一起抬起来，只有在全组里听才判断是否值得。这里还要分清削波的位置：转换器或定点文件已经丢掉的波形，后级压缩救不回来；如果只是浮点节点越过 0 dBFS，且中间没有有界或非线性环节，降低增益仍可能把余量找回来。把这两件事混为一谈，会导致要么乱压缩、要么错过真正需要处理的环节。

把注意力放在三处：击打瞬间军鼓是否还脆、击打之间镲片是否稳定、整段是否比旁通更像一套乐器。下面这段鼓点是起音参照，它本身不提供总线处理的旁通；要比较总线的起音、余响和整体响度，必须在同一段鼓音频上经过实际总线压缩器再做旁通。

```audiolab
{"type":"instrument","gm":"Taiko Drum","synth":"perc","phrase":["C2","C2","G1","C2"],"label":"鼓点起音参照","label_en":"Drum-attack reference","hint":"这里不提供总线处理旁通。请在同一鼓组音频上比较总线压缩的起音、余响和整体响度。","hint_en":"There is no bus-processing bypass here. Compare attack, sustain and loudness on the same drum audio through an actual bus compressor."}
```

## 容易弄错的

以为压缩表动得多就是胶合；以为三种工具叠加越多越专业；以为并行返回可以随便并回总线；以为压缩能修复已经削波的波形。

逐条看：表的读数只说明增益被改变了多少，不能说明鼓件是否更像一件乐器，判断必须回到声音。三种工具各有目标，叠加不是专业度的证明，反会让因果关系无法分辨。并行返回并回总线时，必须检查有没有从返回点绕回自身输入的闭环，也要确认延迟补偿与单声道合并。最后，压缩是动态处理，不是波形修复工具：已经削掉的样点无法靠后级增益找回来，这一点在定点导出前尤其重要。还有一个细节：推子前还是推子后发送，会改变总线推子对并行量的影响，不能只看默认设置。

```image
{"src":"assets/images/prod-drum-bus-glue.svg","alt":"鼓总线胶合：压缩、饱和与并行的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Drum Bus Glue: Compression, Saturation and Parallel: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，确认鼓组各件的路由与总线余量，记录处理前的峰值与短时响度。第二步，做一次纯旁通比较，先写下鼓组缺的是峰值控制、持续密度还是音色，只选一种工具开始。第三步，若选总线压缩，把阈值从高往低调到只有最强击打触发，再按节奏调启动与释放，控制在起点范围内试听。第四步，若选饱和，从轻微驱动开始，用并联混量从 5%–15% 的起点区间试，听镲片与低频是否先出现副作用。第五步，若选并行压缩，从静音开始逐渐加入，每次补偿总输出，按 −12 至 −6 dB 的起点区间试听密度变化。第六步，画清路由图，确认没有返回点绕回自身输入，并检查延迟补偿与单声道合并。第七步，匹配电平后做旁通与全处理的完整段落比较，记录参数与结论，再决定是否需要第二种工具。

## 具体案例

库里的三条都是鼓的素材参照，不含胶合处理前后对照，所以要拿它们当可渲染的起点，在自己的系统里施加处理再比较。

第一个场景对应放克鼓点那条：节奏密集、间隙短，适合先听总线的峰值控制是否咬掉军鼓起音。做法是把素材渲染成音频，只加总线压缩，从高阈值往低调并匹配电平，逐次听起音是否变钝；若变钝，延长启动或降低比率，不用并行去补。

第二个场景对应慢速鼓型那条：击打之间的空隙长，拖尾与抽吸最容易听清。做法是比较释放时间不同的两版，注意镲片是否在每次击打后被拉低又回升；若出现抽吸，延长释放或减小衰减量。

第三个场景对应高密度鼓组编排那条：声部多、串音与房间声更明显，适合检验饱和与并行。做法是把两条支路分别做到只闻其长短，再合并听单声道；若低频先糊，降低饱和驱动；若房间声先脏，减小并行量或改走更干净的发送点。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 军鼓起音被削掉 | 启动时间与衰减量 | 压缩器咬住瞬态 | 延长启动或降低比率，重做旁通 |
| 镲片随节拍抽吸 | 释放时间 | 释放太短，增益恢复过快 | 延长释放，听空隙是否稳定 |
| 鼓组变墙、强弱不分 | 衰减量与工具选择 | 压过头或三种全开 | 退回一种工具，匹配电平再听 |
| 并行版有重影 | 延迟补偿 | 两路时间未对齐 | 开启补偿或手动对齐后重听 |
| 房间声与串音变脏 | 并行量 | 并行支路抬高了不需要的成分 | 减小并行量或改发送点 |
| 单声道下中央变薄 | 相位与宽度 | 靠反相制造宽度 | 单声道合并检查，改用非反相方式 |
| 推总线时并行量不变 | 发送前后选择 | 推子前发送不跟随推子 | 按需要改为推子后发送 |
| 越压越响却不见胶合 | 电平匹配 | 把响度当改善 | 匹配输出后重新旁通比较 |

排查顺序建议固定为：路由图、余量、工具选择、阈值与起音、释放、并行量、延迟与单声道、电平匹配。先在完全旁通下确认目标，再逐项引入变化。

## 练习与验收标准

练习一：在同一段鼓音频上只做总线压缩，分别改变启动与释放各两版，匹配电平后比较。验收标准是你能否指出哪一版保住了军鼓起音、哪一版出现镲片抽吸，并说出对应的参数方向。

练习二：搭一条并行压缩支路，从静音起逐渐加入并补偿输出。验收标准是你能否说明自己听到的是密度增加还是只是更响，并给出停止增加并行量的依据。

练习三：画出一版路由图，标出主总线、并行入口与返回点，并在单声道下检查。验收标准是你能否解释为什么返回不能绕回自身输入，以及延迟补偿缺失会造成什么。

练习四：对一段已知已经符合目标的鼓素材决定不处理。验收标准是你能否给出不处理的理由，而不是默认每条鼓总线都要挂压缩。

完成这些后，你应该能按缺口选工具，而不是把三种效果全部叠上。做不到时，回到纯旁通重新确认目标。

## 相关条目

进一步对照：[[glossary:bus]]、[[glossary:compressor]]、[[glossary:parallel-compression]]、[[instrument:drum-kit]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Drum Bus Glue: Compression, Saturation and Parallel">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="17" font-weight="700" fill="#2A2724">Drum Bus Glue: Compression, Saturation and Parallel</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Glue makes separately recorded drums feel like one kit while preserving the attack of each hit.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Prerequisites and learning goals</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Glue is not squash</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Three tools</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A repeatable starting point</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Order and gain</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">When not to use it</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Easy to get wrong</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Concrete cases</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and checks</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
```image
{"src":"assets/images/prod-drum-bus-glue-en.svg","alt":"鼓总线胶合：压缩、饱和与并行的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Drum Bus Glue: Compression, Saturation and Parallel: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

This assumes you can route drum pieces to a single drum bus, know what threshold, ratio, attack and release do on a compressor, and can bypass and level-match a processor. You do not need the circuitry of a classic bus compressor first, but you should be able to toggle processing on the same drum audio and record the comparison. By the end you should answer four questions: how glue and squash differ to the ear; what bus compression, saturation and parallel compression each solve; why a parallel branch needs an explicit route; and when to add nothing at all. More importantly, you should decide whether the kit lacks peak control, sustain or tone before choosing one tool, rather than stacking all three. The ratios, times and blends below are starting points, not a recipe for every kit.

## Glue is not squash

Drums recorded apart differ in attack, tail and harmonics. Glue lets them share a little envelope and harmonic content so they feel like one kit played by one person; squash cuts every hit to the same height. Glue keeps the snap of the snare distinct from the weight of the kick; squash turns both into a wall. Compare bypass and ask whether the kit sounds more like one instrument, not how far the meter moves.

Make the judgement more concrete: after glue, the snare is still crisp and the kick still weighty, but their attacks and decays share a direction, as if played by one person in one room. Squash erases the dynamic differences: cymbals sit on top, the snare loses edges and the kick turns dull. Level-match the bypass comparison, or the louder version will be mistaken for the glued one. Listen also to the gaps between hits: cleaner gaps mean control, filled-in gaps mean added density, and those are different goals. Meter movement alone cannot tell you whether the kit feels like one instrument.

## Three tools

| Tool | Job | Starting point | Too much |
|---|---|---|---|
| Bus compression | shared envelope | 2:1–4:1, 10–30 ms attack, 100–300 ms release, 1–3 dB | snare loses attack, cymbals pump |
| Saturation | shared harmonics | gentle drive, 5%–15% parallel blend | harsh cymbals, muddy lows |
| Parallel compression | density | fast compression, blend −12 to −6 dB | dirty room, doubled transients |

Bus compression gives multiple kit pieces shared detection and gain changes; saturation and parallel processing offer other density and timbre choices. There is no need to use all three. Compare bypass first to determine whether the aim is peak control, sustain or timbre, then choose a process.

The numbers are starting points, not promises. Ratio and attack decide whether the snare's attack survives, while release decides whether cymbals pump on every hit; too short a release makes the kit swell between beats. Saturation adds shared harmonics and a little dynamics control; excessive drive makes cymbals harsh and lows muddy first. Parallel compression adds sustain density but also raises room sound and spill. Their jobs differ: envelope and peaks, harmonics, and density. Pick the missing one, apply only that, then judge whether a second is needed. Turning everything on at once makes cause and effect impossible to separate.

## A repeatable starting point

Leave input headroom suitable for the next stage and record peak and loudness. Set threshold to see which hits trigger processing, then judge attack and recovery against the groove. Bring a parallel branch up from silence and compare after output compensation. No universal reduction or blend value suits every kit.

Repeatable means changing one parameter at a time and keeping notes. Set the drum input to a level the next stage can accept and record the pre-processing peak and short-term loudness. Bring the threshold down from a high value until the strongest hits begin to trigger; do not copy someone else's reduction blindly. Attack and release must follow the groove: too short a release pumps cymbals in a slow song, while too long a release holds down the next attack in a fast one. Bring the parallel branch up from silence, compensating output each time so you judge texture rather than loudness. Record settings and conclusions for a baseline.

## Order and gain

Draw the routing: drum tracks may feed a main bus and a parallel compressor, whose return may also enter the drum bus provided no route feeds its own input. Pre- or post-fader sends depend on desired level tracking. Check latency compensation and mono summing before choosing EQ before or after compression.

Routing is the heart of this section. Draw a diagram marking the original tracks, the main bus and the parallel branch's send and return points. A parallel return may rejoin the drum bus, but the bus output must never feed its own input or the loop will howl. A pre-fader send ignores bus fader moves while a post-fader send follows them; the choice depends on whether you want parallel level to track the bus fader. Check latency compensation: an uncompensated parallel branch sums with a time offset and creates comb filtering and doubled transients. Finally, sum to mono and listen so that width is not built from phase inversion. EQ before or after compression depends on what spectrum you want the detector to see; neither order is universal.

## When not to use it

Leave suitable source material alone. Parallel compression may raise room sound or spill, which must be judged in context. Compression cannot restore waveform information lost to converter or fixed-point clipping. If only a floating-point node exceeded 0 dBFS without a bounded or nonlinear stage, reducing gain may still recover headroom.

Choosing not to process is a valid result. When the attacks, tails and harmonics already match the goal, processing only adds side effects, especially when the kit already feels like one instrument. Parallel compression lifts room sound and spill together, which only a full-kit listen can justify. Also separate two kinds of clipping: waveform information already lost in a converter or fixed-point file cannot be recovered by later compression, while a floating-point node that merely crossed 0 dBFS without a bounded or nonlinear stage may still recover headroom by lowering gain. Confusing the two leads either to unnecessary compression or to missed problems.

Focus on three places: whether the snare stays crisp on the hit, whether cymbals stay steady between hits, and whether the whole passage feels more like one kit than the bypass. The drum figure below is an attack reference with no bus bypass of its own; to compare attack, sustain and loudness through a bus compressor, run the same drum audio through a real processor and bypass it.

```audiolab
{"type":"instrument","gm":"Taiko Drum","synth":"perc","phrase":["C2","C2","G1","C2"],"label":"Drum-attack reference","label_en":"Drum-attack reference","hint":"There is no bus-processing bypass here. Compare attack, sustain and loudness on the same drum audio through an actual bus compressor.","hint_en":"There is no bus-processing bypass here. Compare attack, sustain and loudness on the same drum audio through an actual bus compressor."}
```

## Easy to get wrong

That a moving meter means glue; that stacking more tools is more professional; that a parallel return can be patched anywhere; that compression restores lost waveform information.

Taken one at a time: meter movement only shows gain change, not whether pieces feel like one instrument, so the judgement must return to listening. The tools have different jobs, and stacking them hides which one caused a change. When returning a parallel branch into the bus, check that no route leads from the return back to its own input, and verify latency compensation and mono summation. Finally, compression is dynamics processing, not waveform repair: clipped samples cannot be recovered by later gain, which matters most before a fixed-point export. One more detail: pre- or post-fader sending changes how bus fader moves affect the parallel level, so do not rely on defaults.

## Executable steps

First, confirm each drum piece's route and bus headroom, recording pre-processing peak and short-term loudness. Second, listen to a pure bypass and write down whether the kit lacks peak control, sustain density or tone; choose one tool to start. Third, for bus compression, bring the threshold down from high until only the strongest hits trigger, then set attack and release by the groove within the starting range. Fourth, for saturation, start with gentle drive and try a parallel blend in the 5%–15% starting range, listening for cymbal harshness or muddy lows. Fifth, for parallel compression, bring it up from silence and compensate output each time, trying the −12 to −6 dB starting range for density. Sixth, draw the routing diagram, confirm no return feeds its own input, and check latency compensation and mono summation. Seventh, level-match and compare full passages bypassed versus processed, record settings and conclusions, then decide whether a second tool is needed.

## Concrete cases

The three library entries are drum references without before-and-after glue processing, so use them as material to render and process on your own system.

For the funk drum events: the dense pattern with short gaps suits checking whether bus peak control bites the snare attack. Render the material, apply bus compression only, bring the threshold down from high with matched level, and listen each time for a blunted attack; if it blunts, lengthen attack or reduce ratio rather than fixing it with parallel compression.

For the slow pattern: long gaps make tails and pumping easy to hear. Compare versions with different release times and listen for cymbals being pulled down and returning after each hit; if they pump, lengthen release or reduce the amount of reduction.

For the dense drum arrangement: many parts make spill and room sound more obvious, which suits testing saturation and parallel. Build each branch so you can hear it alone, then sum and check mono; if lows turn muddy first, reduce saturation drive, and if the room turns dirty first, reduce the parallel blend or use a cleaner send point.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Snare attack shaved off | Attack time and amount of reduction | Compressor catches the transient | Lengthen attack or lower ratio and redo bypass |
| Cymbals pump with the beat | Release time | Release too short, gain returns too fast | Lengthen release and listen to the gaps |
| Kit turns into a wall | Too much reduction or all tools on | Over-processing or stacked tools | Return to one tool, match level and listen |
| Parallel version has doubled transients | Latency compensation | Branches not time-aligned | Enable compensation or align manually |
| Room and spill turn dirty | Parallel blend | Parallel branch raises unwanted material | Lower the blend or change the send point |
| Centre thins in mono | Phase and width | Width built from inversion | Check the mono sum and use a non-inverted method |
| Bus fader does not affect parallel level | Send point choice | Pre-fader send ignores the fader | Switch to post-fader if tracking is wanted |
| Louder but not more glued | Level matching | Loudness mistaken for improvement | Match output and redo the bypass comparison |

Keep the order fixed: routing diagram, headroom, tool choice, threshold and attack, release, parallel blend, latency and mono, level matching. Confirm the goal in pure bypass before introducing changes.

## Exercises and acceptance

Exercise one: apply bus compression only to one drum passage, making two versions each for attack and release, and compare at matched level. You pass when you can name which version keeps the snare attack and which pumps the cymbals, and give the parameter direction for each.

Exercise two: build a parallel compression branch, bring it up from silence and compensate output. You pass when you can say whether you heard added density or only more level, and give the reason you stopped increasing the blend.

Exercise three: draw a routing diagram with main bus, parallel send and return, and check it in mono. You pass when you can explain why a return cannot feed its own input and what missing latency compensation does.

Exercise four: decide not to process a drum passage that already meets its goal. You pass when you can justify the decision instead of assuming every drum bus needs compression.

After these, you should choose the tool from the missing ingredient rather than stacking all three. If not, return to pure bypass and restate the goal.

## Related entries

See also: [[glossary:bus]], [[glossary:compressor]], [[glossary:parallel-compression]], [[instrument:drum-kit]].
:::
