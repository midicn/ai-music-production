---
id: "course-l16-capstone"
site: "ai"
cat: "COURSE"
title: "第 16 课 · 实战工作流（毕业项目）"
title_en: "Lesson 16 · Real-World Workflow (Capstone)"
summary: "毕业项目：把整门课 16 课所学合起来，独立走通需求到交付全流程。"
summary_en: "Capstone: combine all 16 lessons to independently run the brief-to-delivery flow."
level: "page"
tags: ["课程", "实战", "毕业项目", "工作流", "交付"]
tags_en: ["course", "practice", "capstone", "workflow", "delivery"]
alias: ["实战工作流", "毕业项目", "course l16"]
order: 16
links: []
sources:
  - https://ai.midicn.com/work-30s-ad/
  - https://ai.midicn.com/project-client-revision-system/
updated: 2027-01-02
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
content_type: article
---

::: zh
这是最后一课，也是毕业项目。前面 15 课你学了路线、选型、模型、提示词、迭代、结构、导入、混音、人声音效、母带、权利、合同、评估交付。这一课把它们**合起来走通一遍**：独立做一个真实任务，从需求到交付。核心观念：**这门课教你的不是某个工具，是一套可迁移的工作方式。**

## 这节课你将完成

- 选一个实战任务（广告/游戏/短片三选一），写清交付物与验收口径。
- 走通六步全流程：选任务 → 冻结验收 → 生成迭代 → 混音母带 → 权利核验 → 交付归档。
- 产出一版可交付成品 + 一份完整记录。
- 达到毕业标准：每一步可回溯，三年后还能重剪、授权与举证。

## 毕业项目全流程

```image
{"src":"assets/images/course-l16-capstone.svg","alt":"毕业项目全流程：选实战任务、冻结验收、生成与迭代、混音母带、权利核验、交付归档，六步走通。","alt_en":"Capstone flow: pick a real task, freeze acceptance, generate and iterate, mix and master, verify rights, deliver and archive — six steps.","caption":"自绘示意图：把整门课走通一遍。","caption_en":"Original diagram: run the whole course end to end.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① 选实战任务**：广告、游戏、短片三选一。写清交付物与验收口径——这是第 2 课的五步选型法的起点。

**② 冻结验收**：定「合格」标准（时长/格式/用途）。先定再动手，这是第 4 课的核心习惯。

**③ 生成与迭代**：用第 5 课八层提示写需求，第 7 课单变量迭代，第 8 课分段守结构。

**④ 混音母带**：第 10 课分轨五步混，第 11 课人声音效过三关，第 12 课响度对齐母带。

**⑤ 权利核验**：第 13 课六个风险点过一遍，第 14 课署名披露写清。未知项补证据，不能默认通过。

**⑥ 交付归档**：第 15 课清单交付、版本归档、过程记录。

**六步各留一个产出物**，毕业记录就是这六样（示例任务：30 秒咖啡品牌广告配乐）：

> ① 任务单：交付物 = 30 秒 WAV + 分轨 + 工程，用途 = 线上投放 → 一页纸验收口径
> ② 验收冻结记录：时长 30±1 秒、-14 LUFS、无人声 → 冻结的合格标准
> ③ 迭代记录表：提示词 v1-v3、种子号、每版改动与去留 → 一张表
> ④ 混音母带记录：五步顺序各自动了什么 → 简短日志
> ⑤ 权利核验表：六项证据 + 平台商用档截图 → 第 13 课那张表
> ⑥ 交付包：成品/分轨/工程 + 交付清单（第 15 课那份）→ 一个 zip
>
> 六样齐了，「每一步可回溯」就不是口号，是抽屉里六个文件。

## 三个方向，各自的坑

毕业项目三选一，每个方向的验收重点不一样，别用同一把尺子量：

- **广告**：前两秒必须抓人，还要能剪出 15 秒、6 秒的短版——交付时就按「主版 + 剪版」一起给。
- **短片 / 影视**：音乐要给对白让路，能量不能抢台词；接缝要藏在情绪转折处，观众不该察觉。
- **游戏**：这是最容易翻车的方向——音乐不是一条固定轨道，而是要**跟着玩家行为变**。你得做**自适应音乐**（分层、状态切换），保证**循环接缝**听不出断点，还要守住**运行时预算**（文件别太大、内存别超）。交付前过一遍[游戏音频交付表](../game-audio-handoff-sheet/)，循环和状态转移对照[游戏循环接缝审计](../game-loop-seam-audit/)自查。具体做法见[自适应音乐](../adaptive-music-with-ai/)与[游戏音频运行时预算](../game-audio-runtime-budget/)。

选游戏方向的同学，别只交「一首好听的歌」——要交「能在游戏里跑起来的一套音乐系统」。

## 毕业标准

**一版可交付成品 + 一份完整记录**。交付物达标，且每一步可回溯：提示词、种子、候选、修改动作、权利结论、核验日都留了记录。能做到「三年后还能重剪、授权与举证」，才算真正跑通了整门课。

## 动手：毕业作业

下面这个练习是毕业项目的最小启动单元。选一个方向（广告/游戏/短片），用一句话写清你的交付物与验收口径。这就是你的项目起点——后面六步都围绕它展开。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":108,"label":"项目启动示意：稳定拍点供任务起步","label_en":"Project start sketch: steady beat to launch the task","hint":"浏览器合成示意；毕业作业请选一个实战方向，写清交付物与验收口径，再走六步全流程。","hint_en":"A browser-synthesized sketch; for the capstone, pick a real-world direction, write the deliverable and acceptance criteria, then run the six-step flow."}
```

