---
id: "lab-l06-vocals-lyrics-editability"
site: "ai"
cat: "COURSE"
title: "第 6 课 · 人声、歌词、发音、换气与可编辑导出"
title_en: "Lesson 6 · Vocals, Lyrics, Pronunciation, Phrasing and Editable Exports"
summary: "让歌词唱得清、改得对、可交付：分词、发音、换气与可编辑导出的边界。"
summary_en: "Make lyrics singable and deliverable: phrase layout, pronunciation, breathing and what editable export really means."
level: "page"
tags: ["课程", "人声", "歌词", "发音", "可编辑导出"]
tags_en: ["course", "vocals", "lyrics", "pronunciation", "editable exports"]
alias: ["AI 音乐实验室第 6 课", "人声制作", "歌词发音", "lab l06"]
order: 107
links: []
sources:
  - https://github.com/ace-step/ACE-Step
  - https://github.com/multimodal-art-projection/YuE
  - https://github.com/openai/whisper
  - https://github.com/facebookresearch/demucs
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

器乐片段可以靠氛围过关，人声不行：一个字唱错、一口气断错位置，听众立刻出戏。这一课不要求你会声乐，而是给你一套**写词—试唱—核对—导出**的检查流程，并明确「可编辑」在不同工具里到底意味着什么。

> 版本提醒：各模型对歌词语言、段落标签、旋律/曲谱编辑的支持不同，例如 ACE-Step 类模型以标签与歌词配合生成，YuE 系模型强调符号化/曲谱规划，MusicGen、Stable Audio Open 1.0 等则主要面向器乐或音频片段而非完整歌曲人声。使用前查当前模型卡，不要把某一家功能当成全部模型通用。

## 学习目标

- 把歌词整理成模型可读、歌手能唱、自己能核对的格式；
- 用短句试唱找出多音字、吞字、连读、结尾辅音等问题；
- 在时间与节拍上检查换气、停顿和句尾处理；
- 分清「混合成品、分轨、干声、MIDI、工程文件」各自的编辑能力；
- 对歌词版权、声音同意、真人模仿与平台条款做基本核对。

## 前置条件

- 完成第 4 课 brief，确定歌曲语言、时长、段落和情绪；
- 有一段伴奏或能生成伴奏的模型；如使用云端人声，按第 3 课完成数据分级；
- 新建 `30-edit/LYRICS-v01.md` 和 `vocals-check.md`。

## 一、先写「可唱」的歌词，而不是「可读」的文案

### 1. 段落标签与句子长度

多数歌词生成工具支持方括号结构标签（具体写法以模型文档为准，下面为常见示例）：

```
[zh]
[Verse 1]
夜班末班车 停在旧路口
便利店的灯 还亮着不走
[Pre-Chorus]
我把没说完的话 折进衣袖
[Chorus]
别回头 风会替我问候
...
```

- **一段一功能**：主歌叙事、预副歌蓄力、副歌记忆点；不要把所有句子写成一个长段。
- **一行一乐句**：一行对应一口气或一个乐句，通常 6–12 个音节较容易唱；太长就拆行，太短就合并。
- **押韵服务于旋律**：不必每句都押，关键句（副歌首句、句尾）保持元音开口度接近，更容易唱响。
- **语言标记**：若模型要求 `[zh]`、`[en]` 等语言前缀或标签，按模型 README 写；不要混用未经支持的标记。
- **先定发音稿**：多音字、数字、缩写、英文外来词先写清读法；支持拼音/注音提示的模型可用提示，不支持时换成同义表达或拆句，而不是期待模型猜对。

### 2. 歌词—时长—小节换算

结合第 4 课的小节表，给每段分配行数：

- 90 BPM、4/4，每小节 2.67 秒。副歌若 8 小节，共约 21.3 秒；若写 8 行，平均每行约 2.67 秒，字数要配合速度。
- 一行字太多时先删形容词，而不是让模型加速吞字；一行字太少且旋律拖得很长时，考虑加衬词或延长尾音。
- 在 `LYRICS-v01.md` 里标注每段的「行数 / 预计秒数 / 功能」，改词时同时看时间表。

## 二、发音与咬字：先试短句，再生成整首

不要一上来生成完整 3 分钟歌曲。先抽取副歌 2–4 行做 8–15 秒试唱（以模型支持为准），逐项听。

