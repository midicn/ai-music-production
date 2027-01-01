---
id: frequency-conflict
site: prod
cat: A6
title: 频率冲突与避让
title_en: Frequency Conflict and Carving
summary: 冲突不能靠两边提升解决，要让每个频段在每一刻只有一个主人。
summary_en: Conflict is not solved by boosting both sides, but by giving each band a single owner at any moment.
level: standard
tags: [混音, 频段, 掩蔽, 避让]
tags_en: [mixing, frequency, masking, carving]
alias: [频率打架, 频段避让, frequency masking]
links:
  - "[[glossary:eq]]"
  - "[[glossary:sidechain]]"
  - "[[instrument:piano]]"
  - "[[period:classical]]"
instances:
  - musicnet-000097 | 弦乐四重奏四个声部音区接近，掩蔽关系一听就明白（C1）
  - oga-000004 | 游戏战斗段层数多，适合找谁在抢同一块中低频（C1）
  - musicnet-000119 | 木管六重奏音色接近，和弦排列稍密就会互相遮盖（C1）
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, frequency masking and EQ chapters.
  - David Gibson, The Art of Mixing, frequency range ownership.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
频率冲突是混音里最容易被再提升一点毁掉的问题。这一篇把避让讲成一套可核查的顺序：先确认谁在主、谁在抢，再决定改编曲还是改均衡，最后用整段回放验证主次有没有回来。

## 读者前提与学习目标

你需要一段包含至少两件同时发声乐器的工程，最好还有一首响度对齐的参考曲；不需要精确的分析仪读数，但要能在整段回放里分辨某条声部有没有回来。读完应当会做三件事：指出某个频段在同一时刻由谁主导；用静音动作区分编曲问题与音色问题；在次要声部上做一到三 dB 的窄衰减，并说明为什么不是去提升主角。频段数字只是定位线索，不是要填的坑，先把这一点立住，后面的步骤才不会被频谱显示带偏。

## 问题

底鼓与贝斯抢六十到一百赫兹，吉他与键盘挤在两百到五百赫兹，人声与军鼓又在二到四千赫兹相遇。三个例子分别落在低频、中低频和中高频，共同点是两件声音在同一时刻争同一块能量。听不清时最容易做的事是两边都提升，结果掩蔽更重，音量也越来越大，主次反而更模糊。掩蔽不是谁更响谁赢，而是两条信号在听觉上争夺同一个位置时，较弱的那条被较强的那条盖住。把冲突当成音量问题，是这一节要纠正的第一个直觉。

## 目标与判断

同一时刻，每个频段只留一个主人。判断冲突要看整段，不看单轨：把疑似抢频的声部静音，主信息是否立刻回来。若回来，问题在编曲与音区；若不回来，才轮到均衡处理。频谱上的坑不必填平，听感上的主次才要守住。判断时把这条声部在独奏里好不好听先放下，独奏里它永远清楚，冲突只在合奏中发生。另一个判据是时间点：如果两条声部从来不在同一刻发音，频谱再像也不构成冲突，不需要处理。把这两条判据用在整段上，比盯着实时频谱更可靠。

## 做法

先改编曲，换八度、改节奏、挪声像，让两个声部不在同一刻占同一块。再做静态均衡，在次要声部衰减一到三 dB，而不是提升主角。需要持续避让时，用侧链或动态均衡，触发要慢、量要小。每一步都回到整段确认。这里的优先级是编曲早于均衡、衰减早于提升、静态早于动态：前面每一层能解决，就不要进入下一层。动态处理尤其容易听过头，量宁可小一点，让让位发生在背景里，而不是成为明显的音量起伏。每改完一步都回到整段，确认的是主次有没有恢复，而不是频谱有没有变平。

