---
id: "model-netease-tianyin"
site: "ai"
cat: "I"
title: "网易天音"
title_en: "NetEase Tianyin"
summary: "作词、编曲、演唱分三段做，中文初稿快，成品要自己收。"
summary_en: "Lyrics, arrangement and singing in three stages; fast Chinese drafts, finish them yourself."
level: standard
tags: ["模型档案", "中文歌曲", "作词", "编曲"]
tags_en: ["model profile", "Chinese songs", "lyric writing", "arrangement"]
alias: ["天音", "网易天音", "天音 AI 写歌"]
order: 204
model_vendor: "网易（网易云音乐）"
model_form: "网页服务"
model_input: ["文本", "歌词", "参考音频"]
model_output: ["音频", "分轨"]
model_licence: "词曲编唱的产出归属、商用与发行按网易天音与网易云音乐的服务条款；活动规则与付费档会变"
model_verified: "2026-11-28"
links: ["[[glossary:strophic-form]]", "[[instrument:zheng]]", "[[glossary:mechanical-license]]"]
instances: []
sources:
  - https://tianyin.music.163.com/editor/
  - https://tianyin.music.163.com/terms/user-agreement
updated: 2027-01-02
example_mode: "references"
example_basis: "本页介绍网易天音服务，应以当前官方工作台和服务协议核对功能及可用范围；普通曲库MIDI并非天音输出，不能证明咬字、导出档位或服务许可状态。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 作词、编曲、演唱分三段

天音把写歌拆成三个工作区：AI 作词按主题与词格给候选，AI 编曲按风格出伴奏，AI 演唱把词与旋律合成人声。也可以一键从主题出整首初稿，再回到三个工作区改。它面向没有乐理基础的人，界面把和弦、配器等术语藏起来，代价是精细控制少。想改一个鼓的过门或一句和声，通常要导出到 DAW 再做。

输入可以是一句主题、一段随笔、几行歌词，或者一段参考音频；输出是带人声的立体声，部分版本与档位支持分轨导出。生成后能改词、改旋律、换声线、调混响。它的强项是把想法变成能听的 demo，不是把 demo 变成发行级母带。初稿出来以后，编曲的层次、鼓的律动、人声的呼吸，仍要自己补。

| 环节 | 能改的 | 交付时注意 |
|---|---|---|
| 作词 | 主题、词格、段落 | 声调与重音 |
| 编曲 | 风格、乐器、速度 | 低频与鼓的密度 |
| 演唱 | 声线、情绪、混响 | 咬字与换气 |
| 导出 | 混音、部分分轨 | 格式与采样率 |

## 上手操作

1. 写主题：把用途、风格、时长、段落写成需求单，参见[配乐时间表](../music-brief-template/)。
2. 作词：给主题与词格，逐句挑候选，把重音放在强拍，长音留给开口音。
3. 编曲：选风格、乐器与速度，先定低频与鼓的密度再管铺底。
4. 演唱：选声线与情绪，逐句标出咬字与换气的问题时间点。
5. 改稿：一次只改一个主要变量，保留改前改后两版，参见[候选试听记录](../generation-review-sheet/)。
6. 导出：核对格式、采样率、分轨权限，逐文件打开检查。
7. 发行前：填署名、AI 标识与版权信息，按当前服务协议核对。

## 图示：三段工作区怎么接

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 想改一个鼓过门却全曲重生成：把该段导出到 DAW 局部修，不重跑整曲。
- 中文咬字像念经：把重音放到强拍，长音留给开口音，避免连续高平调。
- 同一伴奏换旋律：模板化导致雷同，先改配器层次与鼓的律动再定稿。
- 拼两句像换人：人声跨次一致性一般，整段重生成比拼接稳。
- 把平台许可当著作权：一键发行省事，但署名、AI 标识与版权信息仍要自己填；平台许可不等于著作权，也不等于不侵权。
- 把活动规则写成长期档位：付费档与额外授权会变，按核验日记录。

## 相关条目

进一步对照：[[glossary:strophic-form]]、[[instrument:zheng]]、[[glossary:mechanical-license]]。
:::

::: en
## Lyrics, arrangement and singing in three stages

Tianyin splits songwriting into three work areas: lyric assistance proposes lines from a theme and a syllable pattern, arrangement builds a backing from a style, and singing synthesises words and melody into a voice. You can also generate a whole draft from a theme and return to the three areas to revise. It targets people without theory training, so chords and arrangement terms stay hidden, at the cost of fine control. Changing a drum fill or one harmony usually means exporting to a DAW.

Input can be a theme line, a short note, a few lyric lines or a reference clip; output is stereo with vocals, and some versions and tiers export stems. After generation you can rewrite words, adjust melody, swap voices and change reverb. Its strength is turning an idea into a listenable demo, not turning a demo into a release master. Arrangement depth, drum groove and vocal breath still need your work.

| Stage | What you can change | Check before delivery |
|---|---|---|
| Lyrics | Theme, syllable pattern, sections | Tones and stresses |
| Arrangement | Style, instruments, tempo | Low end and drum density |
| Singing | Voice, mood, reverb | Diction and breath |
| Export | Mix, some stems | Format and sample rate |

## Walkthrough

1. Write the theme: purpose, style, duration and sections in a brief; see the [music brief](../music-brief-template/).
2. Lyrics: give theme and syllable pattern, pick candidates line by line, put stressed syllables on strong beats and long notes on open vowels.
3. Arrangement: choose style, instruments and tempo, settling low end and drum density before the bed.
4. Singing: choose voice and mood, marking diction and breath problems with time points line by line.
5. Revise: change one main variable per round and keep both versions; see the [candidate review record](../generation-review-sheet/).
6. Export: check format, sample rate and stem permission, opening every file.
7. Before release: fill credits, AI disclosure and rights data against the current agreement.

## Diagram: how the three work areas connect

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a thirty-second guofeng short-video draft

Enter one theme line and four lyric lines, generate a whole draft, then return to the three areas. In lyrics, move a run of high level tones onto strong beats so diction returns from chanting to speech. In arrangement, the drum fill repeats, so export and replace it in the DAW. In singing, two stitched lines sound like different singers, so regenerate the whole section instead of stitching. At export, the current tier offers stereo only and no project file, so mark stem delivery unmet and re-record the key track by hand.

| Check | Recorded value | Verdict |
|---|---|---|
| Lyric tones | High level tones moved to strong beats | Improved |
| Drum fill | Repetitive and dense | Needs DAW repair |
| Vocal consistency | Stitched lines sound like two singers | Regenerate |
| Export | Stereo only, no session | Unmet |
| Release data | Credits and AI disclosure pending | To do |

## Troubleshooting

- Wanting to change one drum fill but regenerating the whole song: export that section and repair it locally in a DAW.
- Chinese diction sounding like chanting: put stressed syllables on strong beats and long notes on open vowels, avoiding runs of high level tones.
- The same backing with a different tune: templates cause similarity, so change arrangement depth and drum groove before finalising.
- Two stitched lines sounding like different singers: cross-run consistency is modest, so regenerating the whole section is steadier than stitching.
- Platform licence mistaken for copyright: one-click release saves steps, but credits, AI disclosure and rights data are still yours to fill; a platform licence is not copyright and does not establish non-infringement.
- Campaign rules written as permanent tiers: paid tiers and extra terms change, so record them with a verification date.

### Related entries

See also: [[glossary:strophic-form]], [[instrument:zheng]], [[glossary:mechanical-license]].
:::
