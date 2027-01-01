---
id: loudness-war
site: prod
cat: B5
title: 响度战争
title_en: The Loudness War
summary: 把母带推到极限换来更响，代价是动态与冲击力。
summary_en: Pushing the master to the ceiling buys loudness at the cost of dynamics and impact.
level: standard
tags: [响度战争, 动态范围, 母带, 流媒体]
tags_en: [loudness war, dynamic range, mastering, streaming]
alias: [响度战争, 响度竞赛, loudness war]
links:
  - "[[glossary:lufs]]"
  - "[[glossary:headroom]]"
  - "[[glossary:compressor]]"
instances:
  - mutopia-000497 | 贝多芬第五交响曲第一乐章，强弱的落差本身就是内容（C1）
  - groove-000004 | 84 BPM 放克鼓组，瞬态被压平后律动会变得呆板（C1）
  - atepp-005385 | 拉威尔《绞刑架》，极弱奏在过度压缩的母带里几乎消失（C1）
sources:
  - 响度战争的年代与流媒体响度归一的背景（公开行业报道）。
  - 压缩与限幅对动态范围的影响，参考音频工程惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
响度战争听起来像行业旧闻，其实它留下的是一套默认习惯：先追求更响，再问音乐还在不在。这一节把动态当成内容来讨论，给出从混音到母带的判断顺序，并用三首真实作品说明代价具体丢在哪里。

## 读者前提与学习目标

开始前你需要一段能听出强弱段落的节目、一个可以做等响度 A/B 的播放方式，以及一份交付平台的目标响度说明。你不必先研究行业历史，但要理解动态范围、压缩器与限幅器各做什么。读完这一节，你应能回答四件事：响度战争是什么、为什么更响不等于更好、怎么在强弱转换与弱奏处听出代价、以及哪些做法能保留冲击而不靠推高平均值。学习目标是一句可执行的取舍：在这一段节目上，用比过去低几 LU 的整体响度，换来鼓的尖头与弱奏的呼吸。

## 是什么：要解决的事

同一副耳机里，更响的那版总显得更好听，于是几十年里唱片越做越响。峰值被限幅器压到天花板，弱奏被推上来，动态范围一点点消失。流媒体开始统一响度以后，这场竞赛的收益变小了，但习惯还在。这里的“更响显得更好听”是第一耳效应，不是稳定判断；把两版对齐响度再切一次，往往结论会反过来。历史背景解释了习惯的来源，却不能替你做这一首曲子的决定。

## 为什么：原理

动态范围是乐曲最强与最弱之间的差距。压缩器缩小这个差距，限幅器把峰值削到上限。持续推高平均电平，会让瞬态失去尖头，鼓的冲击变成一堵墙，弱奏失去呼吸。长时间听高响度还会让人耳暂时疲劳，反而觉得不够刺激。流媒体平台按响度归一播放，过响的曲子被整体衰减，被压掉的动态却回不来。因果链是这样的：平均电平上升挤压了峰值上方的空间，瞬态先被削，弱奏被抬，落差变小；平台随后把整曲衰减，响度的优势消失，损失却留在文件里。耳朵疲劳是一个反馈：越不刺激越想推响，越推响越不敏感。

## 做法与参数：怎么做

混音阶段就把动态当内容来设计，段落之间留出真实的强弱。母带时限幅只处理个别过冲，不整体推平。按交付平台的目标响度定值，一般流行歌曲整体响度比过去低几 LU，换来更好的瞬态。需要更响时先想编曲与配器，少靠限幅。AB 对比时对齐响度，才听得出压扁带来的损失。“低几 LU”是起点示例，具体差值取决于平台要求与素材；把目标写成一行记录，比凭印象推响可靠。编曲层面的解法包括减少同时发声的声部、让低频与中频错开，这些做法保留动态而不是消耗动态。

