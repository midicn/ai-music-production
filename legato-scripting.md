---
id: legato-scripting
site: prod
cat: B4
order: 490
title: 连奏脚本
title_en: Legato Scripting
summary: 重叠的音符只是触发条件，脚本还要选过渡、压音量、补延迟。
summary_en: Overlapping notes only trigger the script; it still has to choose a transition, trim its level and pay back the delay.
level: core
tags: [连奏, 采样器, 脚本, 演奏法]
tags_en: [legato, sampler, scripting, articulation]
alias: [连奏脚本, 连音脚本, 过渡采样, legato script, legato]
links:
  - "[[glossary:legato]]"
  - "[[glossary:sampler]]"
  - "[[instrument:violin]]"
instances:
  - musicnet-000067 | 贝多芬第十五弦乐四重奏第一乐章，长句里的换弓与换弦正是连奏脚本要模仿的缝
  - pdmx-000065 | 巴赫第一大提琴组曲，单声部线条没有和声遮挡，过渡音一假就听得出
  - musicnet-000020 | 巴赫第三大提琴组曲前奏，快速走句里每一次落指都可能触发过渡
sources:
  - Native Instruments Kontakt 手册，KSP 脚本与连奏乐器的相关章节（官方文档）。
  - Curtis Roads, The Computer Music Tutorial, MIT Press，采样回放与包络处理。
  - 弦乐换弓与管乐吐音的演奏惯例，对照配器教材整理。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
把两个音叠在一起，采样器不会自动连起来，除非脚本在中间接过手。有的乐器靠过渡样本把两个音缝成一根线，有的乐器根本不该缝；分不清这两种情形，脚本只会把接缝越修越明显。

## 先听断在哪

在键盘上弹一个五度，让第二个音压住第一个音的尾巴。没有脚本时，两段采样各自起音，接缝处叠出一块厚边；有脚本时，第二个音的音头被换成长短不一的过渡采样，听起来才像一根弓毛拉过去。先找到断点，才知道脚本该管什么。弦乐的换弓、换弦、换把，管乐的吐音与滑音，断法不同，用的过渡也不同。

断点要靠听而不是靠看。把同一段音符分别用纯采样和带脚本的版本各弹一遍，重点听第二个音进来那一瞬：两个音头前后叠着响，说明脚本没接住；过渡比主音还响，像是多出一个音，说明过渡电平没压住。弦乐的换弓听起来是摩擦的连续，换把则带一点滑动；管乐的吐音更像一次轻轻的气流重启。把这几种接缝各听熟，后面调参数才有参照。

## 脚本等的是一次重叠

脚本监听 note-on 与 note-off，记下还按着的音。新音进来时，如果旧音仍在，就触发过渡；旧音释放时，再决定是淡出还是接尾音。单声部连奏要抢占发声，复音连奏要为每一对音找过渡。音程也要判断：小二度与大三度往往不是同一条样本。触发门槛可调，重叠太短会漏，太长会让两个音头都留下。

| 参数 | 常见做法 | 调错的后果 |
|---|---|---|
| 重叠门槛 | 几毫秒到几十毫秒 | 太短不触发，太长留下双音头 |
| 过渡选择 | 按音程分组取样本 | 大跳用了级进样本，滑音变糊 |
| 过渡音量 | 压低到接近原音 | 太响像多出一个音，太轻则断开 |
| 释放处理 | 淡出或接 release 样本 | 尾音被硬切，句子像被剪断 |
| 延迟补偿 | DAW 负延迟或播放器预读 | 手感发飘，快句整体往后拖 |

这张表按「先看门槛，再看样本，再看电平，最后看释放与延迟」的顺序读。门槛是开关，样本是材料，电平是配比，释放与延迟是手感。调一项就要重听一次，因为五项互相牵动：压低过渡电平会掩盖样本选错的问题，加大延迟又会让人误以为门槛太短。

