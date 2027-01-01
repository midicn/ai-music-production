---
id: track-naming-and-color
site: prod
cat: A1
title: 轨道命名与配色
title_en: Track Naming and Colour
summary: 命名与配色决定三个月后还能不能读懂自己的工程。
summary_en: Consistent names and colours keep a large session readable at a glance and make routing mistakes obvious.
level: standard
tags: [轨道, 命名, 工程整理]
tags_en: [tracks, naming, organization]
alias: [轨道命名, 轨道颜色, 工程整洁, track naming]
links:
  - "[[glossary:daw]]"
  - "[[glossary:bus]]"
  - "[[glossary:stems]]"
instances:
  - pdmx-000600 | 进行曲声部多，适合练按乐器族命名与配色
  - mutopia-000514 | 交响曲各声部层次多，适合练分组色带与总线路由
  - oga-000001 | 分层配乐含多类音色，适合练按功能而非音源命名
sources:
  - 轨道命名与总线对应的做法，参考 DAW 文档。
  - 颜色分组与可读性的经验；音乐制作工作流惯例是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
命名与配色不是装饰，它们是工程的索引，决定三个月后还能不能读懂自己做过什么。

## 问题

混音台里一排 Audio 1、Audio 2、Kontakt 5，全是默认灰，唯一被静音的轨藏在两条之间。回到旧工程，要先独奏二十分钟，才知道当初搭了什么。

## 做法

按角色加来源命名，例如 Kick、Bass DI、Violin 1，同一种乐器有多条时再加编号。按族配色，鼓一色、低频一色、键盘一色、吉他一色、人声一色、效果一色，全局统一。总线名与子轨对应。备用 take 用前缀标出，不要混在正常轨里。

## 参数与判断

颜色控制在五到六种，眼睛才读得动。名字要短，窄推子下不被截断。红色留给录音待命轨，别处不用。命名在录音前完成，因为那一刻记忆最清楚。

## 听什么

