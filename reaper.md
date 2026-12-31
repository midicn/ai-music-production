---
id: reaper
site: prod
cat: C
order: 7
title: REAPER
title_en: REAPER
summary: 安装包小、几乎每个环节都可改的 DAW，适合愿意自己搭工作流的人。
summary_en: A small, deeply customisable DAW for people who would rather build their own workflow.
level: core
tags: [DAW, 轻量, 可定制]
tags_en: [DAW, lightweight, customisable]
alias: [REAPER, Reaper, Cockos, 收割机]
links:
  - "[[glossary:daw]]"
  - "[[glossary:buffer-size]]"
  - "[[instrument:virtual-instruments]]"
instances:
  - musicnet-000243 | 弦乐六重奏的末乐章，适合对照多轨编辑与图层 comping
  - oga-000049 | 四分多钟的游戏配乐，用来对照长工程的结构与导出
  - groove-000036 | 三分半的爵士放克鼓循环，可对照 take 与循环编辑
  - mutopia-000622 | 四十多秒的人声小曲，用来对照小工程的轻量开工
sources:
  - 厂商公开的产品说明、平台与授权方式（2026-10 复核）。
  - 路由、take 与动作系统的功能范围，参考官方文档与用户手册。
  - 工程交换与插件兼容的限制；DAW 文档是主要依据。
updated: 2026-12-18
tool_kind: daw
tool_vendor: Cockos
tool_form: 桌面应用
tool_platforms: [Windows, macOS, Linux]
tool_price: 买断
tool_jobs: [录音, 剪辑, 混音, 现场录音]
tool_verified: 2026-10-30
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要一台机器、一副监听，以及一段自己录的鼓或多 take 人声；不需要先装脚本包，但要能说出自己重复最多的三个操作是什么。读完应当会做四件事：说清"高度可定制"在什么条件下是优势；判断一台旧机器上该不该用它；用一条起点流程完成"路由模板—comping—动作—导出"；在表格里认出音源薄、交换、定制过深与界面劝退这几类失败并给出动作。写到的路由与动作都是起点：先把这条立住，才不会把"什么都能改"误当成"马上就能交"。

## 它能完成什么

在一台旧机器上录十几轨乐队，剪完、混完、导出，现场录完当天就能交粗混。把整场演出或整张专辑当一条长时间线处理，批量渲染。用自定义动作把重复操作变成一键，做自己的编辑流程。给视频挂参考音轨做简单的画面同步，再用内置的可编程效果搭自己的处理链。把常用的轨道、路由与效果存成模板，开工时一次调出；用批处理把几十个文件的格式与响度统一。

适用场景的判据：机器资源有限、流程高度个人化、或需要长期保存与迁移工程时，它的优势最明显；要开箱即用的音源与成套流程、或要参与主流后期交换时，就要重新比较。选型看的是"你愿不愿意自己搭"，不是插件数量。

## 它怎么工作

每条轨都能当总线，路由矩阵可以任意连，不需要先建辅助轨。片段上可以叠多个 take 与图层，comping 直接在时间线上拼。动作系统把几乎任何操作变成可绑定命令，脚本可以再往下扩展。安装包小、启动快，主题与菜单都能改。内置的可编程效果不占额外授权。批量渲染把同一套处理套到很多文件上。关键词是路由矩阵、take、动作、脚本、JSFX。

这套结构意味着"先建什么"由你决定：轨道即总线，所以路由可以很灵活，也很容易乱；动作系统能省时间，也能把别人的模板变得不可用。把路由表与动作清单写进工程说明，是这种自由度必须付的代价。