## 这门课教你的核心

**工具会换，任务链、判据和证据链不会换。** 带着这套方式，任何新模型你都能快速上手。这就是「从零起步」真正给你的东西——不是记住几个工具的名字，而是建立一套可迁移的工作方式。

## 常见误区

- **「毕业项目要追求惊艳。」** —— 目标是跑通流程、建立可验证的习惯，不是惊艳。
- **「做完交付物就行，记录可省。」** —— 每一步可回溯才是毕业标准；记录是三年后还能举证的前提。
- **「学完课就忘，下次还用老工具。」** —— 工具会换，方式不换；用这套方式快速上手任何新模型。

## 深入阅读

- [三十秒广告](../work-30s-ad/) —— 广告音乐要在两秒内抓住人，还要能剪成十五秒和六秒。
- [客户改稿与版本管理](../project-client-revision-system/) —— 每轮改稿锁定为可回退版本，确认只认书面签收。
- [作品集长期维护](../project-portfolio-maintenance/) —— 作品集不是陈列柜，是一套能持续核验权利与可重开性的档案。
- [候选验收闸门](../project-evaluation-gate/) —— 把四维打分变成可复核的交付闸门。
- [做一集有声书](../work-audiobook/) —— 长文本先分章，角色与气口决定听众能不能跟下去。
- [礼拜与教会活动配乐](../work-church-service/) —— 按流程排歌，调性照顾会众，版权分现场与录制两条线。
- [给客户交付](../work-deliver-client/) —— 交付是一份可核对的清单，不是一条 mp3。
- [游戏循环](../work-game-loop/) —— 循环点、分层与状态切换，比音乐本身更容易出问题。
- [做游戏预告片](../work-game-trailer/) —— 先标 hit point 再写音乐，版本与授权一起交。
- [品牌音效](../work-jingle/) —— 三到五秒要能记住，还要在手机外放上站得住。
- [多语言版本](../work-language-version/) —— 共用一版伴奏，按音节改写歌词，逐语言过母语者。
- [直播配乐与音效](../work-live-stream/) —— 循环要能一直转，触发要短，版权要覆盖直播与回放。
- [长时氛围](../work-meditation/) —— 二十分钟不出现事件，循环接缝与授权才是难点。
- [播客片头](../work-podcast-intro/) —— 片头是每周复用的模板，人声清楚比音乐好听更重要。
- [采样再创作](../work-sample-flip/) —— 先查许可再切片，采样包与老唱片是两套规则。
- [短片配乐](../work-short-film/) —— 先有 cue 表再写音乐，留白与对白位置决定成败。
- [婚礼视频配乐](../work-wedding-video/) —— 情绪曲线先于曲子，授权与版本决定能不能交付。
- [瑜伽课音乐](../work-yoga-class/) —— 一节课六十分钟不出现突发事件，音量比曲子重要。
- [影视 cue 选型](../choose-for-film-cue/) —— 画面先定落点，工具只决定你用什么去填这几个落点。。
- [游戏音频选型](../choose-for-game/) —— 循环、分层与运行时，决定游戏音频路线的是这三件事。。
- [影视配乐](../ai-for-film-scoring/) —— AI 能出 temp 和短 cue，长片的结构与主题仍要人来写。
- [游戏音频](../ai-for-game-audio/) —— 游戏要的是可循环可触发的资产，不是一首完整的曲子。
- [游戏状态切换表](../game-state-transition-map/) —— 用状态与切换条件表，让音频在玩法状态间可预测地切换。。
- [游戏预告片音乐](../game-trailer-ai/) —— 预告片按 hit point 写，三段式只是骨架，留白才是力气。
- [预告片音乐](../trailer-music-ai/) —— 预告片靠留白和落点，生成素材要按 hit point 重剪。
- [同步与 cue 剪辑](../sync-and-cue-editing/) —— 切点要落在乐句收尾，不要切在重音和混响里。。
- [竖屏视频配乐](../vertical-video-scoring/) —— 竖屏先争三秒，字幕占掉下半屏，音乐只能在缝里做功。
- [短视频音乐](../music-for-short-form/) —— 前两秒没有钩子就没有后面，结构还要能循环。
- [影视音频交付格式](../reference-film-formats/) —— 按用途对照成品、分轨、工程与归档格式，先问清对方要做什么再导出。。
- [游戏循环格式对照](../reference-game-loop-formats/) —— 对照循环、分层与状态切换等运行时音频形态的判据与适用边界。。
- [互动对白与音乐](../interactive-dialogue/) —— 对白在说，音乐就得让；状态切换要落在设计好的接缝上。。
- [交互分层](../interactive-layers/) —— 引擎要的是能单独成立、能随时开关的分层文件。。
- [纪录片配乐](../documentary-scoring/) —— 纪录片音乐要能铺十分钟，也要在采访开口时立刻消失。
- [配乐时间表：把画面事件写成音乐任务](../cue-sheet-template/) —— 按时间码记录对白、转场与音乐进入退出，区分音乐需求表和版权cue s…。
- [评测的四种权衡](../concept-evaluation-tradeoffs/) —— 评测每次都在取舍，写清代价才能让结论可复核。。
- [候选试听记录表：从多版里选定一版](../generation-review-sheet/) —— 用文件标识、具体时间点和修改动作记录候选，减少只凭第一印象选曲。。
- [API 成本与返工控制](../project-api-cost-control/) —— 把返工和八类成本记进同一本账，交付前可复算。
- [一个关卡的音频层](../project-game-level-audio/) —— 把循环、分层与状态切换做成引擎里可复验的九件资产。
- [本地批量生成流水线](../project-local-batch-pipeline/) —— 本地批量流水线：任务协议、可替换节点、版本缓存与可复核交付。
- [MIDI 编曲交付](../project-midi-arrangement/) —— 把六十四小节编曲做成可编辑可复核的交付包。
- [提示词版本管理](../project-prompt-versioning/) —— 让每条候选都能回溯到确切的提示词版本。
- [从想法到母带](../workflow-from-idea-to-master/) —— 每个制作阶段保留明确产物与检查点，按问题类型回到合适步骤。。
- [API 任务单](../api-task-schema/) —— 把一次生成写成可追踪任务：输入、鉴权、队列、重试、缓存、输出与权利。。
- [样本生成](../sample-generation/) —— 生成 one-shot 和 loop 之后，长度、音高、尾巴和权利都…。
- [让采样听起来真实](../sample-realism/) —— 采样假在三处，每次一样、力度一样、连奏一样。
- [本地模型硬件预算](../local-model-hardware-budget/) —— 把显存、磁盘、算力、电力和运维放进同一周期，再与云服务成本对照。。
- [何时不该用 AI](../when-not-to-use-ai/) —— 用六道闸门判断何时该换工具。
- [能力边界判别实验](../lab-capability-boundary/) —— 固定交付物，一次只改一条边界条件，用导出证据判断该不该走生成路线。。
- [成本与返工估算](../lab-cost-rework/) —— 用固定任务跑成本与返工估算，一次只改一项，核对金额与积分。。
- [Cue 落点对齐实测](../lab-cue-hit-alignment/) —— 按帧测量音乐峰值与画面事件的差，再逐点复测剪版。。
- [循环接缝二十遍验](../lab-loop-seam-20/) —— 连续播放二十遍，用遍数与时间点记录接缝是否稳定可听。。
- [响度对齐实测](../lab-loudness-match/) —— 先对齐综合响度与真峰值，再判断剩余差异是否来自响度。。
- [模型选型对照实验](../lab-model-selection/) —— 同一任务协议下一次只换一个候选，用记录表而不是名字比较模型。。
- [参考音频 A/B 对照](../lab-reference-audio-ab/) —— 固定提示与种子，只改参考音频，判断它到底改变了什么。。
- [改稿成本核算实验](../lab-revision-cost/) —— 固定已验收版本，一次只改一处改稿项，把显性与隐性成本记在同一张表。。
- [单项目权利核验](../lab-rights-check-one-project/) —— 用单项目样本跑一遍权利核验，记录证据、未知与阻断项。。
- [种子复现实测](../lab-seed-repeatability/) —— 固定种子与参数重复生成，核对差异来源，区分随机性与版本变化。。
- [分轨相加核对](../lab-stem-sum-check/) —— 用相加残差检验分轨是否齐全、对齐且未被错误处理。。
- [人声清晰度实测](../lab-vocal-intelligibility/) —— 去标识、等响度后让独立听者转写歌词，定位听不清的原因。。
- [API 流水线](../tool-ai-api-pipeline/) —— 把生成接进批量流程，省的是重复劳动，欠的是版本、成本与可复现。。
- [有声书工具](../tool-ai-audiobook/) —— 有声书的难点不在音色，而在几十万字的读音一致与章节交付。。
- [游戏中间件里的 AI](../tool-ai-game-middleware/) —— 自适应音乐与批量素材进入中间件，真正的难点在运行时与可复现。。
- [歌词视频工具](../tool-ai-lyric-video/) —— 歌词视频先赢在对齐，再谈模板；词曲与录音授权要分开清。。
- [自动母带服务](../tool-ai-mastering/) —— 上传混音换一版可发布的母带，快而稳，但混音里的问题它救不了。。
- [记谱与音频转谱](../tool-ai-notation/) —— 把演奏或录音变成可编辑的谱面，省下打谱时间，校订仍要逐小节过。。
- [AI 插件（分离/修音/母带）](../tool-ai-plugins/) —— 把分离、修音与母带助手装进宿主，换来速度，也换来格式与授权约束。。
- [采样生成器](../tool-ai-sample-gen/) —— 用文字或参考音生成一段可拖进采样器的素材，快，但要先问版权与可用性。。
- [DAW 内分轨](../tool-ai-stems-in-daw/) —— 在工程里把成品拆成可单独处理的轨，先问分离痕迹会不会毁掉这一版。。
- [视频配乐辅助](../tool-ai-video-sync/) —— 对着画面生成临时配乐与变体，快在试方向，慢在跟剪辑与清权。。
- [人声合成接入](../tool-ai-voice-in-daw/) —— 把合成人声当乐器接进工程，先解决咬字、表情与授权三道关。。
- [用 SoundFont 给 AI/MIDI 结果选音色](../tool-soundfont-timbre/) —— MIDI 只写指令，音色由音源决定；用可核查的音色目录把数据变成能听…。

