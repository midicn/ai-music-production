---
id: sample-orchestra-vs-real
site: prod
cat: A3
title: 采样乐队与真乐队
title_en: Sample Orchestra vs Real Players
summary: 采样能对齐和修改，真乐队给的是连奏与呼吸的不可预测。
summary_en: Samples give alignment and revisions; real players give the unpredictability of bowing and breath.
level: core
tags: [配器, 采样, 录音, 预算]
tags_en: [orchestration, samples, recording, budget]
alias: [采样乐队, 真乐队, 采样与实录, sample orchestra, live orchestra]
order: 334
links:
  - "[[glossary:sampler]]"
  - "[[glossary:legato]]"
  - "[[glossary:dynamics]]"
  - "[[instrument:virtual-instruments]]"
  - "[[instrument:violin]]"
instances:
  - pdmx-000065 | 巴赫《第一大提琴组曲》，单声部大提琴，弓速与换弓都露在外面，采样最难遮 | Bach's First Cello Suite, one exposed line where bow speed and changes are hardest to fake
  - musicnet-000097 | 贝多芬《第八弦乐四重奏》第一乐章，四把琴各占一个通道，可听四声部怎样互相让路 | Beethoven's Eighth Quartet, first movement, four channels showing how the parts make room for each other
  - pdmx-000120 | 科普兰《普通人的号角》，铜管齐奏的音头与层次，最考验采样能否站得住 | Copland's Fanfare for the Common Man, where brass attacks and layers test any sample library
sources:
  - Paul Gilreath, The Guide to MIDI Orchestration, 采样乐队的动态层与连奏
  - Andrea Pejrolo and Rich DeRosa, Acoustic and MIDI Orchestration for the Contemporary Composer, Focal Press
  - Vienna Symphonic Library, 乐器文档中的连奏与力度层说明
  - "https://en.wikipedia.org/wiki/Special:Search?search=Sample%20Orchestra%20vs%20Real%20Players · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
只够录一天弦乐时，最该进棚的不是整段配乐，而是采样永远做不像的那几句连奏和弱奏。

## 先看用途：问题决定比例

片子要改十版，还是只交一版；镜头里有没有乐手；音乐是背景还是主角。这些问题决定真录的比例。需要频繁改调的广告，全采样更省；片尾要署上乐手名字的纪录片，真录的那几件乐器就是凭据。先定用途，再谈音色。

用途可以直接换算成三条判据。修改次数越多，采样越占优，因为改一个音不必重新约人；乐手是否在画面里出现，决定了真录是不是必须；音乐是背景还是主角，决定了细节值不值得花钱。三条都指向"少改、露脸、主角"时，真录的比例就该提高。

## 读者前提与学习目标

开始前只需知道采样是把真实乐器的录音按音高与力度分层，播放时按需要取用；真录是请乐手现场演奏。不必先学完整个采样器，只要能分清动态层与连奏过渡是两件事就够。读完应做到四件事：说出用途如何决定真录比例；判断动态层会在哪里露接缝；找出最值得录的声部；把 mockup 当参考而不是标准答案。本节的分工与预算描述是起点和示例，用来建立尺度感，不是固定方案。

## 动态与连奏差在哪：听哪里会断

采样把力度分成层，层与层之间靠交叉淡化。写一个从弱到强的长音，采样会在某个点换层，听感像换了一张录音。真乐队的渐强是连续的，还带着弓速、气息和房间。[[glossary:legato|连奏]]也一样：采样的连奏是预录的过渡音，速度快时会露接缝，慢时会显得太整齐。

动态层的破绽集中在换层点，判断方法是写一个跨越两层的长音，听音色是否在某处突然换了一张。交叉淡化能缓和但不一定消除这个断点。连奏的破绽在速度与整齐度：预录过渡音在快奏时来不及自然衔接，慢奏时又过于均匀，缺少真乐手随乐句微调的呼吸。房间感是第三个差别，真录里乐器与厅堂一起被记录，采样需要靠混响补，补得不好就会与画面空间脱节。

## 哪些声部最值得录：判断可听性

