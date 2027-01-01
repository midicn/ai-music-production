---
id: mixing-introduction
site: prod
cat: A6
title: 混音导论
title_en: Introduction to Mixing
summary: 混音要解决谁在何时被听见，而不是把每件乐器都做好听。
summary_en: Mixing decides who is heard and when, not how good each track sounds on its own.
level: standard
tags: [混音, 工作流, 判断, 入门]
tags_en: [mixing, workflow, judgement, beginner]
alias: [混音, 混音入门, 混音流程, mixing, mixdown]
links:
  - "[[glossary:bus]]"
  - "[[glossary:automation]]"
  - "[[instrument:drum-kit]]"
  - "[[period:contemporary]]"
instances:
  - oga-000002 | 游戏场景编制多、层次杂，适合练从整体到局部的听法
  - pdmx-000450 | 勃拉姆斯《德意志安魂曲》动态跨度大，合唱与乐队的关系清楚
  - groove-000000 | 放克鼓循环材料单一，适合先建立音量与频段的基线
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, balance and monitoring chapters.
  - Huber and Runstein, Modern Recording Techniques, mixdown chapter.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
混音是从一堆各自成立的轨道里做出一首作品。它不先问哪条轨好不好听，而先问谁在什么时候被听见；这一节把这个问题拆成目标、顺序、听法与检查，让每一步都有可复核的依据。

## 读者前提与学习目标

开始前你需要一个有两条以上声部的工程、一副能听清中低频的监听，以及一个能反复回听同一段的习惯。你不必先掌握所有效果器，但要知道推子、声像与总线分别做什么。读完这一节，你应能回答四件事：混音是什么、为什么判断要靠对比而不是独奏、怎么在副歌与主歌之间听出层次、以及哪些常见做法会让工程越改越乱。学习目标是写出一句主线句：这首歌最重要的一条线是什么，其他声部各让它多少空间。

## 是什么：问题

多轨工程里每件乐器单独听都成立，合在一起却像一堵墙。混音要处理的不是音色好不好，而是谁在什么时候被听见。墙的形成往往不是因为某条轨太差，而是因为所有轨都觉得自己是主角：同一频段挤了五件乐器，同一时刻都在最响处。把问题定义成秩序问题，解决方式才会从加效果转向做取舍。

## 为什么：目标与判断

三个目标按顺序排：清楚、平衡、情绪。清楚指主要信息不被遮住；平衡指各频段与左右位置没有长期缺口或堆积；情绪指副歌比主歌更有推力。判断靠对比，不靠单轨独奏。先问这首歌最重要的一条线是什么，再决定其他声部让出多少空间。顺序不能颠倒：主线没定就去调低频，等于在不知道终点时修路；平衡没做好就谈情绪，副歌只会靠整体变响来制造。独奏之所以不可靠，是因为它把声部从关系里摘出来，而混音处理的正是关系。

## 做法与参数：怎么做

先关掉所有处理，只推推子做静态平衡；用总线压缩与均衡只修整体；再回到单轨处理频段冲突；最后加空间与自动化。每一步都留一版，隔一天回听。参考曲目只用来校准响度与频段，不照搬音色。这个顺序的收益是错误会被限制在局部：静态平衡错了，后面所有处理都在替它补洞。参考曲目的作用是给耳朵一把尺子，告诉你这条段的整体频段大概落在哪里，而不是告诉你某个军鼓必须是什么样子。

