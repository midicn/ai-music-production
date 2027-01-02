---
id: "studio/learn/l03-prompt-and-seed"
site: "ai"
cat: "M"
title: "AI 音乐入门 03：提示词、歌词与 seed 的可复现写法"
title_en: "AI Music 101, Lesson 03: reproducible prompts, lyrics and seeds"
summary: "主题拆成七维brief与四模型提示词；固定seed、时长和调性，只改一个变量。"
summary_en: "Turn a theme into a seven-dimension brief and four model prompts; fix seed, duration and key, changing one variable at a time."
level: standard
tags: ["AI音乐工坊", "入门课程", "提示词", "seed", "同题对比"]
tags_en: ["ai music studio", "beginner course", "prompt", "seed", "same-brief comparison"]
alias: ["提示词与 seed", "提示词", "seed", "L03"]
order: 933
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/music-studio/core
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/README.md
updated: 2027-01-02
example_mode: "references"
example_basis: "七维 brief、S0–S1 步骤、固定 seed 与 ASR 歌词门禁依据 music-studio/README.md、core/seed_batch01.py 与 core/lyric_check.py（2026-12-30）。"
reviewed_on: 2026-12-30
next_review: 2027-06-28
freshness: current
source_level: B
content_type: article
---

::: zh
很多人对 AI 音乐的第一个误解，是以为“提示词越长越玄越好”。在工坊里，提示词只是 **brief 的翻译层**：先有结构化的主题卡，再有四个模型各自的入口提示词。否则你改了三个词、换了模型、又改了时长，最后根本不知道分数变化是因为谁。

```image
{"src":"assets/images/studio-learning-path.svg","alt":"8 节入门课路径图中第 03 课“提示词与 seed”的位置：同题 brief 拆解与固定 seed 复现。","alt_en":"The eight-lesson path highlighting lesson 03, prompts and seeds: shared-brief decomposition and fixed-seed reproduction.","caption":"自绘示意图：第 03 课在课程路径中的位置；提示词与 seed 控制，是后面母带对比与 MV 复现的前提。","caption_en":"Original diagram: lesson 03 in the course path; prompt and seed control underpin later comparisons and MV reproduction.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 先把主题写成七维主题卡

batch-01 的每个主题都先落成一张结构化卡片，至少写清七件事：**风格/场景、情绪、曲式结构、BPM 范围、调性、乐器与音色、人声或器乐（若人声还要给歌词）**；再加上目标时长、是否循环、以及画面方向。例如 1-01 的主题是“甜系流行情歌·夏夜告白”，它会明确是女声流行、BPM、段落顺序、副歌 hook 与 48 秒目标，而不是只写一句“夏日甜歌”。

主题卡用 `theme.json` 保存，歌词用 `lyrics/lyrics.txt`，每行一句、行数受控。这样后面做 ASR 歌词门禁时，才有“标准答案”可对齐。**没有结构化主题卡，就没有公平的同题对比。**

## 编译成四个模型入口提示词

S1 提示词编译会把同一份 master brief 翻成四个模型各自能读懂的入口提示词，保持语义一致而不是逐字照抄：人声主题要明确语言、性别与演唱方式；器乐主题明确禁止人声；Stable Audio 3 Medium Base 只接器乐提示词；ACE Music V1 Flash 支持语言或纯器乐标记。所有提示词文本都留档在 `prompts/<model-slug>.txt`，方便复现。

写提示词时按“**主体 → 风格 → 情绪 → 编曲层次 → 节奏与调性 → 人声/器乐 → 排除项**”的顺序组织，比堆砌形容词更稳定。不要写你无法验证的制作人名或具体版权旋律；不要写“最高质量、大师级”这类空词，它们不会提高代理分。

## seed、时长、调性：锁住不该变的

同题对比的公平规则是：**同一主题、同一提示词语义、同一 seed、同一目标时长与调性**。batch-01 的 S2 对四个模型用统一 seed 与时长跑；如果某个模型原生采样率不同，在 S3 母带阶段统一重采样到 48 kHz、-16 LUFS、真峰值不超过 -1 dBTP。

为什么要锁 seed？因为 seed 决定噪声初始化；不同模型对 seed 的响应不同，但固定它能减少“同一模型两次生成差异”这个噪声源。为什么锁时长？因为时长会改变曲式展开与评分中的动态指标。为什么锁调性？因为调性变化会让“情绪贴合”判断失真。

## 本课动作：只改一个变量

1. 选一个已发布主题（如 4-01 城市民谣），打开 `https://studio.midicn.com/theme.html?id=4-01`，看它的 brief、歌词与四个模型对比。
2. 在本地部署环境中用同一提示词、同一 seed 跑两次 ACE-Step 1.5 XL Turbo：第一次保持原样，第二次只把 BPM 提高 8–10。
3. 对比两次输出的时长、节拍、代理分与歌词门禁；其他变量一律不动。
4. 再只改一个形容词（如把“温暖”改成“清冷”），重复对比，记录变化。
5. 把两次的 prompt、seed、参数写进笔记：**如果一次改了两处，就不要把差异归因给其中一处。**

