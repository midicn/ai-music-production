---
id: symbolic-music-generation
site: prod
cat: B7
title: 符号域生成
title_en: Symbolic Music Generation
summary: 符号域生成在音符与事件层面建模，输出可编辑的 MIDI 或乐谱。
summary_en: Symbolic generation models notes and events, producing editable MIDI or notation.
level: standard
tags: [AI, 符号音乐, MIDI, 生成]
tags_en: [AI, symbolic music, MIDI, generation]
alias: [符号域生成, MIDI 生成, 符号音乐生成, symbolic generation, MIDI generation]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:score]]"
  - "[[glossary:counterpoint]]"
  - "[[glossary:motive]]"
instances:
  - m21-000000 | 四声部众赞歌的和声语法清楚，适合看模型是否守住声部规则
  - atepp-001875 | 三声部创意曲靠动机追逐展开，最能检验生成有没有方向
  - thesession-000001 | 爱尔兰吉格舞曲的变体传统，说明同一动机可以怎样改写
  - atepp-000238 | 肖斯塔科维奇的前奏与赋格，复调密度高，适合压力测试
sources:
  - 符号音乐表示与 token 化方法的公开研究，参考ISMIR 论文。
  - 音乐生成评估中和声、动机与节奏的常用判据；公开论文是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
符号域生成不碰波形，它把音高、时值与力度当作词，学着写出下一串。

## 卡住的地方

音频生成难以只改一个音，符号生成可以；但模型写出的声部常缺少方向，听起来像练习曲。

## 它怎么运转

把 MIDI 切成 token，音高、时值、力度分别编码，用 Transformer 或扩散模型学上下文。条件可以是风格、和弦进行、动机或段落标记。生成长度受上下文窗口限制，长曲需要分段续写，段与段的接缝要单独处理。

## 做法与判断

先给和弦骨架或一个动机，再让模型续写。限制音域与复调数量，生成多条取长补短。到 DAW 里改力度、连奏与配器，保留种子与参数以便复现。判断一段生成是否可用，看它有没有终止式、低音是否只是根音重复、内声部有没有独立走向。

## 耳朵要抓的点

听乐句在哪里呼吸，终止式是否解决，动机有没有在下一次出现时变形。再听低音，如果它只会踩根音，和声就站不住。

## 容易弄错的

符号生成等于作曲；数据越多越好；输出 MIDI 就不用修。模型给的是素材，分句与配器仍要人来定。

## 读者前提与学习目标

读前你需要知道 MIDI 的音高、时值与力度是分开的事件，也大致明白终止式、动机与对位指什么；这些概念在本站的乐理与 MIDI 协议两篇里有铺垫。学完这篇，你应该能回答：什么时候符号生成比音频生成更省事；怎么用一段众赞歌或创意曲判断结果有没有音乐方向；以及为什么种子、条件与后期修改缺一不可。文中数值都是起点或示例。

