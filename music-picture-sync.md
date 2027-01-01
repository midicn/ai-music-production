---
id: music-picture-sync
site: prod
cat: A9
title: 音画关系
title_en: Music and Picture
summary: 同步点、对位与反差，决定音乐是跟着画面走，还是与画面顶撞。
summary_en: Sync points, counterpoint and contrast decide whether music follows the image or pushes against it.
level: standard
tags: [音画同步, 对位, 反差, 剪辑, 配乐]
tags_en: [sync point, counterpoint, contrast, editing, scoring]
alias: [音画关系, 同步点, 音画对位, music and picture]
links:
  - "[[glossary:cue]]"
  - "[[glossary:program-music]]"
  - "[[period:romantic]]"
instances:
  - pdmx-001413 | 里姆斯基-科萨科夫《野蜂飞舞》，连续音型可作追逐段落的同步参考
  - pdmx-000203 | 柴可夫斯基《天鹅湖》，场景与主题同步推进，适合观察音乐如何跟随动作
  - oga-000024 | 游戏追逐曲 ChaseMidi，短循环里的重音落点清楚，方便数同步点
sources:
  - Chion, Michel，Audio-Vision — Sound on Screen（Columbia University Press）— 音画关系与同步概念核对，未引用
  - Kalinak, Kathryn，Film Music — A Very Short Introduction（Oxford University Press）— 对位与反差写法核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
画面与音乐各自有时间线。音画关系处理两者如何咬合：哪一拍落在关门、转身或爆炸上，哪些拍故意错开。

## 问题

铺音乐不难，难的是决定哪里必须对齐、哪里必须让开。全片对齐会像音效，完全不对齐又像两张皮。同步点就是这份合同里的条款。

## 读者前提与学习目标

开始前只要能数出画面里的规律动作，并在音乐里听出一组的第一个音，就够用了。不需要先学配乐史，知道重音与动作可以同帧也可以错开即可。读完应做到四件事：说出硬同步与软同步的区别；举出对位与反差各一个例子；从一段画面里挑出三到五个必须对齐的点；用关画面听、关音乐看的方式检验两边是否都成立。文中提到的三到五个点只是起点和示例，用来建立尺度感，不是固定数量。下面的可执行步骤、具体案例、失败排查与练习验收，是通向这些目标的具体路径。

## 音画关系

同步点分硬同步与软同步。硬同步让重音与动作同帧，软同步只对齐段落情绪。对位让音乐陈述画面没有的信息，比如人物在笑而低音在往下走。反差则把欢快的舞曲放在暴力场景上，制造不适。三种关系可以在一场戏里交替使用。

三种关系的选择不是风格偏好，而是信息分配：硬同步把注意力交给动作，软同步把注意力交给情绪，对位让音乐说话，反差让两者互相质疑。一场戏里若始终只用一种，听者会提前知道音乐要做什么；交替使用才能保持悬念。判断时先问这场戏需要观众看什么，再决定音乐站在哪一边。

## 做法与判断

先数画面的节拍：脚步、开门、切镜。标出最必要的三到五个点，其余留给音乐自己的句法。判断时关掉画面听一遍，再关掉音乐看一遍，两边都成立才不会互相拖累。

三到五个是起点：点太少会让音乐与画面各走各的，点太多会让配乐退化成音效清单。数点的时候优先看重复出现的动作，因为重复给听者建立了预期，对齐或错开都会被听见。关掉画面听一遍，是为了确认音乐本身成立；关掉音乐看一遍，是为了确认画面不需要音乐来解释。两边都成立，咬合才有意义。

```audiolab
{"type":"instrument","gm":"Flute","synth":"blown","phrase":["A4","B4","C5","D5","E5","D5","C5","B4"],"label":"一串可对齐的快速音型","label_en":"A run that can be cut to","hint":"数每一组的第一个音，画面切点通常落在这些重音上","hint_en":"Count the first note of each group; cuts usually land on those accents"}
```

