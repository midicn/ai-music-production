---
id: notation-lyric-alignment
site: prod
cat: B6
title: 歌词对齐
title_en: Lyric Alignment
summary: 歌词对不齐，多半是音节数没数清，不是音高写错。
summary_en: When lyrics drift out of place, the syllable count is usually wrong, not the pitches.
level: standard
tags: [记谱, 歌词, 音节, 校对]
tags_en: [notation, lyrics, syllables, proofing]
alias: [歌词对齐, 歌词对位, 音节对齐, lyric alignment, lyric setting]
order: 512
links:
  - "[[glossary:lied]]"
  - "[[glossary:strophic-form]]"
  - "[[glossary:slur]]"
  - "[[glossary:tie]]"
instances:
  - mutopia-001432 | 舒伯特《野玫瑰》声乐轨 180 个音符，三段歌词共用同一条旋律，每段都要塞进同一串音 | Schubert's Heidenröslein fits 180 vocal notes and three stanzas to one melody
  - mutopia-001435 | 《魔王》四个角色共用一条声乐轨，337 个音符装完整首诗，轨内还换过几次音色 | Erlkönig runs four characters on one vocal track, 337 notes for the whole ballad, with timbre changes inside
  - cyberhymnal-000623 | 赞美诗《Abide with Me》旋律轨 148 个音符，会众多节歌词逐节对同一条旋律 | The hymn Abide with Me, 148 notes in the melody line, several stanzas fitted to the same tune
sources:
  - Dorico 官方文档的歌词章节，音节输入、连字符与延长线
  - Sibelius 官方文档的歌词与分节歌设置
  - Elaine Gould, Behind Bars, Faber Music，歌词与音节对齐的通行规范
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
歌词对不上，多半不是音高错了，而是音节没数清：一个音节跨五个音，谱上只画一条连线，歌手会把下一个字提前唱出来。

## 先切音节

中文一字一个音节，英文按元音切，复合词照词典断。花腔与拖腔是一个音节跨几个音，音符之间要连线，歌词只写一次，后面接延长线。衬词照实写，别留空位让人猜。切开之后先数每句的音节数，再数旋律上的音符数，差两个就顺着乐句找那两个音。

切音节不是语言学练习，而是给后面的对齐建立可数的单位。中文一字一音的规定最省事，遇到拖腔才需要把一个字分摊到几个音上。英文的复合词容易断错，断错后音节数就会对不上。衬词如果不写出来，歌手只能自己猜，结果每次唱得不一样。数完两边之后，差几个就顺着乐句去找，不要从头到尾逐个试。

## 读者前提与学习目标

开始前只要能把一句歌词按字或按词分开，并数出一串音符的个数，就够用了。不需要先学声乐或语言学，知道一个字可以唱好几个音即可。读完应做到四件事：按语言规则切开音节；分辨一音一字、一音多字与一字多音三种情形；在旋律改动后重新核对各段歌词的归属；判断谱面数对了却唱不顺时该改节奏还是改词。文中的规则与写法都是起点和示例，用来建立尺度感，不是固定做法。下面的可执行步骤、具体案例、失败排查与练习验收，是通向这些目标的具体路径。

## 三种情形

中文以一字一音为主，拖腔时才出现一字多音；英文赞美诗的一音多字多出现在缩写与快句里。三种情形的写法不同，混用会让谱面自相矛盾。

| 情形 | 谱面写法 | 常出的错 |
|---|---|---|
| 一音一字 | 音节之间加连字符，词尾不加 | 连字符画成破折号，或每字都加 |
| 一音多字 | 两个音节共用一个音符，用连字符或空格分开 | 第二个字被挤到下一个音 |
| 一字多音 | 音符之间加连线，歌词写一次，后面加延长线 | 延长线太短，被读成休止 |

三种情形的关键，是让歌手一眼看出哪个字唱哪个音。一音一字要分清连字符与词尾，别把词尾也连上；一音多字要让两个字明确共用一个音符，否则第二个字会滑到下一个音；一字多音要靠连线与延长线说明同一个字持续多久。混用最常见于译词，因为译词的字数与原词不同，硬套就会出错。

## 改谱之后