```image
{"src":"assets/images/prod-frequency-conflict.svg","alt":"频率冲突与避让的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Frequency Conflict and Carving: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把避让写成固定流程。第一步，在整段里找出听不清的那一刻，记下时间点，不要凭印象判断是哪一条。第二步，静音最可疑的声部，若主信息立刻回来，问题在编曲；先试换八度或改节奏，再试挪声像。第三步，编曲改不动时，在次要声部上做一到三 dB 窄衰减，中心频率对着冲突那块，而不是提升主角。第四步，若冲突随音量起伏出现，改用侧链或动态均衡，先设慢触发、小量，再按需要收紧。第五步，每改一步都回到整段，确认主次有没有回来，而不是看频谱有没有变平。第六步，把监听音量降到平时以下再听一次，小音量最容易暴露中频掩蔽。

## 具体案例

用工程里的真实素材可以把三类频段各核一遍。弦乐四重奏的四个声部音区接近，掩蔽关系一听就明白：先静音一条，看主旋律是否从堆叠里浮出来。游戏战斗段层数多，适合找谁在抢同一块中低频：在整段里逐条静音最低的两三条，比较低频是否由紧变松。木管六重奏音色接近，和弦排列稍密就会互相遮盖：把其中一件乐器换低八度或改变进入时间，再听轮廓是否分开。这些素材用来练习定位，不代表你的工程一定有同样的问题；每篇引用的曲目只作为可回放的参照，而不是可直接套用的参数。

## 听什么

先听低频是否紧，底鼓起音后贝斯是否还清楚；再听主唱字头有没有被军鼓盖住。下面四个低音依次响起，注意尾音如何叠成一块：当几个音的尾巴同时存在时，厚度会累积，单个音的轮廓会被吃掉。听的时候先抓整体厚度，再分辨每个音还剩下多少可辨认的边缘，这正是从频段冲突走向声部让位的入口。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","E3","G3","B3"],"label":"低音区挤在一起","label_en":"A crowded low register","hint":"先听整体厚度，再分辨每个音还剩下多少轮廓","hint_en":"Hear the thickness first, then how much outline each note keeps"}
```

## 失败案例与排查

下面几种情形是避让时常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 两条都提升后更糊、更大声 | 掩蔽加重，主次消失 | 把提升归零，静音其中一条声部 |
| 频谱很平，听起来还是乱 | 频谱形状不等于听觉主次 | 关掉频谱显示，回到静音对比 |
| 单轨听起来都清楚，合起来就糊 | 冲突只在同时发声时发生 | 在整段里静音，不在独奏里判断 |
| 动态均衡开得越大越不自然 | 触发太快或量太大 | 放慢触发、减小量，必要时改用编曲让位 |
| 低频一紧就加更多低频 | 把掩蔽当成能量不足 | 先切次要声部的低频，而不是加主角 |
| 改了声像却没改善 | 两条仍在同一时刻占同一频段 | 改进入时间或八度，而不是只挪左右 |

## 常见误解

以为每个声部都必须厚，其实很多声部在混音里只需要占据一小块频段就够；以为提升被遮住的频段就能听清，实际提升会同时抬高掩蔽源；以为频谱越平越好，频谱的坑往往是编曲留出的空间，填平反而制造新的冲突。还有一种误会是把同时响当成必须同时响，错开半拍往往比任何均衡都有效。把这些误会逐条放下，避让才会从插件操作回到编曲判断。

## 练习与验收标准

验收看动作，不看说法。第一，能在整段里指出一处冲突发生的确切时间点。第二，能用一次静音让主信息回来，并据此判断问题属于编曲还是音色。第三，能在次要声部上做一到三 dB 的衰减，并解释为什么没有去提升主角。第四，能说出至少一个改编曲优于改均衡的例子。第五，能解释为什么频谱上的坑不必填平。第六，能说明动态避让触发要慢、量要小的理由。六项里独立做到五项，就可以把这套流程用到自己的工程；做不到的回到对应那一节。

## 相关条目

进一步对照：[[glossary:eq]]、[[glossary:sidechain]]、[[instrument:piano]]、[[period:classical]]。
:::

::: en
Frequency conflicts are the mix problem most easily ruined by one more boost. This page turns carving into a checkable order: decide who leads and who competes, then choose between arrangement and EQ, and finally confirm in full-section playback that the hierarchy has returned.

