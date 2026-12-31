---
id: high-pass-routine
site: prod
cat: A6
title: 高通滤波的日常用法
title_en: High-Pass in Daily Practice
summary: 按声部真正有用的最低频定切点，而不是每轨机械切到一百赫兹。
summary_en: Set the corner from the lowest useful note of each part instead of cutting every track at 100 Hz.
level: core
tags: [混音, 均衡, 高通, 低频]
tags_en: [mixing, eq, high-pass, low-end]
alias: [高通滤波, 低切, HPF, high-pass, low cut]
links:
  - "[[glossary:eq]]"
  - "[[glossary:bus]]"
  - "[[instrument:voice]]"
  - "[[instrument:drum-kit]]"
instances:
  - openscore-000008 | 旋律与钢琴低音同处中低频，切得太高会抽走支撑
  - groove-000006 | 流行鼓组各件切点不同，镲片与底鼓要分开判断
  - essen-000000 | 单声部民歌曲调，切点过高会削掉旋律厚度
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, EQ chapter.
  - Udo Zölzer, DAFX.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能听出声音变薄或变浑，能在 EQ 插件里找到高通的切点、斜率与 Q，也知道旁通与电平匹配怎么做。不需要先记住每类乐器的固定数字，但要能判断一个声部真正有用的最低频在哪里。读完你应该能回答四件事：为什么机械地给每轨切 100 Hz 会出问题；怎样用扫频找到该声部的底；为什么切完要匹配电平；什么时候该切伴奏而不是切贝斯。更重要的是，你要能在自己的素材上做出"切点合适"与"切过了"的可核查对照，而不是照抄预设。文中的频率与斜率是起点，最终按编曲与素材决定。

## 问题

高通常被当成每条轨必切的机械动作。切点选错，男声会变薄，钢琴会失去底座，鼓组会变得只剩敲击。

先问这条声部为什么需要高通：是要去掉隆隆声、直流与次声，还是要腾出频段给别的乐器？目的不同，切点差别很大。去掉隆隆声时，切点可以放在有用频率之下很远；腾出频段时，切点必须靠近声部真正用不到的位置，切高了就会伤到自己。把"每轨必切"当成规则，会把这两件事混成一件事：结果既没清掉真正的隆隆声，又把乐器的支撑切掉。男声变薄、钢琴失去底座、鼓组只剩敲击，都是切点越过有用频率后的典型症状。先听清问题，再决定是否切。

## 目标与判断

先找该声部真正有用的最低频，再把无用的低频与隆隆声切掉。判断靠扫频与电平匹配对比，不靠预设。人声通常从七十到一百二十赫兹起切，吉他八十到一百二十赫兹，镲片两百到四百赫兹，但都要按编曲让位。

这些频率是起点，不是标准答案。做法是把切点从很低的位置慢慢往上推，听声音在哪一点开始失去厚度；那个点就是该声部的底，切点应停在它之下。人声在七十到一百二十赫兹的起点区间，吉他八十到一百二十赫兹，镲片两百到四百赫兹，都只是常见起点：同一个声部在不同编曲里可能完全不同。判断时还要问编曲是否让位：若钢琴和低音提琴都在同一区域工作，该让谁保留厚度，不能只看单轨。判断依据是扫频中的听感变化与电平匹配后的旁通比较，不是预设里的数字。切点只要越过了"开始变薄"，就退回来二三十赫兹，给演奏留余地。

## 做法

用每倍频程十二分贝的斜率，先把切点升到明显变薄，再退回二三十赫兹；Q 保持在零点七附近；切完与未切做电平匹配。总线高通要谨慎，除非整首有直流或次声。与贝斯冲突时，先切伴奏而不是切贝斯。切完再听整段，确认低频乐器进入时不会突然变空。

把动作拆成可重复的序列。斜率从每倍频程十二分贝的起点开始，它比更陡的斜率温和，留下更多余地去听变化；先把切点推到明显变薄的位置，再退回二三十赫兹，这一步让切点落在"有用频率"之下而不是之上。Q 保持在零点七附近，避免切点附近出现共振峰。切完必须做电平匹配：高通削掉能量后声音自然变小，不匹配就会把"变小"误认为"变干净"。总线高通要谨慎，除非整首真有直流或次声；多数时候问题在某个声部，不在总线。与贝斯冲突时先切伴奏，因为贝斯通常正是低频的支撑。最后听整段，确认低频乐器进入时不会突然变空——这是单轨检查发现不了的。

## 听什么

听切点升高时胸腔感何时消失；听低频乐器进入时是否变浑；把高通旁通，听整体是否只是变小。

