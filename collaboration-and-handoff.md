---
id: collaboration-and-handoff
site: prod
cat: A1
title: 协作与工程交付
title_en: Collaboration and Handoff
summary: 把工程交给别人前，先让它能自己说明白。
summary_en: What to freeze, name and write down before another person opens your session, so the handoff survives missing plug-ins.
level: standard
tags: [协作, 交付, 工作流]
tags_en: [collaboration, handoff, workflow]
alias: [工程交付, 协作, 交接, handoff]
links:
  - "[[glossary:daw]]"
  - "[[glossary:stems]]"
  - "[[glossary:plugin]]"
instances:
  - pdmx-000600 | 进行曲编制规整，适合练总谱、分谱与工程说明的对应
  - oga-000004 | 战斗曲分层明确，适合练交付前冻结音源与标注段落
  - groove-000010 | 长循环素材，适合练交接时写清速度、起点与循环次数
sources:
  - 工程交接与并轨、冻结的做法；DAW 文档是主要依据。
  - 分轨与工程说明的交付惯例——依据来自影视与唱片后期流程惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
交付不是把工程发过去，而是让对方不必问你，就能打开、听懂并继续做。

## 读者前提与学习目标

读这篇之前，你需要能在一台机器上打开一个工程，并说出哪些插件是必需的、哪些只是个人口味。不需要背平台规格，但要能把一批分轨从同一零点导出。读完你应该能回答四个问题：交接前要冻结什么、轨道与段落怎么命名、说明页写哪几项，以及在什么机器上验证交接是否成立。工程要能自己说明白，而不是靠聊天补。

## 问题

对方打开工程，插件缺失、采样找不到、速度图对不上，只能在聊天里一句句问。来回几轮，一下午的活拖成一周。

## 做法

先把重的虚拟乐器冻结或并轨成音频，同时保留 MIDI 以便修改。轨道按角色命名，段落用标记写清主歌、副歌与转调。附一页说明，写采样率、速度、拍号、调性、参考曲与关键决定。工程与分轨一起交付，所有分轨从同一零点开始。

## 参数与判断

影视方向用 48 kHz，纯音乐常用 44.1 kHz，位深 24。留 6 dB 余量，不要贴着零。确认并轨后淡变与尾音仍在。插件清单写清哪些必需、哪些只是口味，对方没有的提前换成音频或原厂替代。

## 听什么

在一台只有原厂插件的机器上打开，逐组独奏。听平衡是否还在，标记是否落在正确的小节。若某条轨明显变薄，多半是缺失插件被跳过了。

```audiolab
{"type":"instrument","gm":"Cello","synth":"bowed","phrase":["C3","E3","G3","B3","A3","G3","E3","C3"],"label":"交接后仍要能改的一句","label_en":"A line that must stay editable","hint":"听连奏与尾音，并轨后这些细节应当保留","hint_en":"Hear the legato and tail; printing should keep both"}
```

## 常见误解

分轨不能代替需要继续编辑的工程。只发音频也不更安全，它拿走了改一个音的能力。长消息不是文档，下个月就搜不到。

