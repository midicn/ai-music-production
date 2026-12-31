---
id: lilypond
site: prod
cat: B6
title: LilyPond 文本记谱
title_en: LilyPond and Text-Based Notation
summary: 乐谱写成纯文本，改一行重排整份，代价是看不见版面。
summary_en: A score kept as plain text rebuilds the whole page from one edit, at the cost of not seeing it while you type.
level: core
tags: [记谱, LilyPond, 纯文本, 排版]
tags_en: [notation, LilyPond, plain text, engraving]
alias: [LilyPond, 文本记谱, 代码记谱, lilypond, text notation]
order: 511
links:
  - "[[glossary:score]]"
  - "[[glossary:midi-protocol]]"
  - "[[glossary:tablature]]"
instances:
  - mutopia-000042 | 众赞歌三条音乐轨的轨名还留着 \new 字样，能看出文本谱表怎样直接变成 MIDI 轨 | Three music tracks still carry the word \new in their names, showing how staves become MIDI tracks
  - mutopia-001435 | 《魔王》的声乐与钢琴上下谱表各占一轨，轨名 up 与 down 来自同一声部组的上下两行 | Erlkönig puts the voice and the two piano staves on separate tracks, named up and down from one staff group
  - mutopia-000497 | 贝多芬第五第一乐章，12 条轨按 one 到 twelve 命名，木管、圆号与弦乐各占一行 | Beethoven's Fifth, first movement, twelve tracks named one through twelve, each wind, horn and string line kept apart
sources:
  - LilyPond 官方 Notation Reference，音乐变量、谱表装配与版面设置章节
  - Mutopia Project 的公开乐谱源文件，LilyPond 源与导出 MIDI 可对照
  - Elaine Gould, Behind Bars, Faber Music，总谱与分谱排版的一般规范
  - "https://en.wikipedia.org/wiki/Special:Search?search=LilyPond%20and%20Text-Based%20Notation · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
四重奏分谱要改三个音，图形界面里得点开三个窗口；源文件里改三行，重跑一次，整份版面按新内容重排。这份效率不是免费的：你必须接受「写完先看不见」这件事，并用编译和错误日志代替眼睛。

## 读者前提与学习目标

读这一条前，应已知道五线谱的谱表、谱号、拍号与歌词大致如何组织，也用过某种记谱软件。不必会编程，但要能接受用文本指令描述版面，例如「这一行归这个谱表」。读完应能做到：说清文本谱把什么变成可复用的变量、把什么留在装配层；把一个源文件拆成版本、音乐、装配、输出四层；遇到编译报错时按行号定位，而不是从头乱猜。相关术语可回查 [[glossary:score]] 与 [[glossary:midi-protocol]]。

## 文本换来的三件事

乐谱存成纯文本，第一件事是差异看得见：改了哪个音、动了哪条连线，版本记录逐行列出。第二件事是复用：主题写成变量，三个乐章引用同一个定义，改一处全跟着变。第三件事是批量：一套模板配不同参数，几十份分谱一次生成。代价同样具体，版面要编译后才看得到，少一个括号就要从报错行往回找。

这三件事其实都来自同一个性质：源文件是数据，版面是计算结果。数据可以比较、引用和参数化，计算结果不行。理解这一点，就知道为什么分谱与总谱能出自同一份源，也知道为什么「先在界面里拖好再导回文本」往往会破坏这种可复用性。

## 一个文件分几层

写顺手的文件通常分四层：版本与纸张、音乐变量、谱表与歌词的装配、输出块。变量只放音高与节奏，装配层决定它落到哪张谱表、配哪段歌词，输出层分别生成版面与音频。层分清楚，改音高就不会牵动排版参数。

| 层 | 典型写法 | 改动之后 |
|---|---|---|
| 版本与纸张 | `\version`、`\paper`、全局谱表字号 | 全文字号、页边与谱表间距 |
| 音乐变量 | `music = \relative c' { … }` | 所有引用处一起变 |
| 装配 | `\new Staff`、`\new Lyrics \lyricsto` | 谱表数、声部与歌词归属 |
| 输出 | `\layout`、`\midi` | PDF 版面与音频文件 |

四层里最容易出错的是装配层：它既引用音乐变量，又决定版面结构，改动时容易把音高问题和排版问题混在一起。存盘前先看这一层有没有多余的括号，比反复重编译更省时间。

