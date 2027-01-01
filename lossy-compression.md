---
id: lossy-compression
site: prod
cat: B5
title: 有损压缩原理
title_en: How Lossy Compression Works
summary: 丢弃被掩蔽的成分换体积，代价藏在瞬态与高频里。
summary_en: Discarding masked content saves space, and the cost hides in transients and high frequencies.
level: standard
tags: [有损压缩, 心理声学, 码率, 预回声]
tags_en: [lossy compression, psychoacoustics, bitrate, pre-echo]
alias: [有损压缩, 心理声学编码, 预回声, lossy compression]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:monitoring]]"
instances:
  - atepp-001868 | 密集变奏的音符素材，可另渲染后制作编码测试（C1） | Dense-variation notes for separate rendering and codec tests (C1)
  - groove-000000 | 鼓组瞬态的源素材，不包含编码器生成的预回声（C1） | Drum-attack source material without encoder-generated pre-echo (C1)
  - thesession-000083 | 单声部旋律素材，没有不同码率的编码对照（C1） | Single-line melody without alternate-bitrate codec renders (C1)
sources:
  - 心理声学模型与掩蔽阈值的通识；音频编码教材是主要依据。
  - Opus 与 AAC 的公开测试资料——依据来自规范与听测报告。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
有损编码的难点不在让它变小，而在变小之后还能不能听不出差别。这一节从掩蔽讲起，给出从母版到候选文件的对照流程，并用三类素材说明哪些地方最容易露出代价。

## 读者前提与学习目标

开始前你需要一份无损母版、一个可以编码与解码的工具，以及一段能重复对切的听音片段。你不必先学完心理声学，但要理解采样率、码率与声道数分别描述什么。读完这一节，你应能回答四件事：有损压缩是什么、为什么代价集中在瞬态与高频、怎么在受控条件下把代价听出来、以及哪些关于码率的常见说法缺少前提。学习目标是一句可执行的流程：从同一份母版出发，在匹配时间与电平之后，说出两版之间到底差在哪里。

## 是什么：问题

有损编码不存全部样点，而是判断哪些成分人耳听不见，把它们用更少的比特表示。体积降下来，代价藏在瞬态与高频里。这里的“听不见”是特定条件下的判断：掩蔽依赖同时存在的较强声音，也依赖听音环境。把编码理解为一次有条件的取舍，而不是一次简单的删减，后面那些看似矛盾的结论就都好懂了。

## 为什么：原理

感知编码器利用听觉掩蔽、变换和量化等方法分配比特，但具体机制依编码器而异。码率受限时，部分素材可能出现预回声、带宽变化或调制伪影。联合立体声利用左右相关性，某些变换本身可以可逆；不能把联合立体声直接等同于声场变窄。原因是：预回声来自瞬态前时间窗上的量化扩散，带宽变化来自高频被更早舍弃，调制伪影来自参数随时间变化。三者都和素材有关，因此同一设置对不同音乐给出不同结果。联合立体声只是编码手段，真正决定宽度的是左右信号本身的相关性。

## 做法与参数：怎么做

选择编码器、码率和声道数时，先按目标平台与用途要求，再用困难片段试听。语音、立体声音乐和低延迟通信不能共用一个“透明”码率。保存无损母版，只在发行或访问副本上编码，避免从已有有损文件反复转码。峰值余量按编码与交付规范核对，采样峰值不能替代真峰值检查。这里的“透明”是受控听音下的结果描述，不是某个码率的固有属性；把起点设在平台推荐值附近，再用自己的素材验证，比直接套用别人的结论稳妥。

