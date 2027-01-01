---
id: replay-gain
site: prod
cat: B5
title: 回放增益
title_en: ReplayGain
summary: 按测量响度给每首加增益标签，随机播放不再忽大忽小。
summary_en: Measured gain tags even out playback so shuffled tracks no longer jump in level.
level: standard
tags: [响度, 归一, 回放, 随机播放]
tags_en: [loudness, normalization, playback, shuffle]
alias: [回放增益, ReplayGain, 响度归一, replay gain]
links:
  - "[[glossary:loudness-normalization]]"
  - "[[glossary:lufs]]"
  - "[[glossary:loudness-war]]"
instances:
  - cyberhymnal-000785 | 管风琴圣诗音量饱满，随机播放时会把前后曲目压下去（C1）
  - giantmidi-009128 | 鲁特琴独奏音量很小，回放增益把它提到与合奏同一电平（C1）
  - oga-000001 | 游戏管弦编制响度大，与独奏相邻时落差要靠增益抹平（C1）
sources:
  - ReplayGain 的测量与标签机制（公开规范与播放器文档）。
  - EBU R128 响度测量的通识，参考公开标准资料。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能在一个支持回放增益的播放器里打开或关闭它，也听得出随机播放时两首曲子之间明显的音量落差。不需要先学响度测量标准，但要知道"文件数据"与"回放时施加的增益"是两件事。读完你应该能说明：为什么回放增益不改音频数据却能抹平落差；单曲模式与专辑模式分别该在什么时候用；以及在饱满的管风琴圣诗与安静的鲁特琴独奏之间，靠什么对照判断增益是否合适、弱奏细节是否还在、峰值是否被限幅压平。

## 问题

不同录音的电平差得很远，随机播放时一首震耳、下一首几乎听不见。回放增益按测量值写一个增益标签，播放时自动把电平拉齐。

这个问题的根源是不同年代、不同设备、不同风格的作品本就没有统一电平。管风琴圣诗饱满，鲁特琴独奏微弱，把它们放进同一个播放列表，落差会大到让人反复去拧音量。回放增益的思路不是改写文件，而是先测出每首曲子的响度，再写一个标签告诉播放器"播放时把这首提高或降低多少"。它解决的是播放列表的连贯性，而不是母带本身的响度标准——把两者混为一谈，是后面许多误解的来源。

## 原理

工具先测曲目响度，早期用加权 RMS，现在多用 EBU R128 的 LUFS，再与参考值比较得出增益。也可以写专辑增益，保留专辑内部的强弱关系。播放器读到标签后在输出前施加增益，必要时加限幅防止削波。它不改音频数据，只改回放电平。

测量方式从加权 RMS 演进到 EBU R128 的 LUFS，是为了让测量更贴近人耳对响度的感知。工具算出测量值与参考值之差，写成标签；播放器在输出前施加这个增益，并在可能超满刻度时限幅。专辑增益是重要的补充：它按整张专辑测量，保留专辑内部的强弱关系，避免把安静的段落也抬到与强奏一样响。整个过程中音频数据没有变化——这一点决定了回放增益的可逆性：关掉它，文件原样播放。

## 参数与做法

随机播放用单曲模式，整张专辑用专辑模式。目标常用负 18 LUFS 左右。开启防削波，防止峰值过满刻度。改过标签后要重新扫描。流媒体平台用自己的归一，不读本地标签。

模式选择是这里最实际的决定：随机播放让不同专辑的曲子相邻，单曲模式把每首都拉到同一参考电平；整张专辑连续听则用专辑模式，保住专辑内部的起伏。负 18 LUFS 是常见参考，但它是起点示例而非唯一正确值——不同平台与场景的参考不同。防削波要开启，因为它防止增益把峰值推过满刻度。改过标签或文件后必须重新扫描，否则播放器读到的是旧值。流媒体平台用自己的归一，不读本地标签，这一点在本地文件与在线播放之间划出了边界。

## 听什么

