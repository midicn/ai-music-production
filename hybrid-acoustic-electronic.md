---
id: hybrid-acoustic-electronic
site: prod
cat: A2
order: 310
title: 混合编制
title_en: Hybrid Acoustic and Electronic Scoring
summary: 真乐器管表情，合成器管稳定，先分工再谈音色。
summary_en: Real instruments carry expression and synths carry stability; assign the roles before choosing sounds.
level: standard
tags: [编曲, 混合编制, 合成器, 配器]
tags_en: [arranging, hybrid ensemble, synthesizer, orchestration]
alias: [混合编制, 真乐器与合成器, 电子管弦, hybrid scoring, acoustic electronic]
links:
  - "[[glossary:timbre]]"
  - "[[glossary:sidechain]]"
  - "[[glossary:texture]]"
  - "[[instrument:software-synth]]"
instances:
  - oga-000047 | 钢琴、电钢、失真吉他、合成贝斯与弦乐同场，各层分工听得出来（CC0）
  - oga-000052 | 钢琴、颤音琴、钢弦吉他、合成贝斯与合成弦乐并置，真假比例清楚（CC BY 4.0）
  - oga-000064 | 钢琴、管钟、大提琴与方波、锯齿主音轮流领奏，声学与电子交替（CC0）
sources:
  - Buhler, Nevelsteen and Deemer, Hearing the Movies（Oxford University Press）关于混合配乐与音色分层的章节
  - Karen Collins, Game Sound（MIT Press）关于电子与管弦混合编制的章节
  - Curtis Roads, The Computer Music Tutorial（MIT Press）关于合成音色与空间处理的章节
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
真弦乐加合成低音，最常见的失败是两者各自都好听，合起来像两首歌叠在一起。问题不在音色，而在分工：它们抢了同一个角色。

## 先分工，再挑音色

混合编制先列角色：脉冲、低频、和声重量、纹理、高点。每个角色只给一个主承担者。常见分工是合成器负责脉冲与低频，真乐器负责和声重量与表情，采样打击负责节奏的锐度。角色定完再挑音色，才不会出现三件乐器都在做同一件事。若两件都想承担同一角色，就让其中一件改走音区或改走节奏。

## 空间与低频

真乐器自带房间，合成器默认是干的。把两者放进同一个空间，靠的不是给合成器加一个大混响，而是让它的早期反射与真乐器接近：短预延迟、相近的混响时间、少量高频吸收。如果真乐器录得很近，也可以把它的房间压小去迁就合成器。关键是全曲统一，不要主歌一个空间、副歌换另一个。

低频最容易打架。合成低音与贝斯、底鼓与低音提琴，通常只留一个主，另一个让位：错开八度、错开时间，或用侧链让几毫秒。别用均衡硬切来分，切出来的洞会让低频变薄。判断方法很简单：独奏低音组，听哪一件在定义音高；定义音高的那件留下，另一件改成质感层。

## 动态与领奏

真乐器的价值在力度、换气与音头的微小差异；合成器的价值在每一拍都一样。让合成器守住时间与音准，让真乐器在长音、渐强与句尾做文章。全曲都交给合成器会显得机械，全曲都交给真乐器又难保持力度，两者交替领奏，段落之间才有呼吸。

| 角色 | 真乐器 | 合成器 | 注意 |
|---|---|---|---|
| 低频 | 贝斯、大提琴、低音提琴 | 合成贝斯、次低音 | 只留一个定义音高 |
| 脉冲 | 打击、拨弦 | 琶音、序列 | 不要两层同拍 |
| 和声 | 弦乐、铜管、合唱 | 铺底 Pad | 音区错开，别叠满 |
| 纹理 | 弓杆、泛音、气声 | 噪声、调制 Pad | 控制密度 |
| 高点 | 小号、齐奏 | Lead、Riser | 一次只给一个 |

## 加倍与真空

最常见的坏法是把所有东西都加倍：弦乐加合成弦乐，贝斯加合成低音，鼓加电子鼓，结果每一层都在抢同一块频段。第二种是空间不统一，真乐器在音乐厅，合成器在真空里。第三种是动态被压平，合成器的稳定把真乐器的表情也磨掉了。判断标准是撤掉合成器后音乐是否还站得住；站不住，说明它在替真乐器干活，而不是补充。

```audiolab
{"type":"instrument","gm":"Synth Bass 1","synth":"plucked","phrase":["D2","D2","F2","G2","A2","G2","F2","D2"],"label":"低频只能有一个主人","label_en":"Only one owner for the low end","hint":"听合成低音与弦乐低音是否在抢同一个音区","hint_en":"Hear whether synth and string bass fight for one register"}
```

## 读者前提与学习目标：这是什么

前提：你能听出一件真乐器与一个合成音色的区别，知道侧链与混响的基本作用。学完要能用一张角色表判断混合编制是否成立：每个角色是否只有一个主承担者，低频是否只有一个定义音高的声部，以及撤掉合成器后音乐是否还站得住。下文的频段、毫秒与分贝都是起点，具体数值随曲风调整。四要素对应四件事：是什么指角色分工本身，为什么指空间与低频的物理约束，怎么听出来靠本页 audiolab，哪里容易错在末尾表里逐条排查。

