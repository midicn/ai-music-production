---
id: arrangement-for-vocal
site: prod
cat: A2
order: 306
title: 为人声留位
title_en: Arranging Around a Vocal
summary: 人声听不清，多半是伴奏在同一频段和同一时刻做了太多事。
summary_en: A vocal disappears when the backing fills the same band at the same moment, not when it is merely quiet.
level: standard
tags: [编曲, 人声, 频段, 织体]
tags_en: [arranging, vocal, frequency, texture]
alias: [人声留位, 给人声让位, 伴奏编配, arrangement for vocal, vocal space]
links:
  - "[[glossary:tessitura]]"
  - "[[glossary:voicing]]"
  - "[[glossary:doubling]]"
  - "[[instrument:voice]]"
instances:
  - openscore-000131 | 舒伯特《美丽的磨坊女》中的一首，人声与钢琴的声部关系清楚，适合先练让位（CC0）
  - openscore-000008 | 《魔王》在人声的叙事与角色之间切换，动态落差大（CC0）
  - openscore-000018 | 福雷的无词练声曲，长句连续，适合听伴奏怎样托住旋律（CC0）
sources:
  - Walter Piston, Orchestration（W. W. Norton）关于人声与伴奏平衡的章节
  - The New Grove Dictionary of Music and Musicians 中 art song 与 accompaniment 条目
  - Bobby Owsinski, The Mixing Engineer's Handbook 关于人声与伴奏频段分配的章节
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
副歌一来人声就没了，通常不是人声太小，而是伴奏在 1 到 4 kHz 同时干了三件事：铺和弦、走旋律、打节奏。把这三件事分开，比把人声推高三格有效得多。

## 读者前提与学习目标

读这一篇之前，你需要能把一段伴奏拆成若干声部，并在耳机或监听箱上分辨人声的字头与伴奏的和弦层。不需要会混音，但要能导出一条只含主唱的独轨反复循环。读完你应该能回答四个问题：人声的可懂度集中在哪一段频率，伴奏该按什么次序让路，同一时刻最多留几件乐器，以及段落之间靠什么制造落差。这些判据都能在编曲阶段完成，不必等到混音再补救。

## 先定人声的音区

编曲前先唱一遍，标出每段的实际音区与最舒服的几个音。人声在哪个八度、哪几个音上最有力，决定了伴奏的音区该怎么让。人声低时，中低频容易和吉他、钢琴左手打架；人声高时，弦乐与合成铺底会盖住泛音。把主唱旋律单独导一轨，循环播放，任何新声部加进来时，都能立刻听出有没有挡住。

## 频段：让路要有次序

人声的可懂度主要在 1 到 4 kHz，厚度在 200 到 400 Hz，齿音在 5 kHz 以上。伴奏不是一律切掉这些频段，而是分工：铺底让出 1 到 3 kHz，吉他改用中高频的分解，钢琴左手收在 200 Hz 以下。几件乐器同时占同一块，切谁都不干净，最好的办法是换音区或换节奏型。

| 频段 | 人声在这里是什么 | 伴奏怎么让 |
|---|---|---|
| 80 到 200 Hz | 胸腔共鸣的底 | 低音与底鼓分工，别都堆在这里 |
| 200 到 500 Hz | 厚度，也最容易浑 | 钢琴左手、节奏吉他减层 |
| 1 到 3 kHz | 字头与可懂度 | 铺底与弦乐让开，或窄带挖一点 |
| 3 到 6 kHz | 存在感与齿音 | 控制镲片与明亮合成器 |
| 6 kHz 以上 | 空气感 | 少叠高频亮点 |

## 密度：少弹一个音

同一时刻发声的声部数，比每件乐器的音量更能决定人声是否突出。主歌只留三件：人声、低音、一个和声乐器；副歌再加一层，但让新层走长音而不是切分。人声句尾的空隙留给伴奏回应，形成呼应，而不是所有乐器从头到尾齐奏。删掉一层，往往比拉低六条推子更有效。

## 动态：段落之间要有落差

全程一样满，人声就没有地方出来。主歌收、预副歌推、副歌放，是常见做法；也可以在最后一段副歌撤掉鼓，只留人声与低音。动态不只靠音量，还靠音区与密度：副歌让人声留在原音区，把伴奏往高低两端拉开，人声反而更清楚。反过来，如果副歌只是把所有推子推高，人声的相对位置不会变，只是整体更吵。

## 会做坏的地方

给人声让位不等于把伴奏做薄。全曲挖空 2 kHz，会让人声孤立、伴奏发闷；过度侧链压缩会让和弦每次随人声抽气；把所有伴奏压成一样响，动态没了，人声也失去对比。目标是让人听清字，不是让伴奏消失。混音阶段再补往往已经太晚，最好在编曲时就决定谁在什么时候说话。

```audiolab
{"type":"instrument","gm":"Voice Oohs","synth":"vocal","phrase":["G4","A4","B4","D5","B4","A4","G4","E4"],"label":"给人声留一条缝","label_en":"Leaving a gap for the voice","hint":"听伴奏有没有在同一个音区跟着唱","hint_en":"Hear whether the backing sings along in the same register"}
```