```image
{"src":"assets/images/prod-reaper.svg","alt":"REAPER 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for REAPER: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，在 mutopia-000622 这类人声小曲上建一个起点模板：两条录音轨、一条总线、一条参考轨，先不插任何效果。第二步，在 groove-000036 这类鼓循环上叠三条 take，起点用图层 comping 拼一条，听接缝处有没有电平跳变。第三步，在 musicnet-000243 这类弦乐六重奏上试路由矩阵，起点把六件乐器按两两分组送进两条总线，听分组是否清楚。第四步，把重复最多的一个操作绑定成动作，起点只绑定"选中事件并淡入淡出"这一件，试运行一次。第五步，用内置的 JSFX 搭一条简单链，起点只放一个增益与一个滤波，确认不占额外授权也能工作。第六步，在 oga-000049 这类四分多钟的工程上试分段与批量渲染，起点渲染两个片段，核对格式与响度一致。第七步，把模板、路由表与动作说明存进工程文件夹，换机器照单重建。每步只改一处，改完回听或核对一次。

## 具体案例

库里的四条都能作为核查参照，但都不是 REAPER 工程文件。mutopia-000622 是四十多秒的人声小曲：用它对照小工程的轻量开工，起点只建两条录音轨和一条总线，看能否当天出粗混。groove-000036 是三分半的爵士放克鼓循环：用它对照 take 与循环编辑，起点叠三条 take 拼一条，听接缝。musicnet-000243 是弦乐六重奏的末乐章：用它对照多轨编辑，起点两两分组进两条总线，听分组是否清楚。oga-000049 是四分多钟的游戏配乐：用它对照长工程结构与导出，起点渲染两个片段，核对格式与响度。这些曲目提供可听参照，不能替你判断自己机器的实际性能。

## 怎么听出来

把验证集中在三个听点上。第一听接缝：take 拼接处最容易出现电平跳变，起点把接缝放在鼓的空隙或人声的呼吸处，听前后噪声高度是否一致。第二听分组：多轨送进总线后，起点单独独奏一条总线，听它是否仍可辨；分不清就先改路由表，不要继续加处理。第三听渲染：批量渲染后抽一个文件回听，起点核对它与工程内的声音是否一致；不一致先查渲染设置，再查效果链。三处都听清了，再把这套流程用到现场录音。

## 边界与坑

- 自带音源与采样库薄，管弦与流行制作要另配，开箱不等于能开工。
- 没有原生 AAF 或 OMF，影视后期交换靠分轨或第三方脚本。
- 高度可定制意味着别人的模板与快捷键在你这里不通用，出问题要自己查。
- 记谱、和弦轨与配乐打点偏弱，通常另配工具。
- 默认界面与工作流不现代，新手容易被密集的选项劝退。
- 社区教程分散，冷门问题往往只能读文档与论坛。
- 自定义过深会让工程难以交给别人，协作前要约定一套最小设置。
- 判断是否适合，先看是否愿意为流程自己写说明，而不是看启动有多快。

## 失败案例与排查

下面几种情形在轻量可定制的宿主里最常见。左列是遇到的现象，中列是被忽略的环节，右列是可执行的核查动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 开箱后发现没有想要的声音 | 自带音源与采样库薄 | 先确认缺什么音色，再决定配哪套 |
| 协作方打不开自定义工程 | 模板与快捷键不通用 | 交付前约定最小设置，并附一份说明 |
| take 接缝有电平跳变 | 接缝没放在空隙或呼吸处 | 起点改接缝位置并重新拼合 |
| 总线分组后声部分不清 | 路由矩阵接得太随意 | 起点画一张路由表，按表重建 |
| 批量渲染结果不一致 | 渲染设置或效果链不同步 | 抽一个文件回听，核对渲染设置 |
| 影视交换失败 | 没有原生 AAF 或 OMF | 改交分轨，或用第三方脚本 |
| 冷门问题查不到答案 | 社区教程分散 | 回到官方文档与论坛，按关键词查 |
| 旧机器上仍卡顿 | 缓冲或插件负载没调 | 起点加大缓冲，冻结不用的轨 |

## 替代与搭配

想要开箱即用的音源与流程，Logic 或 Studio One 更省事；影视配乐深度，Cubase 更完整；录音棚交换，Pro Tools 是共同语言。取舍判据：愿意自己搭且机器资源紧，留在 REAPER；要开箱即用，看 Logic 或 Studio One；要影视配乐深度，看 Cubase；要录音棚交换，看 Pro Tools。搭配脚本包、任何 VST 插件与轻量音频接口；工程小、依赖少，适合长期保存与迁移。工程要交给别人时，先导分轨并附一份说明，老机器上它常常是唯一跑得动的选择。

## 上手路径

先学三件事：路由与轨道模板、take 与图层 comping、动作与快捷键。配合「缓冲区大小」「总线的处理」「冻结与渲染」读。把这三件事当成一条验证链：能画出路由、能拼出一条人声、能把重复操作绑定成动作，才算真正上手。

## 练习与验收标准

验收看动作，不看说法。第一，能说清"高度可定制"成立的条件。第二，能建一个含两条录音轨与一条总线的起点模板。第三，能用三条 take 拼出接缝听不出的事件。第四，能画出一条轨的路由路径。第五，能把一个重复操作绑定成动作并试运行。第六，能在表格八种情形里认出至少三种并给出动作。六项里做到五项，就可以把 REAPER 用作自己的宿主；做不到的回到对应那一节。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e e e e e e e","bpm":140,"label":"140 BPM 的连续八分","label_en":"A run of eighths at 140 BPM","hint":"先听它是否均匀，再想旧机器上加大缓冲会先牺牲什么","hint_en":"Hear whether it stays even, then ask what a larger buffer costs on an old machine"}
```

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:buffer-size]]、[[instrument:virtual-instruments]]。
:::

