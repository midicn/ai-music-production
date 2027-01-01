---
id: audio-restoration
site: prod
cat: B5
title: 音频修复
title_en: Audio Restoration
summary: 降噪、去嗡、去咔嗒各有代价，修得越狠，原声丢得越多。
summary_en: Noise reduction, hum removal and click repair all cost something; the harder you clean, the more of the original goes.
level: standard
tags: [音频修复, 降噪, 去嗡, 去咔嗒]
tags_en: [restoration, noise reduction, hum removal, click repair]
alias: [降噪, 音频修复, 去噪, restoration, denoise]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:bit-depth]]"
  - "[[glossary:timbre]]"
instances:
  - cyberhymnal-000003 | 管风琴MIDI声部，不包含原录音本底或机械声（C1） | Organ MIDI parts without original recording noise or mechanical sounds (C1)
  - thesession-022200 | 传统曲调的音符参照，不记录弓弦摩擦或呼吸（C1） | Traditional-tune notes without recorded bow friction or breathing (C1)
  - atepp-001111 | 钢琴演奏的音符数据，不包含磁带嘶声或踏板机械噪声（C1） | Piano-performance note data without tape hiss or pedal mechanism noise (C1)
sources:
  - "https://www.izotope.com/community/blog/audio-artifacts"
  - 谱减法与频域降噪的原理，参考音频修复公开资料。
  - 去嗡与去咔嗒的处理顺序；录音修复惯例是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
修复老录音很像在不损坏画的前提下擦掉污渍：噪声和乐音常常共用同一段频率、同一段时间，动得越狠，越容易把想留的东西一起擦掉。好的修复不是让背景彻底安静，而是让噪声退到注意力之外，同时保住瞬态和音色。

## 读者前提与学习目标

读这一条前，应已知道噪声和乐音在频谱上会重叠，也明白处理前后的电平需要匹配才能公平比较。不必精通算法，但要能听出颤动、金属声和断裂这类伪影。读完应能做到：说明为什么不存在对所有录音都适用的固定处理顺序；为一个代表性片段设参数并做旁通比较；在差分信号里听出被误删的有用内容。音色相关概念可回查 [[glossary:timbre]]，采样率与位深可回查 [[glossary:sample-rate]] 与 [[glossary:bit-depth]]。

## 难点在哪

老录音里混着嘶声、嗡声、咔嗒与房间噪声。修复的目标不是把噪声彻底消灭，而是让它在听感上退到背景，同时保住原声的瞬态与音色。修过头的声音会发闷、发水，像隔着一层布。

难点在于 wanted 与 unwanted 常常共用频带。一段弱奏的尾音和磁带嘶声可能落在同一区间，降噪算法无法靠频率把它们完全分开。于是修复的本质是取舍：留下多少残留，换取多少原声不被误伤。接受这个前提，才不会追求把噪声归零这种注定损伤音质的目标。

## 原因

修复方法因问题而异：去嗡可跟踪窄带基频与谐波，去点击可检测局部异常并插值，宽带降噪可利用噪声统计或学习模型，频谱修复可按时间频率选区处理。不是所有算法都简单地从原频谱减掉一份噪声。原始信息与噪声严重重叠时，处理通常存在残留和误伤的取舍。

嗡声通常有明确的基频与谐波，跟踪它们相对可控；咔嗒是短时异常，检测后插值往往比滤波更自然；宽带噪声没有固定音高，只能靠统计或模型估计，误伤风险最高；频谱修复则给出时间频率的选区，让操作者手动指定哪里该动。把问题分类，再选对应工具，比拿起一个降噪插件套在所有毛病上有效得多。