独奏弦乐、木管独奏、铜管渐强、流行弦乐的滑音，这几类最难替代。内声部的长音、打击乐、已经埋在混音里的铺底，用[[glossary:sampler|采样]]通常够。把预算放在能被听见的独奏上，比平均分给每个声部有效。写谱时就要标出哪些句子里有独奏，别等录完再找。

| 方案 | 适合 | 修改成本 | 风险 |
|---|---|---|---|
| 全采样 | 广告、试映、频繁改版 | 低 | 动态层断点、连奏接缝 |
| 独奏真录加采样乐队 | 歌曲、纪录片 | 中 | 真独奏与采样组的房间不匹配 |
| 分组真录加采样补 | 中等预算影视 | 中高 | 编辑点与呼吸对不上 |
| 全真录 | 专辑、院线片 | 高 | 改一个音往往要重新约人 |

这张表是用来判断而不是照抄的：先看修改成本能不能接受，再看风险落在哪里。最容易被听见的独奏优先真录，最不容易被听见的铺底优先采样，中间部分按预算决定。

```image
{"src":"assets/images/prod-sample-orchestra-vs-real.svg","alt":"采样乐队与真乐队的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample Orchestra vs Real Players: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 列出交付条件：修改次数、乐手是否出镜、音乐是背景还是主角。
2. 在总谱上标出所有独奏、弱奏与渐强段落，写出哪几句最怕采样露馅。
3. 对照方案表选出一种组合，说明修改成本与主要风险。
4. 用采样做一版完整 mockup，让乐手听到目标而不只是看到谱。
5. 录音当天先排最难的那八小节，不按谱面顺序走。
6. 把独奏与采样组分开监听，听房间感是否匹配。
7. 对一次渐强做真录与采样的对照，标出层断点出现的位置。
8. 交稿前用同一段素材分别输出全采样与混合版，核对哪种经得起反复修改。

## 预算怎么切

先录最难的八小节，而不是从头录到尾。把独奏、弱奏、渐强单独排时间，齐奏与长音留给采样。真录前用采样做一版完整 mockup，让乐手听到目标，而不是只看到谱。录音当天先排难段，不按谱面顺序走，省下的是反复找感觉的时间。

切口的选择依据是可听性：能被单独听见的句子优先真录，被埋在织体里的部分用采样。时间安排上，难段排在最前面，因为乐手状态与技术准备都最充足；齐奏与长音留在后面或干脆交给采样。mockup 的作用是把目标变成可听的东西，但不要把它当成必须逐音复制的标准。

## mockup 的陷阱

全部对齐到网格、每个音都满力度、渐强画成直线，听起来干净，却没有呼吸。真乐队进来后，指挥会按乐句而不是按格子处理，原来的 mockup 反而成了限制。[[glossary:dynamics|力度]]写得太满，乐手没有余地。把 mockup 当参考，不要当标准答案。

陷阱的本质是把可编辑性误当成音乐性。网格对齐让每个音都准，却抹掉了乐句内部的推拉；满力度让每个音都响，却没有留下渐强的空间；直线的渐强在真乐队那里会被重新塑形。做 mockup 时应当保留力度与时间的余地，让乐手有发挥空间，而不是把他们的动作预先写死。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["D3","A3","D4","F4","A4"],"label":"弦乐组的一条连线","label_en":"A string section line","hint":"先听合成近似，再切到采样，注意音头与尾音哪一处更整齐","hint_en":"Hear the synth first, then the sampled strings, and notice which attack and tail sound too even"}
```

## 具体案例

