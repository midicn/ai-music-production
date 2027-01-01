---
id: mixing-order
site: prod
cat: A6
title: 混音顺序
title_en: The Order of Mixing
summary: 先地基后主次，先平衡后处理，顺序对了每一步都更省力。
summary_en: Foundation before hierarchy, balance before processing; a sound order makes every later step easier.
level: standard
tags: [混音, 工作流, 顺序, 平衡]
tags_en: [mixing, workflow, order, balance]
alias: [混音流程, 处理顺序, mixing order]
links:
  - "[[glossary:bus]]"
  - "[[glossary:automation]]"
  - "[[instrument:drum-kit]]"
  - "[[period:contemporary]]"
instances:
  - oga-000002 | 游戏场景层数多，按地基到主次的顺序最容易搭起来（C1）
  - musicnet-000097 | 弦乐四重奏只有四层，顺序错了会立刻听出来（C1）
  - openscore-000008 | 人声与钢琴关系清楚，适合先定主唱再铺伴奏（C1）
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, mix preparation and workflow.
  - David Gibson, The Art of Mixing, building a mix from foundation upward.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
顺序是一种省力工具：它让每一步都建立在上一步已经站住的基础上。这一节把地基、主次、细节的次序讲清楚，说明为什么后一步推翻前一步时必须回头，并给出可以逐段保存版本的执行流程。

## 读者前提与学习目标

开始前你需要一个声部已分轨的工程、一段能代表全曲的副歌，以及愿意先清理再动手的准备。你不必先学会所有插件，但要知道推子、均衡与总线处理的大致作用。读完这一节，你应能回答四件事：顺序为什么重要、判断某一步是否成立的依据是什么、怎样从清理工程走到自动化、以及哪些看似专业的习惯其实在制造碎片。学习目标是一句可执行的规则：每一步都能在整段里站住，才进入下一步。

## 是什么：问题

打开工程就从第一轨开始加均衡，推到哪算哪；遇到问题就独奏，越修越碎；混了三小时，主唱还没进过整段。顺序混乱时，每个决定都在和上一个决定打架。碎片化的根源是判断尺度：独奏里好听的东西，放回整段未必成立；而在整段里不成立的东西，独奏里再怎么调也没用。把顺序固定下来，等于给每个决定规定它必须被检验的场合。

## 为什么：目标与判断

先地基，再主次，再细节。鼓与贝斯给出节奏与低频的底，主唱或主奏确定前景，和声与键盘填中景，效果与加花放最后。判断标准是每一步都能在整段里站住，而不是单轨好听。若后一步推翻了前一步，就回到上一步，不要在错误的地基上继续装修。地基先行的理由是后面的处理都依赖它：主次是在已稳定的节奏与低频上建立的，空间与自动化又依赖已确定的主次。返回上一步不是失败，而是把错误挡在早期；在错误地基上继续装修，只会让返工成本成倍增加。

## 做法与参数：怎么做

先清理工程、统一增益、标好段落。用推子做静态平衡，再从鼓与贝斯开始处理，接着是人声，最后是吉他、键盘与效果。总线处理放在单轨之后，自动化放在最后。每完成一段存一版，隔一天回听再决定下一步。统一增益是起点示例，目的是让推子位置有可比性，而不是追求某个固定读数。标好段落让后面的自动化有落点；每完成一段存一版让错误可回溯；隔一天回听则避免连续工作带来的判断漂移。