```image
{"src":"assets/images/prod-lilypond.svg","alt":"LilyPond 文本记谱的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for LilyPond and Text-Based Notation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先写一个最小的单谱表文件：版本声明、一个音乐变量、一个谱表、一个输出块，编译通过后再往上加。
2. 把反复出现的乐句抽成变量，并在至少两处引用它，改一次确认两处一起变。
3. 给每一小节末尾加竖线，让编译器按拍号核对时值。
4. 装配歌词时用 lyricsto 绑定到指定声部，检查音节数是否与音符数对上。
5. 编译时读日志里的行号，先修最靠前的报错，再重编译，不要一次改多处。
6. 把调性、速度、标题抽成参数，用同一模板生成两份分谱，确认只有参数不同。
7. 导出总谱与分谱各一份，逐页对照页码、谱号与移调标记。

## 编译这一关

写完运行 lilypond 加文件名，得到 PDF 和一份日志。日志里最有用的是小节校验：每小节末尾写一条竖线，时值与拍号对不上就报出行号。未定义的变量、超出谱表的加线与缺失字体也在这里出现。升级版本时先用 convert-ly 改语法，再逐段比对输出，别一次把整份改完。

读日志要有顺序：同一处错误常会引发后续一串报错，先修最早的那条，后面的多半自动消失。字体缺失与加线溢出属于版面问题，和大纲语法无关，可以放到最后处理。convert-ly 改的是语法而不是审美，所以它只能保证文件还能编译，改完仍要逐页看版面有没有漂移。

## 分谱与批量

总谱与分谱可出自同一个文件：给段落打标签，导出时按标签保留需要的声部。分谱的谱号、移调与换页单独设置，总谱版面不会替它适配。批量生成时把调性、速度、标题抽成参数，模板里只留结构；出错先查参数表再查模板。

批量最容易翻车的地方是「参数表里写错一个值，几十份分谱一起错」。因此生成后要抽查首尾两份，确认标题与调性确实来自参数而不是上次的残留。分谱的换页也要单独看：总谱上合适的断句，到了单声部分谱可能正好把一行切在句中。

## 具体案例

mutopia-000042 是众赞歌，三条音乐轨的轨名还留着 \new 字样，能看出文本谱表怎样直接变成 MIDI 轨；三个音乐轨加一个歌词轨的结构，正是「装配层决定轨名」的直观例子。mutopia-001435 是《魔王》，声乐与钢琴上下谱表各占一轨，轨名 up 与 down 来自同一声部组的上下两行，适合说明一个谱表组如何拆成多条轨。

mutopia-000497 是贝多芬第五第一乐章，12 条轨按 one 到 twelve 命名，木管、圆号与弦乐各占一行，可用来观察大型总谱的装配规模。三条素材都在库中有真实 ID，可按 ID 检索核对；它们展示的是文本谱表导出后的轨道结构，不是可播放的编曲示范。

## 听什么

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"reed","phrase":["C4","E4","G4","E4","C4","E4","G4","E4"],"label":"同一段音乐写进变量，重复时一个音都不差","label_en":"One passage stored as a variable, repeated note for note","hint":"听第二遍是否与第一遍完全相同，再想图形界面里要复制几次","hint_en":"Hear whether the second pass matches the first, then count the copying a GUI would need"}
```

听第二遍是否与第一遍完全相同，再想图形界面里要复制几次。这段合成演示只用来建立「变量重复」的听感，导出 MIDI 的力度与连奏表达有限，不能当作演奏参考。真正要核对重复是否一致，还是要看源文件里的引用关系和导出的轨道数据。

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 编译报行号错误 | 最靠前的报错行、括号是否配对 | 先修第一条报错，再重编译 |
| 小节时值与拍号对不上 | 小节末尾是否漏写竖线、音符时值是否算错 | 补竖线，逐小节核对时值 |
| 变量名未定义 | 引用处拼写、定义处是否在同一文件 | 统一命名，确认变量先定义后引用 |
| 歌词对不上音符 | 音节数、melisma 的使用 | 拆分音节或加上连线标记 |
| 分谱移调不对 | 分谱是否单独设了移调属性 | 在分谱块里设置，并抽查首尾页 |
| 换版本后版面全乱 | 是否有层层叠加的覆盖参数 | 用 convert-ly 后逐页比对，删掉多余覆盖 |

## 哪里会坏