## 课程结语

恭喜你走完 16 课。从「AI 做音乐是什么」到「独立交付一版可验证的作品」，你建立的是一套可迁移的工作方式。接下来多做真实项目，这套方式会在实践中越来越熟。祝你在 AI 音乐的路上走得稳、走得远。

## 学完之后：从工作流到专业制作

这门课给你的是 **AI 音乐的工作流**——选型、提示、生成、迭代、结构、导入、混音顺序、母带判断、权利、交付。但「会用 AI 把音乐做出来并专业交付」和「具备音乐制作的全部专业能力」是两件事，后者还要补两块：

- **音乐技术基础**（乐理/和声/曲式/听辨）：去[乐理站](https://theo.midicn.com/)。懂和声走向、曲式结构，你才能判断 AI 生成的结构对不对、副歌该放哪。
- **音频制作技术**（EQ/压缩/声像/母带细节/声学原理）：去[音频与音乐制作站](https://prod.midicn.com/)。懂 EQ 怎么设、压缩器参数、真峰值测量，你才能把混音从「顺序对」做到「精度高」。

**工作流给你骨架，技术给你血肉。** 这门课让你不迷路、能交付；那两站让你做得精、走得深。三条线合起来，才是从零基础到专业制作的完整路径。

## 课程导航

[← 上一课：第 15 课 · 评估与交付](../course-l15-eval-delivery/) · [📋 课程目录](../course-index/)
:::

::: en
This is the last lesson and the capstone. In the previous 15 lessons you learned routes, selection, models, prompts, iteration, structure, importing, mixing, vocals and SFX, mastering, rights, contracts, evaluation and delivery. This lesson **combines them into one run**: independently do a real task, from brief to delivery. The core idea: **this course teaches not a specific tool but a transferable way of working.**

## What you will complete in this lesson

- Pick a real task (ad, game or short film) and write the deliverable and acceptance criteria.
- Run the six-step flow: pick task → freeze acceptance → generate and iterate → mix and master → verify rights → deliver and archive.
- Produce one deliverable product plus a complete record.
- Meet the graduation standard: every step traceable, re-editable, licensable and evidenceable three years later.

## The capstone flow

```image
{"src":"assets/images/course-l16-capstone.svg","alt":"Capstone flow: pick a real task, freeze acceptance, generate and iterate, mix and master, verify rights, deliver and archive — six steps.","alt_en":"Capstone flow: pick a real task, freeze acceptance, generate and iterate, mix and master, verify rights, deliver and archive — six steps.","caption":"Original diagram: run the whole course end to end.","caption_en":"Original diagram: run the whole course end to end.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① Pick a real task.** Ad, game or short film. Write the deliverable and acceptance criteria — the starting point of the five-step selection method from lesson two.

**② Freeze acceptance.** Define what "passing" looks like (duration, format, purpose). Define before acting — the core habit from lesson four.

**③ Generate and iterate.** Use the eight-layer prompt from lesson five, single-variable iteration from lesson seven, segmented structure from lesson eight.

**④ Mix and master.** Five-step stem mixing from lesson ten, three gates for vocals and SFX from lesson eleven, loudness-aligned mastering from lesson twelve.

**⑤ Verify rights.** Run the six risk points from lesson thirteen, write attribution and disclosure from lesson fourteen. Gather evidence for unknowns; do not assume they pass.

**⑥ Deliver and archive.** Checklist delivery, version archiving and process records from lesson fifteen.

**Leave one deliverable per step** — the graduation record is those six items (example task: a 30-second coffee-brand ad score):

> ① Task brief: deliverable = 30s WAV + stems + project, use = online placement → one page of acceptance criteria
> ② Frozen acceptance record: duration 30±1s, -14 LUFS, no vocals → the frozen passing standard
> ③ Iteration log: prompts v1-v3, seed numbers, each version's change and keep-or-drop → one table
> ④ Mix and master log: what each of the five steps touched → a short journal
> ⑤ Rights-check table: six evidence items + platform commercial-tier screenshot → the table from lesson 13
> ⑥ Delivery package: product/stems/project + delivery checklist (the one from lesson 15) → one zip
>
> With all six in place, "every step traceable" stops being a slogan and becomes six files in a drawer.

## Three directions, each with its own pitfalls

The capstone is a choice of three, and each direction has different acceptance priorities — don't measure them all with one ruler:

- **Advertising**: it must grab people in the first two seconds, and still cut to 15-second and 6-second versions — deliver "main + cutdowns" together.
- **Short film / video**: music must make way for dialogue; energy must not fight the lines. Hide seams at emotional turns; the audience should never notice.
- **Games**: the easiest direction to trip over — music is not one fixed track, it has to **react to player behaviour**. You need **adaptive music** (layers, state switching), **seamless loops** with no audible break, and a **runtime budget** (files not too large, memory not exceeded). Run the [game audio handoff sheet](../game-audio-handoff-sheet/) before delivery, and self-check loops and state transitions against the [game loop seam audit](../game-loop-seam-audit/). For the method see [adaptive music with AI](../adaptive-music-with-ai/) and [game audio runtime budget](../game-audio-runtime-budget/).

If you pick the game direction, don't just deliver "one good song" — deliver "a music system that runs inside the game".

## Graduation standard

**One deliverable product plus a complete record.** The product meets the criteria and every step is traceable: prompt, seed, candidates, edit actions, rights conclusions and verification date are all recorded. Being able to "re-edit, license and evidence three years later" means you have truly run the whole course.

## Hands-on: capstone assignment

This exercise is the minimal launch unit of the capstone. Pick a direction (ad, game or short film) and write the deliverable and acceptance criteria in one sentence. This is your project starting point — the six steps all unfold around it.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":108,"label":"Project start sketch: steady beat to launch the task","label_en":"Project start sketch: steady beat to launch the task","hint":"A browser-synthesized sketch; for the capstone, pick a real-world direction, write the deliverable and acceptance criteria, then run the six-step flow.","hint_en":"A browser-synthesized sketch; for the capstone, pick a real-world direction, write the deliverable and acceptance criteria, then run the six-step flow."}
```

## The core of this course

**Tools change; the task chain, criteria and evidence chain do not.** With this method you can pick up any new model quickly. This is what "starting from zero" really gives you — not memorizing tool names, but building a transferable way of working.

## Common misconceptions

- **"The capstone must be stunning."** — The goal is to run the flow and build a verifiable habit, not to stun.
- **"As long as the product is done, records can be skipped."** — Every step traceable is the graduation standard; records are the precondition for evidence three years later.
- **"Forget the course and keep using old tools."** — Tools change, the method does not; use this method to pick up any new model quickly.

## Further reading

- [30-Second Ad](../work-30s-ad/) — ad music must grab people within two seconds and still cut to fifteen and six seconds.
- [Client Revision and Version Management](../project-client-revision-system/) — lock each revision as a revertible version; confirmation only counts in writing.
- [Portfolio Maintenance](../project-portfolio-maintenance/) — a portfolio is not a showcase but an archive that can keep verifying rights and re-opening.
- [Candidate Acceptance Gate](../project-evaluation-gate/) — turn four-axis scoring into a checkable delivery gate.
- [Produce an Audiobook Episode](../work-audiobook/) — 长文本先分章，角色与气口决定听众能不能跟下去.
- [Music for Church Services](../work-church-service/) — 按流程排歌，调性照顾会众，版权分现场与录制两条线.
- [Delivering to a Client](../work-deliver-client/) — 交付是一份可核对的清单，不是一条 mp3.
- [A Game Loop](../work-game-loop/) — 循环点、分层与状态切换，比音乐本身更容易出问题.
- [Cut a Game Trailer](../work-game-trailer/) — 先标 hit point 再写音乐，版本与授权一起交.
- [A Brand Sonic Logo](../work-jingle/) — 三到五秒要能记住，还要在手机外放上站得住.
- [Multilingual Versions](../work-language-version/) — 共用一版伴奏，按音节改写歌词，逐语言过母语者.
- [Music and SFX for Live Streams](../work-live-stream/) — 循环要能一直转，触发要短，版权要覆盖直播与回放.
- [Long-Form Ambience](../work-meditation/) — 二十分钟不出现事件，循环接缝与授权才是难点.
- [A Podcast Intro](../work-podcast-intro/) — 片头是每周复用的模板，人声清楚比音乐好听更重要.
- [A Sample Flip](../work-sample-flip/) — 先查许可再切片，采样包与老唱片是两套规则.
- [Scoring a Short Film](../work-short-film/) — 先有 cue 表再写音乐，留白与对白位置决定成败.
- [Wedding Video Score](../work-wedding-video/) — 情绪曲线先于曲子，授权与版本决定能不能交付.
- [Music for a Yoga Class](../work-yoga-class/) — 一节课六十分钟不出现突发事件，音量比曲子重要.
- [Choosing a Tool for a Film Cue](../choose-for-film-cue/) — 画面先定落点，工具只决定你用什么去填这几个落点。.
- [Choosing Tools for Game Audio](../choose-for-game/) — 循环、分层与运行时，决定游戏音频路线的是这三件事。.
- [AI for Film Scoring](../ai-for-film-scoring/) — AI 能出 temp 和短 cue，长片的结构与主题仍要人来写.
- [AI for Game Audio](../ai-for-game-audio/) — 游戏要的是可循环可触发的资产，不是一首完整的曲子.
- [Game State Transition Map](../game-state-transition-map/) — 用状态与切换条件表，让音频在玩法状态间可预测地切换。.
- [Music for Game Trailers](../game-trailer-ai/) — 预告片按 hit point 写，三段式只是骨架，留白才是力气.
- [Trailer Music with AI](../trailer-music-ai/) — 预告片靠留白和落点，生成素材要按 hit point 重剪.
- [Sync and Cue Editing](../sync-and-cue-editing/) — 切点要落在乐句收尾，不要切在重音和混响里。.
- [Scoring Vertical Video](../vertical-video-scoring/) — 竖屏先争三秒，字幕占掉下半屏，音乐只能在缝里做功.
- [Music for Short Form](../music-for-short-form/) — 前两秒没有钩子就没有后面，结构还要能循环.
- [Film Audio Delivery Formats](../reference-film-formats/) — 按用途对照成品、分轨、工程与归档格式，先问清对方要做什么再导出。.
- [Game Loop Format Reference](../reference-game-loop-formats/) — 对照循环、分层与状态切换等运行时音频形态的判据与适用边界。.
- [Interactive Dialogue and Music](../interactive-dialogue/) — 对白在说，音乐就得让；状态切换要落在设计好的接缝上。.
- [Interactive Layers](../interactive-layers/) — 引擎要的是能单独成立、能随时开关的分层文件。.
- [Scoring Documentary](../documentary-scoring/) — 纪录片音乐要能铺十分钟，也要在采访开口时立刻消失.
- [A Music Spotting Sheet](../cue-sheet-template/) — 按时间码记录对白、转场与音乐进入退出，区分音乐需求表和版权cue sheet。.
- [Four Evaluation Trade-offs](../concept-evaluation-tradeoffs/) — 评测每次都在取舍，写清代价才能让结论可复核。.
- [A Listening Log for Generation Candidates](../generation-review-sheet/) — 用文件标识、具体时间点和修改动作记录候选，减少只凭第一印象选曲。.
- [API Cost and Rework Control](../project-api-cost-control/) — 把返工和八类成本记进同一本账，交付前可复算.
- [Audio Layers for One Game Level](../project-game-level-audio/) — 把循环、分层与状态切换做成引擎里可复验的九件资产.
- [Local Batch Generation Pipeline](../project-local-batch-pipeline/) — 本地批量流水线：任务协议、可替换节点、版本缓存与可复核交付.
- [Delivering a MIDI Arrangement](../project-midi-arrangement/) — 把六十四小节编曲做成可编辑可复核的交付包.
- [Prompt Versioning Project](../project-prompt-versioning/) — 让每条候选都能回溯到确切的提示词版本.
- [From Idea to Master](../workflow-from-idea-to-master/) — 每个制作阶段保留明确产物与检查点，按问题类型回到合适步骤。.
- [API Task Schema](../api-task-schema/) — 把一次生成写成可追踪任务：输入、鉴权、队列、重试、缓存、输出与权利。.
- [Sample Generation](../sample-generation/) — 生成 one-shot 和 loop 之后，长度、音高、尾巴和权利都要重新核对.
- [Making Samples Sound Real](../sample-realism/) — 采样假在三处，每次一样、力度一样、连奏一样.
- [Hardware Budget for Local Models](../local-model-hardware-budget/) — 把显存、磁盘、算力、电力和运维放进同一周期，再与云服务成本对照。.
- [When Not to Use AI](../when-not-to-use-ai/) — 用六道闸门判断何时该换工具.
- [Capability Boundary Lab](../lab-capability-boundary/) — 固定交付物，一次只改一条边界条件，用导出证据判断该不该走生成路线。.
- [Cost and Rework Estimation](../lab-cost-rework/) — 用固定任务跑成本与返工估算，一次只改一项，核对金额与积分。.
- [Cue Hit Alignment Test](../lab-cue-hit-alignment/) — 按帧测量音乐峰值与画面事件的差，再逐点复测剪版。.
- [Twenty-pass Loop Seam Test](../lab-loop-seam-20/) — 连续播放二十遍，用遍数与时间点记录接缝是否稳定可听。.
- [Loudness Matching Test](../lab-loudness-match/) — 先对齐综合响度与真峰值，再判断剩余差异是否来自响度。.
- [Model Selection Lab](../lab-model-selection/) — 同一任务协议下一次只换一个候选，用记录表而不是名字比较模型。.
- [Reference Audio A/B Test](../lab-reference-audio-ab/) — 固定提示与种子，只改参考音频，判断它到底改变了什么。.
- [Revision Cost Lab](../lab-revision-cost/) — 固定已验收版本，一次只改一处改稿项，把显性与隐性成本记在同一张表。.
- [Rights Check for One Project](../lab-rights-check-one-project/) — 用单项目样本跑一遍权利核验，记录证据、未知与阻断项。.
- [Seed Reproducibility Test](../lab-seed-repeatability/) — 固定种子与参数重复生成，核对差异来源，区分随机性与版本变化。.
- [Stem Sum Check](../lab-stem-sum-check/) — 用相加残差检验分轨是否齐全、对齐且未被错误处理。.
- [Vocal Intelligibility Test](../lab-vocal-intelligibility/) — 去标识、等响度后让独立听者转写歌词，定位听不清的原因。.
- [API Pipelines](../tool-ai-api-pipeline/) — 把生成接进批量流程，省的是重复劳动，欠的是版本、成本与可复现。.
- [Audiobook Tools](../tool-ai-audiobook/) — 有声书的难点不在音色，而在几十万字的读音一致与章节交付。.
- [AI Inside Game Audio Middleware](../tool-ai-game-middleware/) — 自适应音乐与批量素材进入中间件，真正的难点在运行时与可复现。.
- [Lyric Video Tools](../tool-ai-lyric-video/) — 歌词视频先赢在对齐，再谈模板；词曲与录音授权要分开清。.
- [Automated Mastering Services](../tool-ai-mastering/) — 上传混音换一版可发布的母带，快而稳，但混音里的问题它救不了。.
- [Notation and Audio-to-Score](../tool-ai-notation/) — 把演奏或录音变成可编辑的谱面，省下打谱时间，校订仍要逐小节过。.
- [AI Plug-ins for Separation, Tuning and Mastering](../tool-ai-plugins/) — 把分离、修音与母带助手装进宿主，换来速度，也换来格式与授权约束。.
- [Sample Generators](../tool-ai-sample-gen/) — 用文字或参考音生成一段可拖进采样器的素材，快，但要先问版权与可用性。.
- [Stem Separation Inside the DAW](../tool-ai-stems-in-daw/) — 在工程里把成品拆成可单独处理的轨，先问分离痕迹会不会毁掉这一版。.
- [Scoring Assistance for Picture](../tool-ai-video-sync/) — 对着画面生成临时配乐与变体，快在试方向，慢在跟剪辑与清权。.
- [Synthetic Vocals in the Session](../tool-ai-voice-in-daw/) — 把合成人声当乐器接进工程，先解决咬字、表情与授权三道关。.
- [Choosing Timbre with SoundFonts](../tool-soundfont-timbre/) — MIDI 只写指令，音色由音源决定；用可核查的音色目录把数据变成能听的结果。.

## Course closing

Congratulations on finishing the 16 lessons. From "what AI music is" to "independently delivering a verifiable piece", you have built a transferable way of working. Do more real projects next, and this method will grow more familiar in practice. May you walk steadily and far on the AI music path.

## After the course: from workflow to professional production

This course gives you the **AI music workflow** — selection, prompting, generation, iteration, structure, importing, mixing order, mastering judgment, rights and delivery. But "using AI to make music and deliver it professionally" and "having the full capability of music production" are two different things; the latter needs two more blocks:

- **Music technique foundations** (theory, harmony, form, ear training): go to the [Theory site](https://theo.midicn.com/). Knowing harmonic motion and form lets you judge whether AI-generated structure is right and where the chorus belongs.
- **Audio production technique** (EQ, compression, panning, mastering detail, acoustics): go to [Audio and Music Production](https://prod.midicn.com/). Knowing how to set EQ, compressor parameters and measure true peak lets you take mixing from "right order" to "high precision".

**The workflow gives you the skeleton, the technique gives it flesh.** This course keeps you from getting lost and able to deliver; those two sites let you make it precise and go deeper. Together, the three lines form the complete path from zero to professional production.

## Course navigation

[← Previous: Lesson 15 · Evaluation and Delivery](../course-l15-eval-delivery/) · [📋 Catalogue](../course-index/)
:::