```image
{"src":"assets/images/prod-frequency-conflict-en.svg","alt":"频率冲突与避让的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Frequency Conflict and Carving: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a session with at least two parts sounding at once, ideally with a loudness-matched reference as well. You do not need precise analyser readings, but you should be able to hear in a full section whether a part has come back. By the end you should be able to say which part owns a band at a given moment; use a mute to tell an arrangement problem from a tone problem; and cut a supporting part by one to three dB while explaining why you did not boost the lead. Frequency numbers are locators, not holes to fill — fix that idea first or the spectrum display will keep leading you astray.

## The problem

Kick and bass fight over sixty to one hundred hertz, guitar and keys crowd two hundred to five hundred, and vocal and snare meet again between two and four thousand. Those three cases sit in the low, low-mid and upper-mid ranges, and all share one trait: two sounds competing for the same energy at the same moment. When something is hard to hear, the easy move is to boost both sides. Masking gets worse, the level keeps climbing, and the hierarchy gets blurrier. Masking is not about who is louder; it is about two signals competing for the same auditory slot, with the weaker one covered by the stronger. Treating conflict as a volume problem is the first instinct this section corrects.

## Goal and judgement

At any moment, each band should have one owner. Judge conflict across a full section, not in solo. Mute the suspected competitor and see whether the main information returns at once. If it does, the problem lives in arrangement and register. If it does not, EQ may help. Gaps in a spectrum display do not need filling; the audible hierarchy does. Forget for a moment whether a part sounds good in solo — it always will, and conflict only happens in combination. The second test is timing: if two parts never sound at the same moment, similar spectra do not amount to a conflict and need no treatment. Those two tests, applied to a full section, beat staring at a real-time display.

## Method

Change the arrangement first: move an octave, alter the rhythm, shift the pan, so two parts no longer occupy the same band at the same time. Then apply static EQ, cutting one to three dB on the supporting part rather than boosting the lead. For constant overlap, use sidechain or dynamic EQ with a slow trigger and a small amount. Return to the full section after every move. The priority is arrangement before EQ, cutting before boosting, static before dynamic: if an earlier layer solves it, do not go deeper. Dynamic treatment is easy to overdo — keep the amount small so the ducking stays in the background instead of becoming an obvious level swing. After each move, confirm that the hierarchy is back, not that the spectrum looks flatter.

## Executable steps

Make carving a fixed routine. First, find the exact moment in the full section where something becomes unintelligible and note the time; do not trust memory about which part is to blame. Second, mute the most suspect part. If the main information returns, the problem is arrangement — try an octave or a rhythm change, then a pan change. Third, if arrangement cannot move, cut one to three dB on the supporting part with a narrow bell centred on the contested band, rather than boosting the lead. Fourth, if the conflict tracks level changes, use sidechain or dynamic EQ, starting with a slow trigger and a small amount, tightening only as needed. Fifth, return to the full section after every change and check the hierarchy, not the display. Sixth, listen once below your usual monitor level; small speakers expose midrange masking most readily.

## Concrete cases

Real material in the library lets you check all three frequency ranges. A string quartet has four parts in a narrow register, so masking is easy to hear: mute one and see whether the melody lifts out of the stack. A dense game-battle cue has many layers, which is useful for finding who owns the contested low mids: mute the lowest two or three parts in turn and compare whether the bottom tightens. A wind sextet has similar timbres, so a slightly close voicing causes parts to cover one another: drop one instrument an octave or shift its entry, then listen for separate outlines. These references train locating, they do not prove your own session has the same fault, and they are not presets to copy.

## What to listen for

Hear whether the low end stays tight and the bass remains clear after each kick. Then check that the vocal's consonants are not covered by the snare. The four low notes below follow in turn; notice how their tails overlap. When several tails coexist, thickness accumulates and each note's outline gets eaten. Listen for the overall thickness first, then for how much of each note's edge survives — that is the entry point from frequency conflict to part spacing.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C3", "E3", "G3", "B3"], "label": "A crowded low register", "label_en": "A crowded low register", "hint": "先听整体厚度，再分辨每个音还剩下多少轮廓", "hint_en": "Hear the thickness first, then how much outline each note keeps"}
```

## Failure cases and troubleshooting

These are common detours when carving. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Both boosted, now muddier and louder | Masking worse, hierarchy gone | Zero the boosts, then mute one part |
| The display looks flat but it still sounds messy | Spectrum shape is not audible hierarchy | Turn the display off and compare by muting |
| Parts are clear solo and muddy together | Conflict only happens in combination | Mute within the full section, not in solo |
| Dynamic EQ sounds less natural the more you add | Trigger too fast or amount too large | Slow the trigger, reduce the amount, or fix the arrangement |
| Tight low end leads to adding more low end | Masking mistaken for lack of energy | Cut the supporting part's lows instead of adding to the lead |
| Panning changed nothing | Both still occupy the same band at the same time | Shift the entry or the octave, not just left and right |

## Common misconceptions

That every part must sound thick — most parts only need a small slice of spectrum in a mix. That boosting a masked band restores clarity — the boost raises the masking source along with it. That a flat spectrum is the goal — the gaps are often space left by the arrangement, and filling them creates new conflicts. That sounding together means having to sound together — offsetting by half a beat is often more effective than any EQ. Set those aside and carving moves from plug-in operation back to arrangement judgement.

## Practice and acceptance criteria

Judge actions, not claims. One: point to the exact moment a conflict occurs in a full section. Two: use one mute to bring the main information back and decide whether the cause is arrangement or tone. Three: make a one-to-three dB cut on a supporting part and explain why you did not boost the lead. Four: give an example where changing the arrangement beats changing EQ. Five: explain why a spectrum gap does not need filling. Six: explain why dynamic carving needs a slow trigger and a small amount. Manage five of the six independently and the routine is ready for your own sessions; revisit the relevant section for the rest.

## Related entries

See also: [[glossary:eq]], [[glossary:sidechain]], [[instrument:piano]], [[period:classical]].
:::
