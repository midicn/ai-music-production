---
id: "adaptive-music-with-ai"
site: "ai"
cat: "F"
title: "自适应音乐"
title_en: "Adaptive Music with AI"
summary: "分层与重排的前提是共享速度、调性和小节边界"
summary_en: "Layering and resequencing only work when tempo, key and bar lines are shared"
level: standard
tags: ["自适应音乐", "分层", "重排", "过渡"]
tags_en: ["adaptive music", "layering", "resequencing", "transitions"]
alias: ["自适应配乐", "动态音乐", "adaptive music"]
order: 3
links: ["[[glossary:stems]]", "[[glossary:tempo]]"]
instances:
  - oga-000000 | 结构规整、循环边界清晰，可用来对照各层是否在同一小节网格上进入。
  - oga-000001 | 密度变化明显，适合检查同一骨架下只改密度与音区时会不会串调。
  - oga-000002 | 结尾留有余量，用来测试横向重排的切换点是否落在乐句末而非半拍上。
sources:
  - https://www.audiokinetic.com/
  - https://www.fmod.com/
updated: 2027-01-02
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题：四条"同一首曲子"对不上

生成模型按自己的和声逻辑走，不会自动满足共享速度、调性与小节边界。四条分别生成的强度版本，单听每条都成立，叠在一起就成了四首歌。错不在音质，在于生成前没有先定骨架。中间件的行为以官方文档为准，核验日 2026-11-28；关于哪类错位最常听到的判断来自编辑实测与推断。

## 原理：纵向分层与横向重排

纵向分层靠共享速度、调性与和声网格，各层只改变密度和音区。横向重排靠小节边界，切换点必须落在乐句结束或强拍上，最好提前半小节准备。层数越多，共享骨架越要简单，否则每加一层都要重新对齐。把这两件事分开，出错时才知道改哪一处。

## 上手操作

1. 先做四到八小节的和声与节奏骨架，定死调、速度、每小节和弦。
2. 以骨架为条件生成各层，或干脆用同一段 MIDI 换配器。
3. 每层导出时写清 BPM 与起始小节，文件名带版本号。
4. 在引擎里把重排量化到小节，淡入淡出不超过半拍。
5. 转场单独做两小节，不指望淡入淡出解决全部问题。
6. 所有层同时打开，再逐层关掉，听有没有相位或调性冲突。
7. 每次生成前复核骨架未被改动，改动就重跑前面步骤。

## 耳朵要抓的点

合成节奏只用于数拍，不是模型输出，也不是处理前后对比。真实检查要在导出音频与中间件里做：先听层间相位，再听切换点是否落在乐句末尾。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":100,"label":"合成节奏示意","label_en":"Synthesized rhythm","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## 图示：先定位任务再选工具

自适应音乐属于"生成之后还要在引擎里运行"的任务。先确认任务落在需求、生成、分离编辑、混音交付四段的哪一段，再比较工具；权利核验贯穿全程。

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 交叉淡化时调性打架：回到骨架，确认各层调与和弦一致，别在淡化器上找答案。
- 层数一多就乱：简化共享骨架，每加一层重新对齐。
- 切换点卡在半拍：把重排量化到小节，提前半小节准备转场。
- 所有层同时打开出现相位抵消：检查是否由同一段素材改配器，必要时重录一层。
- 把合成节奏当成可用循环资产：它只用于数拍，真实资产必须在引擎里验收。
- 生成前骨架被改：锁定骨架版本，每次改动留一条记录。

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:tempo]]。
:::

::: en
Adaptive music has to answer two questions at once: which layers are heard now, and where the next section enters. Ask AI for four intensity versions of one piece and they usually disagree by two beats in tempo, a semitone in key and a different chord progression, and the crossfade exposes all of it. This page turns the constraints into a buildable skeleton and checkable steps. The three C1 tracks are for process comparison, not model output.

## The problem: four versions that do not line up

A generation model follows its own harmonic logic and does not automatically share tempo, key and bar lines. Four separately generated intensity versions each work alone, but stacked together they become four different songs. The fault is not audio quality; no skeleton was fixed before generation. Middleware behaviour follows official documentation verified on 2026-11-28; which mismatches are most audible is editorial testing and inference.

## How it works: vertical layering and horizontal resequencing

Vertical layering depends on a shared tempo, key and harmonic grid, with each layer changing only density and register. Horizontal resequencing depends on bar lines, so switches land at the end of a phrase or on a strong beat, ideally prepared half a bar early. The more layers there are, the simpler the shared skeleton must be, or each addition needs realigning. Keep the two designs separate so a fault points to one place.

## Walkthrough

1. Build a four to eight bar skeleton of harmony and rhythm, fixing key, tempo and the chord per bar.
2. Generate each layer against that skeleton, or reuse one MIDI part with different orchestration.
3. Label BPM and start bar on every export and put a version number in the filename.
4. Quantize resequencing to the bar in the engine and keep fades under half a beat.
5. Write transitions as their own two bars instead of expecting a fade to fix everything.
6. Open all layers together, then mute them one at a time, listening for phase or key clashes.
7. Check the skeleton is unchanged before each pass; if it changed, restart from step one.

## What the ear catches

The synthesized rhythm is only for counting beats, not model output or a processing comparison. Real checks happen in exported audio and middleware: first listen for inter-layer phase, then confirm the switch lands at the end of a phrase.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":100,"label":"Synthesized rhythm","label_en":"Synthesized rhythm","hint":"A browser-synthesized exercise, not model output or a processing comparison.","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## Diagram: locate the task before comparing tools

Adaptive music is a task that must keep running inside an engine. First determine which of the four stages, brief, generation, separation and editing, mixing and delivery, the task belongs to, then compare tools. Rights checks run through all of them.

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three C1 tracks for process comparison

These three C1 tracks are reference material for checking whether the process holds, not AI model output. Use the regular boundaries of oga-000000 to check that layers enter on one grid, the density changes of oga-000001 to check that density and register alone do not shift key, and the trailing room of oga-000002 to test whether a switch lands at a phrase end.

| Track | Comparison use | Result to look for | Action when it fails |
|---|---|---|---|
| oga-000000 | Layers enter on one grid | First beats aligned | Reset start bars from the skeleton |
| oga-000001 | Density and register change | Key stays put | Reduce overlap in register |
| oga-000002 | Switch-point position | Lands at phrase end | Write a separate two-bar transition |

## Troubleshooting

- Key clashes during a crossfade: return to the skeleton and confirm key and chords match, rather than adjusting the fader.
- chaos as layers accumulate: simplify the shared skeleton and realign after each addition.
- A switch stuck on a half beat: quantize resequencing to the bar and prepare the transition half a bar early.
- Phase cancellation with all layers open: check whether they came from one re-orchestrated part, and re-record a layer if needed.
- A synthesized rhythm mistaken for a usable loop: it is only for counting beats; real assets must be accepted in the engine.
- The skeleton changed before generation: lock its version and log every change.

### Related entries

See also: [[glossary:stems]], [[glossary:tempo]].
:::