```image
{"src":"assets/images/prod-audio-restoration.svg","alt":"音频修复的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audio Restoration: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 保留原始文件，所有处理在副本上进行，并记下每一步的参数。
2. 选一个代表性片段：既含要去的噪声，也含弱奏、瞬态和停顿。
3. 先用匹配电平的旁通比较确认问题，再决定先处理哪一类噪声。
4. 需要噪声样本的工具，选真实底噪段落，不要选弱音音乐段。
5. 每一步都做旁通比较，并监听差分信号，确认没有移走有用内容。
6. 回到完整节目听一遍，判断修复是否分散注意力，必要时回退一档。

## 怎么绕过去

保留原始文件，选一个代表性片段设参数。先处理会干扰后续分析的明显事件是否更合适，要实际比较；没有适用于所有录音的固定顺序。需要噪声样本的工具应选真实底噪，不要把弱音当噪声。每一步都匹配电平做旁通，并监听差分信号，检查是否移除了有用声音。

把弱音当噪声是常见错误：算法会把乐器的弱奏尾音一并压掉，听感上像突然被掐断。顺序也要实际比较：先去咔嗒还是先降噪，取决于咔嗒是否会误导噪声统计，不存在通用答案。匹配电平的旁通比较之所以重要，是因为处理后整体变轻或变响，都会让人误判音质变化；差分信号则把被拿掉的部分单独送出来听，是最直接的误伤检查。

## 具体案例

cyberhymnal-000003 是管风琴 MIDI 声部，不包含原录音本底或机械声。它不能用来演示降噪效果，但可以作为干净参照：把修复后的录音与它对照，能听出修复有没有丢掉本该存在的音符细节，可按 ID 检索核对。

thesession-022200 是传统曲调的音符参照，不记录弓弦摩擦或呼吸；atepp-001111 是钢琴音符数据，不包含磁带嘶声或踏板机械噪声。这两条提醒我们，音符数据和带噪录音是两类素材：前者没有可去除的噪声，适合当目标参照，后者才是修复对象。三条素材都真实存在，但都不能被说成噪音样本，这是核查时必须守住的边界。

## 听这几处

用实际录音中的一段持续音、一处瞬态和一段停顿分别检查：噪声是否下降，原音的起落是否保留，是否新增颤动、金属声或断裂。既检查独奏片段，也回到完整节目判断修复是否分散注意力。

持续音用来听有没有颤动或金属声，瞬态用来听音头是否被削平，停顿用来听底噪是否自然下降。三者缺一不可，只看停顿会把削平音头当成干净。下面这段弦乐是合成音色，不含可去除的录音底噪，用它练的是听音方法，真正的修复判断要用实际带噪音频。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G4","B4","D5","G5","D5","B4","G4","D4"],"label":"弦乐音色参照","label_en":"String-timbre reference","hint":"本段只播放合成音色，不含可去除的录音底噪。请用实际带噪音频检查修复后音乐细节是否保留。","hint_en":"This block plays synthesis without recorded background noise to remove. Check detail retention with actual noisy audio."}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 修完发闷发水 | 降噪强度是否过高、高频是否被误删 | 回退一档，用差分信号确认丢的是什么 |
| 噪声仍明显残留 | 噪声样本是否取自真实底噪、参数是否过轻 | 换真实底噪样本，适度提高处理量 |
| 弱奏尾音被掐断 | 是否把弱音当噪声、阈值是否过低 | 缩小处理选区，降低阈值 |
| 出现颤动或金属声 | 处理强度、算法是否不适合该类噪声 | 换算法，降低强度，分小步处理 |
| 瞬态音头被削平 | 瞬态是否被当作咔嗒、插值是否过硬 | 限制检测范围，改用更柔和的插值 |
| 处理前后听感差异说不清 | 电平是否匹配、是否只听了片段 | 匹配电平后重比，回到完整节目 |

## 常见误解

一种误解认为修得越干净越好，实际上噪声归零往往意味着原声也受损。另一种误解以为所有噪声都能靠同一个插件解决，实际上嗡声、咔嗒和宽带嘶声需要不同思路。还有人以为修复能恢复不存在的细节，它只能改善已有内容的可听性。

差分信号也不是越少越好：如果差分里完全听不到音乐成分，可能意味着处理只动了噪声，也可能意味着算法根本没起作用，要结合处理后的听感判断。修复没有一键答案，只有针对具体素材的取舍。

## 练习与验收标准

做三个练习。第一，选一段带底噪的实际录音，截取含持续音、瞬态和停顿的十秒，逐步提高降噪强度，每档都做匹配电平旁通，并记下音头开始变平的位置。第二，监听差分信号，判断被拿掉的是噪声还是音乐，必要时回退。第三，比较先去咔嗒再降噪与反过来做的结果，说明为什么顺序要实际比较。

验收标准是：能说清修复目标是退到背景而非彻底归零；能用差分信号指出一次处理中是否误伤了有用内容；面对一段新录音，能先分类噪声再选工具，而不是直接套用上次的预设。做到这三点，修复就从凭感觉拧旋钮变成了可核查的取舍过程。
:::

::: en
Restoring an old recording resembles cleaning a painting without damaging it: noise and music often share the same frequencies and the same moments, and the harder you scrub, the more of what you wanted goes too. Good restoration does not make the background silent; it pushes noise below attention while keeping transients and timbre intact.

## Reader prerequisites and learning goals

Before reading, know that noise and music overlap in the spectrum and that levels must be matched for a fair before-and-after comparison. You need not master the algorithms, but you should hear modulation, metallic and discontinuity artifacts. By the end you should be able to: explain why no single order suits all recordings; set parameters on a representative excerpt with a level-matched bypass; and hear lost wanted content in the removed signal. Timbre can be revisited via [[glossary:timbre]], with sample rate and depth via [[glossary:sample-rate]] and [[glossary:bit-depth]].

## Where it gets hard

Old recordings carry hiss, hum, clicks and room noise. Restoration does not aim to erase noise completely but to push it behind the music while keeping transients and timbre intact. Over-cleaned audio sounds dull or watery, as if heard through cloth.

The difficulty is that wanted and unwanted material often share a band. A quiet decay and tape hiss may occupy the same interval, and no algorithm can separate them by frequency alone. Restoration is therefore a trade: how much residue you accept in exchange for how little wanted material is damaged. Accept that premise and you stop chasing a zero-noise result that necessarily harms the sound.

## The reason

Restoration methods differ: de-hum may track narrow fundamentals and harmonics, de-click may detect local anomalies and interpolate, denoising may use noise statistics or learned models, and spectral repair can target time-frequency regions. Not every algorithm subtracts one noise spectrum. When unwanted and wanted material overlap strongly, residual noise and damage require a trade-off.

Hum has a clear fundamental and harmonics, so tracking it is relatively contained; clicks are brief anomalies where interpolation often sounds more natural than filtering; broadband noise has no fixed pitch and must be estimated statistically, carrying the highest risk of damage; spectral repair offers a time-frequency selection the operator can target by hand. Classify the problem before choosing the tool, rather than applying one denoiser to every fault.

## Actionable steps

1. Keep the original and work on copies, logging the parameters of every step.
2. Choose a representative excerpt containing the noise plus a quiet passage, a transient and a pause.
3. Confirm the problem with a level-matched bypass, then decide which noise to address first.
4. Where a tool needs a noise sample, take it from genuine background, never from a quiet musical passage.
5. Bypass-compare every step and monitor the removed signal for lost wanted content.
6. Return to the full programme and judge whether the repair distracts; step back a setting if it does.

```image
{"src":"assets/images/prod-audio-restoration-en.svg","alt":"音频修复的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audio Restoration: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to get around it

Preserve the original and set parameters on a representative excerpt. Test whether obvious events should be removed before later analysis; no single order suits all recordings. Where a noise sample is required, use genuine background rather than quiet wanted sound. Match levels for bypass comparisons and listen to the removed signal for lost content.

Mistaking quiet music for noise is a common error: the algorithm flattens a soft decay and the note seems abruptly cut off. Order must also be tested: whether to remove clicks before denoising depends on whether they mislead the noise statistics, and there is no universal answer. Level-matched bypass matters because a processed passage that is simply quieter or louder will be misjudged; the removed signal plays what was taken away, the most direct check for damage.

## Concrete cases

cyberhymnal-000003 is organ MIDI parts without original recording noise or mechanical sounds. It cannot demonstrate denoising, but it serves as a clean reference: compare a restored recording against it to hear whether restoration dropped detail that should remain. It can be checked by ID.

thesession-022200 is traditional-tune notes without recorded bow friction or breathing, and atepp-001111 is piano note data without tape hiss or pedal mechanism noise. Both remind us that note data and noisy recordings are different materials: the former contains nothing to remove and works as a target reference, the latter is the restoration subject. All three are real library entries, but none may be described as a noise sample — that boundary must hold when checking sources.

## Listen to these

Check a sustained sound, a transient and a pause in the actual recording: has noise fallen, does the wanted envelope remain, and are there new modulation, metallic or discontinuity artifacts? Inspect excerpts and the complete programme to judge whether the repair distracts.

A sustained sound reveals modulation or metallic artefacts; a transient reveals whether the attack was flattened; a pause reveals whether the floor fell naturally. All three are needed — looking only at a pause can mistake a flattened attack for cleanliness. The string passage below is synthesized and has no recorded background noise to remove, so it trains method; real restoration judgements require actual noisy audio.

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G4","B4","D5","G5","D5","B4","G4","D4"],"label":"String-timbre reference","label_en":"String-timbre reference","hint":"This block plays synthesis without recorded background noise to remove. Check detail retention with actual noisy audio.","hint_en":"This block plays synthesis without recorded background noise to remove. Check detail retention with actual noisy audio."}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Dull or watery after processing | Denoising strength too high, highs wrongly removed | Step back, use the removed signal to see what went |
| Noise still obvious | Noise sample taken from real background? Settings too light? | Pick genuine background, increase processing moderately |
| Quiet decay cut off | Quiet music treated as noise, threshold too low | Narrow the selection, raise the threshold |
| Modulation or metallic artifacts | Strength, algorithm unsuited to this noise | Change algorithm, lower strength, process in small steps |
| Transient attack flattened | Transient treated as a click, interpolation too stiff | Limit detection range, use softer interpolation |
| Before/after cannot be judged | Levels matched? Only excerpts heard? | Re-compare at matched level, return to the full programme |

## Common misconceptions

One misconception is that cleaner is always better; zero noise usually means damaged wanted sound too. Another assumes one plug-in solves every fault, when hum, clicks and broadband hiss need different approaches. A third believes restoration can recover detail that never existed; it only improves the audibility of what remains.

The removed signal is not better the smaller it is: if no music is heard in it, either processing touched only noise or the algorithm did nothing at all — judge together with the processed result. Restoration has no one-click answer, only trade-offs specific to the material.

## Exercises and acceptance criteria

Run three exercises. First, take ten seconds of noisy material containing a sustained sound, a transient and a pause, raise denoising step by step, bypass-compare each step at matched level and note where the attack begins to flatten. Second, monitor the removed signal and decide whether what was taken is noise or music, stepping back if needed. Third, compare de-click-then-denoise with the reverse order and explain why order must be tested.

The acceptance criteria are these: you can state that the goal is to recede, not to reach zero; you can use the removed signal to show whether a pass damaged wanted content; and, faced with a new recording, you classify the noise before choosing a tool instead of reusing last time's preset. Reach that point and restoration becomes a verifiable trade-off rather than knob-twisting by feel.
:::