版面由算法决定，特殊间距要一层层覆盖参数，覆盖越多越脆，换个版本就可能全乱。大总谱编译要等，改一个音也重跑整份。协作者只读谱不读代码，改稿要经手会写文件的人。微分音、图形谱与部分民族记谱要靠额外宏包或手绘。导出的 MIDI 只是附带产物，连奏与力度记号表达有限，别拿它当演奏参考。

这些限制决定了文本记谱适合什么场景：版本多、复用多、批量多的曲目受益最大；一次性、强依赖特殊版面的谱面则未必划算。把限制写在流程里——例如协作者只提交修改清单、由会写源文件的人统一改——比指望所有人学会语法更现实。

## 练习与验收标准

做三个练习。第一，写一个含四小节变量的文件，在两处引用它，改其中一个音，确认两处同时变化且版面重排正确。第二，故意漏写一处小节线，编译后按日志行号定位并修复，记录报错与真实问题的距离。第三，用同一模板导出两份只有调性不同的分谱，抽查标题、谱号与页码。

验收标准是：能说清四层各自负责什么，以及为什么改音高不该牵动排版参数；能按日志行号定位最常见的语法错误；遇到分谱移调错误或版本升级后版面漂移，能说出先查参数表还是先查模板。做到这三点，文本记谱就从「看不见的排版」变成了可核查的数据流。
:::

::: en
Three notes change in a quartet part. A graphical editor means opening three windows; a text file means editing three lines, compiling once, and letting the page reflow around the new content. That efficiency is not free: you accept that nothing is visible until compilation, and the error log replaces your eyes.

```image
{"src":"assets/images/prod-lilypond-en.svg","alt":"LilyPond 文本记谱的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for LilyPond and Text-Based Notation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know roughly how staves, clefs, time signatures and lyrics are organised, and have used some notation software. You need not program, but you must accept describing layout with text instructions — for instance, "this line belongs to this staff". By the end you should be able to: say what a text score turns into a reusable variable and what it leaves in the assembly layer; split a source file into version, music, assembly and output layers; and locate a compile error by line number rather than guessing. Revisit [[glossary:score]] and [[glossary:midi-protocol]] for terminology.

## What text buys you

Keep a score as plain text and changes become visible line by line: which pitch moved, which slur was cut, who made the edit. Material can be defined once as a variable and cited in three movements, so one fix propagates everywhere. Templates with different parameters produce dozens of parts in a single pass. The price is concrete: layout exists only after compilation, and one missing brace sends you hunting back from an error line.

All three benefits come from one property: the source is data and the page is a computed result. Data can be compared, cited and parameterised; a rendered page cannot. Understanding this explains why score and parts share one source, and why "lay it out in the GUI then export back to text" tends to destroy the reusability.

## Layers inside one file

A workable file separates four layers: version and paper, music variables, the assembly of staves and lyrics, and the output blocks. Variables hold pitch and rhythm; assembly decides which staff receives them and which text sits underneath; output produces page and sound separately. Keep the layers apart and a pitch fix never disturbs spacing.

| Layer | Typical syntax | What changes downstream |
|---|---|---|
| Version and paper | `\version`, `\paper`, global staff size | Type size, margins, staff spacing |
| Music variables | `music = \relative c' { … }` | Every place that cites it |
| Assembly | `\new Staff`, `\new Lyrics \lyricsto` | Staff count, voice and text ownership |
| Output | `\layout`, `\midi` | PDF layout and audio |

The assembly layer is the easiest to get wrong: it both cites variables and defines structure, so pitch and layout problems get mixed there. Checking it for a stray brace before each compile saves more time than repeated recompilation.

## Actionable steps

1. Start with a minimal single-staff file: version declaration, one music variable, one staff, one output block; add to it only after it compiles.
2. Extract a recurring phrase into a variable and cite it in at least two places; change it once and confirm both change.
3. Put a bar line at the end of every measure so the compiler checks durations against the metre.
4. Bind lyrics to a named voice with lyricsto and check that the syllable count matches the notes.
5. Read error line numbers in order; fix the earliest error first and recompile rather than changing several things at once.
6. Pull key, tempo and title out as parameters and generate two parts from one template, confirming only the parameters differ.
7. Export score and parts and compare page numbers, clefs and transposition marks page by page.

## Passing the compiler

