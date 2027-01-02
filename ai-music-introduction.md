---
id: ai-music-introduction
site: prod
cat: B7
title: AI 音乐导论
title_en: Introduction to AI Music
summary: AI 音乐分符号与音频两条路，各自解决不同的生成问题。
summary_en: AI music follows two paths, symbolic and audio, each solving a different generation problem.
level: standard
tags: [AI, 生成, 符号音乐, 音频]
tags_en: [AI, generation, symbolic music, audio]
alias: [AI 音乐导论, 人工智能音乐, AI 音乐, AI music, generative music]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:sampler]]"
  - "[[glossary:music-copyright]]"
instances:
  - atepp-001875 | 巴洛克创意曲的主题追逐，是符号模型最容易学到的结构
  - thesession-000000 | 同一首民间曲调有大量变体，能看出风格与具体版本的差别
  - oga-000033 | 游戏配乐层层叠加，适合判断音频生成能否做出同样的层次
  - atepp-000369 | 自由速度的夜曲，最能检验生成结果有没有演奏呼吸
sources:
  - 符号音乐生成与音频生成的综述结论（ISMIR 公开论文）。
  - 生成式音乐工具的输入条件与输出形态，参考公开文档。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
让机器写出一段像某风格的音乐，今天不难；难的是让它服从结构、可以修改、权利清楚。

## 为什么会用到

一段音乐包含音高、节奏、和声、配器与演奏表情。生成哪一层，决定了输出能不能改、像不像、归谁。

## 原理与流程

符号域把音符与控制器当数据，在事件层面学习上下文，输出 MIDI 或乐谱，改一个音很容易。音频域直接在波形或频谱上生成，听感完整，却难以拆开。训练把大量作品压成统计规律，生成时按提示与条件采样；风格、段落与时长分别由不同条件控制。

## 做法与判断

先明确要的是小样、素材还是成品。要改就选符号或分层输出，要成品就选音频。检查能否指定调性、段落与时长，保留人工编辑环节，记录工具版本与提示，方便复现和替换。

```image
{"src":"assets/images/prod-ai-music-introduction.svg","alt":"AI 音乐导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Introduction to AI Music: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先写清要的是小样、可编辑素材还是成品，三种目标对应不同输出路径。
2. 要改就选符号或分层输出，要成品的听感就选音频输出，不拿一种去要求另一种。
3. 检查工具能否指定调性、段落与时长，把可控项写进一张清单。
4. 用一段短提示生成候选，先听段落转折是否生硬，再听和声是否长期停在同一区域。
5. 检查重复是否机械，尾音与混响是音乐结束还是文件结束。
6. 把选中的候选导入 DAW 或制谱工具，保留人工编辑环节，记录改了什么。
7. 记下工具版本、提示与条件，让下一次能复现或替换，而不是靠记忆。
8. 交付前把权利与署名要核对的项目另列一行，不把听起来像当成可用。

## 耳朵要抓的点

听段落转折是否生硬，和声是否长期停在同一个区域，重复是否机械。再听尾音与混响，判断它是音乐结束还是文件结束。

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 生成的段落转折很生硬 | 段落条件没有指定或没生效 | 重写条件并分别听各段交接处 |
| 和声长期停在一个区域 | 模型只学到局部统计 | 换参照或改提示，再逐段检查 |
| 重复听起来机械 | 缺少变化条件 | 增加变化约束，保留人工编辑 |
| 想把成品改成别的和声却改不了 | 选了音频输出却要求符号级编辑 | 回到符号或分层输出重新生成 |
| 尾音像是文件被截断 | 没有区分音乐结束与文件结束 | 检查尾部混响与收束，再决定是否续写 |
| 换一次生成结果完全不同 | 没有记录版本与提示 | 记录工具版本、提示与条件以便复现 |
| 把听起来像当成可用 | 没有做权利核对 | 交付前另列权利与署名核对项 |

## 容易弄错的

AI 会作曲；听起来像就等于合法；一次生成就能交付。工具能给出候选，判断仍要由人做。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4","A4","G4","E4"],"label":"一条可被续写的短句","label_en":"A short phrase waiting to be continued","hint":"听完最后两个音，想一个模型会怎样接下去，再想它会不会只是重复开头","hint_en":"After the last two notes, imagine how a model would continue, and whether it would simply repeat the opening"}
```
## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:sampler]]、[[glossary:music-copyright]]。
:::

::: en
Making a machine produce music in a recognisable style is no longer hard. Making it follow structure, stay editable and carry clear rights is.

```image
{"src":"assets/images/prod-ai-music-introduction-en.svg","alt":"AI 音乐导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Introduction to AI Music: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Why you reach for it

Music involves pitch, rhythm, harmony, orchestration and performance expression. Which layer is generated decides whether the output can be edited, how convincing it sounds and who owns it.

## Principle and process

Symbolic systems treat notes and controllers as data, learn context at the event level and output MIDI or notation, where one note is easy to change. Audio systems generate waveforms or spectra, sounding complete but hard to take apart. Training compresses a corpus into statistical patterns; generation samples under a prompt and conditions for style, section and length.

## Practice and judgement

Decide whether you need a demo, material or a finished track. Choose symbolic or layered output when edits matter, audio when the finished sound matters. Check key, section and duration controls, keep a human editing stage, and log tool versions and prompts for reproduction.

## Walkthrough

1. Write down whether you need a demo, editable material, or a finished track. Each goal implies a different output path.
2. Choose symbolic or layered output when edits matter, audio output when the finished sound matters; do not ask one to do the other's job.
3. Check whether key, section and duration can be specified, and put the controllable items on a list.
4. Generate a candidate from a short prompt, listening first for abrupt section changes and then for harmony stuck in one area.
5. Check whether repetition feels mechanical and whether the tail and reverb mean the music ended or the file ended.
6. Bring the chosen candidate into a DAW or notation tool, keep a human editing stage, and record what was changed.
7. Log the tool version, prompt and conditions so the next run can be reproduced or replaced rather than remembered.
8. Before delivery, list the rights and attribution items separately; sounding similar is not the same as being usable.

## What the ear catches

Hear whether section changes are abrupt, harmony sits in one place and repetition feels mechanical. Then hear tails and reverb, and ask whether the music ends or the file ends.

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Section changes sound abrupt | Section conditions were absent or ignored | Rewrite the conditions and listen at each join |
| Harmony stays in one area | Only local statistics were learned | Change the reference or prompt and check section by section |
| Repetition feels mechanical | No variation condition was given | Add variation constraints and keep a human editing stage |
| A finished track cannot be re-harmonised | Audio output was chosen for a symbolic job | Return to symbolic or layered output and regenerate |
| The tail sounds cut off | Musical end and file end were confused | Check the final reverb and cadence before deciding to continue |
| Different runs give unrelated results | Versions and prompts were not recorded | Log version, prompt and conditions for reproduction |
| Sounding alike is treated as usable | No rights check was run | Add a separate rights and attribution list before delivery |

## Exercises and acceptance criteria

Exercise one: for the same material, write which output path suits a demo, editable material and a finished track. The acceptance criterion is stating what each path gives up and what it buys.

Exercise two: use atepp-001875 as a reference and check one generation's structure, writing down whether the theme is chased. The acceptance criterion is citing structural evidence rather than saying only that it sounds similar.

Exercise three: compare layers against oga-000033, then listen to breathing in atepp-000369. The acceptance criterion is describing missing layers and missing breathing as two different faults.

Exercise four: write a reproducibility record for one generation with version, prompt, conditions and human edits. The acceptance criterion is that another person can locate the same candidate from your record.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:sampler]], [[glossary:music-copyright]].
:::