问自己能不能在三秒内找到任意一条轨。独奏一个颜色组，听它是否构成一个完整的层。若一组听起来不像一件事，多半是命名掩盖了路由问题。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","C5","G4","E4"],"label":"按声部拆开的一层","label_en":"One layer split by part","hint":"听这一层是否像一个整体，再决定它归哪一组","hint_en":"Hear whether the layer sounds like one thing, then decide its group"}
```

## 常见误解

颜色不是装饰，它在编码乐器族。长描述在推子里会被截断，反而更难认。事后改名可以，但会打断已经建立的肌肉记忆。

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道一个工程里会有几十条轨，而混音台窄到只显示名字的前几个字；也知道轨道可以送进总线，按族分组。你不必先学完某款软件的快捷键，但要分清名字与颜色各自承担什么：名字说出这条轨是什么，颜色说出它属于哪一族，两者都不负责解释音色。学完应能回答三件事：命名与配色是什么，为什么命名要在录音前完成，以及怎么从三秒内找轨与独奏一个颜色组来检验工程是否可读。本页提到的五种颜色、三秒与十五分钟都是起点示例，用来建立第一次整理的尺度；真正的判断要来自你自己的工程。后面所有判据都围绕三条线：名字说不说得清角色，颜色是不是全局统一，以及总线名与子轨是否对得上。

## 为什么这些判据成立

混音台里一排默认名字与灰色，唯一的静音轨藏在两条之间；回到旧工程要先独奏二十分钟，才知道当初搭了什么。这说明默认状态不提供索引，索引必须由命名与配色补上。按角色加来源命名，例如底鼓、贝斯 DI、第一小提琴，能让他人一眼知道轨在做什么；同一种乐器有多条时才加编号，避免名字里堆满无用数字。按族配色，鼓一色、低频一色、键盘一色、吉他一色、人声一色、效果一色，全局统一，眼睛才能靠色带定位；颜色控制在五到六种，是因为再多就读不动。红色留给录音待命轨、别处不用，是因为这个颜色一旦被滥用，待命状态就失去警示作用。总线名与子轨对应，是因为路由问题常常藏在名字不一致里：一组听起来不像一件事，多半是命名掩盖了路由决定。备用 take 用前缀标出、不混在正常轨里，是因为试听版本插进流程会让人误选。命名在录音前完成，因为那一刻记得最清楚；事后改名可以，但会打断已经建立的肌肉记忆。名字要短，窄推子下不被截断；长描述反而更难认。

```image
{"src":"assets/images/prod-track-naming-and-color.svg","alt":"轨道命名与配色的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Track Naming and Colour: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 在录音前先建轨并命名，起点是角色加来源；同一种乐器有多条才加编号。
2. 按族配色，起点是鼓、低频、键盘、吉他、人声、效果各一色，全工程统一。
3. 把颜色控制在五到六种，起点是眼睛还能一眼分辨；红色只留给录音待命轨。
4. 让总线名与子轨对应，起点是每组有一个能读懂的组名，路由一眼可见。
5. 备用 take 加前缀，起点是让它们排在正常轨之外，试听时不会误选。
6. 用三秒测试，起点是随机说一条轨名，看能否在三秒内找到它。
7. 独奏一个颜色组，起点是听它是否构成一个完整的层；若不像一件事，先查路由再改名字。
8. 回到本页 audiolab，听按声部拆开的一层是否像整体，再决定它归哪一组；若你能说出分组依据，这套判据已经可用。

## 具体案例

示例一，进行曲声部多，适合按乐器族命名与配色：起点是先把铜管、木管、弦乐与打击分成几组，再给每组一色；试听时独奏一色，听它是不是一个完整的层。示例二，交响曲各声部层次多，适合练分组色带与总线路由：起点是让总线名对应子轨，随后逐组独奏，检查有没有子轨其实送错了组。示例三，分层配乐含多类音色，适合按功能而非音源命名：起点是给推进层、铺底层与点缀层各起功能名，再听它们在混音里是否各自占位。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，颜色数量与三秒都只是起点示例，结论要来自你自己的工程检查。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 回到旧工程认不出轨 | 一直用默认名字 | 起点是按角色加来源重新命名，再做一次三秒测试 |
| 独奏一组听起来不像一件事 | 子轨送错了总线 | 起点是核对总线名与子轨，再重听这一组 |
| 颜色越来越多却更难读 | 色数超过眼睛能分辨的范围 | 起点是收回到五到六种，并全工程统一 |
| 录音待命状态没人注意 | 红色被用在别处 | 起点是把红色只留给待命轨 |
| 选错试听版本 | 备用 take 混在正常轨里 | 起点是给 take 加前缀，移到正常流程之外 |
| 名字在推子里被截断 | 名字写得过长 | 起点是缩短到角色加来源，删掉描述性后缀 |
| 改名后手感变乱 | 事后改名打断肌肉记忆 | 起点是录音前定名，必要时记录旧名对照 |

## 练习与验收标准

练习一：给一条新轨写出角色加来源的名字。验收：他人不看说明也能说出这条轨做什么。练习二：为一个二十轨工程配五到六种颜色。验收：独奏任意一色时，眼睛能先于名字找到整组。练习三：核对总线名与子轨的对应关系。验收：每组听起来像一件事，没有送错组的子轨。练习四：把备用 take 加前缀并移出主流程。验收：三秒内能找到任意正常轨，且不会误选试听版。四项全过，才说明你能把命名与配色当成工程的索引，而不是收尾时的美化。

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:bus]]、[[glossary:stems]]。
:::

::: en
Names and colours are not decoration. They index a session and decide whether you can still read it in three months.

```image
{"src":"assets/images/prod-track-naming-and-color-en.svg","alt":"轨道命名与配色的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Track Naming and Colour: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

The mixer shows Audio 1, Audio 2 and Kontakt 5 in default grey, and the muted track hides between two others. Returning to the project costs twenty minutes of soloing to learn what you built.

## The practice

Name by role and source, such as Kick, Bass DI or Violin 1, and add numbers only when several share a role. Colour by family, using one colour for drums, one for low end, one for keys, one for guitars, one for voices and one for effects. Make bus names match their children. Mark alternate takes with a prefix instead of leaving them in the flow.

## Settings and judgement

Keep the palette to six colours so the eye still reads it. Keep names short enough to survive a narrow mixer strip. Reserve red for record-armed tracks and use it nowhere else. Name before recording, not after, because the moment after is when memory is strongest.

## What to listen for

Ask whether you can find any track within three seconds. Solo a colour family and hear whether it forms a coherent layer. If a group does not sound like one thing, the naming is probably hiding a routing decision.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C4", "E4", "G4", "C5", "G4", "E4"], "label": "One layer split by part", "label_en": "One layer split by part", "hint": "听这一层是否像一个整体，再决定它归哪一组", "hint_en": "Hear whether the layer sounds like one thing, then decide its group"}
```

## Common misunderstandings