```image
{"src":"assets/images/prod-lossy-compression.svg","alt":"有损压缩原理的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for How Lossy Compression Works: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一份无损母版，记下它的采样率、位深与时长，后续所有候选都从它出发。
2. 按目标平台、用途与兼容性要求，选一组起点设置：编码器、码率与声道数各记一项。
3. 另选一段困难片段，密集音型或强瞬态都可以，用它做第一次对照。
4. 把候选解码回与母版相同的格式，匹配时间起点与电平，再做盲听。
5. 按瞬态前、持续高频、立体声定位、安静尾音四个位置逐项记录，听不出也照样记。
6. 看完文件名后复核一次，把设置、素材与结论写进交付记录，换素材时重新验证。

## 具体案例

第一个案例是 atepp-001868 的密集变奏音符素材。它适合另渲染后制作编码测试：先把音符用固定音源渲染成无损文件，再生成候选，重点听快速音符之间是否出现模糊与预回声。第二个案例是 groove-000000 的鼓组瞬态源素材。它本身不包含编码器生成的预回声，因此可以作为干净的参照；把编码后的军鼓音头与它对齐比较，才不会把源素材的短促误认为编码伪影。第三个案例是 thesession-000083 的单声部旋律素材。它本身没有不同码率的编码对照，所以要先自行生成两版，再在匹配电平后切换听。单声部最容易被误判为“怎么编都没差别”，实际上安静尾音与高频泛音最容易露出变化。三类素材分别覆盖密度、瞬态与稀疏旋律，合起来才能避免用一种音乐替所有音乐下结论。

## 怎么听出来：听什么

从同一无损母版生成候选，解码后与原版匹配时间和电平，再检查瞬态前、持续高频、立体声定位和安静尾音。先盲听再看文件名；若无法可靠分辨差异，也应记录，而不是预先断言某个码率必然糊或必然透明。匹配时间是第一步，差一个采样就会把相位差误听成音质差。匹配电平是第二步，稍响一点的版本总会被听成更清楚。听不出差别是一个有效结果，它说明在这段素材与这套监听条件下差异不显著，而不是说明设置普遍安全。

```audiolab
{"type":"instrument","gm":"Harpsichord","synth":"plucked","phrase":["C5","E5","G5","C6","G5","E5","C5"],"label":"快速音型参照","label_en":"Fast-figure reference","hint":"这段没有码率开关。把同一无损音频分别编码、解码后匹配电平，才可检查预回声和高频伪影。","hint_en":"There is no bitrate switch. Encode and decode the same lossless audio at different settings, then match level to inspect pre-echo and high-frequency artifacts."}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 军鼓前出现轻微前面声 | 码率不足导致瞬态前量化扩散 | 改用困难片段重测，适度提高起点设置 | 盲听时不再定位到音头之前 |
| 镲片变暗、空气感消失 | 高频被更早舍弃 | 比较持续高频而非音头 | 与母版的差异在记录中可描述 |
| 立体声像被拉向中间 | 联合立体声处理了高相关素材 | 检查左右相关性后再判断 | 定位与母版一致，而非凭印象 |
| 每一版都听成更响的那版更好 | 未匹配电平 | 先对齐电平再盲听 | 切换后差异只来自音质 |
| 从已有有损文件再次编码后更差 | 发生了有损到有损的代际损失 | 回到无损母版重新生成候选 | 所有候选共用同一母版 |

## 哪里容易错：常见误解

有损解码后转存无损格式可以避免下一次再编码，但不会恢复已经丢弃的信息。码率也不是跨编码器统一的质量标尺；应把文件体积、延迟、兼容性与受控听音结果一起考虑。把这两条误解合起来看，问题都在于想用一个数字代替一次判断。转存无损只是换容器，不是把信息找回来；码率相同的两种编码器面对同一段素材，结果可能不同。把素材、设置、监听条件与结论写在一起，才是一份能被复核的记录。

## 练习与验收标准

练习一：从同一份无损母版生成两版候选，匹配时间与电平后做一次盲听，写下四处检查位置的差异。练习二：用一段密集音型与一段单声部分别对照，说明为什么同一设置给出不同结论。练习三：把一段有损文件转存为无损格式后再听，确认已丢信息没有回来，并写出你的判断依据。验收标准是：能说明掩蔽、变换与量化各自扮演的角色；能区分预回声、带宽变化与调制伪影；能描述一套从母版到盲听的完整流程；看到某个码率必然透明的说法时，能指出它缺少的素材与监听前提。四项都做到，这一节就算读完。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:monitoring]]。
:::

::: en
The hard part of lossy coding is not making a file smaller; it is making the reduction hard to hear. This section starts from masking, gives a controlled workflow from master to candidate, and uses three kinds of material to show where the cost appears first.

## Reader prerequisites and learning goals

You need a lossless master, a way to encode and decode, and a listenable excerpt you can switch repeatedly. You do not need to finish psychoacoustics first, but you should know what sample rate, bitrate and channel count describe. By the end you should answer four questions: what lossy compression is, why the cost concentrates in transients and highs, how to hear it under controlled conditions, and which common claims about bitrate lack a premise. The goal is one usable workflow: from one master, after matching time and level, say exactly where the two versions differ.

## What it is: the question

Lossy coding skips what the ear will not notice, spending fewer bits there. Size falls, and the cost hides in transients and highs. The phrase will not notice holds only under given conditions: masking depends on a stronger sound being present at the same time, and on the listening environment. Treating coding as a conditional trade rather than a simple deletion makes the apparently contradictory conclusions below much easier to follow.

## Why: how it works

Perceptual codecs allocate bits using tools such as masking models, transforms and quantisation, with mechanisms varying by codec. Limited bitrate may expose pre-echo, bandwidth changes or modulation artifacts on some material. Joint stereo exploits channel correlation and some transforms are reversible; it is not inherently a narrowed stereo image. The causes differ: pre-echo comes from quantisation spreading across the time window before a transient, bandwidth loss from high frequencies being discarded earlier, and modulation artifacts from parameters changing over time. All three depend on material, so one setting gives different results on different music. Joint stereo is a coding tool; what really decides width is the correlation of the left and right signals.