本页实例给出三种可听的差别。pdmx-000065 是巴赫《第一大提琴组曲》，单声部大提琴的弓速与换弓都露在外面，采样最难遮，适合判断真录是否必要。musicnet-000097 是贝多芬《第八弦乐四重奏》第一乐章，四把琴各占一个通道，可听四声部怎样互相让路，适合核对多少声部值得单独录。pdmx-000120 是科普兰《普通人的号角》，铜管齐奏的音头与层次最考验采样能否站得住，适合听齐奏是否合成一层。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 长音中途像换了录音 | 采样在力度层之间切换 | 换用交叉淡化更细的库，或改用真录 |
| 快奏连奏露出接缝 | 预录过渡音来不及衔接 | 降低速度要求或改用真乐手 |
| 慢奏连奏过于整齐 | 过渡音缺少乐句微调 | 加少量时间摆动或改用真录 |
| 真独奏与采样组不像在一个房间 | 房间感不匹配 | 统一混响或让独奏也进同一个厅 |
| mockup 很干净但真录没有呼吸 | 全对齐网格且满力度 | 留出力度与时间的余地，不要把 mockup 当标准 |
| 改一个音要重新约人 | 选了全真录方案 | 按用途重新评估，考虑独奏真录加采样 |
| 录音当天找不到感觉 | 按谱面顺序从头录 | 先排最难的八小节，再处理其余 |

## 练习与验收标准：判断达标

练习一：在 pdmx-000065 里听弓速与换弓。验收标准是能说明为什么单声部大提琴最难用采样遮，并指出哪些细节必须现场录。

练习二：写一个跨越两个力度层的长音。验收标准是能听出层断点出现的位置，并说明交叉淡化缓和了什么、没有消除什么。

练习三：在 musicnet-000097 里听四声部怎样互相让路。验收标准是能判断哪些声部值得单独录，理由落在可听性而不是乐器名。

练习四：为同一段音乐做全采样与混合两版。验收标准是能说出各适合什么用途，并解释为什么 mockup 只能当参考。
:::

::: en

```image
{"src":"assets/images/prod-sample-orchestra-vs-real-en.svg","alt":"采样乐队与真乐队的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample Orchestra vs Real Players: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Start with the use: the problem sets the ratio

Will the film be revised ten times or delivered once? Are players visible on screen? Is the music background or foreground? Those answers set the ratio of live playing. An advert with constant retiming is cheaper fully sampled; a documentary that credits players earns credibility from the instruments you record. Decide the use before the timbre.

The use converts into three checks. More revisions favour samples, because one changed note need not bring players back. A visible performance makes live playing mandatory. A foreground score justifies spending on detail. When all three point to few changes, visible players and a leading role, the live proportion should rise.

## Prerequisites and learning goals

Before starting, know that sampling stores recordings of a real instrument in pitch and velocity layers, played back on demand, while live recording asks players to perform in the room. You need not learn the whole sampler; separating dynamic layers from legato transitions is enough. By the end you should be able to do four things: say how the use sets the live ratio; judge where a layer break will show; find the parts most worth recording; and treat a mockup as a reference rather than an answer. The divisions and budgets described here are starting points and examples for scale, not fixed plans.

## Where dynamics and legato differ: what the ear catches

Samples split dynamics into layers and crossfade between them. Write a long crescendo and the patch changes layer at some point, so the ear hears a different recording. A real crescendo is continuous and carries bow speed, breath and room. Legato is the same story: sampled legato uses pre-recorded transitions, which show a seam at fast speeds and sound too even at slow ones.

Layer breaks concentrate at the switching point; write a long note crossing two layers and listen for a sudden change of recording. Crossfading softens but may not remove it. Legato breaks show in speed and evenness: pre-recorded transitions cannot join smoothly at fast tempos, and at slow tempos they are too regular, lacking the phrases a player adjusts. Room is the third difference: a live recording captures instrument and hall together, while samples need added reverb, which can detach the sound from the picture's space.

## Which parts are worth recording: judging audibility

Solo strings, solo woodwind, brass swells and pop-string slides are the hardest to replace. Inner sustains, percussion and pads already buried in the mix are usually fine sampled. Spend the budget on solos that will be heard rather than spreading it evenly. Mark those solo phrases in the score instead of looking for them after the session.

| Option | Suits | Revision cost | Risk |
|---|---|---|---|
| All samples | Adverts, previews, frequent cuts | Low | Layer breaks, legato seams |
| Live solos plus sampled band | Songs, documentaries | Medium | Solo and sample room do not match |
| Section sessions plus samples | Mid-budget film | Medium-high | Edit points and breaths misalign |
| Full live orchestra | Albums, cinema releases | High | One changed note means new players |

The table is for judgement rather than copying: first ask whether the revision cost is acceptable, then where the risk falls. Solos that will be heard get live recording first, buried pads get samples first, and the middle follows the budget.

## Executable steps

1. List the delivery conditions: number of revisions, whether players appear on screen, and whether the music is background or foreground.
2. Mark every solo, soft passage and swell in the score and name the phrases samples would spoil.
3. Pick one combination from the table and state its revision cost and main risk.
4. Make a complete sampled mockup so players hear the target rather than only reading it.
5. On the session day, rehearse the hardest eight bars first rather than following the score order.
6. Monitor the live solo and the sampled section separately and check whether the rooms match.
7. Compare one crescendo live and sampled, marking where the layer break appears.
8. Before delivery, render an all-sample and a mixed version of the same passage and check which survives repeated changes.

## Splitting the budget

Record the hardest eight bars first, not the piece from beginning to end. Schedule solos, soft passages and swells separately, and leave tuttis and sustains to samples. Before the session, make a complete sampled mockup so the players hear the target rather than only reading it. Start the day with the hardest passages instead of running the score in order, and save the time normally spent finding the feel.

The cut follows audibility: phrases that can be heard alone get live players, parts buried in the texture get samples, and the middle follows budget. In scheduling, the hard passages come first because the players are freshest; tuttis and sustains come later or go to samples. The mockup turns the target into something audible, but it is not a score to copy note for note.

## The mockup trap

Everything on the grid, every note at full velocity, every crescendo drawn as a straight line: it sounds clean and has no breath. When the players arrive, the conductor shapes phrases rather than bars, and the mockup becomes a limit instead of a guide. Dynamics written at full tilt leave no room. Treat the mockup as a reference, not as the answer.

The trap is mistaking editability for musicality. Grid alignment makes every note accurate but removes the push and pull inside a phrase; full velocity makes every note loud but leaves no room to grow; a straight crescendo will be reshaped by real players. Leave room in dynamics and timing so players can respond rather than having their gestures written out in advance.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["D3", "A3", "D4", "F4", "A4"], "label": "A string section line", "label_en": "A string section line", "hint": "Hear the synth first, then the sampled strings, and notice which attack and tail sound too even", "hint_en": "Hear the synth first, then the sampled strings, and notice which attack and tail sound too even"}
```