```image
{"src":"assets/images/prod-legato-scripting.svg","alt":"连奏脚本的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Legato Scripting: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先关掉脚本，把目标乐句弹一遍，标出每一处接缝属于换弓、换弦、换把、吐音还是滑音。
2. 打开单声部连奏，把重叠门槛设在几毫秒这一起点，弹一遍看是否漏触发；再逐步加长，直到双音头出现，然后退回到双音头出现前的位置。
3. 按音程分组装入过渡样本，先用级进样本跑一遍，再用跳进样本跑一遍，听哪一段出现滑音变糊。
4. 把过渡电平压到接近主音，起点可设在略低于主音的位置，逐次微调到既不多出一个音、也不断开。
5. 处理释放：短句用淡出，长句接 release 样本，听尾音是否被硬切。
6. 在 DAW 里做延迟补偿，用快速走句检查手感是否跟上手指。
7. 最后换一件乐器复测，确认这套参数没有被 accidental 地绑定在原来的音域上。

## 弦乐与管乐不是一套

弦乐的连奏靠换弓与换弦，过渡样本里带着弓毛的摩擦；管乐靠气息与按键，连奏更像音高滑过去，而不是重新起音。把弦乐脚本套在长笛上，句子会显得过分黏。铜管还要考虑起音前的气息声，过长的过渡会把铜管的棱角磨平。写脚本前先问：这件乐器在两个音之间到底做了什么动作。

同一件乐器在不同音区也不完全一致：高把位的换弦距离短，低把位的换弦距离长，过渡样本若不分音区，高音会显得拖、低音会显得急。因此按乐器分只是第一步，按音区分才是第二步。

## 听什么

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G3","A3","B3","C4","D4","E4"],"label":"六个音连成一条线","label_en":"Six notes joined into one line","hint":"先听每个音之间的接缝，再想象脚本把后一个音的起音换成了过渡","hint_en":"Hear the seam between notes, then imagine the script replacing the next attack with a transition"}
```

先听每个音之间的接缝，再想象脚本把后一个音的起音换成了过渡。这是合成演示，不含可切换的连奏脚本，因此它练的是听接缝的习惯，不是某套脚本的评测。听的时候把注意力放在第二音进入的那几毫秒：那里决定整条线是否成立。

## 常见故障定位

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 接缝仍有双音头 | 重叠门槛是否太短、音符是否真的重叠 | 加长门槛，确认两个音在时间上真的交叠 |
| 句尾被硬切 | 释放处理是否只设了淡出、release 样本是否缺失 | 接 release 样本，延长淡出时间 |
| 声音糊成一片 | 快速重复音是否被误判为过渡、过渡电平是否过高 | 让轮替组接手重复音，压低过渡电平 |
| 大跳处滑音变糊 | 跳进是否用了级进样本 | 按音程分组重新分配样本 |
| 实时演奏手感发飘 | 播放器是否为等过渡而推迟发声 | 做负延迟补偿或改用预读 |
| 换乐器后句子过分黏 | 是否把弦乐过渡直接套到管乐上 | 按乐器重选过渡，铜管还要留出气息声 |

## 什么时候别用脚本

快速重复同一个音、又让它们略微重叠时，连奏脚本会把每次重复都当成过渡，声音反而糊成一片，这时该让[[glossary:sampler|采样器]]里的轮替组接手。超过八度的跳进，多数过渡样本只覆盖常见音程，硬触发不如留一个短缝。延迟也是代价：为了等过渡样本，播放器可能整体推迟几毫秒，实时演奏时这份延迟会传到手指上。脚本能修的是音符之间的接缝，修不了不合理的分句。

还有一种更隐蔽的误用：把脚本当成修正演奏的工具。如果原始演奏的节奏本身不稳，过渡样本只会把不稳的地方包得更圆滑，却没有解决根因。遇到这种情形，先修演奏或分句，再考虑要不要上脚本。
:::

::: en
Stack two notes and most samplers simply play both. A legato script is what turns the overlap into one moving line. Some instruments want that seam sewn shut with a transition sample; others should not be sewn at all. Confusing the two only makes the seam more obvious.

