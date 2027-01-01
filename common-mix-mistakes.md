---
id: common-mix-mistakes
site: prod
cat: A6
title: 常见错误的听辨
title_en: Hearing Common Mix Mistakes
summary: 浑浊、刺耳、扁平、空心，四种症状对应四类动作。
summary_en: Mud, harshness, flatness and hollowness are four symptoms pointing to four different moves.
level: standard
tags: [混音, 听辨, 浑浊, 相位, 动态]
tags_en: [mixing, listening, mud, phase, dynamics]
alias: [常见错误, 混音错误, 听辨错误, mix mistakes, critical listening]
links:
  - "[[glossary:mixdown]]"
  - "[[glossary:phase-check]]"
  - "[[glossary:headroom]]"
instances:
  - pdmx-002592 | 密集配器的音符参照，可用于讨论声部让位 | Dense-instrumentation notes for discussing part spacing
  - groove-000000 | 鼓组节奏参照，不包含过度压缩的音频版本 | Drum-rhythm reference without an overcompressed audio version
  - mutopia-000546 | 声乐与钢琴的声部参照，不记录真实演唱齿音 | Voice-and-piano parts without recorded vocal sibilance
sources:
  - Owsinski, Bobby，The Mixing Engineer's Handbook（Cengage）— 混音常见问题章节核对，未引用
  - Katz, Bob，Mastering Audio（Focal Press）— 单声道检查与动态判断章节核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
这一篇把混音里最常见的四种听感问题——浑浊、刺耳、扁平、空心——变成可以逐项核查的动作。重点不是记住一串插件参数，而是先确定症状属于哪一类，再决定改编曲、改增益还是改效果链。

## 读者前提与学习目标

读这一篇需要你能在自己的监听系统上稳定回放同一段混音，并且手边有一段自己经手过的工程。你不需要先掌握复杂的频谱分析，但要习惯在上下文中判断，而不是盯着某一条轨道的仪表。读完应当能做到三件事：听到一个毛病时说出它属于浑浊、刺耳、扁平还是空心；为每类毛病列出至少两个可能的成因；用一个可重复的旁通或静音动作验证自己的判断，而不是凭印象下结论。这四个词描述的是听感症状，不是诊断结果，把它们分开是后面所有步骤的前提。如果不先命名症状，检查就会变成挨个插件试运气，结果也无法归因。

## 为什么会用到

混音的错误往往不刺耳，只是还行，直到换一套系统才暴露。在熟悉的音箱上听久了，耳朵会自动补上缺失的信息；一换到手机或车里，掩蔽、失衡和相位问题就一起冒出来。听辨训练的目标是给每种毛病找到对应的症状与动作，让你在换系统之前就能定位它。四种症状里，浑浊通常指中低频糊成一片、声部轮廓消失；刺耳指某些音节或镲片扎耳；扁平指动态被压平、起音没有起伏；空心指中频被挖掉、声音只剩两端。先给症状命名，才谈得上排查。

## 它怎么工作

把症状当线索而非诊断：浑浊可能来自音区、增益、混响或频谱重叠；刺耳也可能只出现在少数音节；起音变弱可能来自演奏、包络或动态处理。每一条成因都对应一个可验证的动作：怀疑音区就换八度听，怀疑增益就拉小电平听，怀疑混响就旁通效果，怀疑频谱重叠就静音其中一条声部。检查单声道时应将左右声道按正确方式求和，关闭一只音箱只会少听一条声道，不能代替单声道折叠；真正的折叠会把左右相加，暴露反相造成的抵消。同一个人声在单声道里突然变薄，往往不是均衡问题，而是两条声道相位不一致。线索与动作一一对应，才不会把听感问题误当成某一支插件的错。

## 参数与取舍