## Method and settings: how to do it

Choose codec, bitrate and channel count for platform and use, then audition difficult excerpts. Speech, stereo music and low-latency communication do not share one transparent bitrate. Retain a lossless master, encode distribution/access copies and avoid lossy-to-lossy generations. Check peak headroom for the codec and specification; sample peak does not replace true-peak measurement. Transparent here describes a result under controlled listening, not an inherent property of a bitrate. Starting near the platform's recommended value and verifying with your own material is safer than borrowing someone else's conclusion.

## Actionable steps

1. Fix one lossless master and note its sample rate, bit depth and duration; every candidate starts from it.
2. Choose a starting set for codec, bitrate and channel count based on platform, use and compatibility, recording each item.
3. Pick a difficult excerpt, dense figures or strong transients both work, for the first comparison.
4. Decode candidates back to the master's format and match start time and level before listening blind.
5. Record findings at four positions: before transients, sustained highs, stereo position and quiet tails; record no-difference too.
6. Re-check after revealing filenames, then write settings, material and conclusion into the delivery log; re-verify when the material changes.

## A concrete case

The first case is the dense-variation notes of atepp-001868, rendered separately for codec tests with a fixed sound source. Render to lossless first, generate candidates, then listen for blur and pre-echo between fast notes. The second is the drum-attack source in groove-000000. It contains no encoder-generated pre-echo, so it serves as a clean reference; align the encoded snare attack with it before judging, so the source's short attack is not mistaken for an artifact. The third is the single-line melody in thesession-000083, which has no alternate-bitrate renders of its own, so you must make two versions and switch at matched level. A single line is easy to mistake for sounding the same under any setting, while quiet tails and high harmonics are exactly where changes show. The three cases cover density, transients and sparse melody, so you avoid drawing universal conclusions from one kind of music.

```image
{"src":"assets/images/prod-lossy-compression-en.svg","alt":"有损压缩原理的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for How Lossy Compression Works: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: what to listen for

Generate candidates from one lossless master, decode and align time and level, then inspect pre-transients, sustained highs, stereo position and quiet tails. Listen blind before filenames; record a failure to distinguish reliably rather than presuming one bitrate must blur or be transparent. Match time first, because a one-sample offset turns a phase difference into a supposed quality difference. Match level second, because the slightly louder version always sounds clearer. Hearing no difference is a valid result: it says the difference was not significant under this material and these monitors, not that the setting is universally safe.

```audiolab
{"type":"instrument","gm":"Harpsichord","synth":"plucked","phrase":["C5","E5","G5","C6","G5","E5","C5"],"label":"Fast-figure reference","label_en":"Fast-figure reference","hint":"There is no bitrate switch. Encode and decode the same lossless audio at different settings, then match level to inspect pre-echo and high-frequency artifacts.","hint_en":"There is no bitrate switch. Encode and decode the same lossless audio at different settings, then match level to inspect pre-echo and high-frequency artifacts."}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| A faint sound before the snare attack | Quantisation spreading before a transient at low bitrate | Re-test with a difficult excerpt and raise the starting setting slightly | Blind listening no longer locates sound before the attack |
| Cymbals darken and air disappears | High frequencies discarded earlier | Compare sustained highs rather than attacks | Difference from the master is describable in the log |
| Stereo image pulls toward the centre | Joint stereo applied to highly correlated material | Inspect left/right correlation before judging | Position matches the master rather than an impression |
| The louder version always wins | Levels were not matched | Match level before blind listening | Difference comes only from quality after switching |
| A second encoding sounds worse | Lossy-to-lossy generation loss | Return to the lossless master and regenerate candidates | All candidates share one master |

## Common misconceptions

Saving decoded lossy audio in a lossless format can avoid another coding generation, but cannot restore discarded information. Bitrate is not a uniform quality scale across codecs; consider size, latency, compatibility and controlled listening together. Both misconceptions try to replace a judgement with a single number. Re-wrapping in a lossless container changes the container, not the missing information; two codecs at the same bitrate may differ on the same material. Writing material, settings, monitoring conditions and conclusion together produces a record that can be checked.

## Practice and acceptance criteria

Practice one: generate two candidates from one master, match time and level, listen blind and describe differences at four positions. Practice two: compare a dense figure with a single line and explain why one setting yields different conclusions. Practice three: re-wrap a lossy file as lossless, confirm the discarded information did not return, and write down your reasoning. Acceptance: you can name the roles of masking, transforms and quantisation; you can distinguish pre-echo, bandwidth change and modulation artifacts; you can describe a full workflow from master to blind listening; and when someone claims a bitrate is always transparent, you can name the missing material and monitoring premises. All four mean this section is done.

## Related entries

See also: [[glossary:sample-rate]], [[glossary:monitoring]].
:::
