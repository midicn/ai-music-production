---
id: "pillars/ai-lyrics-prompting-playbook"
site: "ai"
cat: "B"
title: "AI 歌词与提示词手册：把“好听”写成可执行的约束"
title_en: "AI Lyrics and Prompting Playbook: Turning “Sounds Good” into Executable Constraints"
summary: "主题卡、可唱歌词、七层提示词、seed 与同题对比的本地 AI 音乐提示词手册。"
summary_en: "A reusable local AI music prompt playbook: theme cards, singable lyrics, seven prompt layers, seeds and same-brief comparison."
level: "page"
tags:
  - "AI音乐"
  - "提示词"
  - "歌词"
  - "工作流"
  - "可复现"
tags_en:
  - "AI music"
  - "prompting"
  - "lyrics"
  - "workflow"
  - "reproducibility"
alias:
  - "AI 音乐提示词"
  - "AI 写歌词"
  - "提示词模板"
  - "AI music prompting"
order: 1105
links:
  - "[[glossary:strophic-form]]"
  - "[[glossary:meter]]"
  - "[[glossary:timbre]]"
sources:
  - "https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline"
  - "https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/core/lyric_check.py"
  - "https://studio.midicn.com/"
updated: 2027-01-02
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
content_type: article
---

::: zh
“帮我写一首好听的古风歌”不是提示词，是许愿。模型能稳定执行的是**具体、彼此不冲突、能被检查的约束**。本文给出一套在本地 AI 音乐工作流里反复使用的写法：先把主题写成主题卡，再把主题卡编译成分层提示词，最后用 seed 与同题对比验证它是否真的有效。

需要先明确：不同模型对提示词格式的偏好不同，ACE-Step 1.5 XL Turbo、MiniMax Music 3、ACE Music V1 Flash INT8 与 Stable Audio 3 Medium Base 的入口模板也不完全一样。下面给的是**语义层**的结构，落地时再由 Studio 的提示词编译器翻译成各模型入口格式，保证同题语义一致。

## 一条好提示词必须回答的七个问题

1. **做什么**：歌曲、器乐、循环背景、片头，还是某段剧情的配乐？
2. **什么风格**：流派、年代感、参考气质，用音乐术语而不是空泛形容词。
3. **谁在演奏**：主奏乐器、编制大小、人声类型与语言。
4. **什么速度与律动**：BPM 范围、拍号、节奏密度，是稳还是切分。
5. **什么结构**：前奏、主歌、预副歌、副歌、桥段、尾奏各要多长。
6. **什么情绪弧线**：从哪里开始、在哪推到高点、最后落在哪里。
7. **不要什么**：不削波、不突然结束、不模仿真实歌手、不出现不相关语言。

把这七个答案写进提示词，模型才有机会给出可比较的结果。只写“高级、震撼、大气”，十个模型会给你十种互相无法比较的猜测。

## 主题卡：把题面锁死

主题卡是提示词的上游。它至少包含：主题 ID、七维标签、曲式、BPM、调性、时长、是否循环、seed、歌词或 master brief、画面方向。写主题卡时要注意三点：

- **一个主题只解决一个场景**：不要在同一张卡里既要婚礼又要悬疑。
- **参数要可执行**：写“96 BPM、G 大调、150 秒、主歌—预副歌—副歌—桥段—副歌”，不要写“中速、明亮、长一点”。
- **画面方向只服务主题**：MV 的画面提示词从主题卡派生，不额外引入与歌曲无关的剧情。

主题卡一旦定稿，同一批对比里不再修改；要改就新开版本号并记录原因。

## 歌词：先能唱，再谈文采

AI 唱歌的难点是“字要装进旋律里”。写歌词时按下面的顺序检查：

- **每行字数适中**：中文歌词每行 7–14 字通常更稳，长短句交替要有呼吸位；一行塞进二十多个字，最容易出现含糊或漏唱。
- **句尾留换气**：连续长句中间加短句或停顿，副歌前留半拍空间。
- **押韵自然**：优先服务语义与可唱性，不要为了押韵硬塞生僻词；同一段韵脚统一，段落之间可以换韵。
- **结构可唱**：主歌叙事、预副歌蓄力、副歌给记忆点、桥段换视角；每段行数不要相差太大，方便模型学习段落。
- **给歌名与情绪提示**：歌名帮助收束主题，情绪提示说清“克制的遗憾”还是“明亮的告白”。
- **避免真实人名与歌手模仿**：不写“像某位真实歌手的声音”，既违反平台规则也容易触发模型拒绝。