::: en

```image
{"src":"assets/images/prod-reaper-en.svg","alt":"REAPER 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for REAPER: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a machine, monitors and a drum or multi-take vocal of your own; you do not need a script pack first, but you must be able to name the three operations you repeat most. By the end you should be able to say when "deeply customisable" is actually an advantage; judge whether to use it on an old machine; run one starting workflow from routing template through comping, actions and export; and recognise thin stock sounds, interchange, over-customisation and a daunting interface in the table and name an action for each. Routing and actions below are starting points. Fix that idea first or "anything can be changed" will keep being mistaken for "ready to deliver".

## What it lets you finish

Track a dozen channels of a band on an old machine, edit, mix and export. Treat a whole concert or album as one long timeline and render in batches. Turn repeated operations into one-key actions and build your own editing workflow. Put a reference audio track against picture for simple sync, and build a processing chain from the built-in programmable effects. Save tracks, routing and effects as a template, and batch-process dozens of files to one format and loudness without opening each.

State the selection criterion: when machine resources are limited, the workflow is highly personal or projects must stay portable for years, the advantage is clearest; when you want stock sounds and a ready-made flow, or need to join mainstream post interchange, compare again. Choose by whether you are willing to build the workflow, not by plug-in count.

## How it works

Every track can act as a bus, and the routing matrix connects anything to anything without first creating auxiliaries. Items stack several takes and lanes, so comping happens directly on the timeline. The action system turns almost any operation into a bindable command, and scripts extend it further. The installer is small, startup is fast, and themes and menus are editable. Built-in programmable effects need no extra licence. Batch rendering applies one chain to many files. Vocabulary: routing matrix, take, action, script, JSFX.

That structure means you decide what to build first: a track is already a bus, so routing is flexible and easy to mess up; the action system saves time and makes somebody else's template unusable. Writing a routing sheet and an action list into the project is the price of that freedom.

## Executable steps

First, build a starting template on a short vocal piece like mutopia-000622: two record tracks, one bus and one reference track, with no effects yet. Second, stack three takes on a drum loop like groove-000036 and comp one with lanes at a starting point, listening for level jumps at joins. Third, try the routing matrix on a string-sextet finale like musicnet-000243, sending instruments in pairs into two buses at a starting point and hearing whether the groups are clear. Fourth, bind one repeated operation to an action, starting with "select item and apply fade in and out", and run it once. Fifth, build a simple chain from a built-in JSFX, starting with one gain and one filter, and confirm it works without an extra licence. Sixth, try sectioning and batch rendering on a four-minute project like oga-000049, rendering two sections at a starting point and checking format and loudness match. Seventh, save the template, routing sheet and action notes inside the project folder so a new machine can be rebuilt from them. Change one thing at a time and play back or verify after each.

## Concrete cases

All four references work as checks, but none is a REAPER project. mutopia-000622 is a short vocal piece: use it for a light start, building only two record tracks and a bus and seeing whether a rough mix can be delivered the same day. groove-000036 is a three-and-a-half-minute jazz-funk drum loop: use it for takes and loop editing, stacking three takes and listening at the join. musicnet-000243 is the finale of a string sextet: use it for multitrack editing, grouping instruments in pairs into two buses at a starting point and hearing whether the groups stay clear. oga-000049 is a four-minute game cue: use it for long-project structure and export, rendering two sections and checking format and loudness. These tracks provide playable references; they cannot measure your own machine's performance.

## What to listen for

Place the check at three listening points. First the join: take comps most often jump in level, so start the join at a drum gap or a vocal breath and hear whether the noise before and after sits at the same height. Second the groups: once tracks feed buses, solo one bus at a starting point and hear whether it is still identifiable; if not, fix the routing sheet before adding processing. Third the render: pull one rendered file back into the session at a starting point and compare it with the original sound; if they differ, check render settings before the effect chain. Once all three are clear, take the workflow into a live recording.

## Limits and traps

- Stock instruments and sample libraries are thin, so orchestral and pop production needs outside purchases.
- There is no native AAF or OMF, so post exchanges rely on stems or third-party scripts.
- Deep customisation means somebody else's template and shortcuts do not apply; troubleshooting is on you.
- Notation, chord tracks and picture hit-points are weak, so those usually mean another tool.
- The default interface and workflow look dated, and the dense options can put beginners off.
- Community tutorials are scattered, and unusual problems often end at the manual and forums.
- Over-customised setups are hard to hand over, so agree on a minimal configuration before collaborating.
- Decide whether it suits you by asking if you are willing to document your workflow, not by how fast it starts.

## Failure cases and troubleshooting

These are the detours most common in a light, customisable host. The left column is what you meet, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| No suitable sounds after install | Stock instruments and samples are thin | Identify the missing sounds, then choose what to add |
| A collaborator cannot open a custom project | Templates and shortcuts are not portable | Agree on minimal settings and include a note |
| A take join jumps in level | Join is not at a gap or breath | Move the join at a starting point and recomp |
| Parts blur after bus grouping | Routing matrix was wired casually | Draw a routing sheet at a starting point and rebuild |
| Batch renders differ | Render settings or chains are out of sync | Pull one file back and check render settings |
| Post interchange fails | No native AAF or OMF | Deliver stems or use a third-party script |
| An unusual problem has no tutorial | Community guides are scattered | Search the official manual and forums by keyword |
| An old machine still stutters | Buffer or plug-in load is not tuned | Increase the buffer at a starting point and freeze unused tracks |

## Alternatives and pairings

For stock sounds and a ready-made workflow, Logic or Studio One saves time. For picture-scoring depth, Cubase is more complete. For studio interchange, Pro Tools is the shared language. The trade-off: if you will build the workflow yourself and resources are tight, stay with REAPER; for a ready-made start, look at Logic or Studio One; for film-scoring depth, look at Cubase; for studio interchange, look at Pro Tools. Pair REAPER with a script pack, any VST plug-in and a light interface; on an old machine it is often the only option that keeps up. For handover, export stems with a note.

## First three things to learn

Learn three things first: routing with track templates, take and lane comping, and actions with shortcuts. Read the entries on buffer size, bus processing and freezing and rendering. Treat these three as one verification chain: draw the routing, comp a vocal and bind one repeated action.

## Practice and acceptance criteria

Judge actions, not claims. One: say when "deeply customisable" is an advantage. Two: build a starting template with two record tracks and one bus. Three: comp a clean event from three takes. Four: draw one track's routing path. Five: bind a repeated operation to an action and run it. Six: recognise at least three of the eight situations in the table and give an action for each. Manage five of the six and REAPER can be your host; revisit the relevant section for the rest.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e e e e e e e","bpm":140,"label":"140 BPM 的连续八分","label_en":"A run of eighths at 140 BPM","hint":"先听它是否均匀，再想旧机器上加大缓冲会先牺牲什么","hint_en":"Hear whether it stays even, then ask what a larger buffer costs on an old machine"}
```

## Related entries

See also: [[glossary:daw]], [[glossary:buffer-size]], [[instrument:virtual-instruments]].
:::