```image
{"src":"assets/images/prod-music-picture-sync.svg","alt":"音画关系的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Music and Picture: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 通看画面，数出脚步、开门、切镜等重复动作，记下它们的节奏。
2. 从这些动作里挑出三到五个必须对齐的点，其余留给音乐自己的句法。
3. 对每一个必须对齐的点，注明用硬同步、软同步、对位还是反差。
4. 单独听音乐，找出一串重音清楚的音型，确认每组的第一个音能被数出来。
5. 把画面切点对到重音上，再退回半拍试听，比较两种听感。
6. 关掉画面只听音乐一遍，确认它脱离画面仍然成立。
7. 关掉音乐只看画面一遍，确认画面不需要音乐来解释动作。
8. 换掉参考曲后重新走一遍，检查同步点还在但句法是否已经不对。

## 听什么

听《野蜂飞舞》的连奏怎样制造追逐感，听《天鹅湖》主题出现时画面与乐句怎样同时呼吸，再听游戏追逐曲的循环重音。演示用长笛吹一串快速音型，注意重音落在哪里，剪辑点通常就落在那里。

连奏之所以能制造追逐感，是因为它不给听者落脚的间隙，画面的快速动作正好借用了这股惯性。主题与画面同时呼吸时，句法的起落与动作的起落重合，听者会把两者当成一件事。循环重音的好处是每个小节都一样，数同步点时不会迷路。听演示音型时，先找到每组的第一个音，再想象画面切点落在那里；换成落在组内其他位置，立刻会感到别扭。

## 具体案例

拿 pdmx-001413 做第一组对照：《野蜂飞舞》的连续音型可作追逐段落的同步参考，照可执行步骤第 5 步把切点对到重音上，再退回半拍比较。第二组用 pdmx-000203，《天鹅湖》场景与主题同步推进，适合观察音乐如何跟随动作，重点听句法与动作是否同时呼吸。第三组用 oga-000024，游戏追逐曲的短循环重音落点清楚，方便数同步点，也最容易试出对位与反差的差别。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 音乐听起来像音效堆砌 | 硬同步点设得太多 | 减到三到五个必须对齐的点，其余交回句法 |
| 画面与音乐像两张皮 | 一个点也没有对齐 | 挑重复动作，至少对齐一处重音 |
| 切点听着别扭但说不清哪里错 | 切在音组中间而非第一个音 | 退回半拍，把切点移到组的起音上 |
| 换了参考曲后全片不对 | 同步点还在但句法已变 | 重写音乐，不要硬贴原来的落点 |
| 对位用得太多，观众看不懂情绪 | 音乐与画面长期互相矛盾 | 一场戏里交替使用几种关系，而不是始终顶撞 |
| 关掉画面音乐就不成立 | 音乐只靠画面给意义 | 单独听一遍，补上自身的句法与落点 |

## 常见误解

同步不等于每个动作都要有音。音乐也不总跟着情绪走，反差同样是有意写法。另一点，换掉参考曲后同步点往往还在，但句法已经不对，需要重写而不是硬贴。

## 练习与验收标准

练习一：在 pdmx-000203 上数出画面里的重复动作，挑出三到五个必须对齐的点。验收标准是能说明为什么选这些点，以及其余部分为什么可以交给音乐自己的句法。

练习二：对同一个切点分别做硬同步与软同步，描述两者的听感差别。验收标准是能说出哪一处把注意力交给动作、哪一处交给情绪。

练习三：在 oga-000024 的循环上试一次对位、一次反差，各写一句效果说明。验收标准是能举出画面没有说而音乐说了的信息，或两者互相质疑的具体时刻。

练习四：关画面听、关音乐看各一遍。验收标准是两边都能独立成立，并能指出换掉参考曲后需要重写而不是硬贴的地方。

## 相关条目

进一步对照：[[glossary:cue]]、[[glossary:program-music]]、[[period:romantic]]。
:::

::: en
Picture and music each have a timeline. Music and picture is how they lock together: which beat lands on a door, a turn or an explosion, and which beats are left out of phase.

```image
{"src":"assets/images/prod-music-picture-sync-en.svg","alt":"音画关系的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Music and Picture: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Laying music over an image is easy. Deciding where it must align and where it must give way is not. Align everything and the score behaves like sound effects; align nothing and the two feel pasted together. Sync points are that contract.

## Prerequisites and learning goals

Before starting, it is enough to count regular actions in the image and hear the first note of a group in the music. You do not need scoring history first; knowing that an accent can share a frame with an action or be offset from it is enough. By the end you should be able to do four things: tell hard sync from soft sync; give one example each of counterpoint and contrast; pick three to five points that must align in a scene; and check whether both sides stand up by listening without picture and watching without music. The three to five points are a starting point and example for getting a sense of scale, not a fixed number. The executable steps, concrete case, troubleshooting and exercises below are the route to those goals.

## Music and picture

Hard sync puts an accent on the same frame as an action; soft sync aligns only the mood. Counterpoint lets the music state what the image does not, such as a character smiling over a descending bass. Contrast sets a cheerful dance against violence. The three can alternate in a scene.

The choice is not a style preference but an allocation of information: hard sync hands attention to action, soft sync to mood, counterpoint lets music speak, and contrast makes the two question each other. A scene that uses only one relation all the way tells the listener in advance what the music will do; alternating keeps the tension. Decide first what the scene needs the audience to look at, then which side the music should take.

## Practice and judgement

Count the beats: footsteps, doors, cuts. Mark the three to five points that matter and leave the rest to the phrase. Listen without the image, then watch without the music. If both stand alone, they will not drag each other down.

Three to five is a starting point: too few and music and picture walk apart, too many and the score collapses into a list of sound effects. Counting favours repeated actions, because repetition builds an expectation in the listener, so aligning or offsetting becomes audible. Listening without picture confirms the music works on its own; watching without music confirms the image does not need music to explain the action. Only when both stand alone is the lock meaningful.

```audiolab
{"type": "instrument", "gm": "Flute", "synth": "blown", "phrase": ["A4", "B4", "C5", "D5", "E5", "D5", "C5", "B4"], "label": "A run that can be cut to", "label_en": "A run that can be cut to", "hint": "数每一组的第一个音，画面切点通常落在这些重音上", "hint_en": "Count the first note of each group; cuts usually land on those accents"}
```

## Executable steps

1. Watch the picture and count repeated actions such as footsteps, doors and cuts, noting their rhythm.
2. Pick three to five points from those actions that must align, leaving the rest to the phrase.
3. For each point, note whether it uses hard sync, soft sync, counterpoint or contrast.
4. Listen to the music alone and find a run with clear accents, confirming the first note of each group can be counted.
5. Align a picture cut to an accent, then pull it back half a beat and compare the two readings.
6. Listen without picture and confirm the music still stands alone.
7. Watch without music and confirm the image does not need music to explain the action.
8. Replace the temp track and run the sequence again, checking whether the sync points survive but the phrasing no longer fits.

## What to listen for

Hear Flight of the Bumblebee create chase, the Swan Lake theme breathe with the scene, and the accents in the game chase loop. The demo is a fast flute run; cuts usually land on its accents.

Legato creates chase because it leaves the listener no foothold, and the rapid action on screen borrows that momentum. When a theme and the scene breathe together, the rise and fall of the phrase matches the rise and fall of the action, and the listener treats them as one thing. A loop is useful because every bar is the same, so counting sync points cannot go astray. In the demo run, find the first note of each group and imagine a cut there; move the cut inside the group and the discomfort is immediate.

## A concrete case

Use pdmx-001413 for the first comparison: the continuous run of Flight of the Bumblebee suits a chase sequence, so align a cut to an accent following step 5 and then pull it back half a beat. The second pair is pdmx-000203, where Swan Lake advances scene and theme together, ideal for seeing how music follows action and whether the phrase breathes with it. The third is oga-000024, whose short chase loop has unmistakable accents, easy for counting sync points and for trying counterpoint and contrast. All three are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Music sounds like a pile of effects | Too many hard sync points | Cut back to three to five essential points and return the rest to phrasing |
| Picture and music feel pasted together | Not a single point aligned | Count repeated actions and align at least one accent |
| A cut feels wrong but the reason is unclear | Cut inside a group rather than on its first note | Pull back half a beat and move the cut to the group's attack |
| Everything is off after replacing the temp track | Sync points remain but phrasing changed | Rewrite the cue instead of fitting it to the old landing points |
| Too much counterpoint confuses the emotion | Music and image contradict for too long | Alternate relations within a scene instead of pushing against it throughout |
| Music collapses without picture | Music derives meaning only from the image | Listen alone and supply its own phrasing and landing points |

## Common misunderstandings

Sync does not mean a sound for every action. Music does not always follow the mood either; contrast is deliberate. When a temp track is replaced, sync points survive but the phrasing no longer fits, so the cue needs rewriting.

## Exercises and acceptance criteria

Exercise one: on pdmx-000203 count the repeated actions in the image and pick three to five points that must align. The acceptance criterion is justifying those points and explaining why the rest can follow the music's own phrasing.

Exercise two: treat the same cut once with hard sync and once with soft sync, describing the difference in feel. The acceptance criterion is saying which one hands attention to action and which to mood.

Exercise three: try one counterpoint and one contrast on the oga-000024 loop, writing a sentence on each effect. The acceptance criterion is naming what the image does not say but the music does, or a moment where the two question each other.

Exercise four: listen without picture and watch without music. The acceptance criterion is that both stand alone and that you can point to where a replaced temp track needs rewriting rather than hard fitting.

## Related entries

See also: [[glossary:cue]], [[glossary:program-music]], [[period:romantic]].
:::