写完后大声读一遍，或者用本地语音合成读一遍：读起来拗口的地方，唱出来大概率更拗口。

## 提示词七层结构：可以直接套用的模板

下面的模板适合人声歌曲，器乐版把“人声”一层换成“主奏乐器”：

```
【任务】生成一首 {时长} 秒的 {语言} 人声歌曲，输出规格 {采样率/声道}。
【主题】{主题一句话}；情绪弧线：{开头情绪} → {高潮情绪} → {结尾情绪}。
【风格】{流派}，{年代/地域气质}；参考乐器编制：{乐器1、乐器2、乐器3}。
【人声】{男声/女声/合唱}，{音域与音色描述}，咬字清晰，中频突出。
【结构】前奏 {x} 秒 → 主歌 → 预副歌 → 副歌 → 桥段 → 副歌 → 尾奏。
【节奏与调性】{BPM} BPM，{调性}，{律动描述}。
【禁止】削波、爆音、突然截断、含糊吞字、未授权歌手音色模仿、无关语言。
```

器乐模板则把结构改为“起—承—转—合”，把“人声”换成主奏乐器与音色质感，例如“钢琴为主、弦乐铺底、低频克制”。Stable Audio 3 Medium Base 这类纯器乐模型不需要歌词行，但需要更清楚的情绪与场景描述。

## 负面提示词怎么写才有效

负面提示词不是“写得越多越好”，而是写**你在这个主题里最可能翻车的点**。常见负面项分四类：

- **音频质量**：削波、爆音、底噪过大、突然静音、提前结束。
- **人声问题**：吞字、漏唱整段、语言漂移、音色突变、过度修音。
- **结构问题**：没有尾奏、段落重复单调、副歌没有抬升。
- **权利问题**：模仿真实歌手、复制现有歌曲旋律、使用未授权采样。

把负面项写成可观察的结果，而不是“难听”“低级”这类主观词。

## seed、参数与同题对比

**seed 不是保证一模一样的魔法按钮，但它是同题比较的前提。** 在同一模型内，固定 seed、BPM、调性、时长、歌词与提示词，你才能判断改的是哪一个变量；换模型时保留同一组参数，才能比较模型差异。记录至少包括：

| 字段 | 为什么必须记 |
|---|---|
| 模型全名与权重哈希 | 同名不同版本是两种模型 |
| seed | 复现同一次随机采样 |
| BPM、调性、时长、循环 | 题面核心参数 |
| 提示词与负面提示词 | 解释结果差异 |
| 歌词或 master brief 版本 | 防止中途偷改题 |
| 输出哈希与 QA | 证明交付的就是这一版 |

同题对比时一次只改一个维度：先固定歌词比较模型，再固定模型比较混音提示词，不要一口气全改。

## 常见错误与修正

- **堆风格词**：把“爵士、电子、交响、古风”堆在一起。修正：选一个主动派，其他最多作为配器点缀。
- **提示词与歌词冲突**：歌词写失恋，风格写欢快庆典。修正：先定情绪，再定风格。
- **结构没写**：只写“一首歌”。修正：写清各段顺序与大致时长。
- **一行太多字**：副歌整段漏唱。修正：拆短句、留换气，再用歌词门禁核对。
- **忽略输出规格**：不同模型采样率不同，直接混剪会变调或爆音。修正：母带阶段统一到同一采样率与声道。
- **只看第一版**：一次生成定生死。修正：同题至少三版，先过 QA 再复听。

## 常见问题

### 提示词用中文还是英文更好？

取决于模型与入口模板。有些模型对英文风格标签更稳，有些对中文歌词与描述更敏感。关键是同题对比时保持语义一致；不要一个模型用中文、另一个用英文后直接比较结果。