```image
{"src":"assets/images/prod-symbolic-music-generation.svg","alt":"符号域生成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Symbolic Music Generation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先定用途：把输出当素材，不假定它能直接成为作品。
2. 给一个和弦骨架或动机作条件，限制音域与复调数量（起点做法）。
3. 生成多条，保留种子与参数，方便复现那一条最好的。
4. 先听终止式与低音：低音只会踩根音的结果直接淘汰。
5. 检查内声部有没有独立走向，动机再现时有没有变形。
6. 长曲分段续写，接缝单独处理，不要指望一次生成整首。
7. 到 DAW 里改力度、连奏与配器，再决定这段能不能用。

## 具体案例

用 m21-000000（四声部众赞歌，和声语法清楚）看声部规则：先听终止式有没有解决，再看四个声部是否各自成立。用 atepp-001875（三声部创意曲靠动机追逐展开）检验方向：动机有没有在下一次出现时变形，是这段最关键的判据。用 thesession-000001（爱尔兰吉格舞曲的变体传统）看同一动机可以怎样改写，而不是只换音高。用 atepp-000238（肖斯塔科维奇的前奏与赋格，复调密度高）做压力测试：声部一多，模型最容易露出无方向的问题。四首都在实例清单里，可逐条回放复核。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 给动机作条件 | 有可辨认的展开 | 与无条件生成对比 |
| 限制复调数量 | 声部更清楚 | 听声部是否打架 |
| 低音走向多样化 | 和声站得住 | 听低音是否只踩根音 |
| 分段续写 | 长曲断层减少 | 专门听接缝 |
| 在 DAW 里改配器 | 从素材变成作品 | 处理前后 A/B |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 听起来像练习曲 | 缺少方向 | 给动机或和弦骨架重新生成 |
| 低音只踩根音 | 模型偏好 | 加限制或手动改低音 |
| 声部互相打架 | 复调失控 | 限制声部数量 |
| 长曲接缝断裂 | 上下文窗口有限 | 分段续写，单独处理接缝 |
| 以为可以直接交付 | 高估模型能力 | 当作素材，人工分句与配器 |
| 好结果无法复现 | 没留种子与参数 | 记录种子和设置 |

## 练习与验收标准

练习一：在 m21-000000 上生成一段四声部续写，验收：终止式有解决，四个声部不打架。练习二：在 atepp-001875 上用动机作条件，验收：动机再现时有节奏或音高的变形。练习三：在 atepp-000238 上做一次高压测试，验收：能指出哪一处声部失去方向并决定改或弃。三项通过，才算把生成结果当成了可用素材。

```audiolab
{"type":"instrument","gm":"Harpsichord","synth":"plucked","phrase":["C4","E4","G4","C5","G4","E4","C4"],"label":"一个可被模仿的动机","label_en":"A motif that invites imitation","hint":"听完这段，试着在心里接一句相似的答句，再想模型会不会只换音高不换节奏","hint_en":"After the phrase, imagine a matching answer, then ask whether a model would change pitch but keep the rhythm"}
```

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:score]]、[[glossary:counterpoint]]、[[glossary:motive]]。
:::

::: en
Symbolic generation never touches a waveform. It treats pitch, duration and velocity as words and learns to write the next string.

## Where it snags

Audio generation cannot easily change one note; symbolic generation can. Yet the voices a model writes lack direction and sound like studies.

## How it runs

MIDI becomes tokens, with pitch, duration and velocity encoded separately, and a Transformer or diffusion model learns context. Conditions can be style, chord progression, motif or section markers. Length is limited by the context window, so long pieces need continuation and careful seams.

## Practice and judgement

Supply a chord skeleton or motif, then let the model continue. Limit range and polyphony, generate several takes and combine. Edit velocity, legato and orchestration in the DAW, and keep seeds and settings for reproduction. Judge a take by cadences, a bass that does more than repeat roots, and inner voices with their own motion.

## What the ear catches

Hear where phrases breathe, whether cadences resolve and whether the motif changes on return. Then hear the bass; if it only stamps roots, the harmony cannot stand.

## Easy to get wrong

Symbolic generation is composition; more data is always better; MIDI output needs no editing. The model supplies material; phrasing and orchestration remain human decisions.

## Reader prerequisites and learning goals

Before reading, you should know that pitch, duration and velocity are separate MIDI events, and roughly what a cadence, a motif and counterpoint are; the site's MIDI protocol and theory pages cover these. By the end you should be able to answer: when symbolic generation is easier than audio generation; how to judge from a chorale or an invention whether a take has musical direction; and why seeds, conditions and later editing are all necessary. All values are starting points or examples.

## Executable steps

1. Decide the use first: treat the output as material, not as a finished piece.
2. Supply a chord skeleton or a motif as a condition, and limit range and polyphony as a starting practice.
3. Generate several takes and keep the seed and settings so the good one can be reproduced.
4. Listen to cadences and bass first: discard a take whose bass only stamps roots.
5. Check whether inner voices move independently and whether the motif changes on return.
6. For longer pieces, continue in sections and handle the seams separately rather than expecting one pass to cover the whole.
7. Edit velocity, legato and orchestration in the DAW, then decide whether the passage can be used.

## Concrete cases

Use m21-000000 (a four-part chorale with clear harmonic grammar) to check voice rules: hear whether cadences resolve and whether all four voices stand on their own. Use atepp-001875 (a three-part invention built on chasing a motif) to test direction: whether the motif changes on return is the decisive sign. Use thesession-000001 (an Irish jig with a tradition of variations) to see how one motif can be rewritten rather than merely transposed. Use atepp-000238 (a Shostakovich prelude and fugue with dense counterpoint) as a stress test: crowded voices expose a lack of direction fastest. All four tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-symbolic-music-generation-en.svg","alt":"符号域生成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Symbolic Music Generation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| Motif supplied as a condition | Recognisable development | Compare with an unconditional take |
| Polyphony limited | Clearer voices | Listen for voices colliding |
| Bass made more varied | Harmony stands up | Hear whether the bass only stamps roots |
| Continued in sections | Fewer breaks in a long piece | Listen at the seam |
| Orchestration edited in the DAW | Material becomes a piece | A/B before and after |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| It sounds like a study | No direction | Supply a motif or chord skeleton and regenerate |
| Bass only repeats roots | Model bias | Add constraints or edit the bass by hand |
| Voices collide | Polyphony out of control | Limit the number of voices |
| Seams break in a long piece | Limited context window | Continue in sections and fix seams |
| Treated as ready to deliver | Model ability overestimated | Treat as material; phrase and orchestrate by hand |
| A good take cannot be reproduced | Seed not recorded | Keep the seed and settings |

## Exercises and acceptance criteria

Exercise one: generate a four-part continuation on m21-000000. Pass when cadences resolve and the voices stay clear. Exercise two: supply a motif on atepp-001875. Pass when the motif returns with a changed rhythm or pitch. Exercise three: run a stress test on atepp-000238. Pass when you can name the point where a voice loses direction and decide to fix or discard it. All three mean the output has become usable material.

```audiolab
{"type": "instrument", "gm": "Harpsichord", "synth": "plucked", "phrase": ["C4", "E4", "G4", "C5", "G4", "E4", "C4"], "label": "A motif that invites imitation", "label_en": "A motif that invites imitation", "hint": "听完这段，试着在心里接一句相似的答句，再想模型会不会只换音高不换节奏", "hint_en": "After the phrase, imagine a matching answer, then ask whether a model would change pitch but keep the rhythm"}
```

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:score]], [[glossary:counterpoint]], [[glossary:motive]].
:::