## 为什么这些判据成立

真乐器与合成器合起来像两首歌，原因不是音色不好，而是两者抢了同一个角色。角色先定、音色后挑，才不会三件乐器做同一件事。真乐器自带房间与力度起伏，合成器默认干、每一拍都一样；把它们放进同一空间，靠的是匹配早期反射而不是加一个大混响。低频最容易打架：两件同时定义音高，听觉就失去锚点；用侧链让几毫秒，比用均衡硬切更稳，硬切切出的洞会让低频变薄。判断标准是可回退的：撤掉合成器后音乐还站得住，说明它在补充；站不住，说明它在替真乐器干活。

```image
{"src":"assets/images/prod-hybrid-acoustic-electronic.svg","alt":"混合编制的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Hybrid Acoustic and Electronic Scoring: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 列出五个角色：脉冲、低频、和声重量、纹理、高点，每个角色只给一个主承担者，写成一张表。
2. 分配低频：合成低音与贝斯、底鼓与低音提琴，只留一件定义音高，另一件错开八度或错开时间。
3. 统一空间：短预延迟、相近混响时间、少量高频吸收，让合成器早期反射接近真乐器；全曲不换空间。
4. 处理高频重叠：锯齿铺底给管弦留中频，纹理层控制密度，高点段落一次只给一件。
5. 安排领奏：合成器守住时间与音准，真乐器做长音、渐强与句尾，两者交替。
6. 听本页 audiolab 的合成低音，先判断它与弦乐低音是否在抢同一音区，再想撤掉它后低频是否还成立。

## 具体案例

示例一：合成低音加真贝斯。起点写法是合成低音定义音高，真贝斯只做质感层并错开八度；侧链让合成低音给底鼓让出几毫秒。示例二：真弦乐加合成铺底。弦乐占中高频与和声重量，Pad 只在下方铺底并让出中频，两者共用同一房间。示例三：交替领奏段落。主歌由合成器守住脉冲，副歌交给真弦乐做渐强，交替处用共用混响粘合，不靠压缩。三例的共同点是：角色单一、空间统一、低频唯一。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 合起来像两首歌 | 两件乐器抢同一角色 | 起点：角色表只留一个主承担者 |
| 低频发薄 | 用均衡硬切分频 | 起点：改错开八度或侧链几毫秒 |
| 合成器在真空里 | 干声没做早期反射 | 起点：短预延迟加相近混响时间 |
| 主歌副歌空间不同 | 空间不统一 | 起点：全曲共用一套混响参数 |
| 中频糊成一片 | 锯齿铺满，没给真乐器让位 | 起点：Pad 让出中频，降低密度 |
| 表情被磨平 | 合成器稳定压过真乐器 | 起点：交替领奏，长音交给真乐器 |

## 练习与验收标准

练习一：为一段混合编制列出五角色表，标出每件乐器的主承担者。验收：没有两个角色标在同一件乐器上。练习二：独奏低频组，说出哪件在定义音高。验收：能指出唯一主人并说出让位方案。练习三：撤掉全部合成器听一遍，再撤掉全部真乐器听一遍。验收：两种情形都能说出缺了什么。三项全过，才说明你把混合编制当成了一张可核查的角色表。

## 相关条目

进一步对照：[[glossary:timbre]]、[[glossary:sidechain]]、[[glossary:texture]]、[[instrument:software-synth]]。
:::

::: en
Real strings plus a synth bass usually fail in the same way: each sounds good alone, and together they sound like two songs stacked. The trouble is not timbre but role, because both are doing the same job.

```image
{"src":"assets/images/prod-hybrid-acoustic-electronic-en.svg","alt":"混合编制的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Hybrid Acoustic and Electronic Scoring: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Assign roles before sounds

List the roles first: pulse, low end, harmonic weight, texture, peak. Give each role one primary owner. A common split has synths handling pulse and low end, real instruments carrying weight and expression, and sampled percussion sharpening the rhythm. Choose sounds after that, or three instruments end up doing one thing. If two want the same role, move one to a different register or a different rhythm.

## Space and low end

Real instruments bring a room; synths arrive dry. Putting them in one space is not a matter of a large reverb on the synth but of matching early reflections: short pre-delay, a similar decay, a little high-frequency absorption. If the real instruments were recorded close, shrink their room instead to meet the synth. What matters is consistency; do not give the verse one space and the chorus another.

The low end fights hardest. Between synth bass and bass guitar, or kick and double bass, keep one as the owner and make the other yield by octave, by timing, or by a few milliseconds of sidechain. Do not split them with a hard equaliser cut; the hole thins the whole bottom. Solo the low group and hear which instrument defines the pitch. Keep that one and turn the other into a texture layer.

## Dynamics and taking the lead

A real instrument is valuable for small differences in attack, breath and force; a synth is valuable because every beat is identical. Let the synth hold time and tuning while the real players shape long notes, crescendos and phrase endings. An all-synth arrangement sounds mechanical, an all-acoustic one struggles to stay even, and alternating the lead gives the sections room to breathe.

| Role | Acoustic | Electronic | Watch for |
|---|---|---|---|
| Low end | Bass, cello, double bass | Synth bass, sub | One pitch owner only |
| Pulse | Percussion, plucked strings | Arpeggio, sequencer | No two layers on the beat |
| Harmony | Strings, brass, choir | Pad | Separate registers, do not stack |
| Texture | Col legno, harmonics, breath | Noise, modulated pad | Keep density in check |
| Peak | Trumpet, unison | Lead, riser | One at a time |

## Doubling and vacuum

The usual failure is doubling everything: strings plus synth strings, bass plus synth bass, drums plus electronic drums, until every layer fights for the same band. The second is mismatched space, real instruments in a hall and synths in a vacuum. The third is flattened dynamics, where the steadiness of the synth sands off the players' expression. A simple test: mute the synths and see whether the music still stands. If it collapses, they were doing the instruments' job rather than adding to it.

```audiolab
{"type": "instrument", "gm": "Synth Bass 1", "synth": "plucked", "phrase": ["D2", "D2", "F2", "G2", "A2", "G2", "F2", "D2"], "label": "Only one owner for the low end", "label_en": "Only one owner for the low end", "hint": "Hear whether synth and string bass fight for one register", "hint_en": "Hear whether synth and string bass fight for one register"}
```

## Prerequisites and learning goals: what this is

You can hear the difference between a real instrument and a synth, and you know what sidechain and reverb do. By the end you should use one role table to judge a hybrid ensemble: whether each role has a single owner, whether the low end has one pitch-defining part, and whether the music still stands with the synths muted. Frequencies, milliseconds and decibels below are starting points; adjust them to the style. The four signals map to four questions: what role division is, why space and the low end constrain it, how to hear it in the audiolab, and where it goes wrong in the table at the end.

## Why these criteria hold

Real instruments plus synths sound like two songs stacked not because the timbres are bad but because both claim the same role. Assign roles before choosing sounds, or three instruments end up doing one job. A real instrument brings a room and changing force; a synth arrives dry and repeats every beat exactly. Putting them in one space means matching early reflections, not adding a large reverb. The low end fights hardest: when two parts define the pitch at once, the ear loses its anchor. A few milliseconds of sidechain holds better than a hard equaliser cut, because the cut leaves a hole that thins the bottom. The test is reversible: if the music stands with the synths muted, they were adding; if it collapses, they were doing the instruments' work.

## Executable steps: how to hear it

1. List five roles: pulse, low end, harmonic weight, texture and peak, and give each role one owner in a table.
2. Split the low end: between synth bass and bass guitar, or kick and double bass, keep one pitch owner and offset the other by octave or timing.
3. Unify the space: use a short pre-delay, a similar decay and a little high-frequency absorption so the synth's early reflections approach the real instrument; keep one space all through.
4. Handle overlap: leave midrange for the orchestra under the saws, control texture density, and give the peak to one part at a time.
5. Alternate the lead: let the synth hold time and tuning while the real players shape long notes, crescendos and phrase endings.
6. Hear the audiolab bass: ask whether it fights the string bass for one register, then whether the low end still holds when it is removed.

## A concrete case

Case one, synth bass plus real bass. Starting point: the synth defines the pitch, the real bass becomes a texture layer an octave away, and the synth sidechains a few milliseconds for the kick. Case two, real strings plus a synth pad. The strings take the mid-highs and harmonic weight, the pad sits below and yields the midrange, and both share one room. Case three, an alternating lead. The synth holds the pulse in the verse, real strings shape a crescendo in the chorus, and a shared reverb glues the join instead of compression. All three share one rule: one owner per role, one space, one pitch owner in the low end.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Sounds like two songs stacked | Two parts claim one role | Starting point: one owner per role in the table |
| Low end turns thin | Hard equaliser split | Starting point: offset by octave or sidechain a few milliseconds |
| Synth sits in a vacuum | Dry sound with no early reflections | Starting point: short pre-delay and similar decay |
| Verse and chorus use different spaces | Inconsistent space | Starting point: one reverb setting for the whole piece |
| Midrange turns to mud | Saws fill everything, no room for real instruments | Starting point: pad yields the midrange and thins density |
| Expression sanded off | Synth steadiness overpowers the players | Starting point: alternate the lead and give long notes to players |

## Exercises and acceptance criteria

Exercise one: list the five roles for a hybrid passage and mark the owner of each. Pass: no two roles point to the same instrument. Exercise two: solo the low group and name the part defining the pitch. Pass: you identify one owner and a yielding plan. Exercise three: mute all synths, then mute all real instruments, and listen to each. Pass: you can say what is missing in both cases. Pass all three and you are reading a hybrid ensemble as a checkable role table.

## Related entries

See also: [[glossary:timbre]], [[glossary:sidechain]], [[glossary:texture]], [[instrument:software-synth]].
:::