```image
{"src":"assets/images/prod-legato-scripting-en.svg","alt":"连奏脚本的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Legato Scripting: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where the line breaks

Play a fifth and let the second note sit on the tail of the first. Without a script the two attacks pile up and the join sounds thick. With one, the second attack is replaced by a transition sample and the phrase reads as a single bow stroke. Find the break first: bow change, string crossing, shift, tonguing or slide. Each has its own transition.

Find the break by listening, not by looking. Play the same phrase twice, once with plain samples and once with the script, and focus on the instant the second note arrives: two attacks stacked mean the script missed it; a transition louder than the main note adds a phantom note. A bow change sounds like continuous friction, a shift carries a small slide, and tonguing is a gentle restart of the airflow. Learn each seam by ear and the parameters have a reference.

## What the script waits for

The script watches note-on and note-off and keeps a list of held notes. A new note while an old one is still down triggers a transition; the release decides whether to fade or hand over to a release sample. Monophonic legato steals the voice, polyphonic legato finds a transition for every pair. Interval matters: a minor second and a major third rarely use the same sample. The overlap threshold is adjustable; too short and it misses, too long and both attacks remain.

| Parameter | Common practice | What goes wrong |
|---|---|---|
| Overlap threshold | A few to a few dozen milliseconds | Too short misses; too long leaves two attacks |
| Transition choice | Samples grouped by interval | A leap uses a step sample and turns muddy |
| Transition level | Trimmed close to the main note | Too loud adds a note; too quiet breaks the line |
| Release handling | Fade or a release sample | The tail is cut and the phrase sounds clipped |
| Delay compensation | Negative DAW delay or player pre-read | Playing feels loose and fast lines drag |

Read the table in this order: threshold first, then sample, then level, then release and delay. The threshold is the switch, the sample is the material, the level is the blend, and release and delay are the feel. Change one thing and listen again, because all five interact: a lower transition level can hide a wrongly chosen sample, and added delay can make you think the threshold is too short.

## Actionable steps

1. First switch the script off and play the target phrase once, marking each seam as a bow change, string crossing, shift, tongue or slide.
2. Turn on monophonic legato and set the overlap threshold to a few milliseconds as a starting point; play once to see whether it misses, then increase until double attacks appear, and step back to just before they do.
3. Load transition samples grouped by interval; run the phrase once with step samples and once with leap samples, and hear which passage goes muddy.
4. Trim the transition level close to the main note, starting a little below it, and adjust until it neither adds a note nor breaks the line.
5. Handle the release: use a fade for short phrases and a release sample for long ones, and check whether the tail is cut.
6. Apply delay compensation in the DAW and use a fast passage to check whether the feel follows your fingers.
7. Finally test with a second instrument to confirm the settings are not accidentally tied to the original range.

## Strings and winds are not one job

A string legato is a bow change or a string crossing, and the transition carries bow noise. A wind legato is breath and key work, closer to a pitch connection than a new attack. Put a string script on a flute and the line turns sticky. Brass needs the breath before the note, and a long transition sands off its edge. Ask what the instrument actually does between two pitches.

The same instrument is not fully consistent across its range either: string crossings are short in high positions and long in low ones, so a sample that ignores the register drags in the highs and rushes in the lows. Choosing by instrument is only the first step; choosing by register is the second.

## What to listen for

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G3","A3","B3","C4","D4","E4"],"label":"Six notes joined into one line","label_en":"Six notes joined into one line","hint":"Hear the seam between notes, then imagine the script replacing the next attack with a transition","hint_en":"Hear the seam between notes, then imagine the script replacing the next attack with a transition"}
```

Hear the seam between notes, then imagine the script replacing the next attack with a transition. This is a synthesis demo with no switchable legato script, so it trains the habit of hearing seams rather than evaluating any particular script. Put your attention on the few milliseconds as the second note arrives; that is where the whole line succeeds or fails.

## Troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Double attacks remain at the seam | Threshold too short, notes not truly overlapping | Lengthen the threshold; confirm the notes actually overlap in time |
| Phrase ends with a hard cut | Release set to fade only, missing release sample | Add a release sample and lengthen the fade |
| Sound smeared into mud | Repeated notes misread as transitions, transition level too high | Let round robin handle repeats; trim the transition level |
| Slides turn muddy on big leaps | Leap using a step sample | Regroup samples by interval |
| Playing feels loose in real time | Playback delayed while waiting for the transition | Apply negative delay compensation or use pre-read |
| Sticky line after changing instrument | String transitions copied onto a wind instrument | Reselect transitions by instrument; leave breath noise on brass |

## When not to script it

On fast repeated notes the script treats every repeat as a transition and smears them; round robin should take over. Leaps beyond an octave often fall outside the recorded intervals, and a small gap beats a forced transition. Delay is the other cost: waiting for a transition can push playback a few milliseconds late, and that latency reaches the fingers in a live take. A script repairs the join, not the phrasing.

A subtler misuse is treating the script as a fix for performance. If the underlying timing is unsteady, the transition only wraps that unsteadiness in a smoother surface without solving the cause. Fix the playing or the phrasing first, then decide whether a script is needed.

### Exercises and acceptance criteria

Run three exercises. First, take a single-line melody and play it three times with the script off and on, logging whether each seam is thick, sticky or clean, to find a usable threshold range. Second, change only the transition level on the same melody, from too loud to too quiet, and locate the boundary between an added note and a break. Third, retest the same settings on a wind instrument and record which parameters had to change.

The acceptance criteria are these: you can say that the script watches the overlap of note-on and note-off rather than pitch itself; you can choose transition samples by instrument and interval and explain why a string transition cannot be copied onto a flute; and you can locate double attacks, a cut tail, muddiness and a loose feel respectively in threshold, release, level and delay. Reach that point and legato scripting stops being a mystery and becomes a seam you can check item by item.
:::