Run lilypond on the file and you get a PDF plus a log. The most useful lines are bar checks: place a bar line at every measure and a duration that disagrees with the metre is reported with a line number. Undefined variables, ledger lines far outside the staff and missing fonts surface in the same place. Before a version upgrade, run convert-ly over the syntax, then compare output passage by passage rather than converting everything at once.

Read the log in order: one mistake often triggers a string of later errors, so fixing the earliest makes most of them disappear. Missing fonts and stray ledger lines are layout issues unrelated to syntax and can wait. convert-ly changes syntax, not taste, so it only guarantees the file still compiles; you still need to look at every page for drift.

## Parts and batches

Score and parts can come from one source: tag each passage, keep only the staves a player needs at export. Clefs, transposition and page turns in parts need their own settings; the score layout will not adapt for them. For batch work, pull key, tempo and title out as parameters and leave structure in the template. When something breaks, check the parameter table before the template.

The classic batch failure is one wrong value in the parameter table corrupting dozens of parts at once. So sample the first and last generated part to confirm titles and keys came from the parameters rather than leftovers from a previous run. Page turns also need separate attention: a break that suits the score may cut a line in the middle of a phrase in a single-staff part.

## Concrete cases

mutopia-000042 is a chorale whose three music tracks still carry the word \new in their names, a direct view of how text staves become MIDI tracks; its three music tracks plus one lyric track show how the assembly layer decides track names. mutopia-001435 is Erlkönig, where the voice and the two piano staves occupy separate tracks named up and down from one staff group — a clear example of a group splitting into several tracks.

mutopia-000497 is Beethoven's Fifth, first movement, with twelve tracks named one through twelve, each wind, horn and string line kept apart; it shows the scale of assembly in a large score. All three have real library IDs and can be checked by ID; they display the track structure produced by text staves, not playable arrangements.

## What to listen for

```audiolab
{"type": "instrument", "gm": "Church Organ", "synth": "reed", "phrase": ["C4", "E4", "G4", "E4", "C4", "E4", "G4", "E4"], "label": "One passage stored as a variable, repeated note for note", "label_en": "One passage stored as a variable, repeated note for note", "hint": "Hear whether the second pass matches the first, then count the copying a GUI would need", "hint_en": "Hear whether the second pass matches the first, then count the copying a GUI would need"}
```

Hear whether the second pass matches the first, then count the copying a GUI would need. This synthesized demo only builds the feeling of variable repetition; exported MIDI carries slurs and dynamics poorly, so it is no performance reference. To verify that a repeat is truly identical, look at the citations in the source and the exported track data.

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Compiler reports an error line | Earliest error line, unmatched braces | Fix the first error, then recompile |
| Measure duration disagrees with metre | Missing bar line, miscalculated durations | Add the bar line, check each measure |
| Variable reported undefined | Spelling at the citation, definition present? | Unify names, define before citing |
| Lyrics do not line up | Syllable count, melisma use | Split syllables or add melisma marks |
| Part transposition wrong | Transposition set separately for the part? | Set it in the part block, sample first and last pages |
| Layout breaks after a version upgrade | Stacked override parameters | Use convert-ly, compare page by page, delete excess overrides |

## Where it breaks

Layout is algorithmic. Special spacing needs override after override, and a tall stack of overrides is brittle across versions. A large score takes time to compile, and one pitch change rebuilds the whole file. Collaborators who read music but not code cannot edit directly. Microtones, graphic scores and some regional systems need extra packages or hand drawing. Exported MIDI is a by-product: slurs and dynamic marks survive poorly, so do not treat it as a performance reference.

These limits decide where text notation pays off: pieces with many versions, much reuse and large batches benefit most, while one-off pages that depend on special layout may not. Building the limit into the workflow — collaborators submit change lists and one person edits the source — is more realistic than expecting everyone to learn the syntax.

## Exercises and acceptance criteria

Run three exercises. First, write a file with a four-measure variable cited in two places, change one note, and confirm both places change and the page reflows correctly. Second, deliberately omit a bar line, locate and fix it by the log's line number, and note how far the reported line is from the real problem. Third, export two parts from one template differing only in key, and sample titles, clefs and page numbers.

The acceptance criteria are these: you can say what each of the four layers is responsible for and why a pitch change should not disturb spacing; you can locate common syntax errors by line number; and you can decide whether to check the parameter table or the template first when a part's transposition is wrong or a version upgrade scrambles the layout. Reach that point and text notation stops being invisible typesetting and becomes a verifiable data flow.
:::