先用较小监听音量检查平衡，再与匹配响度的参考比较。逐个旁通可疑处理，在上下文中判断原因：若降低一条声部就解决掩蔽，不必先给每轨高通；若只有一个擦音刺耳，可局部处理，不必削暗整首。独奏用于定位，最终判断仍要回到全组。这里的取舍是宁可少动几处、每处都可归因，也不要一次推十几个推子。响度匹配尤其关键，人耳天然偏爱更响的版本，不把两侧对齐就会把更响误判成更好。每轮只改一类问题，改动之间留出可比较的间隔，才知道是哪一步真正起了作用。

## 耳朵要抓的点

贝斯与底鼓是否在同一条线上，人声是否被埋，镲片是否先于内容吸引注意，关掉混响后细节是否回来。可以把这四问按顺序走一遍：先关掉所有效果，只听声部平衡；再打开处理，逐项旁通；最后做一次单声道折叠。下面这段低音区密集和弦可以帮你体会音符叠置的听感；但要注意，谱面密集不等于混音一定浑浊，真实问题还要结合音色、增益和效果链判断。听的时候先抓整体厚度，再分辨每个音还剩下多少可辨认的边缘，这正是从症状走向成因的入口。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","D3","E3","G3","B3"],"label":"低音区密集和弦","label_en":"Dense bass-register chord","hint":"可以观察低音区音符叠置的听感；实际混音问题还需检查音色、增益和效果链，不能只由谱面判断。","hint_en":"Hear notes crowded into the bass register. Actual mix faults also require checking timbre, gain and processing rather than the score alone."}
```

```image
{"src":"assets/images/prod-common-mix-mistakes.svg","alt":"常见错误的听辨的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Hearing Common Mix Mistakes: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把上面的原则落成一串固定动作，便于每次复用。第一步，把监听音量降到比平时小两格，先只听平衡，不动任何插件。第二步，拿一首响度对齐的参考曲，来回切三次，记下最明显的差异属于哪一类症状。第三步，从最可疑的一条声部开始，单独旁通它的处理，看症状是否消失；消失就停在这一步，不要继续往别的轨道加处理。第四步，若旁通无效，改成静音该声部，区分是掩蔽还是音色本身的问题。第五步，做一次单声道折叠，确认没有反相抵消。第六步，恢复所有处理，回到整段判断，而不是停留在独奏状态。每一步只改变一个变量，这样结果才能归因到具体的动作上。

## 具体案例

用工程里的真实素材可以把四个症状各做一次核对。密集配器的音符参照适合验证浑浊是不是来自音区：先把其中一条声部静音，若中频立刻松开，就说明问题在编排而不是均衡。鼓组节奏参照没有过度压缩的音频版本，适合验证扁平是不是动态处理造成的：把动态处理旁通，比较起音是否回来。声乐与钢琴的声部参照不记录真实演唱齿音，适合验证刺耳是不是局部问题：只在有问题的音节上做处理，而不是给整条人声削暗。这些素材只用来定位症状，不代表你的混音一定有同样的毛病；它们提供的是可回放的场景，而不是可以直接抄用的参数。

## 失败案例与排查

下面几种情形是听辨训练里常见的走弯路方式。表里左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 越调越糊，均衡推子越抬越高 | 两边同时提升，掩蔽加重 | 把提升量归零，改静音其中一条声部 |
| 单声道一折叠人声就变薄 | 左右声道相位不一致 | 检查立体声处理与效果链，而不是加中频 |
| 关掉一只音箱以为做了单声道检查 | 少听一条声道，不等于左右求和 | 用宿主的单声道折叠再听一次 |
| 手机上一切正常，监听上一团糟 | 只在单一系统上判断 | 换成响度对齐的参考曲，在两种系统上各听一次 |
| 每个轨道都高通之后低频更空 | 把频谱的坑当成问题 | 恢复高通，回到编曲与音区找原因 |
| 母带后中频仍然糊 | 问题在混音阶段已固化 | 回到分轨重做声部让位，不要指望母带补救 |

## 容易弄错的

以为响就是好，或每个轨道都要加均衡。响度会骗过耳朵，匹配响度之前任何比较都不算数。问题常常出在编曲与音区，而不是插件；母带也救不回已经糊掉的中频。还有一种误会是把独奏当成判断工具：独奏只用来定位，长时间在独奏里调音色，回到全组往往全错。把系统差异当成玄学也不对，换系统后暴露的问题通常都有可定位的成因，只是需要按顺序核查。

## 练习与验收标准

验收按下面的清单逐条勾，能稳定复述才算掌握。第一，听到一段混音，能在三十秒内说出症状属于四类里的哪一类，并说出至少一个可能成因。第二，能用旁通或静音做一个动作，让症状按预期变化；若做了三个动作症状都没变，说明分类错了，退回第一步。第三，能在响度匹配的前提下，和参考曲比较后指出一处真实差异，而不是一句整体更好。第四，能完成一次单声道折叠，并解释关闭一只音箱为什么不等价。第五，能说出至少一种改编曲优于改插件的情形。第六，能解释为什么频谱上的坑不必填平。六项里能独立做到五项，就可以把这套流程用到自己的工程里；做不到的部分，回到对应的那一节重读。

## 相关条目

进一步对照：[[glossary:mixdown]]、[[glossary:phase-check]]、[[glossary:headroom]]。
:::

::: en
This page turns the four most common listening faults in a mix — mud, harshness, flatness and hollowness — into checks you can actually run. The point is not to memorise plug-in settings: name the symptom first, then decide whether to change the arrangement, the gain or the effect chain.

```image
{"src":"assets/images/prod-common-mix-mistakes-en.svg","alt":"常见错误的听辨的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Hearing Common Mix Mistakes: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a playback system you know well and a session you have worked on yourself. You do not need advanced spectrum analysis, but you should be used to judging in context rather than staring at one track's meter. By the end you should be able to name a fault as mud, harshness, flatness or hollowness; list at least two plausible causes for each; and verify a hunch with a repeatable bypass or mute instead of trusting memory. The four words describe symptoms, not diagnoses — keeping them separate is what makes everything below work. Without naming the symptom first, troubleshooting turns into trying plug-ins at random and the result cannot be attributed to anything.

## Why you reach for it

Mix mistakes rarely shout; they pass as fine until another system exposes them. On a familiar pair of monitors your ears fill in what is missing; switch to a phone or a car and masking, imbalance and phase problems surface together. Critical listening should attach a symptom and an action to each fault, ideally before you change systems. Mud means the low mids turn to soup and parts lose their outline; harshness means certain syllables or cymbals stab the ear; flatness means dynamics are squashed and attacks stop moving; hollowness means the mids are carved out and only the extremes remain. Name the symptom before you troubleshoot.

## How it works

Treat symptoms as clues rather than diagnoses: mud may come from register, gain, reverb or spectral overlap; harshness may affect only a few syllables; weak attacks may reflect performance, envelopes or dynamics. Every suspected cause has a test — change octave for register, pull down level for gain, bypass the effect for reverb, mute one part for overlap. A mono check sums left and right correctly. Muting one speaker removes a channel and is not a substitute; a real fold-down adds the channels and reveals cancellation from out-of-phase signals. A vocal that thins out in mono is usually a phase issue, not an EQ issue. Matching each clue to one test keeps you from blaming the wrong plug-in.

## Settings and trade-offs

Check balance at moderate level, then compare a loudness-matched reference. Bypass suspect processing one element at a time in context. If lowering one part fixes masking, do not automatically high-pass every track; if one sibilant is harsh, treat it locally rather than darkening the whole mix. Soloing locates problems, but final judgement belongs in the mix. The trade-off is simple: change fewer things, each attributable, rather than pushing a dozen faders. Loudness matching matters most — ears prefer the louder version, so without it you will call louder better. Work on one class of problem per pass and leave a gap between changes so you can hear which one mattered.

## What the ear catches

Whether bass and kick share one line, whether the voice is buried, whether cymbals draw attention before the content, and whether detail returns when the reverb is bypassed. Run those four questions in order: turn off all effects and hear balance only; re-enable processing and bypass one item at a time; finish with a mono fold-down. The dense low chord below shows what stacked notes sound like — a busy score is not automatically a muddy mix, so judge it alongside timbre, gain and the effect chain. Listen first for thickness, then for how much of each note's edge survives; that is the entry point from symptom to cause.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","D3","E3","G3","B3"],"label":"Dense bass-register chord","label_en":"Dense bass-register chord","hint":"Hear notes crowded into the bass register. Actual mix faults also require checking timbre, gain and processing rather than the score alone.","hint_en":"Hear notes crowded into the bass register. Actual mix faults also require checking timbre, gain and processing rather than the score alone."}
```

## Executable steps

Turn the principles into a fixed routine you can repeat. First, drop the monitor level a couple of notches and listen to balance only — no plug-in edits. Second, bring in a loudness-matched reference, switch back and forth three times, and note which single symptom stands out. Third, pick the most suspect part and bypass its processing on its own; if the symptom clears, stop there instead of adding treatment elsewhere. Fourth, if bypass does nothing, mute the part to separate masking from its tone. Fifth, do a mono fold-down to rule out phase cancellation. Sixth, restore everything and judge the full section, not a solo. Change one variable per step so the result can be attributed to a concrete action.

## Concrete cases

The real material in the session lets you check each symptom. The dense-instrumentation reference (pdmx-002592) has many parts in a narrow register — mute one and see if the mids open up; if they do, the cause is arrangement, not EQ. The drum-rhythm reference (groove-000000) has no overcompressed version, so it is useful for testing whether flatness comes from dynamics processing: bypass it and hear if the attacks return. The voice-and-piano reference (mutopia-000546) carries no recorded vocal sibilance, which makes it a clean way to test local harshness: treat only the offending syllable rather than darkening the whole vocal. These references locate symptoms; they do not prove your own mix has the same fault, and they are not settings to copy.

## Failure cases and troubleshooting

These are common detours in listening practice. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| The more you tweak, the muddier it gets | Both sides boosted, masking worse | Zero the boosts, then mute one part |
| The vocal thins out in mono | Left and right out of phase | Check stereo processing and the chain, not the mids |
| One speaker off was treated as a mono check | A channel removed, not a sum | Fold to mono in the DAW and listen again |
| Phone fine, monitors a mess | Judgement from a single system | Match a reference and listen on both systems |
| Every track high-passed, low end now empty | A spectrum gap treated as a fault | Restore the high-passes and look at arrangement |
| Midrange still muddy after mastering | The fault was baked into the mix | Rework part spacing in the multitrack |

## Common misconceptions

That loud is good — loudness fools the ear, and no comparison counts until levels are matched. That every track needs EQ — the problem often sits in the arrangement and register rather than a plug-in, and mastering cannot rescue a midrange that has already turned to mud. That solo is a judgement tool; it is a locating tool, and mixing for too long in solo usually sounds wrong in the full group. Treating system differences as magic is another trap: faults exposed by a new system almost always have a locatable cause, they just need checking in order.

## Practice and acceptance criteria

Tick the list below; knowing it means being able to do it. One: hear a passage and name its symptom within thirty seconds, with at least one plausible cause. Two: perform one bypass or mute that changes the symptom as predicted; if three actions change nothing, reclassify and start over. Three: compare with a loudness-matched reference and point to one concrete difference, not a vague overall improvement. Four: do a mono fold-down and explain why switching off one speaker is not equivalent. Five: describe a case where changing the arrangement beats changing a plug-in. Six: explain why a gap in a spectrum display does not need filling. Manage four of the six independently and the routine is ready for your own sessions; revisit the relevant section for the rest.

## Related entries

See also: [[glossary:mixdown]], [[glossary:phase-check]], [[glossary:headroom]].
:::