## A concrete case

The instances give three audible differences. pdmx-000065, Bach's First Cello Suite, exposes bow speed and changes on one line, the hardest thing to fake with samples, making it a test of whether live recording is needed. musicnet-000097, the first movement of Beethoven's Eighth Quartet, gives four parts four channels, showing how many parts are worth recording separately. pdmx-000120, Copland's Fanfare for the Common Man, tests whether brass attacks and layers stand up in a sample library. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| A long note seems to switch recordings | The sample crossed a velocity layer | Use a library with finer crossfades or record it live |
| Fast legato shows a seam | Pre-recorded transitions cannot join in time | Lower the speed requirement or use live players |
| Slow legato sounds too even | Transitions lack phrase-level adjustment | Add slight timing variation or record it live |
| A live solo and the sampled section sound like different rooms | Room mismatch | Unify the reverb or record the solo in the same hall |
| The mockup is clean but the live take has no breath | Everything on the grid at full velocity | Leave room in dynamics and timing instead of treating the mockup as the answer |
| One changed note means new players | Full live orchestra was chosen | Reassess against the use and consider live solos plus samples |
| The players cannot find the feel on the day | The session followed the score order | Rehearse the hardest eight bars first |

## Exercises and acceptance criteria: judging the result

Exercise one: listen to bow speed and bow changes in pdmx-000065. The acceptance criterion is saying why an exposed cello line is hardest to fake with samples and which details must be recorded live.

Exercise two: write a long note crossing two velocity layers. The acceptance criterion is locating the break by ear and saying what crossfading softened and what it did not.

Exercise three: hear how four parts make room for each other in musicnet-000097. The acceptance criterion is judging which parts merit separate recording, with reasons based on audibility rather than instrument names.

Exercise four: render an all-sample and a mixed version of one passage. The acceptance criterion is saying which use each suits and explaining why a mockup can only be a reference.
:::