### 歌词需要写标点符号吗？

需要基本断句，但不要依赖标点控制节奏。更可靠的是控制每行字数与段落结构；标点只作为语义停顿的辅助。

### 为什么同样的提示词，两次生成差很多？

扩散或采样模型具有随机性；seed、模型版本、量化方式、采样步数、CFG 与显存状态都可能影响结果。先固定所有变量复现，再判断差异来自哪里。

## 下一步

把提示词放进完整流程：读[从主题卡到成片的七步管线](../ai-song-to-mv-pipeline/)；生成后读[AI 混音与质量验收](../ai-music-mixing-qa/)；需要核对模型许可时回到[AI 音乐商用许可总览](../ai-music-commercial-license/)。

### 关联条目

[[glossary:strophic-form]]、[[glossary:meter]]、[[glossary:timbre]]
:::

::: en
“Write me a nice ancient-style song” is a wish, not a prompt. Models execute **specific, non-conflicting, checkable constraints**. This playbook covers theme cards, singable lyrics, a layered prompt template, negative constraints, seeds and same-brief comparison for local AI music.

## Seven questions every good prompt answers

What are you making, in which genre, with which instruments and voice, at what tempo and groove, in what structure, along which emotional arc, and with what prohibitions? Write answers in musical terms instead of empty adjectives.

## Theme card: lock the brief

Record the topic ID, dimensions, form, BPM, key, duration, loop flag, seed, lyrics or master brief and visual direction. One card addresses one scene. Use executable values: “96 BPM, G major, 150 seconds, verse–pre-chorus–chorus–bridge–chorus”, not “medium tempo, bright”.

## Lyrics: singable before literary

Keep Chinese lines roughly 7–14 characters, leave breathing room, rhyme naturally, vary long and short lines, and keep section shapes consistent. Avoid real singer names or voice imitation. Read the lyric aloud after drafting; awkward speech rarely becomes graceful singing.

## A seven-layer prompt template

```
[Task] Generate a {duration}-second {language} vocal song at {sample rate/channels}.
[Theme] {one-line topic}; emotional arc: {start} → {peak} → {end}.
[Genre] {genre}, {era/regional feel}; instrumentation: {instrument 1, 2, 3}.
[Voice] {male/female/choir}, {range and timbre}, clear diction, forward mids.
[Structure] intro {x}s → verse → pre-chorus → chorus → bridge → chorus → outro.
[Rhythm and key] {BPM} BPM, {key}, {groove}.
[Avoid] clipping, pops, abrupt cut-off, mumbled words, imitation of real singers, unrelated language.
```

For instrumental models, replace voice with lead instrument and timbre, and describe the scene and emotional shape more explicitly.

## Effective negative prompts

Group avoid terms into audio quality (clipping, noise, silence, early stop), vocal issues (mumbling, skipped verses, language drift), structure issues (no outro, flat chorus) and rights issues (real-singer imitation, copied melodies, unlicensed samples).

## Seeds, parameters and same-brief comparison

Seeds are not a magic reproducibility button, but they are a precondition for controlled comparison. Record model name and weight hash, seed, BPM, key, duration, loop, prompts, lyric version, output hash and QA. Change one dimension at a time.

## Common mistakes and fixes

Stacking contradictory genre tags — choose one primary genre. Writing lyrics that conflict with the mood. Omitting structure. Overloading lines so the chorus is skipped. Ignoring sample-rate differences. Judging after one take instead of generating three versions and gating them.

## FAQ

### Should prompts be in Chinese or English?

It depends on the model and its template. Keep semantic equivalence across models; never compare a Chinese prompt on one model with an English prompt on another.

### Do lyrics need punctuation?

Basic punctuation helps phrasing, but line length and section structure control singability more reliably.

### Why do two runs with the same prompt differ?

Sampling randomness, seed, model version, quantisation, steps, CFG and memory state can all matter. Fix every variable before attributing the difference.

## Next steps

Put prompts into the [seven-step pipeline](../ai-song-to-mv-pipeline/), then review output with [AI mixing and QA](../ai-music-mixing-qa/). Check [commercial licensing](../ai-music-commercial-license/) before release.
:::