```image
{"src":"assets/images/prod-loudness-war.svg","alt":"响度战争的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Loudness War: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在混音阶段标出全曲最强与最弱的段落，把落差写进工程说明，作为不可压缩的内容。
2. 在母带链上先只设输出上限，限幅量从只处理个别过冲开始。
3. 按交付平台的目标响度定整体值，记录实际测得的数值与测量条件。
4. 做一版更平的、一版保留落差的，匹配响度后 A/B 切换，只判断瞬态与弱奏。
5. 若还需要更响，先回到编曲与配器做减法，而不是继续增加限制量。
6. 休息后再听一次，并记录第一耳与第二耳的结论是否不同。

## 具体案例

第一个案例是 mutopia-000497 中贝多芬第五的第一乐章。强弱的落差本身就是内容：主题动机从极弱处生长，若弱奏被推上来，动机推进的力量就没有了。做法是在母带阶段只削个别过冲，保留段落之间的真实落差。第二个案例是 groove-000004 的 84 BPM 放克鼓组。瞬态被压平后律动会变得呆板，因为切分依赖军鼓音头的尖度；把两版匹配响度后切换，先听军鼓是否还有点，再听整体律动是否往前走。第三个案例是 atepp-005385 的拉威尔《绞刑架》。极弱奏在过度压缩的母带里几乎消失，而这首作品的张力正建立在极弱与稍强之间。听的时候把音量调到能听见房间噪声的边缘，看弱奏是否还在。三首作品分别覆盖段落落差、鼓的瞬态与极弱细节，合起来说明动态为什么是内容而不是余量。

## 怎么听出来：耳朵要抓的点

在贝多芬第五的强弱转换处听落差是否还在，在放克鼓组的军鼓上听瞬态有没有被削平，在《绞刑架》的极弱段落里听细节是否还听得见。压得过狠的母带，第一耳更响，第二耳更累。听的顺序有讲究：先匹配响度，否则更响的一版会赢；再听强奏后的落差，因为那是最先被牺牲的地方；最后听弱奏里的细节。把疲劳也当作一条数据：如果十分钟后想关掉，而你也说不出具体哪里不对，先怀疑动态被压平，而不是怀疑自己听累了而已。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","C3","C3","C3","G3","G3","C4","C4"],"label":"弱到强的推进","label_en":"From soft to strong","hint":"听每一组音逐步加力，动态被压平后这段推进会变得平直","hint_en":"Each group should push harder; flatten the dynamics and the climb goes limp"}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 第一耳更响，第二耳想关掉 | 动态被压平导致疲劳 | 匹配响度后 A/B，只听落差与弱奏 | 连续听一段仍不疲劳 |
| 军鼓没有尖头，律动呆板 | 瞬态被限幅器削掉 | 退回只处理个别过冲的设置 | 小音量下仍有冲击 |
| 极弱段落只剩底噪感 | 弱奏被整体抬高并压缩 | 单独听弱奏，检查限制量 | 弱奏细节清楚可辨 |
| 平台播放后比参考曲小声 | 目标响度高于平台归一结果 | 按平台要求重定整体值 | 回放响度与参考一致 |
| 推响之后反而更不刺激 | 耳朵疲劳形成反馈 | 休息后重听，并记录两次结论 | 休息后判断仍成立 |

## 哪里容易错：常见误解

把响度当成质量，把更平当成更稳，把平台归一当成可以把动态推回来。三条误解的共同点是忽略了落差本身是内容。更平不会更稳，只会更早疲劳；平台衰减的是整体增益，被压掉的瞬态与弱奏不会随增益回来。把落差写进工程说明，让每一次推响都先对照那份记录，能避免大多数这类错误。

## 练习与验收标准

练习一：取一段有强弱落差的节目，做保留落差与压平落差两版，匹配响度后列出三处听感差异。练习二：在同一段鼓循环上比较两种限幅量，写出军鼓音头从哪一步开始变钝。练习三：把一段极弱奏作为检查点，记录它在两版中的可辨程度。验收标准是：能说明动态范围如何被压缩与限幅消耗；能解释流媒体归一只衰减增益、不恢复动态；能给出一套从混音到母带的取舍流程；看到更响就是更好的说法时，能指出第一耳效应这个前提。四项都做到，这一节就算读完。

## 相关条目

进一步对照：[[glossary:lufs]]、[[glossary:headroom]]、[[glossary:compressor]]。
:::

::: en
The loudness war may sound like old industry news, but it left behind a default habit: make it louder first, ask whether the music survived later. This section treats dynamics as content, gives an order of decisions from mix to master, and uses three real works to show exactly what is lost.

```image
{"src":"assets/images/prod-loudness-war-en.svg","alt":"响度战争的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Loudness War: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

You need a programme with audible loud and quiet sections, a way to A/B at matched loudness, and the delivery platform's target loudness note. You do not need the industry history first, but you should know what dynamic range, a compressor and a limiter do. By the end you should answer four questions: what the loudness war was, why louder is not better, how to hear the cost at transitions and in quiet passages, and which choices preserve impact without raising the average. The goal is one usable trade: on this programme, accept a few LU less integrated loudness in exchange for drum points and breathing room in the quiet parts.

## What it is: the problem to solve

On the same pair of headphones the louder version always seems better, so records grew louder for decades. Limiters pinned peaks to the ceiling, quiet passages were pushed up, and dynamic range quietly disappeared. Streaming loudness normalisation has shrunk the payoff, but the habit remains. Louder sounding better is a first-listen effect, not a stable judgement; switch versions at matched loudness and the conclusion often reverses. The history explains where the habit came from, but it cannot make the decision for this song.

## Why: principle

Dynamic range is the distance between the loudest and quietest moments. A compressor narrows that distance and a limiter shaves peaks at the ceiling. Raising average level continuously robs transients of their point, turns drum impact into a wall and takes the breath out of quiet passages. Long exposure to high level also tires the ear, so the music stops feeling exciting. Platforms normalise playback loudness, turning down over-hot tracks, but the dynamics that were crushed do not come back. The chain runs like this: a higher average leaves less room above the peaks, transients are shaved first, quiet parts are lifted, and contrast shrinks; the platform then attenuates the whole track, so the loudness advantage disappears while the loss stays in the file. Ear fatigue forms a feedback loop: less exciting pushes you to raise level, and more level makes you less sensitive.

## Method and settings: how to do it

Treat dynamics as content at the mixing stage and leave real contrast between sections. At mastering, let the limiter catch occasional overshoots rather than flattening everything. Set integrated loudness to the delivery target, often a few LU below the loudness of past pop records in exchange for better transients. When something needs to feel louder, look at arrangement and orchestration before reaching for the limiter. Compare versions at matched loudness to hear what squashing actually costs. A few LU lower is a starting example; the exact difference depends on the platform and material. Write the target as one line rather than pushing by impression. Arrangement-level fixes include reducing simultaneous parts and staggering low and mid energy, which keep dynamics instead of spending them.

## Actionable steps

1. At the mixing stage mark the loudest and quietest sections and write the contrast into the session notes as content not to be compressed away.
2. At mastering, set only the output ceiling first and start with limiting that catches isolated overshoots.
3. Set the integrated loudness to the platform target and record the measured value and conditions.
4. Make one flatter and one contrast-preserving version, switch at matched loudness, and judge only transients and quiet passages.
5. If more loudness is still needed, go back to arrangement and orchestration before adding limiting.
6. Listen again after a rest and record whether the first and second opinions differ.

## A concrete case

The first case is the first movement of Beethoven's Fifth in mutopia-000497. The loud-to-quiet contrast is the content: the motif grows out of near silence, and lifting the quiet passages removes the force of that growth. Let the limiter catch only isolated overshoots and keep the real section contrast. The second is the 84 BPM funk kit in groove-000004. Flattened transients make the groove stiff because syncopation depends on the snare's point; switch two matched-loudness versions and first ask whether the snare still has a point, then whether the groove moves forward. The third is Ravel's Le gibet in atepp-005385. Its extreme pianissimo almost disappears on an over-compressed master, and the tension lives exactly between extremely soft and slightly louder. Listen with the level low enough that room noise is near the threshold and see whether the quiet part remains. The three works cover section contrast, drum transients and extreme quiet, showing why dynamics are content rather than leftover headroom.

## What the ear catches

At the shift from soft to strong in the Beethoven Fifth, hear whether the contrast survives; on the funk kit, whether the snare still has a point; in the quiet stretches of Le gibet, whether detail is still audible. An over-crushed master sounds bigger on first listen and more tiring on the second. The order matters: match loudness first or the louder version wins; listen to the drop after a loud passage next, because that is the first thing sacrificed; check quiet detail last. Treat fatigue as data too: if you want to switch it off after ten minutes and cannot say what is wrong, suspect flattened dynamics rather than assuming you are simply tired.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","C3","C3","C3","G3","G3","C4","C4"],"label":"From soft to strong","label_en":"From soft to strong","hint":"Each group should push harder; flatten the dynamics and the climb goes limp","hint_en":"Each group should push harder; flatten the dynamics and the climb goes limp"}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Bigger first, want to switch it off second | Flattened dynamics causing fatigue | A/B at matched loudness and listen only to contrast and quiet parts | A continuous listen stays comfortable |
| Snare has no point, groove stiff | Transients shaved by the limiter | Return to limiting that catches isolated overshoots | Impact survives at low volume |
| Extreme quiet feels like noise floor | Quiet parts lifted and compressed | Listen to the quiet part alone and check limiting | Quiet detail is clearly audible |
| Quieter than reference after platform playback | Target above the platform's normalised result | Re-set integrated loudness to the platform requirement | Playback level matches the reference |
| Louder feels less exciting | Ear-fatigue feedback | Rest and listen again, recording both opinions | The judgement still holds after rest |

## Common misconceptions

Treating loudness as quality, flatter as steadier, and normalisation as something that can restore dynamics. All three ignore that contrast is content. Flatter is not steadier, only more tiring; a platform attenuates gain, and crushed transients and quiet detail do not return with it. Write contrast into the session notes and check every push for loudness against that record, and most of these mistakes disappear.

## Practice and acceptance criteria

Practice one: take a programme with real contrast, make a contrast-preserving and a flattened version, and list three differences at matched loudness. Practice two: compare two limiting amounts on the same drum loop and write down at which step the snare attack dulls. Practice three: use an extreme pianissimo as a check point and record how audible it is in both versions. Acceptance: you can explain how compression and limiting consume dynamic range; you can explain that normalisation only attenuates gain and does not restore dynamics; you can describe a decision order from mix to master; and when someone claims louder is better, you can name the first-listen effect as its premise. All four mean this section is done.

## Related entries

See also: [[glossary:lufs]], [[glossary:headroom]], [[glossary:compressor]].
:::