```image
{"src":"assets/images/prod-mixing-order.svg","alt":"混音顺序的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Order of Mixing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 清理工程：命名轨、删掉空轨、统一增益、标出段落。
2. 旁通所有处理，只用推子做静态平衡，先让鼓与贝斯在整段里稳定。
3. 处理鼓与贝斯，确认节奏与低频的底不再变化。
4. 引入主唱或主奏，确定前景，并在副歌最满处检验它是否仍在前。
5. 处理吉他、键盘与和声，填中景并为主次让位，再加效果与加花。
6. 做总线处理与自动化，每完成一段存一版，隔一天回听后决定下一步。

## 具体案例

第一个案例是 oga-000002 的游戏场景编制。它层数多，按地基到主次的顺序最容易搭起来：先把节奏与低频底定住，再放主旋律，最后加环境层与装饰层；若装饰层加入后主旋律退后，就回到装饰层处理，而不是推高主旋律。第二个案例是 musicnet-000097 的弦乐四重奏。它只有四层，顺序错了会立刻听出来：先把大提琴与中提琴的低中音区定住，再加第一、第二小提琴；若先处理小提琴，后面会反复推翻低音区的平衡。第三个案例是 openscore-000008 的人声与钢琴。两者关系清楚，适合先定主唱再铺伴奏：主唱的前景位置一旦确定，钢琴的动态与频段落点就有了参照。三个案例从多层编制、四声部室内乐到人声加钢琴，说明同一顺序在不同规模下都成立。

## 怎么听出来：听什么

听副歌进入时层次是否自然，主唱是否一开口就在前，低频是否从头到尾稳定。下面四个音按顺序出现，注意先建立的是哪一层。副歌进入是起点示例，实际上是检查任何段落切换：层次应当从已有的地基上长出来，而不是突然出现。低频稳定要在整段里听，不从某一小节判断；如果低频在段落间跳动，说明地基还没做好，后面所有处理都会跟着晃。听四个音的顺序时，关注的是先听见哪一层，而不是四个音各自的音色。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","E4","C5"],"label":"一层一层搭起来","label_en":"Built one layer at a time","hint":"听低音、和声、旋律加入的先后","hint_en":"Hear the order in which bass, harmony and melody arrive"}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 三小时后主唱没进过整段 | 从第一轨开始逐轨处理 | 先旁通处理，用整段做静态平衡 | 主唱在整段里已被听过 |
| 越修越碎 | 在独奏里做判断 | 每一步回到整段检验 | 决定能在整段里站住 |
| 后一步推翻前一步 | 地基未稳定就进入细节 | 回到上一步重做 | 后续步骤不再推翻前面 |
| 低频在段落间跳动 | 鼓与贝斯未先定住 | 回到地基阶段重做平衡 | 低频从头到尾稳定 |
| 隔天回听结论全变 | 连续工作导致判断漂移 | 每段结束后休息再听 | 隔天结论与当天一致 |

## 哪里容易错：常见误解

以为存在唯一正确的顺序；以为先加均衡更专业；以为独奏好听就能拼成好混音。三条误解分别把顺序当成教条、把插件当成资历、把局部当成整体。顺序的原则是稳定者优先，具体轨序可以随作品调整；先加均衡不比先做平衡更专业，只是更早暴露问题；独奏是检查音色的工具，不是判断混音的场合。把“在整段里站住”写在工程旁，每步对照一次，能挡住这三种偏差。

## 练习与验收标准

练习一：取一段工程，先只做地基，再逐步加入主次与细节，每加一层都在整段里检验一次。练习二：故意先处理细节层，记录它后来被地基推翻的次数，再按正确顺序重做对比。练习三：为一段节目建立分段版本，隔一天回听并记录当天没听出的问题。验收标准是：能说出地基、主次、细节的次序及理由；能判断某一步是否在整段里站住；能描述从清理工程到自动化的完整流程；看到独奏好听就能拼成好混音的说法时，能指出检验场合的问题。四项都做到，这一节就算读完。

## 相关条目

进一步对照：[[glossary:bus]]、[[glossary:automation]]、[[instrument:drum-kit]]、[[period:contemporary]]。
:::

::: en
Order is a labour-saving tool: it lets each step stand on a foundation already settled. This section explains the sequence of foundation, hierarchy and detail, why a later step that overturns an earlier one requires going back, and a workflow that saves a version at each stage.

```image
{"src":"assets/images/prod-mixing-order-en.svg","alt":"混音顺序的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Order of Mixing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

You need a session with separated parts, a chorus that represents the whole piece, and a willingness to clean before editing. You do not need every plug-in, but you should know roughly what faders, EQ and bus processing do. By the end you should answer four questions: why order matters, what proves a step is valid, how to move from session cleanup to automation, and which professional-looking habits actually create fragments. The goal is one usable rule: a step is complete only when it holds across a full section.

## What it is: the problem

Open the session and start EQing the first track, pushing faders wherever the ear leads. Every problem is solved in solo, so the work fragments. Three hours later the lead vocal has never been heard in context. With no order, each decision fights the one before it. Fragmentation comes from the scale of judgement: something pleasing in solo may not work in the full mix, and something that fails in the full mix cannot be fixed in solo. Fixing an order means specifying the context in which each decision must be tested.

## Why: goal and judgement

Foundation first, hierarchy second, detail last. Drums and bass establish rhythm and low end, the lead vocal or instrument defines the foreground, harmony and keys fill the middle, and effects and ornaments come at the end. The test is whether each step holds across a full section, not whether a solo sounds good. If a later step overturns an earlier one, go back rather than decorating a bad foundation. Foundation comes first because everything downstream depends on it: hierarchy is built on a stable rhythm and low end, and space and automation depend on a settled hierarchy. Going back is not failure; it stops the error early, while continuing on a bad foundation multiplies rework.

## Method and settings: how to do it

Clean the session, set consistent gain and mark the sections. Build a static balance with faders, then process drums and bass, followed by the vocal, then guitar, keys and effects. Bus processing comes after the tracks, and automation comes last. Save a version at each stage and listen again the next day before deciding the next move. Consistent gain is a starting example; its purpose is comparable fader positions, not a fixed reading. Marked sections give automation landing points, saved versions make errors traceable, and next-day listening avoids judgement drift from continuous work.

## Actionable steps

1. Clean the session: name tracks, delete empties, set consistent gain and mark sections.
2. Bypass all processing and set static faders so drums and bass stay steady across the full section.
3. Process drums and bass until the rhythm and low-end foundation stops changing.
4. Bring in the lead vocal or instrument, set the foreground and check it stays in front at the fullest chorus.
5. Process guitar, keys and harmony to fill the middle and yield to the hierarchy, then add effects and ornaments.
6. Add bus processing and automation, saving a version at each stage and listening the next day before continuing.

## A concrete case

The first case is the game scene in oga-000002, with many layers, easiest to build in foundation-to-hierarchy order: fix rhythm and low end, place the melody, then add ambience and decoration; if the decoration pushes the melody back, work on the decoration rather than raising the melody. The second is the string quartet in musicnet-000097, with only four parts, where a wrong order is immediately audible: settle cello and viola in the low middle first, then add violins; starting with the violins means repeatedly overturning the low balance. The third is the voice and piano in openscore-000008, with a clear relationship, suited to setting the vocal before the accompaniment: once the foreground is fixed, the piano's dynamic and spectral placement has a reference. The three cases show the same order holding in a dense arrangement, a chamber group and voice with piano.

## What to listen for

Hear whether the chorus enters with a natural hierarchy, whether the lead is in front from its first word, and whether the low end stays steady throughout. The four notes below arrive in order; notice which layer is established first. The chorus entry is a starting example; the real check is any section change, where layers should grow out of an existing foundation rather than appear abruptly. Low end must be judged over a full section rather than one bar; if it jumps between sections, the foundation is not done and every later processor will follow its wobble. In the four notes, notice which layer arrives first rather than the timbre of each note.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C3", "G3", "E4", "C5"], "label": "Built one layer at a time", "label_en": "Built one layer at a time", "hint": "听低音、和声、旋律加入的先后", "hint_en": "Hear the order in which bass, harmony and melody arrive"}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Lead never heard in context after hours | Started at track one, one track at a time | Bypass processing and build static balance with full sections | The lead has been heard in the full mix |
| Work fragments into isolated fixes | Judgement made in solo | Return to the full section after every step | Each decision holds in context |
| Later step overturns an earlier one | Detail before a stable foundation | Go back and redo the earlier step | Later steps no longer overturn earlier ones |
| Low end jumps between sections | Drums and bass not settled first | Return to foundation and rebuild balance | Low end stays steady throughout |
| Next-day listening reverses everything | Judgement drift from continuous work | Rest after each stage and re-listen | Next-day and same-day conclusions agree |

## Common misconceptions

That one correct order exists; that starting with EQ is more professional; that good solos automatically add up to a good mix. These treat order as doctrine, plug-ins as seniority and the local as the whole. The principle is that stable parts come first, while the exact track order can follow the piece; starting with EQ is not more professional than building balance, it just exposes problems earlier; solo is a tool for timbre, not a context for judging a mix. Write holds across a full section beside the session and check each step against it.

## Practice and acceptance criteria

Practice one: take a session, build only the foundation, then add hierarchy and detail, testing each layer in the full section. Practice two: deliberately process a detail layer first, count how many times it is later overturned, then redo in the correct order and compare. Practice three: create section versions for a programme, listen the next day and note what you missed. Acceptance: you can name the foundation, hierarchy and detail order and why; you can tell whether a step holds across a full section; you can describe the workflow from cleanup to automation; and when someone claims good solos make a good mix, you can name the problem of testing context. All four mean this section is done.

## Related entries

See also: [[glossary:bus]], [[glossary:automation]], [[instrument:drum-kit]], [[period:contemporary]].
:::