如果你还没有本地环境，可以在线旁听主题页的四个模型版本，练习“听出编曲层次差异”，这也是一种单变量观察。

## 常见坑

- **歌词超长**：歌词行多但总时长不变，模型会吞字；人声主题必须先过本地 ASR 歌词完整度门禁（100% 行被唱到），宁可少写两句。
- **提示词互相冲突**：同时写“极简钢琴”和“完整管弦乐”，模型只能随机取舍。
- **把 seed 当质量开关**：seed 只控制可复现性，不保证更好听；换 seed 不应替代改 brief。
- **用 LLM 代替思考**：语言模型可以帮你扩写字幕或改写描述，但不会知道你的主题卡；工作台里的 LLM 扩写是可选功能，需你自填端点与 Key。

## 接下来

进入 [第 04 课：本地部署](../l04-local-deploy/) 把 prompt 与 seed 跑在自己的显卡上；或先读 [AI 音乐工坊的 S0–S6 流程](../../how-it-works/) 看这些规则在管线中的位置。
:::

::: en
A first misconception about AI music is that longer, more mystical prompts are better. In this studio, a prompt is only the **translation layer of a brief**: first a structured theme card, then one entry prompt per model. Otherwise, after changing three words, switching models and altering duration, you cannot tell what caused the score change.

```image
{"src":"assets/images/studio-learning-path.svg","alt":"The eight-lesson path highlighting lesson 03, prompts and seeds: shared-brief decomposition and fixed-seed reproduction.","alt_en":"The eight-lesson path highlighting lesson 03, prompts and seeds: shared-brief decomposition and fixed-seed reproduction.","caption":"Original diagram: lesson 03 in the course path; prompt and seed control underpin later comparisons and MV reproduction.","caption_en":"Original diagram: lesson 03 in the course path; prompt and seed control underpin later comparisons and MV reproduction.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## First write a seven-dimension theme card

Every batch-01 theme starts as a structured card covering at least seven things: **genre/scene, mood, song form, BPM range, key, instruments and timbre, and vocal or instrumental (with lyrics if vocal)** — plus target duration, looping and visual direction. Theme 1-01, “sweet pop love song · summer-night confession”, specifies a female pop vocal, BPM, section order, chorus hook and a 48-second target instead of just “summer sweet song”.

The card is stored as `theme.json`, lyrics as `lyrics/lyrics.txt` with one line per lyric and a controlled line count. This gives the ASR lyric gate a ground truth to align against. **Without a structured theme card there is no fair same-brief comparison.**

## Compile into four model entry prompts

The S1 prompt compilation translates the shared master brief into prompts each model understands, keeping semantics consistent rather than copying words: vocal themes state language, gender and singing style; instrumental themes forbid vocals; Stable Audio 3 Medium Base only receives instrumental prompts; ACE Music V1 Flash accepts language tags or instrumental mode. Every prompt is archived as `prompts/<model-slug>.txt` for reproduction.

Organise prompts as **subject → genre → mood → arrangement layers → rhythm and key → vocals/instrumental → exclusions**. That is more stable than piling adjectives. Avoid artist names you cannot verify or copyrighted melodies, and avoid empty phrases like “highest quality, masterpiece” that do not improve proxy scores.

## Seed, duration and key: lock what should not change

Fair comparison means **same theme, same prompt semantics, same seed, same target duration and key**. Batch-01 S2 runs all four models with a shared seed and duration; if native sample rates differ, S3 mastering resamples to 48 kHz, -16 LUFS and true peak no higher than -1 dBTP.

Why lock seed? It fixes noise initialisation, reducing run-to-run variance as a noise source. Why lock duration? Duration changes song form and dynamic metrics. Why lock key? Key changes distort “mood fit” judgements.

## Lesson action: change only one variable

1. Pick a published theme such as 4-01 city folk; open `https://studio.midicn.com/theme.html?id=4-01` to read its brief, lyrics and four-model comparison.
2. On a local setup, run ACE-Step 1.5 XL Turbo twice with the same prompt and seed: unchanged first, then with BPM raised by 8–10 only.
3. Compare duration, tempo, proxy score and lyric gate; leave every other variable alone.
4. Then change only one adjective, e.g. “warm” to “cool”, and compare again.
5. Record prompt, seed and parameters for both runs: **if you changed two things, do not attribute the difference to one of them.**

Without a local setup, audition the four versions on theme pages and practise hearing arrangement differences — also a single-variable observation.

## Common pitfalls

- **Overlong lyrics**: too many lines for the duration make the model swallow words; a vocal theme must pass the local ASR lyric-completeness gate (100% of lines sung), so write fewer lines.
- **Contradictory prompts**: “minimal piano” and “full orchestra” together force random choices.
- **Treating seed as a quality switch**: it only controls reproducibility; changing it does not replace revising the brief.
- **Using an LLM instead of thinking**: a language model can expand subtitles or descriptions but does not know your theme card; workbench LLM expansion is optional and needs your own endpoint and key.

## Next

Go to [Lesson 04: local deployment](../l04-local-deploy/) to run prompts and seeds on your own GPU, or read [the S0–S6 pipeline](../../how-it-works/) to see where these rules sit.
:::