Colour is not cosmetic when it encodes family. Long descriptive names do not help in a mixer strip, because they get truncated. Renaming later breaks the memory you built.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that a session holds dozens of tracks and the mixer strip shows only the first few characters of a name, and that tracks can be routed to buses and grouped by family. You need no complete shortcut course, but you must separate what names and colours do: a name says what a track is, a colour says which family it belongs to, and neither explains the timbre. By the end you should answer three questions: what naming and colouring are, why names are decided before recording, and how a three-second find plus a soloed colour group tests whether a session is readable. The colours, the three seconds and the twenty minutes here are starting examples for learning to organise; the real judgement must come from your own session. Every criterion turns on three lines: whether the name states a role, whether colours are consistent across the session, and whether bus names match their children.

## Why these criteria hold

A mixer full of default names in default grey hides the one muted track between two others; returning to an old project costs twenty minutes of soloing to learn what was built. Default state provides no index, so naming and colouring must supply one. Naming by role and source, such as kick, bass DI or violin one, tells another person what a track does; number a part only when several share the role, so names do not fill with useless digits. Colouring by family, one colour each for drums, low end, keys, guitars, voices and effects, gives the eye a band to locate, and keeping the palette to five or six colours is what leaves it readable. Reserving red for record-armed tracks and using it nowhere else keeps the warning meaningful. Matching bus names to child tracks matters because routing faults often hide in a name mismatch: if a group does not sound like one thing, naming is probably covering a routing decision. Alternate takes get a prefix and stay out of the normal flow so an audition cannot pick the wrong one. Naming before recording matters because memory is strongest at that moment; renaming later is possible but breaks muscle memory. Names must be short enough for a narrow strip, since long descriptions get truncated and become harder to read.

## Executable steps: how to hear it

1. Create and name tracks before recording, starting with role plus source; add a number only when several share the same instrument.
2. Colour by family, starting with one colour each for drums, low end, keys, guitars, voices and effects, consistent across the whole session.
3. Keep the palette to five or six colours, starting with what the eye still separates at a glance; reserve red for record-armed tracks alone.
4. Match bus names to child tracks, starting with a readable group name so routing is visible at once.
5. Prefix alternate takes, starting by keeping them out of the normal flow so auditions cannot select them by mistake.
6. Run the three-second test, starting with a random track name and looking for it within three seconds.
7. Solo one colour group, starting by asking whether it forms a complete layer; if not, check routing before changing names.
8. Return to the audiolab on this page and hear whether the layer split by part sounds like one thing. If you can say why it belongs in that group, the criteria are working.

## A concrete case

Case one: a march with many parts suits naming and colouring by instrument family. Start by grouping brass, woodwinds, strings and percussion, give each group a colour, then solo one colour and hear whether it is a complete layer. Case two: a symphony with many layers suits colour bands and bus routing. Start by matching bus names to children, then solo each group and check whether any child actually routes elsewhere. Case three: a layered game cue with many sound types suits naming by function rather than source. Start by naming the drive layer, the bed and the accent layer, then hear whether each holds its place in the mix. All three are in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here, and colour counts and three seconds are starting examples only. The conclusion must come from your own session check.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| An old project's tracks are unrecognisable | Default names were never replaced | Start by renaming by role and source, then run the three-second test again |
| A soloed group does not sound like one thing | A child routes to the wrong bus | Start by matching bus names to children and listening again |
| More colours make reading harder | The palette exceeds what the eye separates | Start by returning to five or six colours used consistently |
| Record-armed status goes unnoticed | Red is used elsewhere too | Start by reserving red for armed tracks alone |
| The wrong audition take gets selected | Alternates sit among normal tracks | Start by prefixing takes and moving them out of the main flow |
| Names are truncated in the strip | Names are too long | Start with role plus source and drop descriptive suffixes |
| Renaming scrambles your workflow | Names were changed after tracking | Start by naming before recording and keep a note of old names |

## Exercises and acceptance criteria

Exercise one: write a role-plus-source name for a new track. Pass: another person can say what it does without extra explanation. Exercise two: colour a twenty-track session with five or six colours. Pass: you can find a whole group by colour before reading any name. Exercise three: check bus names against child tracks. Pass: each group sounds like one thing and nothing routes to the wrong group. Exercise four: prefix alternate takes and move them out of the main flow. Pass: you can find any normal track in three seconds without picking an audition. Pass all four and you can treat naming and colouring as the index of a session rather than final decoration.

## Related entries

See also: [[glossary:daw]], [[glossary:bus]], [[glossary:stems]].
:::