```image
{"src":"assets/images/prod-mixing-introduction.svg","alt":"混音导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Introduction to Mixing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 写出一句话目标：这条线最重要，其余声部排在它之后。
2. 旁通全部处理，只用推子排出静态平衡，并在副歌最满处确认主线还在前。
3. 在总线上做小幅整体修正，只处理全曲共有的问题，不动单轨细节。
4. 回到单轨解决频段冲突，优先衰减竞争声部，而不是无限推高主角。
5. 最后加空间与自动化，并按段落检查主线是否始终成立。
6. 每一步存一版，隔一天回听后再决定下一步，别在当天连续决策。

## 具体案例

第一个案例是 oga-000002 的游戏场景编制。它层次多、编制杂，适合练从整体到局部的听法：先只听氛围层与主体层谁在前，再逐层加入装饰声部，每加一层都问是否盖住了主线。第二个案例是 pdmx-000450 中勃拉姆斯的《德意志安魂曲》。它动态跨度大、合唱与乐队的关系清楚，适合练“清楚”这一项目标：在合唱进入时，乐队让出的空间应该能被听见，而不是靠整体压低来腾地方。第三个案例是 groove-000000 的放克鼓循环。它材料单一，适合先建立音量与频段的基线；在这条基线上，再把主奏加进来，判断主奏是否一出现就在前。三个案例分别练整体听法、层次关系与基线建立，正好对应从复杂到简单的一条练习路径。

## 怎么听出来：听什么

从副歌最满的八小节开始，听主唱或主奏是否始终在前；切到主歌，听是否突然空掉；再把总音量降得很低，听平衡是否还在。八小节是一个起点示例，换成更短的段落也能做同样检查。低音量检查之所以有效，是因为它拿掉了响度带来的兴奋感，只留下层次关系。听的时候按固定顺序问三个问题：谁在最前，谁在支撑，谁只在缝隙里出现。如果三个问题都答得出，说明这条线已经立住；如果只有一个模糊的“都挺清楚”，说明还没有主线。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","E4","G4"],"label":"钢琴四音","label_en":"Four piano notes","hint":"先听整体轮廓，再分辨每个音的位置","hint_en":"Hear the overall shape first, then locate each note"}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 副歌很满却没有主次 | 没有先写主线句 | 旁通处理，只用推子重排静态平衡 | 低音量下仍能指出主线 |
| 主歌突然空掉 | 支撑声部只在副歌出现 | 逐轨检查段落自动化与演奏分布 | 主歌仍有稳定支撑层 |
| 每条轨独奏都好，合起来糊 | 频段冲突未处理 | 找到重叠最重的两轨，小幅衰减其一 | 主线在重叠频段仍可辨 |
| 越改越乱，交付前改坏 | 没有留版本 | 每步存一版并隔天回听 | 能回到任意一个已通过的步骤 |
| 听起来像参考曲却没有自己 | 照搬了参考的音色 | 只用参考校准整体响度与频段 | 主线句仍属于本作品 |

## 哪里容易错：常见误解

以为混音就是加效果；以为独奏好听就等于混音成立；以为响度越大越专业。三条误解都把手段当成了目标。效果器解决的是具体问题，不是混音的定义；独奏抽掉了关系，而关系正是要处理的对象；响度是交付参数，不是判断质量的尺子。把主线句贴在工程旁边，每加一个处理都对照一次，能挡住大多数这类偏差。

## 练习与验收标准

练习一：在三首不同编制的素材上各写一句主线句，并让一位听众只听副歌八小节，说出他认为的主线，看是否与你的句子一致。练习二：旁通全部处理做一版静态平衡，隔一天后再听，记下你当天没注意到的两个问题。练习三：用参考曲只校准整体频段，不修改任何单轨音色，比较前后是否仍有自己的性格。验收标准是：能说出三个目标的顺序及理由；能在低音量下指出主线；能描述从静态平衡到空间与自动化的完整顺序；看到混音就是加效果的说法时，能说明它漏掉的关系问题。四项都做到，这一节就算读完。

## 相关条目

进一步对照：[[glossary:bus]]、[[glossary:automation]]、[[instrument:drum-kit]]、[[period:contemporary]]。
:::

::: en
Mixing turns a set of individually convincing tracks into one piece. It does not start by asking which track sounds good, but who is heard and when; this section breaks that question into goals, order, listening and checks so every step can be verified.

## Reader prerequisites and learning goals

You need a session with at least two parts, monitors that reveal low-mid detail, and the habit of replaying the same passage. You do not need every effect, but you should know what faders, panning and a bus do. By the end you should answer four questions: what mixing is, why judgement relies on comparison rather than solo, how to hear hierarchy between chorus and verse, and which habits make a session messier. The goal is one written sentence: this is the line that matters most, and here is how much room each other part gives it.

## What it is: the problem

Every track sounds fine alone; together they form a wall. Mixing is not about making each sound pretty. It decides who is heard, when, and at what distance. A wall rarely comes from one bad track; it comes from every track believing it is the lead, with five instruments in the same band and all at their loudest at the same moment. Defining the problem as one of order shifts the solution from adding effects to making choices.

## Why: goal and judgement

Three goals in order: clarity, balance, emotion. Clarity means the main message is never buried. Balance means no band or side is permanently empty or crowded. Emotion means the chorus pushes harder than the verse. Judge by comparison, never by solo. Ask which single line carries the song, then decide how much room everything else gives it. The order cannot be reversed: shaping low end before defining the lead is roadwork without a destination, and talking about emotion before balance makes the chorus louder rather than more expressive. Solo is unreliable because it removes a part from its relationships, and relationships are exactly what mixing handles.

## Method and settings: how to do it

Turn off processing and set static faders first. Fix the whole picture with bus EQ and compression. Return to tracks for masking. Add space and automation last. Keep a version at each step and listen again the next day. Use a reference only to calibrate level and spectrum, not to copy timbre. This order confines mistakes to one place: if static balance is wrong, every later processor is patching that hole. A reference is a ruler for the ear, telling you roughly where the overall spectrum sits, not prescribing what a snare must sound like.

## Actionable steps

1. Write one goal sentence: this line leads, the others come after it.
2. Bypass all processing and set static faders, confirming the lead stays in front at the fullest chorus.
3. Make small overall corrections on the bus, touching only problems shared by the whole song, not track detail.
4. Return to tracks for masking, attenuating competing parts first rather than endlessly raising the lead.
5. Add space and automation last, checking by section that the lead still holds.
6. Save a version at each step and listen again the next day before deciding the next move.

## A concrete case

The first case is the game scene in oga-000002, with many layers and a busy arrangement. It trains whole-to-part listening: first decide which of the atmosphere and main layers leads, then add decorative parts one at a time, asking each time whether it covered the line. The second is Brahms' German Requiem in pdmx-000450, with a wide dynamic span and a clear choir-orchestra relationship. It trains clarity: when the choir enters, the space the orchestra gives up should be audible, not produced by lowering everything. The third is the funk loop in groove-000000, with minimal material, good for establishing a level and spectral baseline. Add the lead on top of that baseline and judge whether it is in front from its first note. The three cases train whole listening, hierarchy and baseline building, a path from complex to simple.

```image
{"src":"assets/images/prod-mixing-introduction-en.svg","alt":"混音导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Introduction to Mixing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: what to listen for

Start at the fullest eight bars of the chorus and check that the lead stays in front. Drop to the verse and hear whether the arrangement collapses. Then lower the whole mix and see if the balance survives. Eight bars is a starting example; a shorter passage works too. Low-level listening works because it removes the excitement of loudness and leaves only relationships. Ask three questions in a fixed order: who is in front, who supports, who appears only in the gaps. If all three have answers, the line is established; if the only answer is that everything is clear, there is no lead.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C3", "G3", "E4", "G4"], "label": "Four piano notes", "label_en": "Four piano notes", "hint": "先听整体轮廓，再分辨每个音的位置", "hint_en": "Hear the overall shape first, then locate each note"}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Chorus is full but has no hierarchy | No goal sentence was written | Bypass processing and rebuild static faders | The lead is identifiable at low volume |
| Verse suddenly empties out | Supporting parts appear only in the chorus | Check per-track automation and performance distribution | Verse keeps a steady support layer |
| Solos are good but the mix is muddy | Masking was never treated | Find the two most overlapped tracks and attenuate one | The lead stays legible in that band |
| Endless changes break the mix | No versions were kept | Save at each step and listen the next day | Any passed step can be restored |
| Sounds like the reference but not like itself | Reference timbre was copied | Use the reference only for overall level and spectrum | The goal sentence still belongs to this piece |

## Common misconceptions

That mixing means adding effects; that a good solo means a good mix; that louder is more professional. All three mistake means for ends. Effects solve specific problems and are not the definition of mixing; solo removes relationships, which are the object of work; loudness is a delivery parameter, not a quality scale. Keep the goal sentence beside the session and check every new processor against it, and most of these deviations are caught early.

## Practice and acceptance criteria

Practice one: write a goal sentence for three arrangements of different sizes and have a listener who hears only eight chorus bars name the lead, then compare with your sentence. Practice two: make a static-balance version with all processing bypassed and, the next day, note two problems you missed. Practice three: use a reference only for overall spectrum, change no track timbre, and compare whether the piece keeps its character. Acceptance: you can name the three goals in order and why; you can identify the lead at low volume; you can describe the full order from static balance to space and automation; and when someone says mixing means adding effects, you can name the relationship problem it omits. All four mean this section is done.

## Related entries

See also: [[glossary:bus]], [[glossary:automation]], [[instrument:drum-kit]], [[period:contemporary]].
:::
