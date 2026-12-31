---
id: scoring-workflow
site: prod
cat: A9
title: 配乐工作流程
title_en: The Scoring Workflow
summary: 读本、spotting、写 cue、录音与混录，配乐靠流程管理而不是等灵感。
summary_en: Script, spotting, cues, sessions and the mix: scoring runs on process rather than waiting for inspiration.
level: core
tags: [配乐流程, 读本, 时码, 录音, 交付]
tags_en: [scoring workflow, spotting, timecode, recording, delivery]
alias: [配乐流程, 配乐工作流, scoring workflow, spotting]
links:
  - "[[glossary:cue]]"
  - "[[glossary:score]]"
  - "[[glossary:daw]]"
instances:
  - pdmx-000027 | 柴可夫斯基《胡桃夹子》全剧，按场次编号的舞曲可看作一套完整 cue 表
  - pdmx-001192 | 格里格《培尔·金特》戏剧配乐，前奏、间奏与舞曲各有明确功能
  - pdmx-000092 | 门德尔松《仲夏夜之梦》配乐，序曲与场景曲的次序对应戏剧结构
sources:
  - Davis, Richard，Complete Guide to Film Scoring（Berklee Press）— 从 spotting 到录音的流程核对，未引用
  - Kalinak, Kathryn，Film Music — A Very Short Introduction（Oxford University Press）— 配乐制作环节核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能读一份剧本或分镜，知道时码是什么，也在 DAW 里把音乐对齐过画面。不需要先做过大片，但要先接受一个前提：配乐看起来是作曲，实际更像一条生产线，每一步都有交付物。读完你应该能说清读本、spotting、写 cue、做 mockup、录音与混录各自解决什么问题、为什么一条 cue 只解决一个问题、为什么长度跟着画面而不是乐段，并能用可核查的判断确定一条 cue 是否完成。你还要知道，这里的八小节钢琴短句只演示进入与收住，不能代替实际试映中的修改。

## 问题

导演不会等你慢慢找灵感。片子锁剪之后，配乐要在固定窗口内完成，还要通过试映修改。没有流程，改动会层层返工，最后连主题都被改散。

问题的根源是配乐不是孤立作品，而是依附在画面上的服务。锁剪之后时间窗口固定，试映之后还会提出修改；如果每一条 cue 都靠临时决定，改动就会层层返工：改一个进入点，前后 cue 的连接都要重做；改一次配器，已经录好的声部要重录。最后连主题都被改散，因为谁都在改音符，没人守住整体。流程不是创作的对立面，它把时间留给真正需要判断的地方。

## 流程

先读本并与导演过一遍 spotting，标出需要音乐与需要安静的位置。每个 spot 写成一条 cue，注明起止时码、情绪、配器与参考。写完先做 mockup 给剪辑试用，确认后再进录音棚。录音按 cue 分批，混录时把音乐压到对白之下，最后交付分轨与不同版本。

流程的每一步都有明确交付物：读本之后要能说出故事的情绪线与关键场景；spotting 之后要有一张表，标出哪里需要音乐、哪里需要安静、哪里只能用环境声；每条 cue 要写清起止时码、情绪、配器与参考，让人一看就知道要解决什么；mockup 是给剪辑试用的临时版本，确认之后才进录音棚；录音按 cue 分批，便于控制时间与返工范围；混录把音乐压到对白之下，最后交付分轨与不同版本。顺序不能随意跳：没有 spotting 就写 cue，容易写出用不上的音乐；没有 mockup 就录音，试听阶段的修改会变成昂贵的重录。

## 做法与判断

每条 cue 只解决一个问题，长度跟着画面而不是跟着乐段。给修改留出版本号与备用段落。判断一条 cue 是否完成，看它进入与退出是否自然，而不是看它单独播放时是否完整。