| 问题 | 常见表现 | 优先修改 |
|---|---|---|
| 多音字读错 | 同形字被读成高频读音 | 换同义词/拆句；查模型是否支持发音提示 |
| 吞字/含糊 | 介词、助词或句尾辅音消失 | 缩短一行音节数，拉宽拍位，减少密集齿音 |
| 声调/重音错 | 中文变调不自然，英文重音落在错音节 | 用更简单句式，或把关键词移到重拍 |
| 节奏挤 | 一行字被压进太少音符 | 删字、拆成两行、增加对应小节 |
| 结尾被切 | 尾音/鼻音/辅音被截断 | 给最后一句留 1–2 拍尾音，检查选区/时长 |
| 不自然连读 | 两句之间没有呼吸，或字间粘在一起 | 用标点、换行或短休止隔开乐句 |

**判断标准**：把试唱放给一个没看过歌词的人听，请对方写下听到的词；错处与你怀疑的位置一致就修改，不要只凭「感觉差不多」。

## 三、换气、停顿与乐句处理

- **先看波形，再听呼吸**：在 DAW 或音频编辑器里看每句前后的空隙，至少留半拍到一拍的空间；不是所有模型都会自然换气，缺气口时可用编辑剪开并加短淡入淡出。
- **英语结尾辅音**：`s / t / k / d` 等如果完全消失会听不清；必要时补录/补生成一句，或在混音里给 3–5 kHz 一点存在感，但不要靠激励器硬救。
- **一句一版本**：如果只有某一句发音差，优先局部重绘或替换单句（第 5 课），不要整首重来。
- **人声是编曲的一部分**：主歌不要过密，副歌可以叠双轨/和声；但合成人声叠太厚容易糊，先保留一条清楚的主唱干声作底。

## 四、分清五种「可编辑」，别被导出格式骗了

| 产物 | 你能改什么 | 不能改什么 | 适合交付给谁 |
|---|---|---|---|
| 混合成品（WAV/MP3） | 整体音量、剪辑、均衡、动态、响度 | 单独改某个音、去掉鼓、改一句歌词 | 只做最终播放的客户 |
| 分轨（vocals / drums / bass / other） | 各声部平衡、混响、替换、重混 | 分离不完美处仍带串音；不等于原始工程 | 混音师、二次编曲 |
| 主唱干声 + 伴唱 | 贴唱、修音高、加效果、重新编曲 | 改唱词内容需重生成/补录 | 制作人、后期 |
| MIDI / 曲谱（旋律与歌词） | 逐音改音高、节奏、力度，换音色重编 | 不能保留原合成人声音色；需要重新演唱/合成 | 编曲、要版权的甲方 |
| 完整 DAW 工程（含素材） | 轨道、自动化、效果器、版本 | 取决于模型/素材许可是否能交付源文件 | 接手制作人、长期维护 |

**关键判断**：把混合成品丢给分轨工具得到的是「分离轨」，不是模型生成的原始干声；分离会引入伪影与串音，也不是无损可逆的。交付前在 README 里写清是「原始分轨」还是「后期分离」。

## 五、推荐流程：先定编辑目标，再选工具

1. **只做小样/提案**：完整歌曲模型出混合成品即可，标注不可逐音编辑、不可商用风险按条款核对；
2. **要做正式发行/混音**：优先选能导出干声、分轨或曲谱/MIDI 的方案；如果本地只有混合输出，考虑用分轨做后期，但把降质风险写清；
3. **要改词/改旋律**：优先有曲谱/MIDI/可重生成段落的流程，或云端导出 stem + 重新生成单句；
4. **涉及真人声音**：必须取得声音权利人的书面同意（范围、期限、地域、是否可商用、是否可再授权），不要用「像某歌手」的提示或未授权参考音做音色克隆。

## 六、授权与合规边界

- **歌词版权**：自己写的歌词保留原稿与时间戳；用 AI 辅助改词不自动改变原词来源；引用他人歌词需授权。
- **声音/肖像**：合成声音若模仿可识别真人，可能涉及声音权益、形象权或平台规则；平台条款不替代权利人同意。
- **训练数据与输出**：模型权重许可与平台条款分开核对；输出是否可商用、是否需披露、是否允许客户再授权，按第 13、14 课逐项确认。
- 不要生成诽谤、色情、仇恨或冒充真实人物的歌词/声音；平台审核与法律风险都属于项目风险。

## 本课验收

- [ ] 我的歌词按段落和乐句排版，每段行数/预计秒数能对上第 4 课时间表；
- [ ] 我用短句试唱找到了至少一处发音或节奏问题，并记录了修改前后；
- [ ] 我在 DAW/编辑器里检查了至少两处换气/停顿和一句尾音；
- [ ] 我能说清交付的是混合、分离轨、干声、MIDI 还是工程文件；
- [ ] 我没有把分离轨写成「原始干声」，没有用未授权真人声音或歌词；
- [ ] 涉及云端的部分记录了平台、日期和条款查阅结论。

