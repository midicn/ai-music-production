---
id: choir-writing
site: prod
cat: A3
title: 合唱写作
title_en: Writing for Choir
summary: 合唱写作要按声部音域、换气与歌词重音落笔。
summary_en: Choral writing follows vocal range, breath and the stress of the words, not the other way round.
level: core
tags: [配器, 合唱, 声部, 换气]
tags_en: [orchestration, choir, voice-leading, breath]
alias: [合唱写作, 合唱配器, 人声写作, choral writing, choir scoring]
order: 333
links:
  - "[[instrument:voice]]"
  - "[[instrument:choir-scoring]]"
  - "[[glossary:motet]]"
  - "[[glossary:mass]]"
instances:
  - pdmx-000014 | 蒙特威尔第《Adoramus te》，六个声部从女高音一到男低音各占一条轨，声部间距一目了然 | Monteverdi's Adoramus te, six parts from Soprano I to Bass on separate tracks
  - pdmx-000106 | 勃拉姆斯《Geistliches Lied》，四部合唱加管风琴，可听伴奏怎样让人声让位 | Brahms's Geistliches Lied, four voices with organ, the accompaniment making room for the choir
  - pdmx-000088 | 贝多芬《C 大调弥撒》，合唱四部与木管、定音鼓、弦乐同谱，可听人声怎样浮在乐队上 | Beethoven's Mass in C, four choral parts with winds, timpani and strings in one score
sources:
  - Elaine Gould, Behind Bars, Faber, 合唱记谱与歌词对齐
  - The Cambridge Companion to Choral Music, Cambridge University Press, 声部写作与合唱传统
  - Handbook of the International Phonetic Association, Cambridge University Press, 元音与辅音的分类
  - "https://en.wikipedia.org/wiki/Special:Search?search=Writing%20for%20Choir · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
合唱团不会因为写了七个声部就自动变厚。声部数量、换气点和歌词重音，任何一项没落对，排练时都会退回三部和声。

## 歌词先定节奏

先读一遍词，标出重音与句读，再配旋律。一个音节配一个音，还是拉长成花腔，决定声部能不能同时换气。中文歌词还要看声调：旋律上行落在去声字上，唱出来会像另一个字。英文的辅音群要留时间，否则合唱团会把辅音唱成一团。词在前，和声在后，顺序反了就得重写。

## 四个声部的舒适区

女高音不是越高越好，长音停在 G5 以上会紧；女低音不是女高音低八度，G3 以下容易虚；男高音的高音区需要提前准备，别把整段旋律挂在那里；男低音在 C2 以下只剩气声。分声部时先看这两端的音，再排内声部。四部写不下时先减音，不要随手加 divisi。

| 声部 | 常用音域 | 换气 | 混音处理 |
|---|---|---|---|
| 女高音 | C4 到 A5 | 每句留一口气 | 少量高频激励 |
| 女低音 | G3 到 E5 | 内声部易被盖 | 中低频收一点 |
| 男高音 | C3 到 A4 | 高音前留半拍 | 二到四千赫兹稍退 |
| 男低音 | E2 到 E4 | 长音最耗气 | 八十到一百二十赫兹控制 |

## 换气点写进谱

换气记号不是建议，是编配的一部分。一句超过四小节，女高音和男低音都会偷偷换气，位置还不一样。长音可以用声部交替呼吸，但要在谱上标明谁在什么时候换。休止不是空白，是下一句的准备时间。[[glossary:motet|经文歌]]这类连续文本尤其要算好气口。

## 语言与元音

合唱的融合靠元音，清晰靠辅音。同一个和弦，唱 ah 比唱 ee 更容易融在一起；闭口元音在高音区会挤。写外语作品时，把发音说明或国际音标附在谱上，比让合唱团猜更省时间。中文作品要先决定用普通话还是方言，两者的声调与咬字完全不同。[[glossary:mass|弥撒]]的拉丁文有固定的句读，改写之前先确认教会传统。

## 混音救不了写作