```image
{"src":"assets/images/prod-collaboration-and-handoff.svg","alt":"协作与工程交付的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Collaboration and Handoff: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，把重的虚拟乐器冻结或并轨成音频，同时保留 MIDI 以便修改。第二步，轨道按角色命名，段落用标记写清主歌、副歌与转调。第三步，写一页说明，列出采样率、速度、拍号、调性、参考曲与关键决定。第四步，把插件清单分成必需与口味两类，对方没有的提前换成音频或原厂替代。第五步，工程与分轨一起交付，所有分轨从同一零点开始，并在只有原厂插件的机器上打开核对。参数值是起点示例。

## 具体案例

以 pdmx-000600 的进行曲为例，编制规整，适合练总谱、分谱与工程说明的对应：打开工程后逐条核对轨道名与分谱角色是否一致。oga-000004 的战斗曲分层明确，适合练交付前冻结音源与标注段落，把每段标记与说明页对照一遍。groove-000010 是长循环素材，适合练交接时写清速度、起点与循环次数，对方拿到后不用问就能接上。三条都能直接听，交接结果能逐条核对。

## 失败案例与排查

第一种失败是插件缺失、采样找不到，对方只能一句句问，排查时打开插件清单逐项核对必需与口味。第二种并轨后淡变与尾音被切掉，回到音频上核对连奏与尾音，必要时重做并轨。第三种是分轨从不同零点开始，叠起来对不上，重新导出并统一零点。第四种是只发音频或只发分轨，拿走改一个音的能力，工程与分轨要一起交。第五种是长消息当文档，下个月搜不到，把关键决定写进说明页。

| 症状 | 先查什么 | 处理动作 |
|---|---|---|
| 对方反复问插件与采样 | 插件清单是否分必需与口味 | 缺失的换成音频或原厂替代 |
| 并轨后尾音被切 | 淡变与尾音是否保留 | 重做并轨并保留余量 |
| 分轨叠不对 | 是否都从同一零点开始 | 重新导出并统一零点 |
| 对方不能改一个音 | 是否只发了音频或分轨 | 工程与分轨一起交付 |
| 下个月查不到决定 | 是否写在说明页 | 把关键决定归档进说明页 |

## 练习与验收标准

练习时准备一个含虚拟乐器与插件的工程，按五步做一次交接，再按三条验收：在只有原厂插件的机器上打开，所有轨都能出声且平衡没变；逐组独奏，标记落在正确的小节，尾音仍在；把工程与分轨交给另一位合作者，对方不用提问就能说出速度、调性与参考曲。三条都过，说明交接能自己说明白。不过关时回到对应步骤，先补清单与说明，再谈音色细节。

复核时把工程在第二天重新打开一次，按说明页逐项对照：采样率、速度、拍号、调性、参考曲都要能在工程里找到对应位置。若有一项对不上，当场改说明页，不要等对方来问。把插件清单、分轨列表与标记表一起归档，作为交付记录的一部分。另请一位合作者只看说明页就接手五分钟，记录他提问的次数；提问超过一次，说明说明页还缺项，回到第三步补写。把每次交接的提问记录留档，下一版说明页按记录增删。每次只改一处，改完隔一天再看一遍，说明页仍能独立读懂才算过。分轨从同一零点导出的结论要用波形对齐来核对，不靠文件名声称。冻结后的 MIDI 与音频要成对存放，名字只差一个后缀，避免下次拿错版本。每次复核只补说明页里被问到的那一项，改完把新旧版本并排，确认其余条目没有跟着变。若合作者仍在问同一类问题，先查说明页是不是写得太笼统，再决定是否补例子。归档时附上提问记录，隔周回看能看出哪些信息反复缺失。

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:stems]]、[[glossary:plugin]]。
:::

::: en
Handing off is not sending a project file. It is letting someone else open it, understand it and continue without asking you.

```image
{"src":"assets/images/prod-collaboration-and-handoff-en.svg","alt":"协作与工程交付的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Collaboration and Handoff: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

Before reading, you should be able to open a session on one machine and say which plug-ins are essential and which are only a matter of taste. You do not need platform specs by heart, but you must be able to export a batch of stems from the same zero point. By the end you should answer four questions: what to freeze before handoff, how to name tracks and sections, which items a one-page note must contain, and on what machine to verify the handoff. The session should explain itself instead of relying on chat.

## The problem

The other person opens the session and finds missing plug-ins, missing samples and a misaligned tempo map. Questions arrive one message at a time, and an afternoon stretches into a week.

## The practice

Freeze heavy virtual instruments to audio, but keep the MIDI so edits remain possible. Name tracks by role and mark verse, chorus and key change. Attach a one-page note with sample rate, tempo, meter, key, reference track and the main decisions. Deliver session and stems together, starting from the same zero point.

## Settings and judgement

Use 48 kHz for picture work and 44.1 kHz for music-only projects, at 24 bit. Leave about 6 dB of headroom instead of sitting near zero. Confirm fades and tails survive printing. List which plug-ins are essential and which are taste. For anything they lack, print audio or use stock replacements.

## What to listen for

Open it on a machine with only stock plug-ins and solo each group. Hear whether the balance still holds and whether section markers land on the right bars. If one track is thinner, a missing plug-in was probably skipped.

```audiolab
{"type": "instrument", "gm": "Cello", "synth": "bowed", "phrase": ["C3", "E3", "G3", "B3", "A3", "G3", "E3", "C3"], "label": "A line that must stay editable", "label_en": "A line that must stay editable", "hint": "听连奏与尾音，并轨后这些细节应当保留", "hint_en": "Hear the legato and tail; printing should keep both"}
```

## Common misunderstandings

Stems are not a substitute for a session when the other side must edit. Sending audio only is not safer either; it removes the ability to change a note. A long message is not documentation, because it cannot be searched next month.

## Actionable steps

First, freeze heavy virtual instruments to audio while keeping the MIDI for edits. Second, name tracks by role and mark verse, chorus and key change. Third, write a one-page note listing sample rate, tempo, meter, key, reference track and main decisions. Fourth, split the plug-in list into essential and taste, printing audio or substituting stock plug-ins for anything the other side lacks. Fifth, deliver the session and stems together from the same zero point and open them on a machine with only stock plug-ins. Values here are starting examples.

## A concrete case

Take the march pdmx-000600, with a well-defined ensemble, to practise matching the score, parts and session note: open the session and check each track name against its part. oga-000004, a battle cue with clear layers, suits practising freeze before delivery and marking sections, checking each marker against the note. groove-000010 is a long loop where you can practise writing tempo, start point and repeat count so the recipient can continue without asking. All three are directly listenable and the handoff can be checked item by item.

## Failure cases and how to troubleshoot

The first failure is missing plug-ins and samples, leaving the other person to ask one question at a time; check the plug-in list item by item. The second is fades and tails cut by printing; check the audio for legato and tail and reprint if needed. The third is stems starting from different zero points so they will not stack; re-export with a common zero. The fourth is sending only audio or only stems, taking away the ability to change a note; deliver the session with the stems. The fifth is treating a long message as documentation, unsearchable next month; put key decisions in the note.

| Symptom | Check first | Action |
|---|---|---|
| Recipient keeps asking about plug-ins and samples | Whether the list splits essential from taste | Print audio or substitute stock plug-ins |
| Tails cut after printing | Whether fades and tails survived | Reprint while preserving the tail |
| Stems will not stack | Whether all share the same zero point | Re-export with one common zero |
| Recipient cannot change a note | Whether only audio or stems were sent | Deliver the session with the stems |
| Decisions cannot be found later | Whether they are in the note | Archive key decisions in the note |

## Practice and acceptance criteria

Practise a handoff on a session with virtual instruments and plug-ins using the five steps, then self-check against three conditions: open it on a machine with only stock plug-ins and every track sounds with the balance intact; solo each group and the markers land on the right bars with tails preserved; hand the session and stems to a collaborator who can state tempo, key and reference without asking. If all three hold, the handoff explains itself. If one fails, return to that step and complete the list and note before worrying about tone.

## Related entries

See also: [[glossary:daw]], [[glossary:stems]], [[glossary:plugin]].
:::