下一课处理另一半：把成品拆成分轨、修复问题、做混音与局部返修，而不是一有问题就整首重生成。

返回[栏目目录](../lab-index/)；上一课：[第 5 课 · 生成控制](../lab-l05-generation-control/)。

## 半音偏差与咬字音高

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "interval", "a": "C4", "b": "C#4", "label": "C4–C#4 小二度", "label_en": "C4–C#4 minor second", "hint": "浏览器合成示意；用相邻半音核对唱词音高，再判断跑调是演唱、修音还是导出移调。", "hint_en": "Browser-synthesised illustration; use adjacent semitones to check sung pitch before blaming tuning or export.", "hint2": "先分开听两个音，再听合在一起的关系。"}
```

:::

::: en

An instrumental clip can pass on atmosphere; vocals cannot. One wrong word or a breath in the wrong place pulls the listener out. This lesson gives a **write—audition—check—export** workflow and clarifies what "editable" actually means in different tools.

> Version note: support for lyric languages, section tags and score editing differs by model. ACE-Step-style models pair tags with lyrics; YuE-family models emphasise symbolic/score planning; MusicGen and Stable Audio Open 1.0 mainly target instrumental or audio clips rather than full-song vocals. Check the current model card; do not generalise one family's features to all.

## Learning goals

- Format lyrics so a model can read them, a singer can phrase them and you can check them;
- Use short auditions to find polyphonic characters, swallowed syllables, liaison and final consonants;
- Check breaths, pauses and phrase endings against time and bars;
- Distinguish mixed masters, stems, dry vocals, MIDI and session files by what they can edit;
- Check lyric copyright, voice consent, real-person imitation and platform terms.

## Prerequisites

- Lesson 4 brief complete: language, duration, sections and mood defined;
- A backing track or a model that can make one; for cloud vocals, classify assets per Lesson 3;
- Create `30-edit/LYRICS-v01.md` and `vocals-check.md`.

## 1. Write lyrics that can be sung, not just read

### 1. Section tags and line length

Most lyric tools support bracketed section tags (check model docs for exact syntax; common example):

```
[en]
[Verse 1]
Last train home stops by the old crossroads
The corner store light still refuses to close
[Pre-Chorus]
I fold the words I never said into my sleeve
[Chorus]
Don't look back, let the wind ask for me
...
```

- **One function per section**: verse tells the story, pre-chorus builds, chorus carries the hook.
- **One phrase per line**: each line maps to one breath or musical phrase; 6–12 syllables is often comfortable. Split long lines, merge short ones.
- **Rhyme serves melody**: you do not need every line to rhyme; matching vowel openness at key line endings helps the hook project.
- **Language tags**: use `[zh]`, `[en]` or a leading language code only if the model README requires it.
- **Pronunciation script first**: polyphonic characters, numbers, abbreviations and loanwords need an intended reading. Use phonetic hints where supported; otherwise paraphrase or split the line instead of hoping the model guesses.

### 2. Lyrics—duration—bar arithmetic

Use the Lesson 4 bar table to assign lines:

- At 90 BPM in 4/4 a bar is 2.67 s; an 8-bar chorus lasts 21.3 s. Eight lines average 2.67 s each, so syllable count must fit the tempo.
- If a line is too dense, cut adjectives rather than making the model rush. If too sparse, add a connecting word or sustain the vowel.
- In `LYRICS-v01.md` note "lines / estimated seconds / function" for each section; check the timeline whenever you rewrite.

## 2. Pronunciation and diction: audition short lines first

Do not generate a full three-minute song immediately. Take 2–4 chorus lines for an 8–15 second audition and listen closely.

| Problem | What it sounds like | First fix |
|---|---|---|
| Wrong polyphonic reading | Character uses its most common reading | Swap synonym/split line; check phonetic hints |
| Swallowed syllables | Prepositions, particles or final consonants vanish | Fewer syllables per line, wider placement, fewer sibilants |
| Tone/stress errors | Unnatural Mandarin tone or English stress on wrong syllable | Simpler syntax; move keyword to a strong beat |
| Cramped rhythm | Many words squeezed into few notes | Cut words, split lines, add bars |
| Cut ending | Final vowel/nasal/consonant chopped | Give the last line 1–2 beats and check duration/selection |
| Unnatural liaison | No breath between phrases or words glued together | Punctuation, line breaks or short rests |

**Test**: play the audition to someone who has not seen the lyrics and ask them to write down what they hear. Fix the places where they misheard the same thing you suspected; do not rely on "close enough".

## 3. Breaths, pauses and phrasing

- **Look at the waveform, then listen for breaths**: inspect gaps before/after each line; leave at least half a beat where possible. Not every model breathes naturally; edit a small gap with short fades if needed.
- **English final consonants**: if `s / t / k / d` vanish, intelligibility drops. Regenerate/record the line or add a little presence around 3–5 kHz in the mix; do not rely on exciters to fix it.
- **One line, one version**: if only one line is bad, inpaint or replace that line (Lesson 5), not the whole song.
- **Vocals are arrangement**: keep verses sparse and add doubles/harmonies in choruses where useful; stacked synthetic vocals turn muddy easily, so keep one clear lead dry track as the foundation.

## 4. Five meanings of "editable"

| Deliverable | What you can edit | What you cannot | Best for |
|---|---|---|---|
| Mixed master (WAV/MP3) | Overall level, edits, EQ, dynamics, loudness | One note, drums, one lyric | Clients who only need playback |
| Stems (vocals/drums/bass/other) | Balance, reverb, replacement, remix | Separation bleed remains; not the original session | Mixers, rearrangers |
| Lead dry vocal + backing | Comping, pitch, effects, new arrangement | Changing lyrics needs regeneration/recording | Producers, post |
| MIDI / score (melody + lyrics) | Note pitch, timing, velocity, new sounds | Original synthetic voice timbre; needs re-singing/synthesis | Arrangers, clients needing editable notes |
| Full DAW session (with assets) | Tracks, automation, effects, versions | Depends on licence to deliver source assets | Handoff producers, long-term work |

**Key point**: separating a mixed master with a stem tool gives "separated stems", not the model's original dry vocal. Separation adds artefacts and bleed and is not lossless. State "original stems" vs "post-separated" in the README.

## 5. Recommended route: pick the editing target first

1. **Demo/pitch only**: a full-song model's mixed output is enough; mark that note-level editing is unavailable and check commercial terms.
2. **Release or mix**: prefer tools that export dry vocals, stems or scores/MIDI. If local output is mixed only, stem separation can support post-production, but record the quality risk.
3. **Change lyrics or melody**: prefer score/MIDI/section regeneration, or cloud stems plus single-line regeneration.
4. **Real voices**: obtain written consent from the voice rights holder (scope, term, territory, commercial use, sublicensing). Never prompt "like [singer]" or clone from an unauthorised reference.

## 6. Licence and compliance boundaries

- **Lyric copyright**: keep drafts and timestamps of your own lyrics; AI-assisted edits do not automatically change the source of the words. Quoting others' lyrics needs permission.
- **Voice/likeness**: synthetic voices imitating an identifiable real person may engage voice/likeness rights or platform rules; platform terms do not replace consent.
- **Training data and outputs**: check weight licences and platform terms separately; confirm commercial use, disclosure and client sublicensing in Lessons 13–14.
- Do not generate defamatory, sexual, hateful or impersonating lyrics/voices; moderation and legal risk are project risks.

## Self-check

- [ ] Lyrics are laid out by section and phrase, and line counts/estimated seconds match the Lesson 4 timeline;
- [ ] A short audition found at least one pronunciation or timing issue, with before/after recorded;
- [ ] I checked at least two breaths/pauses and one phrase ending in a DAW/editor;
- [ ] I can state whether I am delivering a mix, separated stems, dry vocal, MIDI or session;
- [ ] I did not call separated stems "original dry vocals", and used no unauthorised voices or lyrics;
- [ ] Any cloud stage has platform, date and terms-check result recorded.

Next, handle the other half: split finished audio into stems, repair problems, mix and do local revisions instead of regenerating the whole track whenever something is wrong.

Back to [the catalogue](../lab-index/); previous: [Lesson 5 · Generation Control](../lab-l05-generation-control/).

## Semitone offset and sung pitch

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "interval", "a": "C4", "b": "C#4", "label": "C4–C#4 小二度", "label_en": "C4–C#4 minor second", "hint": "浏览器合成示意；用相邻半音核对唱词音高，再判断跑调是演唱、修音还是导出移调。", "hint_en": "Browser-synthesised illustration; use adjacent semitones to check sung pitch before blaming tuning or export.", "hint2": "先分开听两个音，再听合在一起的关系。"}
```

:::