让管风琴圣诗与鲁特琴独奏相邻播放，听开启前后的落差。注意弱奏细节是否还在，峰值是否被限幅压平。再听专辑内部，强奏与弱奏的相对关系是否保留。

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"reed","phrase":["C3","G3","C4","E4","G4"],"label":"饱满的管风琴和弦","label_en":"A full organ chord","hint":"听完它再换一首独奏，比较开启回放增益前后的落差","hint_en":"Then play a quiet solo and compare the jump with and without gain"}
```

这段管风琴和弦只提供饱满音量的素材，没有施加任何增益。要核查回放增益，必须在支持它的播放器里准备一首饱满曲目和一首安静曲目，分别开启与关闭回放增益，匹配听音条件后比较落差、弱奏细节和峰值是否被压平。单看一段素材无法说明增益是否合适——它只在曲目之间的关系里才有意义。

## 常见误解

回放增益会改写文件，它只写标签。它会压缩动态，单曲模式只改整体电平，不改变曲内起伏。开了就都一样响，测量误差与限幅仍会留下差别。它也不等于母带响度标准。

回放增益不改写音频数据，只写标签；关掉标签，文件原样播放。单曲模式只改整体电平，不改变曲内起伏，所以"压缩动态"的说法不成立。开了也不等于完全一样响，测量误差与限幅仍会留下差别，不同素材的真实响感也不会完全相同。它更不是母带响度标准：母带处理追求的是作品本身的响度与音色目标，回放增益只是播放时的便利。把这四件事分开，回放增益的定位就清楚了——它管的是播放列表的连贯，不管作品的制作。

```image
{"src":"assets/images/prod-replay-gain.svg","alt":"回放增益的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for ReplayGain: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在播放器里确认回放增益可用，并准备一饱满一安静两首曲目作对照素材。
2. 先关闭回放增益，连续播放两首，记下音量落差的主观幅度。
3. 开启回放增益，选单曲模式，用同样的听音条件再播一次，比较落差是否被抹平。
4. 检查弱奏细节是否还在、峰值是否被限幅压平；若细节丢失，考虑是否用了过强的限幅。
5. 换成整张专辑，改用专辑模式，确认强奏与弱奏的相对关系仍然保留。
6. 若改过文件或标签，重新扫描一次，并确认播放器读取的是更新后的增益值。

## 具体案例

场景一：随机播放时管风琴圣诗之后接鲁特琴独奏，落差很大。可核查的做法是开启单曲模式回放增益，匹配听音条件后再播一次，比较落差是否缩小。判断依据是这次对照，而不是标签上的数值。

场景二：开启增益后弱奏细节不见了。先检查限幅设置是否过强，再换一首素材复核；每次只改一项，否则无法区分是增益还是限幅造成的。

场景三：整张专辑聆听时强奏与弱奏变得一样响。改用专辑模式重新扫描，确认专辑内部的强弱关系是否恢复；若仍不对，检查播放器是否误用了单曲模式。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 曲目之间落差仍然很大 | 回放增益是否开启 | 标签未被读取或功能未启用 | 开启功能并确认标签存在 |
| 弱奏细节消失 | 限幅是否过强 | 防削波限幅压平了细节 | 调整限幅设置，换素材复核 |
| 专辑内强弱关系被抹平 | 单曲模式是否误用 | 整张专辑用了单曲增益 | 改用专辑模式并重新扫描 |
| 改标签后落差没变 | 是否重新扫描 | 播放器仍读取旧增益值 | 重新扫描并确认新值被读取 |
| 在线与本地回放表现不同 | 平台是否读取本地标签 | 流媒体用自己的归一 | 不要把本地标签的预期套到在线播放 |

排查顺序建议为：先确认功能开启与标签存在，再确认模式选择，然后确认限幅设置，最后才讨论数值是否合适。标签没被读取时，任何关于增益效果的判断都不成立。

## 练习与验收标准

练习一：在一饱满一安静两首曲目上做开启与关闭回放增益的对照。验收标准是你能说明落差如何变化、弱奏细节是否保留，并指出判断来自哪一次对照。

练习二：同一批曲目分别用单曲模式与专辑模式播放。验收标准是你能说出单曲模式抹平曲目间落差、专辑模式保留曲内关系，而不是把两者都说成"让声音一样响"。

练习三：改过标签后重新扫描，再复核落差。验收标准是你能说明扫描前后的差别来自标签更新，而不是素材本身变化。

完成这三步后，面对播放列表你应该先确认模式与标签，再判断落差。如果第一反应是"开了就都一样响"，回到排查表从功能开启重新走一遍。

## 相关条目

进一步对照：[[glossary:loudness-normalization]]、[[glossary:lufs]]、[[glossary:loudness-war]]。
:::

::: en

```image
{"src":"assets/images/prod-replay-gain-en.svg","alt":"回放增益的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for ReplayGain: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can switch ReplayGain on and off in a player that supports it and hear an obvious level jump between tracks in shuffle. You do not need loudness-standard theory, but you should know that file data and the gain applied at playback are two different things. By the end you should explain why ReplayGain evens out jumps without changing audio data, when to use track mode versus album mode, and what comparison between a full organ hymn and a quiet lute solo tells you about whether the gain fits, whether quiet detail survives, and whether peaks flatten under limiting.

## The question

Recordings differ widely in level, so shuffle jumps from deafening to silent. ReplayGain measures each track and writes a gain tag that playback applies automatically.

The root is that works from different eras, devices and styles were never made to one level. A full organ hymn and a quiet lute solo in one playlist create a jump large enough to make you reach for the volume knob repeatedly. ReplayGain does not rewrite the file; it measures each track's loudness and writes a tag telling the player how much to raise or lower it at playback. It solves playlist continuity, not the mastering loudness of the work itself — confusing the two is the source of most later misunderstandings.

## How it works

The tool measures loudness, historically with weighted RMS, now usually with EBU R128 LUFS, then compares it with a reference to derive a gain. Album gain can preserve relative levels inside an album. The player reads the tag and applies gain before output, limiting if needed. No audio data changes, only playback level.

Measurement moved from weighted RMS to EBU R128 LUFS to track perceived loudness more closely. The tool writes the difference between the measured value and a reference as a tag; the player applies it before output and limits if peaks would exceed full scale. Album gain is an important addition: measured across the whole album, it keeps the internal loud-soft relationships instead of lifting quiet passages to the level of loud ones. Throughout, audio data is untouched — which is why ReplayGain is reversible: turn it off and the file plays as it did.

## Settings and practice

Use track mode for shuffle and album mode for whole albums. The target commonly sits near -18 LUFS. Enable clipping protection so gain cannot push peaks past full scale. Rescan after editing tags. Streaming services normalise on their own and ignore local tags.

Mode choice is the most practical decision here: shuffle puts tracks from different albums next to each other, and track mode pulls each to one reference; listening to a whole album calls for album mode to keep its internal shape. Around -18 LUFS is a common reference but a starting example, not the only correct value — platforms and scenarios differ. Clipping protection should be on, because gain can otherwise push peaks past full scale. After editing tags or files you must rescan, or the player reads stale values. Streaming services normalise on their own and ignore local tags, drawing a line between local files and online playback.

## What to listen for

Play an organ hymn beside a lute solo and hear the jump with gain on and off. With it on, check whether quiet detail survives and peaks flatten under limiting. Then listen inside one album, where loud and soft movements should keep their relationship.

```audiolab
{"type": "instrument", "gm": "Church Organ", "synth": "reed", "phrase": ["C3", "G3", "C4", "E4", "G4"], "label": "A full organ chord", "label_en": "A full organ chord", "hint": "听完它再换一首独奏，比较开启回放增益前后的落差", "hint_en": "Then play a quiet solo and compare the jump with and without gain"}
```

This organ chord supplies full-level material only; no gain is applied. To check ReplayGain, prepare one full and one quiet track in a supporting player, play them with gain on and off under the same listening conditions, and compare the jump, quiet detail and whether peaks flatten. A single passage cannot show whether the gain fits — it only has meaning in the relationship between tracks.

## Common misconceptions

ReplayGain does not rewrite files, only tags. It does not compress dynamics; track mode changes overall level, not the shape within a track. It does not make everything equally loud, since measurement error and limiting leave differences. It is not a mastering loudness standard.

ReplayGain does not rewrite audio data, only tags; turn them off and the file plays unchanged. Track mode changes overall level, not internal shape, so "compressing dynamics" does not apply. On does not mean equally loud either: measurement error and limiting leave differences, and material genuinely differs in perceived loudness. Nor is it a mastering loudness standard: mastering pursues the work's own loudness and tonal goals, while ReplayGain is a playback convenience. Keep these four things apart and its role becomes clear — it governs playlist continuity, not production.

## Actionable steps

1. Confirm ReplayGain is available in your player and prepare one full and one quiet track as comparison material.
2. With gain off, play the two in sequence and note the subjective size of the jump.
3. Turn gain on, choose track mode, play them again under the same conditions and see whether the jump shrinks.
4. Check whether quiet detail survives and peaks flatten under limiting; if detail is lost, consider whether limiting is too strong.
5. Switch to a whole album, use album mode, and confirm the loud-soft relationship inside it is preserved.
6. If you edited tags or files, rescan once and confirm the player reads the updated gain.

## A concrete case

Case one: an organ hymn followed by a lute solo jumps in shuffle. A checkable approach is to enable ReplayGain in track mode, play them again under the same conditions and see whether the jump narrows. The evidence is that comparison, not the number on the tag.

Case two: quiet detail disappears after enabling gain. Check whether limiting is too strong first, then verify on a second track; change one thing at a time or you cannot tell gain from limiting.

Case three: loud and soft movements sound equally loud in an album. Rescan in album mode and see whether the internal relationship returns; if not, check whether the player is mistakenly using track mode.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| The jump between tracks is still large | Whether gain is on and tags exist | Tags not read or feature disabled | Enable the feature and confirm tags are present |
| Quiet detail disappears | Whether limiting is too strong | Clipping protection flattened detail | Adjust limiting and verify on another track |
| Album loud-soft shape is flattened | Whether track mode was misused | Track gain applied to a whole album | Use album mode and rescan |
| The jump does not change after editing tags | Whether a rescan happened | The player still reads old values | Rescan and confirm the new values are read |
| Online and local playback differ | Whether the platform reads local tags | Streaming services normalise their own way | Do not carry local-tag expectations into online playback |

Check that the feature is on and tags exist first, then mode, then limiting, and only then whether the number fits. If tags are not being read, no conclusion about the gain holds.

## Exercises and acceptance

Exercise one: compare one full and one quiet track with gain on and off. You pass when you can say how the jump changes, whether quiet detail survives, and name the comparison behind the judgement.

Exercise two: play the same batch in track mode and album mode. You pass when you can say that track mode evens out jumps between tracks while album mode keeps the shape inside a work, rather than calling both "making everything equally loud".

Exercise three: rescan after editing a tag and recheck the jump. You pass when you can say the difference came from the tag update rather than a change in the material.

With these done, a playlist should first prompt a check of mode and tags, then a judgement of the jump. If your first move is "on means equally loud", go back to the check table and start from whether the feature is enabled.

## Related entries

See also: [[glossary:loudness-normalization]], [[glossary:lufs]], [[glossary:loudness-war]].
:::