多数软件里歌词附着在音符上，中间插一个音，后面的音节整体后移，甚至跳进下一小节。改完旋律要重新核对每一段的归属，反复段落尤其要问：第二遍唱同样的词，还是跳回第一段。分节歌按编号排列，各节音节数不一致时逐节校。MusicXML 会保留音节、连字符与延长线，转成 MIDI 全丢，校对只能在谱上看。

歌词附着在音符上，是软件方便录入的方式，也是改谱后出错的根源：插入一个音，后面所有音节都跟着挪位。因此改完旋律后，第一件事不是看音高，而是重新核对每一段歌词的归属。反复段落要特别小心，因为第二遍可能重复同样的词，也可能跳回第一段，软件不会替你判断。分节歌逐节校，是因为各节音节数往往不同。校对只能在谱面上做，因为 MIDI 不保留音节、连字符与延长线。

```image
{"src":"assets/images/prod-notation-lyric-alignment.svg","alt":"歌词对齐的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Lyric Alignment: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 按语言规则切开歌词：中文一字一音节，英文按元音与词典断复合词。
2. 数出每句的音节数，再数对应旋律的音符数，记下差值。
3. 对每个音节判断属于一音一字、一音多字还是一字多音，按三种情形的写法标注。
4. 一字多音处加连线，歌词只写一次，后面接足够长的延长线。
5. 衬词照实写进谱面，不留空位。
6. 改完旋律后重新核对各段歌词的归属，反复段落确认是重复还是跳段。
7. 分节歌按编号逐节校，各节音节数不同时分别处理。
8. 在谱面上做最终校对，必要时导出 MusicXML 检查音节、连字符与延长线是否保留。

## 哪里会坏

中文按拼音断词、英文断在词中间，翻页处最容易被切坏；一个音节跨系统换行，连字符会落到下一行开头。声部交叉时歌词容易挂错行。谱面音节数对得上，唱出来仍可能挤，因为音符时值太短、气口不够，这时该改节奏而不是改词。译词音节数变化大，硬套原旋律就会吞字。

翻页处最容易坏，因为断字与连字符会在两行之间拆开，读谱的人不知道该连到哪里。声部交叉时歌词会挂到错误的谱表上，因为软件按音高就近附着。最隐蔽的问题是谱面数对了却唱不顺：这时问题不在字数，而在时值与气口，改词只会更糟。译词与原旋律的音节数差异往往很大，硬套就会吞字，需要重写节奏或重新填词。

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"vocal","phrase":["G4","A4","B4","A4","G4"],"label":"五个音唱同一个音节，中间不能换字","label_en":"Five notes on one syllable, with no new word in between","hint":"听这串音的走向，再想每个音下面都写一个字会挤成什么样","hint_en":"Follow the line, then imagine a separate syllable printed under every note"}
```

## 具体案例

拿 mutopia-001432 做第一组对照：舒伯特《野玫瑰》三段歌词共用同一条旋律，每段都要塞进同一串音，照可执行步骤第 7 步逐节校。第二组用 mutopia-001435，《魔王》四个角色共用一条声乐轨，轨内还换过几次音色，适合检验改谱后歌词是否挂错声部。第三组用 cyberhymnal-000623，《Abide with Me》会众多节歌词逐节对同一条旋律，最适合练习分节歌的编号与逐节校对。这些都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 歌手提前唱出下一个字 | 一字多音处没有连线或延长线太短 | 加连线并把延长线拉到足够长 |
| 第二个字滑到下一个音 | 一音多字没有写在同一音符上 | 用连字符或空格明确共用关系 |
| 翻页处断字读不出来 | 连字符落到下一行开头 | 调整系统断点，让音节不跨行 |
| 歌词挂到错误谱表 | 声部交叉导致就近附着 | 手动指定归属，再核对每一声部 |
| 谱面数对了却唱不顺 | 音符时值太短、气口不够 | 改节奏而不是改词 |
| 译文吞字 | 译词音节数与原词差太多 | 重写节奏或重新填词，不要硬套 |

## 容易弄错的

把歌词对不齐都归咎于音高；把连字符写成破折号；以为谱面数对就一定唱得顺；用 MIDI 文件核对歌词，而 MIDI 根本不保留音节信息。