很多采样合唱只录了有限几个元音，写快速辅音会露出拼接；真实录音里，混响太多会把歌词吞掉，太少又显得干。混音能修平衡，修不了换气点。若一段合唱听起来不齐，先检查谱上的气口与句读，再动均衡与压缩。

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"vocal","phrase":["C4","E4","G4","C5"],"label":"合唱音色的四个音","label_en":"Four notes in a choral timbre","hint":"听这四个音跨了多远，再想它们同时响起时会怎样叠","hint_en":"Hear how far the four notes span, then imagine them sounding together"}
```

## 读者前提与学习目标：这是什么

前提：你能读四部总谱，也知道一个音节配一个音与花腔的区别。学完要能按歌词定节奏、按声部音域定音、按换气点定句法，并能说出混音为什么救不了写作。下面的音域与频点都是起点，不是硬边界；换语种、换合唱团都要重校。读完之后，你应当能在一段总谱上圈出三处：歌词重音落在哪一拍、四个声部两端有没有越界、气口写在第几小节。

## 为什么这些判据成立

合唱的融合发生在元音上，清晰发生在辅音上，而这两件事都受换气制约。同一个和弦唱 ah 比唱 ee 更容易融，因为元音的共振位置更接近；闭口元音在高音区会挤。词在前、和声在后，是因为重音与句读决定旋律轮廓，反过来写就得重写。声部不是越多越厚：一旦气口算错，听众听到的仍是三部和声。中文还要算声调，上行旋律落在去声字上会唱成另一个字，这属于语言层面的判据，不能靠均衡修。混音能修平衡，修不了换气点，这是写作与混音的分界线。

```image
{"src":"assets/images/prod-choir-writing.svg","alt":"合唱写作的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Writing for Choir: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 朗读歌词一遍，标出重音与句读；中文另标声调，英文另标辅音群，决定每音节配几个音。
2. 按起点分配音域：女高音 C4 到 A5，女低音 G3 到 E5，男高音 C3 到 A4，男低音 E2 到 E4；先核两端再排内声部。
3. 每句算一口气：四小节以上必须写交替呼吸，并在谱上标明谁在何时换；男高音高音前留半拍准备。
4. 定元音与语言说明：外语附发音或国际音标，中文先定普通话还是方言，弥撒拉丁文先确认教会句读传统。
5. 记录混音起点：女高音少量高频激励，女低音中低频收一点，男高音二到四千赫兹稍退，男低音八十到一百二十赫兹控制。
6. 听本页 audiolab 的四个音，判断跨度，再想象同时响起时四声部如何叠；随后在曲目里核对气口位置。

## 具体案例

示例一：蒙特威尔第《Adoramus te》六个声部各占一条轨，女高音一到男低音的间距一目了然；它说明加声部之前先有音区分配。示例二：勃拉姆斯《Geistliches Lied》四部加管风琴，伴奏让人声让位；听的时候注意管风琴在中低频收手的位置。示例三：贝多芬《C 大调弥撒》里合唱与木管、定音鼓、弦乐同谱，人声靠句读和元音浮在乐队上，而不是靠提高力度。三条对照本页表：女低音内声部易被盖，起点是中低频收一点；男高音二到四千赫兹稍退；男低音八十到一百二十赫兹控制。把频点写在谱边，排练时才有统一口径。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 合唱听起来不齐 | 气口没写进谱，各声部偷偷换气 | 起点：在谱上标明交替呼吸的位置 |
| 高音发紧 | 长音停在 G5 以上 | 起点：把长音下移二度，短句再上高音 |
| 女低音被盖住 | 内声部与伴奏同频 | 起点：伴奏中低频收一点，或让女低音移高 |
| 歌词听不清 | 混响过长吞掉辅音 | 起点：先改谱面句读，再缩短混响 |
| 采样露出拼接 | 只录了有限元音，写了快速辅音 | 起点：减少辅音密度，或换元音素材 |
| 中文唱成别的字 | 旋律走向与声调冲突 | 起点：改字或改上行方向 |

## 练习与验收标准

练习一：为四句歌词标重音、句读与换气点，写出每句的小节数。验收：没有一句超过四小节而不标交替呼吸。练习二：用同一个和弦分别唱 ah 与 ee，说出哪一个更容易融合并解释原因。验收：能联系元音与共振位置。练习三：听一段听起来不齐的合唱录音，列出先查的三项。验收：气口、句读、元音顺序排在均衡之前。三项全过，你就能把「不齐」先当作谱面问题排查，而不是先去动机箱。
:::

::: en
A choir does not get thicker because you wrote seven parts. Part count, breath points and word stress decide whether the rehearsal keeps the harmony or falls back to three parts.

```image
{"src":"assets/images/prod-choir-writing-en.svg","alt":"合唱写作的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Writing for Choir: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The words set the rhythm

Read the text aloud, mark the stresses and the punctuation, then write the melody. One note per syllable or a long melisma decides whether the parts can breathe together. In Mandarin, the tone matters as well: a rising phrase under a falling tone can turn the word into another one. English consonant clusters need time, or the choir sings them as one blur. Words first, harmony second; reversing the order means rewriting.

## Comfortable ranges

A soprano is not better the higher she goes; a sustained note above G5 tightens. An alto is not a soprano an octave down; below G3 the tone goes hollow. The tenor's top needs preparing, so do not hang a whole melody there, and a bass below C2 is mostly air. Check both outer ends before filling in the inner parts. If four parts will not fit, remove notes rather than adding divisi.

| Part | Range | Breath | Mix treatment |
|---|---|---|---|
| Soprano | C4 to A5 | One breath per phrase | A little high-end lift |
| Alto | G3 to E5 | Inner part easily covered | Trim the low mids |
| Tenor | C3 to A4 | Half a beat before the top | Ease back 2 to 4 kHz |
| Bass | E2 to E4 | Long notes cost most air | Control 80 to 120 Hz |

## Write the breaths in

A breath mark is part of the arrangement, not a suggestion. Past four bars, sopranos and basses will steal breaths in different places. Sustained notes can use staggered breathing, but the score has to say who breathes when. A rest is not empty space; it is preparation for the next phrase. Continuous texts such as a motet need the breath plan worked out first.

## Language and vowels

Blend comes from vowels, clarity from consonants. On the same chord, ah fuses more easily than ee, and closed vowels pinch in the high register. For a foreign text, put a pronunciation guide or IPA on the score instead of leaving the choir to guess. For Chinese, decide between Mandarin and a dialect before writing; the tones and diction are different. Latin mass settings have traditional punctuation, so check the convention before rewriting it.

## Mixing cannot fix the writing

Many sampled choirs record only a few vowels, and fast consonants expose the joins. In a real recording, too much reverb swallows the words and too little sounds dry. A mix can fix balance but not breath points. If the choir sounds unsteady, check the rests and punctuation before touching EQ or compression.

```audiolab
{"type": "instrument", "gm": "Choir Aahs", "synth": "vocal", "phrase": ["C4", "E4", "G4", "C5"], "label": "Four notes in a choral timbre", "label_en": "Four notes in a choral timbre", "hint": "Hear how far the four notes span, then imagine them sounding together", "hint_en": "Hear how far the four notes span, then imagine them sounding together"}
```

## Prerequisites and learning goals: what this is

You can read a four-part score and you know the difference between one note per syllable and melisma. By the end you should set rhythm from the text, notes from vocal range and phrasing from breath points, and explain why mixing cannot fix the writing. Every range and frequency below is a starting point, not a hard boundary; recheck for another language or choir. When you finish you should be able to circle three things in a score: where word stress falls, whether the outer ends of the four parts are safe, and which bar carries the breath mark.

## Why these criteria hold

Blend happens in vowels, clarity in consonants, and both are governed by breath. On the same chord, ah fuses more easily than ee because the vowel resonances sit closer together, and closed vowels pinch high up. Words come before harmony because stress and punctuation shape the melodic line; reverse the order and you rewrite. More parts do not automatically mean more body: if the breath plan is wrong, the ear still hears three parts. Mandarin adds tone, and a rising phrase under a falling tone turns the word into another one, which is a language-level criterion that equalisation cannot fix. A mix can fix balance but not breath points; that is the line between writing and mixing.

## Executable steps: how to hear it

1. Read the text aloud, mark stresses and punctuation; add tones for Mandarin and consonant clusters for English, then decide notes per syllable.
2. Allocate ranges from these starting points: soprano C4 to A5, alto G3 to E5, tenor C3 to A4, bass E2 to E4; check both ends before filling inner parts.
3. Plan one breath per phrase: past four bars, write staggered breathing and say in the score who breathes when; leave half a beat before the tenor top.
4. Set vowels and language notes: add a pronunciation guide or IPA for a foreign text, choose Mandarin or dialect for Chinese, and check the traditional punctuation of a Latin mass.
5. Record mix starting points: a little high-end lift for soprano, trim low mids for alto, ease back 2 to 4 kHz for tenor, control 80 to 120 Hz for bass.
6. Hear the four notes in the audiolab, judge the span, then imagine them sounding together; check the breath points against the pieces.

## A concrete case

Case one, Monteverdi's Adoramus te: six parts each on a track, from Soprano I to Bass, with the spacing visible at a glance; it shows that range allocation comes before adding parts. Case two, Brahms's Geistliches Lied: four voices with organ, the accompaniment making room, most audible where the organ pulls back in the low mids. Case three, Beethoven's Mass in C: four choral parts with winds, timpani and strings, where the voices float on punctuation and vowels rather than extra force. Set against the table: the alto is easily covered, so trim low mids as a starting point; ease back 2 to 4 kHz for tenor; control 80 to 120 Hz for bass. Put those points at the edge of the score so rehearsals share one vocabulary.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Choir sounds unsteady | Breath points not written, parts steal breaths | Starting point: mark staggered breathing in the score |
| Top tightens | Sustained notes above G5 | Starting point: drop the sustain a second and save the top for short phrases |
| Alto covered | Inner part shares frequency with accompaniment | Starting point: trim accompaniment low mids or raise the alto |
| Words unclear | Too much reverb swallows consonants | Starting point: fix punctuation first, then shorten the reverb |
| Sampled choir shows joins | Only a few vowels recorded, fast consonants written | Starting point: thin the consonants or change vowel material |
| Chinese sung as another word | Melodic direction against the tone | Starting point: change the word or the rising direction |

## Exercises and acceptance criteria

Exercise one: mark stress, punctuation and breaths on four lines of text with bar counts. Pass: no phrase exceeds four bars without a staggered-breath mark. Exercise two: sing the same chord on ah and ee and say which fuses more easily and why. Pass: you connect it to vowel resonances. Exercise three: hear an unsteady choral recording and list the first three things to check. Pass: breath, punctuation and vowels come before equalisation. Pass all three and you treat unsteadiness as a score problem first.
:::