按这三个问题练。第一，缓慢升高切点，注意胸腔感与厚度在哪一档突然消失；这正是切点越界的信号，记下它，下一轮就在它之下设切点。第二，在整段里听低频乐器进入的瞬间：若一进入就变浑，说明伴奏在同频段留得太多，该切伴奏，而不是把低音乐器也切掉。第三，把高通旁通并匹配电平，判断处理前后是否只是响度差；如果只是变小，说明这次高通没有解决实际问题。下面这段钢琴素材适合听低音与切点变化；它本身不带扫频控制，也不能替你判断切点，真正的对照要在实际 EQ 上做。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C2","G2","C3","G3"],"label":"低频钢琴","label_en":"Low piano","hint":"先听低音，再把高通从 20 Hz 推到 120 Hz","hint_en":"Hear the low notes, then move the high-pass from 20 Hz to 120 Hz"}
```

## 常见误解

以为所有轨都要切；以为切得越高越干净；以为高通只影响低频。

三条对应三个盲点。第一，是否需要高通取决于这条声部有没有无用低频；一条本来就很干净的轨，切了只会拿掉它自身的厚度。第二，切得越高并不越干净：切点越过有用频率后，损失的是声音的支撑，而且切点附近的相位变化也会影响听感。第三，高通虽然作用在低频，但切点附近与更高频段的相位关系也会改变，不能只看低频有没有少。还有一个失误：用同一数值切所有鼓件，把底鼓的体感与镲片的窄带需求混为一谈；鼓组各件的切点要分开判断。把"清掉没用的"与"切掉有用的"分清，这条日常动作才不会变成损伤。

```image
{"src":"assets/images/prod-high-pass-routine.svg","alt":"高通滤波的日常用法的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for High-Pass in Daily Practice: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，旁通听这条声部，写出它真正有用的最低音或最低频，以及是否存在隆隆声、直流或次声。第二步，把斜率放在每倍频程十二分贝的起点，Q 放在零点七附近。第三步，把切点从很低的位置缓慢上推，听厚度什么时候开始消失，记下那个位置。第四步，把切点退回二三十赫兹，给演奏留余地，并做电平匹配后的旁通比较。第五步，在整段里听低频乐器进入时是否变浑；若变浑，先切伴奏，不切贝斯。第六步，检查相邻声部是否在同一区域争位置，按编曲决定谁保留厚度。第七步，最后才考虑总线高通，且只在整首确有直流或次声时谨慎使用；记录切点与判断依据。

## 具体案例

库里的三条都涉及中低频重叠，适合练习按声部定切点，它们本身不是高通对照。

第一个场景对应旋律与钢琴低音同处中低频那条：切得太高会抽走支撑。做法是在钢琴轨上按扫频找它的底，把切点停在厚度开始消失之前；再在整段里确认旋律与低音同时出现时，钢琴仍提供底座。

第二个场景对应流行鼓组那条：各件切点不同，镲片与底鼓要分开判断。做法是分别处理底鼓与镲片：底鼓保留体感、只切次声，镲片按窄带需求把切点推高到两百到四百赫兹的起点区间；最后合并听一次，确认鼓组既干净又有重量。

第三个场景对应单声部民歌曲调那条：切点过高会削掉旋律厚度。做法是先用很低的切点确认原声厚度，再逐步上推到厚度刚要消失的位置并退回；验收点是清唱段仍然饱满，而不是只剩一条细线。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 男声变薄 | 切点是否越过有用频率 | 推得太高 | 退回二三十赫兹并匹配电平 |
| 钢琴失去底座 | 低音区被切 | 切点高于有用最低频 | 按扫频重新定切点 |
| 鼓组只剩敲击 | 底鼓体感被切 | 用同一数值切所有鼓件 | 底鼓与镲片分开判断 |
| 低频乐器进入时变浑 | 伴奏低频占位 | 伴奏没让位 | 先切伴奏而不是切贝斯 |
| 切完只是变小 | 是否匹配电平 | 把响度下降当干净 | 匹配输出后重做旁通 |
| 切点附近有共振 | Q 值 | Q 偏离零点七附近 | 把 Q 调回起点附近再听 |
| 整首低频突然变空 | 总线高通 | 在总线上切得过高 | 撤回总线处理，逐声部解决 |
| 单轨好、整体变糟 | 编曲让位 | 相邻声部争同频段 | 在整段里决定谁保留厚度 |

排查顺序建议固定为：声部有用最低频、扫频定位、切点与退回量、Q、电平匹配、编曲让位、总线复核。先找到该声部的底，再决定切在哪里。

## 练习与验收标准

练习一：在一段男声上用扫频找到厚度开始消失的位置。验收标准是你能否把切点停在它之下，并说明退回量来自听感而不是预设。

练习二：对底鼓与镲片分别定切点。验收标准是你能否解释为什么两者不能用同一个数字，并给出各自保留的频率范围。

练习三：做一次电平匹配后的旁通比较。验收标准是你能否区分"变小"与"变干净"，并说明判断依据来自哪一处听感。

练习四：处理一段旋律与钢琴低音重叠的素材。验收标准是你能否让钢琴继续提供底座，而不是把两者一起切薄。

完成这些后，你应该能把高通当作按声部定制的日常动作，而不是每轨必做的机械步骤。做不到时，回到扫频重新找该声部的底。

## 相关条目

进一步对照：[[glossary:eq]]、[[glossary:bus]]、[[instrument:voice]]、[[instrument:drum-kit]]。
:::

::: en

```image
{"src":"assets/images/prod-high-pass-routine-en.svg","alt":"高通滤波的日常用法的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for High-Pass in Daily Practice: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

This assumes you can hear a sound get thin or muddy, find the cutoff, slope and Q controls on an EQ plug-in, and know how to bypass and level-match. You do not need fixed numbers for every instrument first, but you should be able to find the lowest frequency a part actually uses. By the end you should answer four questions: why mechanically cutting every track at 100 Hz causes problems; how to find a part's floor by sweeping; why level matching matters after the cut; and when to filter the accompaniment instead of the bass. More importantly, you should make a checkable comparison between a suitable corner and an excessive one on your own material instead of copying a preset. The frequencies and slopes here are starting points; the final decision follows the arrangement and the source.

## The problem

High-pass filtering has become a reflex: cut every track at 100 Hz. The wrong corner thins a male vocal, removes the floor from a piano, and leaves drums with nothing but clicks.

Ask why this part needs a high-pass at all: to remove rumble, DC and subsonic energy, or to make room for another instrument? The purposes demand very different corners. For rumble, the corner can sit far below any useful frequency; for making room, it must sit just below where the part stops being useful, and cutting higher damages the part itself. Treating cut-every-track as a rule confuses the two, clearing neither real rumble nor preserving the instrument's support. A thin vocal, a floorless piano and drums with only clicks are the typical symptoms of a corner pushed past useful frequencies. Listen before deciding whether to cut.

## Goal and judgement

Find the lowest frequency the part actually uses, then remove rumble and unused lows below it. Judge by sweeping and matching level, not by preset. Vocals often start between 70 and 120 Hz, guitars between 80 and 120 Hz, cymbals between 200 and 400 Hz, but arrangement decides.

Those frequencies are starting points, not answers. Move the corner up slowly from very low and listen for where the sound starts losing weight; that is the part's floor, and the corner should sit below it. A vocal in the 70 to 120 Hz starting range, a guitar in the 80 to 120 Hz range and cymbals in the 200 to 400 Hz range are common beginnings: the same part in another arrangement may be entirely different. Also ask what the arrangement makes room for: if piano and double bass work in the same region, decide who keeps the weight rather than judging one track. The judgement comes from the sweep and a level-matched bypass comparison, not a preset number. Once the corner passes the point where thinning begins, back off by 20 to 30 Hz to leave room for performance.

## Method

With a 12 dB per octave slope, raise the corner until the sound clearly thins, then back off 20 to 30 Hz. Keep Q near 0.7 and match level before comparing filtered and bypassed. Be careful with a master high-pass unless the whole mix has DC or subsonic content. When fighting bass, filter the accompaniment before filtering the bass. After filtering, hear the full section to ensure the low end does not drop out when bass enters.

Break the action into a repeatable sequence. Start with a 12 dB per octave slope, gentler than a steeper one, leaving more room to hear the change; raise the corner until thinning is obvious, then back off 20 to 30 Hz so the corner lands below the useful range rather than above it. Keep Q near 0.7 to avoid a resonance peak at the corner. Always level-match: a high-pass removes energy, so the sound gets quieter, and without matching you will mistake smaller for cleaner. Be careful with a master high-pass unless the whole mix really has DC or subsonic content; most problems live in one part. When fighting bass, filter the accompaniment first, because the bass is usually the support you need. Finally listen through the whole section and check that the low end does not drop out when the bass enters, which a single-track check cannot reveal.

## What to listen for

When chest weight disappears as the corner rises; whether the mix turns muddy when the bass enters; whether bypassing the filter only makes things louder.

Practise with three questions. First, raise the corner slowly and notice at which step chest weight and thickness suddenly vanish; that is the signal that you crossed the limit, so next time set the corner below it. Second, in the full passage listen to the moment a low instrument enters: if the mix turns muddy, the accompaniment is holding too much in the same region, so filter the accompaniment rather than cutting the low instrument too. Third, bypass the high-pass with level matched and decide whether the difference was only loudness; if it was, this high-pass solved no real problem. The piano figure below suits hearing low notes and the corner moving; it has no sweep control and cannot choose a corner for you, so do the real comparison on an EQ.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C2", "G2", "C3", "G3"], "label": "Low piano", "label_en": "Low piano", "hint": "先听低音，再把高通从 20 Hz 推到 120 Hz", "hint_en": "Hear the low notes, then move the high-pass from 20 Hz to 120 Hz"}
```

## Common misconceptions

That every track needs a high-pass; that a higher corner is cleaner; that the filter only affects low frequencies.

Each mistake hides a blind spot. A high-pass is only needed when a part has unusable lows; a clean track will only lose its own thickness. A higher corner is not cleaner: past the useful range you lose the sound's support, and phase changes near the corner affect what you hear. Although the filter works on lows, the phase relationship near and above the corner also changes, so you cannot judge by low-frequency energy alone. Another error is cutting every drum piece at one value and treating kick body and cymbal needs as the same thing; drum pieces need separate corners. Separating clearing the useless from cutting the useful turns this daily action from damage into a tool.

## Executable steps

First, listen bypassed and write down the lowest note or frequency this part truly uses and whether there is rumble, DC or subsonic content. Second, set the slope to a 12 dB per octave starting point and Q near 0.7. Third, raise the corner slowly from very low and note where thickness starts to disappear. Fourth, back off 20 to 30 Hz and compare bypassed at matched level. Fifth, listen through the whole passage for muddiness when the low instrument enters; if it turns muddy, filter the accompaniment before the bass. Sixth, check whether neighbouring parts compete in the same region and decide by arrangement who keeps the weight. Seventh, only then consider a master high-pass, and only if the whole mix has DC or subsonic content; record the corner and the reasoning.

## Concrete cases

The three library entries all involve low-mid overlap and suit practising a part-by-part corner; they are not high-pass comparisons themselves.

For the melody with piano bass entry: cutting too high removes the support. Find the piano's floor by sweeping and set the corner below the point where thickness begins to go; then check in the full passage that the piano still supports the melody when both are present.

For the pop drum kit entry: the pieces need different corners, so judge cymbals and kick separately. Treat the kick by preserving its body and cutting only subsonic content, while moving cymbals into the 200 to 400 Hz starting range; then sum and listen to confirm the kit is both clean and weighty.

For the solo folk melody: an excessive corner cuts the melody's thickness. Confirm the original weight with a very low corner, raise slowly until thickness just begins to go and back off; the check is that the unaccompanied passage still sounds full rather than a thin line.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Male vocal thins | Whether the corner passed useful frequencies | Pushed too high | Back off 20 to 30 Hz and match level |
| Piano loses its floor | Low range cut | Corner above the useful lowest frequency | Reset the corner by sweeping |
| Drums left with only clicks | Kick body cut | Same value used for every drum piece | Judge kick and cymbals separately |
| Muddiness when bass enters | Accompaniment occupying lows | Accompaniment did not make room | Filter the accompaniment before the bass |
| Only got quieter | Level matching | Level drop mistaken for cleanliness | Match output and redo bypass |
| Resonance near the corner | Q value | Q away from near 0.7 | Return Q to the starting range |
| Whole low end drops out | Master high-pass | Cut too high on the bus | Remove it and solve part by part |
| Good alone, worse in context | Arrangement room | Parts competing in one region | Decide in the full passage who keeps weight |

Keep the order fixed: useful lowest frequency, sweep location, corner and back-off, Q, level matching, arrangement room, master check. Find the part's floor before deciding where to cut.

## Exercises and acceptance

Exercise one: find where thickness starts to disappear on a male vocal by sweeping. You pass when you set the corner below that point and cite the listening rather than a preset for the back-off.

Exercise two: set separate corners for kick and cymbals. You pass when you can explain why one value cannot serve both and name the range each keeps.

Exercise three: make a level-matched bypass comparison. You pass when you can tell smaller from cleaner and name the listening spot behind your judgement.

Exercise four: process a melody with overlapping piano bass. You pass when the piano still provides a floor instead of both parts being thinned together.

After these, you should treat a high-pass as a part-by-part daily action rather than a compulsory step on every track. If not, return to the sweep and find the part's floor again.

## Related entries

See also: [[glossary:eq]], [[glossary:bus]], [[instrument:voice]], [[instrument:drum-kit]].
:::