## 练习与验收标准

练习一：在 mutopia-001432 上切分三段歌词并数出音节数。验收标准是能说明为什么分节歌要逐节校，以及音节数不一致时怎样处理。

练习二：为一段旋律分别写出一音一字、一音多字与一字多音的标注。验收标准是能说出三种情形各自最容易出什么错。

练习三：在 mutopia-001435 上改动一处旋律，再重新核对歌词归属。验收标准是能指出插入音符后哪一段会整体后移，并确认是否挂错声部。

练习四：找一处谱面数对却唱不顺的地方。验收标准是能判断问题在时值与气口，并说明为什么改节奏而不是改词。

## 相关条目

进一步对照：[[glossary:lied]]、[[glossary:strophic-form]]、[[glossary:slur]]、[[glossary:tie]]。
:::

::: en
Lyrics drift out of place for a reason that is rarely pitch: the syllable count is wrong. One syllable stretched over five notes, one slur drawn on the page, and the singer arrives at the next word early.

```image
{"src":"assets/images/prod-notation-lyric-alignment-en.svg","alt":"歌词对齐的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Lyric Alignment: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Count syllables first

Chinese gives one syllable per character. English divides at vowels, and compounds follow the dictionary. Coloratura and drawn-out phrases put several notes on a single syllable: tie the notes, print the word once, then add an extension line. Write filler syllables as they are sung instead of leaving a gap for someone to guess. After dividing, count each phrase against the notes in the melody; a difference of two points to the notes worth inspecting.

Dividing syllables is not a linguistic exercise; it creates countable units for alignment. The one-character-one-syllable rule in Chinese is the simplest, and only melisma needs one character spread across several notes. English compounds are easy to divide wrongly, which then throws off the count. Filler syllables must be written or the singer guesses differently each time. After counting both sides, follow the phrase to find the difference rather than testing every note from the start.

## Prerequisites and learning goals

Before starting, it is enough to split a line of lyrics into characters or words and count a string of notes. You do not need voice training or linguistics first; knowing that one syllable can be sung on several notes is enough. By the end you should be able to do four things: divide syllables by language rules; distinguish one-note-one-syllable, two-syllables-one-note and one-syllable-many-notes; recheck each stanza's ownership after a melodic edit; and decide whether to change rhythm or words when the page counts correctly but singing is cramped. The rules and writing styles here are starting points and examples for getting a sense of scale, not fixed practice. The executable steps, concrete case, troubleshooting and exercises below are the route to those goals.

## Three cases

Chinese song mostly sets one note per character, with melisma in drawn-out phrases; English hymns put two syllables on one note in abbreviations and fast lines. Each case is written differently, and mixing them makes the page contradict itself.

| Case | How it is written | Usual fault |
|---|---|---|
| One note, one syllable | Hyphen between syllables, none at word end | Hyphen drawn as a dash, or after every character |
| Two syllables, one note | Both share a note, split by hyphen or space | The second syllable slides to the next note |
| One syllable, many notes | Ties between notes, word printed once, extension after | Extension too short and read as a rest |

The key in all three is letting the singer see at a glance which word belongs to which note. One-note-one-syllable must distinguish hyphen from word end. Two-syllables-one-note must share a single note, or the second slides. One-syllable-many-notes needs ties and an extension to show how long the word lasts. Mixing often comes from translation, where the new syllable count differs from the original.

## After the melody moves

In most programs lyrics attach to notes. Insert one note and every later syllable shifts, sometimes into the next bar. Recheck ownership after each melodic edit, and in repeated sections ask whether the second pass repeats the words or jumps back to the first stanza. Number the stanzas and proof each one wherever syllable counts differ. MusicXML keeps syllables, hyphens and extensions; MIDI keeps none of them, so proofing happens on the page.

Attachment is what makes entry convenient and what makes edits fail: insert a note and every later syllable moves. So after a melodic edit the first task is not to check pitches but to recheck which stanza each syllable belongs to. Repeated sections need special care because the second pass may repeat the same words or jump back to the first stanza, and the program will not decide for you. Number the stanzas and proof each because counts usually differ. Proofing must happen on the page because MIDI keeps no syllables, hyphens or extensions.

## Executable steps

1. Divide the lyrics by language rules: one syllable per Chinese character, English at vowels and dictionary compounds.
2. Count each phrase's syllables and the melody's notes, then log the difference.
3. Judge each syllable as one-note-one-syllable, two-syllables-one-note or one-syllable-many-notes and mark it accordingly.
4. For one-syllable-many-notes, add ties, print the word once and add a sufficiently long extension.
5. Write filler syllables into the score rather than leaving gaps.
6. After a melodic edit, recheck each stanza's ownership and confirm whether a repeated section repeats words or jumps stanzas.
7. Number the stanzas and proof each, treating differing syllable counts separately.
8. Do the final check on the page, and export MusicXML to confirm syllables, hyphens and extensions survived.

## Where it breaks

Words split by pinyin in Chinese and mid-word in English break worst at page turns; a syllable crossing a system break can leave its hyphen at the start of the next line. When voices cross, text attaches to the wrong line. A page can count correctly and still sing badly because the note values leave no room to breathe; fix the rhythm, not the words. Translated stanzas rarely match the original count, and forcing them swallows syllables.

Page turns break most often because the split word and its hyphen are divided across two lines, leaving the reader unsure what connects to what. Crossing voices attach text to the wrong staff because the program assigns it to the nearest pitch. The most hidden problem is a page that counts correctly but sings badly: the fault is then in note values and breath, and changing words makes it worse. Translations rarely match the original count, and forcing them swallows syllables.

```audiolab
{"type": "instrument", "gm": "Choir Aahs", "synth": "vocal", "phrase": ["G4", "A4", "B4", "A4", "G4"], "label": "Five notes on one syllable, with no new word in between", "label_en": "Five notes on one syllable, with no new word in between", "hint": "Follow the line, then imagine a separate syllable printed under every note", "hint_en": "Follow the line, then imagine a separate syllable printed under every note"}
```

## A concrete case

Use mutopia-001432 for the first comparison: three stanzas of Schubert's Heidenröslein fit one melody, so each must be pressed into the same string of notes; follow step 7 and proof stanza by stanza. The second pair is mutopia-001435, where Erlkönig runs four characters on one vocal track with timbre changes, ideal for checking whether a melodic edit attached text to the wrong voice. The third is cyberhymnal-000623, where Abide with Me fits several stanzas to one tune, best for practising stanza numbering and per-stanza proofing. All are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The singer arrives at the next word early | No tie or extension too short on melisma | Add a tie and lengthen the extension |
| The second syllable slides to the next note | Two syllables not written on one note | Mark the shared note with a hyphen or space |
| A split word cannot be read at a page turn | Hyphen landed at the start of the next line | Adjust the system break so the syllable stays on one line |
| Text attached to the wrong staff | Voices crossed and text took the nearest pitch | Assign ownership by hand and check each voice |
| The page counts but singing is cramped | Note values too short, no breath | Change the rhythm rather than the words |
| The translation swallows syllables | Translated count differs too much from the original | Rewrite the rhythm or re-set the text instead of forcing it |

## Common misunderstandings

Blaming pitch for every alignment problem; drawing a hyphen as a dash; assuming a correct count guarantees smooth singing; checking lyrics in a MIDI file, which keeps no syllable information at all.

## Exercises and acceptance criteria

Exercise one: divide the three stanzas of mutopia-001432 and count their syllables. The acceptance criterion is explaining why stanzas are proofed individually and how differing counts are handled.

Exercise two: mark one passage in each of the three cases — one-note-one-syllable, two-syllables-one-note, one-syllable-many-notes. The acceptance criterion is naming the fault each case most easily produces.

Exercise three: make one melodic edit on mutopia-001435 and recheck lyric ownership. The acceptance criterion is identifying which stanza shifts after an inserted note and confirming no text attached to the wrong voice.

Exercise four: find a place where the page counts correctly but singing is cramped. The acceptance criterion is diagnosing note values and breath and explaining why the rhythm, not the words, should change.

## Related entries

See also: [[glossary:lied]], [[glossary:strophic-form]], [[glossary:slur]], [[glossary:tie]].
:::