```image
{"src":"assets/images/prod-arrangement-for-vocal.svg","alt":"为人声留位的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Arranging Around a Vocal: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，把主唱旋律单独导成一条轨，循环播放整首歌的副歌，先标出每段的实际音区与最舒服的几个音。第二步，按频段表给伴奏分工：铺底让出 1 到 3 kHz，吉他改成中高频分解，钢琴左手收在 200 Hz 以下，低音与底鼓错开落点。第三步，控制密度，主歌只留人声、低音与一件和声乐器，副歌加一层长音而不是切分。第四步，画段落落差，主歌收、预副歌推、副歌放，最后一段副歌可以撤掉鼓。第五步，把新轨一条条加回来，每加一条都对照独轨确认字头还在。以上小节数与频段值是起点示例，按曲目实际调整。

## 具体案例

以 openscore-000131 为例，这首舒伯特艺术歌曲的人声与钢琴声部关系清楚，适合逐段核对让位。做法是把钢琴右手旋律与人声对齐，看二者是否在同一音区同时密集出现；在乐句换气处，钢琴常用短句补位，这正是人声句尾留白的位置。再对照 openscore-000008《魔王》，它在叙事与角色之间切换，动态落差大，可以检查角色切换时伴奏是否换音区而不是只加音量。openscore-000018 的无词练声曲长句连续，适合验证伴奏怎样用长音托住旋律而不抢可懂度。这三首都可直接听，结论不依赖想象。

## 失败案例与排查

失败通常有三种，排查时按顺序做。第一种是字头被埋：听不清辅音，先在 1 到 3 kHz 找是哪件乐器在同时发声，优先换音区或改节奏型，而不是先动人声电平。第二种是人声孤立：全曲挖空 2 kHz 后伴奏发闷，回填一段窄带并把和弦层移回中频。第三种是段落听不出落差：副歌只是把所有推子推高，改成撤掉一层或把伴奏推向高低两端。排查表把症状、定位方法与处理动作一一对应。

| 症状 | 先查什么 | 处理动作 |
|---|---|---|
| 副歌字头听不清 | 1 到 3 kHz 同时发声的声部 | 换音区或改节奏型，不动人声推子 |
| 人声孤立、伴奏发闷 | 2 kHz 是否被全曲挖空 | 回填窄带，把和弦层移回中频 |
| 和弦随人声抽气 | 侧链压缩量是否过大 | 减小压缩量或改为静态让位 |
| 副歌只是更吵 | 各层推子是否一起抬高 | 撤一层，把伴奏推向高低两端 |
| 句尾没有呼应 | 伴奏是否在整段齐奏 | 在句尾留白，安排一件乐器回应 |

## 练习与验收标准

练习从一首带主唱的短曲开始，按上面的五步做一遍，然后自检。验收标准有三条：把主唱独轨与混音后的人声交替播放，副歌里每个字头都能辨出；逐条静音伴奏声部，确认没有任何一层与人声在同一音区长时间密集齐奏；主歌、预副歌、副歌三段各自听一遍，能指出哪一层进了、哪一层撤了。三条都过，说明让位发生在编曲而非混音。若某条不过，回到对应步骤重做，不要靠整体提升人声音量掩盖。

## 相关条目

进一步对照：[[glossary:tessitura]]、[[glossary:voicing]]、[[glossary:doubling]]、[[instrument:voice]]。
:::

::: en
When the chorus arrives and the voice vanishes, the vocal is usually not too quiet. The backing is doing three jobs at once between one and four kilohertz: holding chords, carrying a melody and marking the rhythm. Separating those jobs works far better than pushing the vocal up three decibels.

```image
{"src":"assets/images/prod-arrangement-for-vocal-en.svg","alt":"为人声留位的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Arranging Around a Vocal: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

Before reading, you should be able to split a backing into its separate parts and hear the difference between a vocal's consonants and the chord layer on headphones or monitors. Mixing experience is not required, but you need to be able to bounce the lead vocal to its own track and loop it. By the end you should answer four questions: where speech intelligibility sits in the frequency spectrum, in what order the backing should yield, how many parts may sound at once, and what creates contrast between sections. All of these decisions belong at the arranging stage, not at the mix.

## Set the vocal's register first

Sing the song before arranging and mark the actual range of each section and the notes where the voice is strongest. That range decides where the backing must yield. A low vocal collides with guitar and piano left hand in the low mids; a high vocal loses overtones under strings and pads. Bounce the lead melody to its own track, loop it, and any new part will announce immediately whether it blocks the voice.

## Frequency: yielding in order

Intelligibility sits mainly between one and four kilohertz, body between two and four hundred hertz, sibilance above five. The backing should not cut all of it but divide the work: pads clear one to three kilohertz, guitars move to broken figures higher up, the piano left hand stays below two hundred. When several instruments occupy the same band, no cut is clean; change register or change the rhythm instead.

| Band | What the voice has there | How the backing yields |
|---|---|---|
| 80 to 200 Hz | Chest resonance | Split the role between bass and kick |
| 200 to 500 Hz | Body, and the easiest to muddy | Thin piano left hand and rhythm guitar |
| 1 to 3 kHz | Consonants and intelligibility | Move pads and strings aside, or notch narrowly |
| 3 to 6 kHz | Presence and sibilance | Tame cymbals and bright synths |
| Above 6 kHz | Air | Avoid stacking high sparkle |

## Density: play one note fewer

How many parts sound at once decides whether a vocal stands out more than any single level. A verse can run on three: voice, bass and one chordal instrument. The chorus adds a layer, but that layer holds long notes rather than syncopation. Leave the gaps at phrase endings for the backing to answer, so the arrangement converses instead of everyone playing from bar one to the end. Removing a layer usually beats pulling down six faders.

## Dynamics: contrast between sections

If everything is full all the time, the voice has nowhere to emerge. A common shape is a restrained verse, a building pre-chorus and an open chorus; another is dropping the drums in the final chorus and leaving voice and bass. Dynamics come from register and density as much as level: keep the voice where it is in the chorus and spread the backing towards the outer registers, and the voice often becomes clearer. Raise every fader instead and the vocal keeps the same relative place, only louder.

## Where it goes wrong

Making room is not the same as thinning the backing. Scooping two kilohertz across the whole song isolates the voice and leaves the track hollow; heavy sidechain compression makes chords pump with every syllable; flattening the backing to one level removes the contrast the voice needs. The goal is intelligible words, not a backing that disappears. Fixing it at the mix is often too late; decide who speaks when at the arranging stage.

```audiolab
{"type": "instrument", "gm": "Voice Oohs", "synth": "vocal", "phrase": ["G4", "A4", "B4", "D5", "B4", "A4", "G4", "E4"], "label": "Leaving a gap for the voice", "label_en": "Leaving a gap for the voice", "hint": "Hear whether the backing sings along in the same register", "hint_en": "Hear whether the backing sings along in the same register"}
```

## Actionable steps

First, bounce the lead melody to its own track, loop the chorus of the whole song, and mark the actual range of each section and the notes where the voice is strongest. Second, divide the backing by frequency using the table: pads clear one to three kilohertz, guitars move to higher broken figures, the piano left hand stays below two hundred hertz, and bass and kick take different beats. Third, control density with three parts in the verse and one long-note layer added in the chorus. Fourth, draw the section shape with a restrained verse, a building pre-chorus and an open chorus, dropping the drums in the last one if needed. Fifth, add each new part back one at a time and check against the solo vocal track that the consonants survive. Bar counts and frequency values here are starting examples; adjust to the song.

## A concrete case

Take openscore-000131, the Schubert song, as a case you can verify by ear. Align the piano's right-hand melody with the voice and check whether they become dense in the same register at the same time; at phrase breaths the piano answers with a short figure, which is exactly the gap left at the end of the vocal phrase. Compare openscore-000008, Erlkönig, where the narration switches between characters with large dynamic drops; check whether the backing changes register at each switch rather than merely raising the level. openscore-000018, a wordless vocalise with continuous long phrases, shows how a backing supports a melody with sustained notes without stealing intelligibility. All three are listenable, so the conclusions do not depend on imagination.

## Failure cases and how to troubleshoot

Three failures cover most of it, and the checks should run in order. First, buried consonants: if words are unclear, find which part is sounding in one to three kilohertz and change its register or rhythm before touching the vocal level. Second, an isolated voice: if scooping two kilohertz across the whole song makes the backing hollow, put a narrow band back and move the chord layer into the midrange. Third, no section contrast: if the chorus is merely every fader pushed up, remove a layer or spread the backing towards the outer registers. The table maps each symptom to a location method and an action.

| Symptom | Check first | Action |
|---|---|---|
| Chorus consonants unclear | Parts sounding in 1 to 3 kHz | Change register or rhythm, not the vocal fader |
| Voice isolated, backing hollow | Whether 2 kHz is scooped throughout | Restore a narrow band, return chords to midrange |
| Chords pump with the voice | Excessive sidechain compression | Reduce the amount or yield statically |
| Chorus only louder | All faders raised together | Remove a layer, spread backing to outer registers |
| No answer at phrase ends | Backing playing throughout | Leave a gap and give one part the reply |

## Practice and acceptance criteria

Practise on one short song with a lead vocal, work through the five steps, then self-check. Acceptance has three conditions: alternate the solo vocal track with the mixed vocal and confirm every consonant in the chorus is legible; mute each backing part in turn and confirm none shares a dense, sustained register with the voice; listen to verse, pre-chorus and chorus separately and name which layer entered and which left. If all three hold, the yielding happened at the arranging stage. If one fails, return to that step rather than masking the problem by raising the overall vocal level.

## Related entries

See also: [[glossary:tessitura]], [[glossary:voicing]], [[glossary:doubling]], [[instrument:voice]].
:::