这条判断是整个流程的核心。一条 cue 承担一个任务：建立地点、推进情绪、连接两场、或者收住一段。想让一条 cue 同时做三件事，结果往往是哪件都没做好。长度由画面决定，一个镜头多长就写多长，不要为了凑一个乐段而拖长；该短的地方八小节就够。给修改留出版本号与备用段落，因为导演最常改的不是音符，而是进入点与长度。判断完成与否，不是看它单独播放时是否像一首完整的曲子，而是看它进入与退出是否自然——能不能在画面需要时进来，在画面不需要时退出。

## 听什么

听《胡桃夹子》里各段舞曲如何按场次切换，听《培尔·金特》前奏怎样在几小节内建立地点，听《仲夏夜之梦》序曲怎样把全剧材料先摆出来。演示用钢琴弹一条八小节的短 cue，注意它如何起、如何收。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","B4","A4","G4","E4","C4"],"label":"一条八小节的短 cue","label_en":"A short eight-bar cue","hint":"听它怎样在最后一小节收住，为下一场留出进入点","hint_en":"Hear it close in the last bar and leave room for the next scene"}
```

听它怎样在最后一小节收住，为下一场留出进入点。听辨要对应三条具体线索：舞曲按场次切换时，注意音乐如何为画面让位；前奏建立地点时，注意几小节内如何定下情绪；序曲摆出全剧材料时，注意主题如何先出现。这条八小节短句只演示进入与收住，不涉及试映修改，不能代替实际项目中根据导演意见调整进入点与长度的过程。

## 常见误解

流程不是创作的对立面，它把时间留给真正需要判断的地方。demo 通过也不等于配乐完成，录音与混录会改变平衡。另一点，导演要改的常常不是音符，而是进入点与长度。

把流程当成束缚，往往是因为把每一步都当成额外文书工作。实际上每一步都在替后面的自己省时间：spotting 决定写什么，cue 表决定写成什么样，mockup 决定要不要进棚。demo 通过只说明音乐方向对，录音与混录会改变平衡，真乐器与样品的音色也会改变声部关系，所以 demo 不是完成品。导演提出修改时，最常说的是早一点进来、晚一点出去、短一点，而不是某个音不对；把注意力放在音符上，容易改错地方。

```image
{"src":"assets/images/prod-scoring-workflow.svg","alt":"配乐工作流程的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Scoring Workflow: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 读本并标出故事的情绪线与关键场景，和导演过一遍 spotting，列出需要音乐与需要安静的位置。
2. 把每个 spot 写成一条 cue，注明起止时码、情绪、配器与参考，每条只解决一个问题。
3. 先做 mockup 给剪辑试用，确认进入点、长度与情绪后再安排录音。
4. 按 cue 分批录音，每批保存版本号与备用段落，方便试映后修改。
5. 混录时把音乐压到对白之下，检查进入与退出是否自然，再交付分轨与不同版本。
6. 每次修改都记录改了进入点、长度还是音符，把结论限定在本项目，不推广为通用规则。

## 具体案例

场景一：导演说某段音乐进得太早。先查 cue 表上的起始时码与画面事件是否对齐，再听进入点是否抢在画面之前；改进入点而不是改音符，并保存一个新版本。

场景二：试映后要求把一条 cue 缩短两小节。先看原 cue 的退出是否落在乐句中间，再把收束移到新的终点；若备用段落里有更短的收法，优先取用。

场景三：mockup 通过但录音后平衡全变。真乐器的动态与音色改变了声部关系，回到混录阶段重新安排平衡，不要急着改谱；把这一版与 demo 逐段对照，找出变化最大的段落。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 音乐抢在画面之前进来 | cue 起始时码 | 进入点没对齐画面事件 | 改进入点并保存新版本 |
| 音乐退出很突然 | 退出点是否落在乐句中间 | 长度跟着乐段而不是画面 | 把收束移到新终点，或用备用短段落 |
| 一条 cue 听起来什么都想说 | 是否承担多个任务 | 想同时建立地点、推进情绪、连接场景 | 拆成两条，每条只解决一个问题 |
| demo 通过但录音后不平衡 | 真乐器与样品的差异 | 把 demo 当成完成品 | 回到混录重新平衡，逐段对照 |
| 试映修改层层返工 | 是否留了版本号与备用段落 | 每次都在上一版上覆盖 | 另存新版本，改进入点时保留旧版 |
| 主题被改散 | 是否有人守住整体 | 谁都在改音符 | 把修改集中到进入点与长度，必要时回到 cue 表 |

排查顺序是：先确认进入点与长度，再看一条 cue 是否只解决一个问题，然后才讨论音符与配器。进入点错了，改音符不会让音乐更贴合画面。

## 练习与验收标准

练习一：给一段短片做 spotting 表，列出至少三条 cue 的起止时码、情绪与配器。验收标准是每条 cue 只写一件事，且安静的位置也被明确标出。

练习二：写一条八小节短 cue，分别用完整收束与提前两小节收住两个版本。验收标准是你能说明导演改长度时该改退出点而不是音符，并让两版都自然进出。

练习三：把一条 mockup 与录音后的版本逐段对照，记录平衡变化最大的段落。验收标准是你能说明 demo 不等于完成品，并指出混录阶段具体改了什么。

完成这三步后，面对一次配乐任务你应该先读本与 spotting、再写 cue、最后才进棚。如果第一反应是先写一段好听的旋律，回到排查表从进入点那一行重新开始。

## 相关条目

进一步对照：[[glossary:cue]]、[[glossary:score]]、[[glossary:daw]]。
:::

::: en

```image
{"src":"assets/images/prod-scoring-workflow-en.svg","alt":"配乐工作流程的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Scoring Workflow: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can read a script or storyboard, know what timecode is, and have aligned music to picture in a DAW. You do not need a feature film behind you, but you must accept one premise: scoring looks like composing but behaves like a production line, with a deliverable at each stage. By the end you should explain what script reading, spotting, cue writing, mockups, recording and mixing each solve, why one cue solves one problem, why length follows picture rather than musical form, and how to judge a cue finished by checkable means. You should also know that the eight-bar piano cue only demonstrates entering and closing, not the revisions of a real test screening.

## The problem

A director will not wait while you look for inspiration. Once the cut is locked, the score must be finished inside a fixed window and revised after test screenings. Without a process, each change causes another round of rework until the themes come apart.

The root is that a score is not a standalone work but a service attached to picture. After picture lock the window is fixed, and test screenings bring revisions; if every cue is decided ad hoc, changes cascade. Move one entrance and the connections to neighbouring cues must be rebuilt; change an orchestration and recorded parts must be redone. In the end even the themes come apart, because everyone edited notes and nobody guarded the whole. Process is not the enemy of creation; it protects time for judgement.

## The workflow

Read the script and go through spotting with the director, marking where music is needed and where silence is. Turn each spot into a cue with start and end timecode, mood, instrumentation and references. Build a mockup, confirm it, then book the session. Record cue by cue, mix under dialogue, and deliver stems and alternates.

Each stage has a deliverable: after reading you should describe the emotional line and key scenes; after spotting you need a table marking where music, silence or only ambience belongs; each cue states start and end timecode, mood, instrumentation and a reference so a reader knows what it solves; the mockup is a temporary version for the editor, confirmed before the studio is booked; recording happens cue by cue to control time and rework; mixing places music under dialogue, and final delivery includes stems and alternates. Skipping steps is costly: writing cues without spotting produces music nobody needs, and recording without a mockup turns early revisions into expensive retakes.

## Practice and judgement

One cue should solve one problem, and its length follows the picture, not a musical form. Keep version numbers and alternates for revisions. A cue is finished when its entrance and exit feel natural, not when it sounds complete alone.

This is the core judgement. A cue has one task: establish a place, advance an emotion, bridge two scenes or close a section. Asking it to do three things usually means none is done well. Length follows the picture; keep a shot as long as the shot, and do not stretch to complete a musical period, since eight bars are enough where they are enough. Keep version numbers and alternates because directors most often change the entrance and length rather than the notes. A cue is finished when it enters and exits naturally, not when it sounds like a complete piece in isolation.

## What to listen for

Hear The Nutcracker's dances change scene by scene, the Peer Gynt prelude establish a place in a few bars, and the Midsummer overture lay out the play's material. The demo is an eight-bar piano cue; notice how it starts and closes.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "B4", "A4", "G4", "E4", "C4"], "label": "A short eight-bar cue", "label_en": "A short eight-bar cue", "hint": "听它怎样在最后一小节收住，为下一场留出进入点", "hint_en": "Hear it close in the last bar and leave room for the next scene"}
```

Hear it close in the last bar and leave room for the next scene. Listen for three concrete threads: how dances yield to the picture as scenes change, how a prelude fixes a place within a few bars, and how an overture presents themes before the action. This eight-bar phrase only demonstrates entering and closing; it does not include test-screening revisions and cannot replace adjusting entrances and lengths against a director's notes.

## Common misunderstandings

Process is not the enemy of creation; it protects time for judgement. A passed demo is not a finished score, since recording and mixing change the balance. Directors usually want the entrance and length changed, not notes.

Treating process as a constraint usually comes from seeing each stage as extra paperwork. In fact each stage saves time later: spotting decides what to write, the cue table decides how to write it, and the mockup decides whether to book the studio. A passed demo only confirms direction; recording and mixing change the balance, and real instruments alter part relationships, so a demo is not the finished score. When directors ask for changes, they most often want music to come in earlier, leave later or be shorter, not a different note; focusing on notes means changing the wrong thing.

## Actionable steps

1. Read the script and mark its emotional line and key scenes, then go through spotting with the director to list where music and silence belong.
2. Turn each spot into a cue with start and end timecode, mood, instrumentation and reference, each solving one problem.
3. Build a mockup for the editor and confirm entrance, length and mood before booking the session.
4. Record cue by cue, saving version numbers and alternates for each batch so test screenings can be handled.
5. Mix under dialogue, checking that entrances and exits feel natural, then deliver stems and alternates.
6. Record whether each revision changed entrance, length or notes, and limit conclusions to this project rather than generalising.

## A concrete case

Case one: the director says a passage comes in too early. Check the cue's start timecode against the picture event and listen for music arriving before the image; move the entrance and save a new version rather than editing notes.

Case two: a test screening asks for a cue two bars shorter. See whether the original exit falls in the middle of a phrase, move the cadence to the new end, and prefer a shorter alternate if one exists.

Case three: a mockup passes but the recorded balance changes completely. Real instruments altered dynamics and tone, so return to mixing rather than rewriting; compare with the demo section by section and find the largest changes.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Music arrives before the picture | Cue start timecode | Entrance not aligned to the picture event | Move the entrance and save a new version |
| The exit feels abrupt | Whether the exit cuts a phrase | Length followed form instead of picture | Move the cadence to the new end or use a shorter alternate |
| A cue seems to say everything | Whether it carries one task | Establishing place, advancing emotion and bridging at once | Split into two cues, one problem each |
| A passed demo fails after recording | Instrument versus sample differences | Treating the demo as finished | Rebalance in mixing and compare section by section |
| Revisions cascade | Version numbers and alternates | Overwriting the previous version | Save a new version and keep the old one when changing entrances |
| The theme comes apart | Whether anyone guarded the whole | Everyone editing notes | Focus changes on entrance and length and return to the cue table |

Check entrance and length first, then whether a cue solves one problem, and only then notes and orchestration. When the entrance is wrong, changing notes does not bring music closer to picture.

## Exercises and acceptance

Exercise one: spot a short sequence and list at least three cues with start and end timecode, mood and instrumentation. You pass when each cue states one task and the silent positions are marked explicitly.

Exercise two: write an eight-bar cue with a full close and a version closing two bars earlier. You pass when you can say a length change means moving the exit rather than the notes, and both versions enter and exit naturally.

Exercise three: compare a mockup with the recorded version section by section and note where balance changed most. You pass when you can explain that a demo is not the finished score and name what mixing actually changed.

With these done, a scoring task should first prompt reading and spotting, then cue writing, and only then the studio. If your first move is to write a nice melody, return to the check table and start at the entrance row.

## Related entries

See also: [[glossary:cue]], [[glossary:score]], [[glossary:daw]].
:::
