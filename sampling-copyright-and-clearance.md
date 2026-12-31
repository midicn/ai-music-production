---
id: sampling-copyright-and-clearance
site: prod
cat: B4
title: 采样版权与清权
title_en: Sampling Copyright and Clearance
summary: 采样要清两层权，作品与录音，文件许可不等于作品授权。
summary_en: Sampling needs two clearances, composition and recording; a file licence is not a work licence.
level: core
tags: [采样, 版权, 清权, 许可]
tags_en: [sampling, copyright, clearance, licence]
alias: [采样清权, 采样版权, sample clearance]
links:
  - "[[glossary:sample-clearance]]"
  - "[[glossary:music-copyright]]"
  - "[[glossary:fair-use]]"
  - "[[glossary:creative-commons]]"
instances:
  - oga-000004 | 标注 CC BY-SA 的战斗曲，可对照署名与相同方式共享的义务
  - pdmx-002459 | 莫里康内《西部往事》主题仍在版权期，文件标注开放不等于作品可用
  - pdmx-000251 | 柴可夫斯基旋律已入公有领域，但任何一份现代录音仍受录音权保护
sources:
  - U.S. Copyright Office, Copyright Law of the United States — 用于核对作品权与录音权的分层。
  - Creative Commons, About CC Licenses — 用于核对署名与相同方式共享条款。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你拿到过别人分享的音频或 MIDI 文件，知道文件可以带许可说明，也知道发行一份作品需要交代素材来源。不需要先学法律，但要先接受一个前提：拿到一个文件不等于拿到使用它的全部权利，尤其是采样会同时碰到作品与录音两层权利。读完你应该能说清两层权分别属于谁、为什么公有领域的旋律仍可能牵涉现代录音、许可条款怎样影响署名与发行、以及为什么合理使用不能当作默认通行证。你还要能用一张清单把素材、来源、许可、义务与期限记下来，并知道这里的旋律演示只能说明两层权的区别，不能替代具体许可条款的核实。

## 为什么会碰到

一段两秒的鼓点，为什么不能直接拿来用？

因为这两秒里通常叠着不止一种权利。你听到的是某个人弹的、某个人录的、某个人写的，文件只是把这些内容装进了一个容器。容器上写着开放，并不代表里面的每一层都开放。采样又是特别容易出问题的用法：它不是参考一下旋律，而是把原声音搬进新作品，可辨认度高，权利人也更容易认出自己的东西。于是两秒的小片段，背后可能要找两三位权利人，拿两份许可。

## 工作方式

录音制品上通常叠着两层权利。一层是作品权，属于作曲与作词；另一层是录音制作者权，属于把声音录下来的人。采样同时用到这两层，所以要分别获得许可。公有领域的作品，其现代录音仍可能受保护；反过来，一份标注开放的编曲文件，也可能对应一首仍在版权期的作品。许可条款决定能做什么，署名、相同方式共享与非商业限制都会影响发行。合理使用在多数地区是抗辩而非授权，不能当作默认许可。

把这两层拆开看，路径就清楚了。先问作品：旋律、和声、歌词是谁写的，在什么地区、多长时间里受保护，作品本身是否已经进入公有领域。再问录音：这份具体的声音是谁录的、谁发行的，录音权与作品权往往不属于同一方。作品进入公有领域只解开第一把锁，第二把锁仍要单独看；一份编曲文件标注开放，也可能只是编曲者对自己贡献的授权，管不到底层的作品。许可条款再决定义务：署名要怎么写、改动后是否要同样方式共享、能不能用于商业发行。合理使用在多数地区是事后可以被主张的抗辩，不是事先就能依赖的授权，把它当成默认许可，风险落在自己身上。

## 旋钮与做法

先确认素材来源与许可文本，保存页面与下载日期。分清作品与录音，分别找权利人。需要署名时，把署名写进元数据与发行说明。修改后是否要共享，取决于原许可。商用前做一次清权清单，列出素材、来源、许可、义务与期限。拿不准时换素材，比事后补救便宜。

清单要写到能被别人复核的程度：素材是哪一个文件、从哪个页面取得、许可原文怎么写的、下载日期是哪天，都要留下可回溯的记录，页面日后改动时才有凭据。接着把作品与录音分成两行，分别找权利人，不要把其中一方的答复当成另一方的许可。署名按许可要求写进元数据与发行说明，写清作者、作品名与许可名称。改动之后要不要以同样方式共享，回到原许可条款去找答案，不要凭印象判断。商用发行前把清单过一遍，尤其核对期限与地域是否覆盖发行范围。遇到条款模糊、权利人联系不上、或者需要的是商业用途而许可只允许非商业的情形，换素材往往比事后补救便宜得多。

## 耳朵要抓的点

听成品里的采样，判断它是否可辨认。可辨认的旋律与音色更容易被认出，也更容易引发争议。听经过变调与切片后的片段，确认它是否仍能追溯到原曲。听编曲层，判断你用的是旋律、节奏型还是音色本身。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["E4","E4","F4","G4","G4","F4","E4","D4"],"label":"一段公有领域旋律","label_en":"A public-domain melody","hint":"这段旋律已入公有领域，但换成任何一份现代录音或编曲，都要重新看清许可","hint_en":"This melody is public domain, but any modern recording or arrangement needs its own licence check"}
```

这段旋律本身已入公有领域，但换成任何一份现代录音或编曲，都要重新看清许可。听辨时要分三步：先判断采样是否可辨认，再判断变调与切片之后是否还能追溯到原曲，最后判断自己借用的是旋律、节奏型还是音色。可辨认度越高，争议风险越集中；经过处理的片段是否仍可追溯，往往要靠与原素材并排听才能确认。这段演示只说明两层权的区别，具体条款仍要回到许可文本核实。

## 容易弄错的

以为标注免费就等于可以商用；以为改过音高就无需清权；以为短采样一定安全。

第一个错误的根子是把下载方便当成授权范围，免费下载的许可可能只允许非商业使用，或者要求署名与相同方式共享。第二个错误是以为变调、切片或加效果能把声音变成自己的，处理改变的是声音，不改变权利归属，只要仍可辨认，两层权就还在。第三个错误是把时长当成安全线，短到多少算安全并没有通用答案，判断要看可辨认程度与具体条款，而不是某个固定秒数。还有一个常见误解是把作品进入公有领域当成整份录音都能自由使用，实际上录音权要单独确认。

```image
{"src":"assets/images/prod-sampling-copyright-and-clearance.svg","alt":"采样版权与清权的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sampling Copyright and Clearance: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 列出作品里所有外来素材，给每一条标出文件、来源页面与下载日期。
2. 对每条素材拆出两层：作品权归谁、录音权归谁，分别查找许可文本并保存副本。
3. 按许可要求落实署名、相同方式共享或非商业限制，并写进元数据与发行说明。
4. 做一张清权清单，逐行写明素材、来源、许可、义务与期限，核对地域与发行范围。
5. 把采样的可辨认程度逐条听一遍，变调与切片后仍可追溯的按高风险处理。
6. 遇到条款模糊、权利人联系不上或商业用途不被允许时，替换为来源清楚的素材，重新走一遍清单。

## 具体案例

场景一：一段两秒鼓点来自免费下载的循环包。先查许可文本是否允许商业发行，再看是否需要署名；若只写免费而未写用途，或明确排除商业使用，就不要直接放进商用作品。

场景二：使用一段公有领域旋律的现代录音。旋律这一层已经没有障碍，但录音这一层仍在保护期，必须单独获得录音制作者的许可，或者改用自己演奏的版本。

场景三：一份标注开放的编曲文件，对应一首仍在版权期的作品。编曲者的授权只覆盖他自己的贡献，底层作品仍要单独确认，不能因为文件标注开放就跳过这一层。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 采样一响就能认出原曲 | 可辨认程度与两层权利 | 旋律或音色过于容易辨认 | 换取来源清楚的素材，或先取得相应许可 |
| 变调切片后仍像原曲 | 处理后是否仍可追溯 | 以为处理能改变权利归属 | 与原素材并排听，仍可追溯的按原样对待 |
| 发行后被指未署名 | 许可里的署名义务 | 署名只写作者没写许可名称 | 按许可把署名写进元数据与发行说明 |
| 商业发行被质疑 | 许可是否允许商业用途 | 把免费下载当成可商用 | 回到许可文本核对用途，必要时换素材 |
| 以为旋律公有就能用任意录音 | 录音权是否单独确认 | 把作品权与录音权混为一谈 | 分别确认两层，或改用自己演奏的版本 |
| 把合理使用当成通行证 | 是否属于可主张的情形 | 把抗辩当成事先授权 | 按具体条款核实，不依赖默认许可 |

排查顺序是：先确认作品权，再确认录音权，然后看许可条款允许什么用途，最后核对署名地域与期限。两层权没有分开之前，任何关于可辨认度的讨论都只是风险提示，不能替代清权。

## 练习与验收标准

练习一：找一件外来素材，把作品权与录音权拆成两行，分别写出权利人、许可名称与允许用途。验收标准是你能说明为什么其中一层开放不代表另一层也开放。

练习二：给一条旋律做变调与切片，再与原素材并排听。验收标准是你能判断处理后是否仍可追溯，并说明处理不改变权利归属。

练习三：为一件假想发行做一张清权清单，包含素材、来源、许可、义务与期限五列。验收标准是你能逐行核对商业用途与地域范围，并对条款模糊的一项给出换素材的决定。

完成这三步后，面对一段想用的采样，你应该先拆两层权利，再查许可条款，最后才判断可辨认度。如果第一反应是处理后就安全，回到排查表从作品权那一栏重新开始。

## 相关条目

进一步对照：[[glossary:sample-clearance]]、[[glossary:music-copyright]]、[[glossary:fair-use]]、[[glossary:creative-commons]]。
:::

::: en

```image
{"src":"assets/images/prod-sampling-copyright-and-clearance-en.svg","alt":"采样版权与清权的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sampling Copyright and Clearance: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you have received audio or MIDI files from someone else, know that a file can carry a licence note, and know that releasing a work means accounting for sources. You do not need law, but you must accept one premise: obtaining a file is not the same as obtaining every right to use it, and sampling in particular touches both composition and recording rights. By the end you should explain who owns each layer, why a public-domain melody can still involve a modern recording, how licence terms shape credit and release, and why fair use cannot be a default permission. You should also keep a clearance list with material, source, licence, obligations and term, and know that the melody example here illustrates the two layers but does not replace checking an actual licence.

## Why you meet it

Why can a two-second drum loop not simply be dropped into a track?

Because those two seconds usually carry more than one right. What you hear was written by someone, played by someone and recorded by someone, and the file is only a container for all of it. An open label on the container does not mean every layer inside is open. Sampling is especially prone to trouble because it moves the original sound into a new work rather than merely referring to a melody, so it is recognisable and rightsholders can identify their own material. A two-second fragment can therefore involve two or three rightsholders and two separate permissions.

## The working principle

A recording usually carries two layers of rights. One is the composition, owned by the writer; the other is the recording, owned by the person or company that captured the sound. Sampling uses both, so both need clearance. A public-domain work can still have a protected recording; conversely, an open file may encode a work still in copyright. The licence sets what is allowed: credit, share-alike and non-commercial terms all shape release. Fair use is a defence in some jurisdictions, not a default permission.

Separating the layers makes the path clear. Ask about the composition first: who wrote the melody, harmony and lyrics, where and for how long it is protected, and whether the work itself has entered the public domain. Then ask about the recording: who captured and released this specific sound, since recording and composition rights often sit with different parties. A work in the public domain unlocks only the first lock; the second still needs checking. An open arrangement file may only license the arranger's contribution and say nothing about the underlying work. Licence terms then set obligations: how credit is worded, whether changes must be shared alike, and whether commercial release is allowed. Fair use is a defence that can be argued after the fact in many jurisdictions, not an advance permission, and treating it as one puts the risk on you.

## Knobs and practice

Identify the source and the licence text, and keep a copy with the download date. Separate composition from recording and approach each rights holder. Where credit is required, put it in metadata and release notes. Whether changes must be shared depends on the original licence. Before release, build a clearance list with material, source, licence, obligations and expiry. When in doubt, replace the sample; it is cheaper than repairing later.

The list should be detailed enough for someone else to check: which file, from which page, what the licence actually says, and the download date all need a retrievable record so that a later change to the page does not erase your evidence. Then split composition and recording into two rows and find each rightsholder separately; one party's reply is not the other's permission. Put credit in metadata and release notes as the licence requires, naming the author, the work and the licence. Whether changes must be shared alike goes back to the original terms, not to memory. Before a commercial release, run the list and check whether the term and territory cover the release. When terms are unclear, the rightsholder cannot be reached, or the desired use is commercial under a non-commercial licence, replacing the material is usually cheaper than repairing afterwards.

## What the ear catches

Hear the sample in the finished track and judge if it is recognisable. Recognisable melodies and timbres are identified easily and challenged often. Hear the processed fragment and check whether it still traces back. Hear the arrangement layer and decide whether you borrowed a melody, a groove or a timbre.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["E4", "E4", "F4", "G4", "G4", "F4", "E4", "D4"], "label": "A public-domain melody", "label_en": "A public-domain melody", "hint": "This melody is public domain, but any modern recording or arrangement needs its own licence check", "hint_en": "This melody is public domain, but any modern recording or arrangement needs its own licence check"}
```

This melody is in the public domain, but any modern recording or arrangement needs its own licence check. Listen in three steps: is the sample recognisable, does it still trace back after transposition and slicing, and did you borrow a melody, a groove or a timbre. Higher recognisability concentrates the risk, and whether a processed fragment is still traceable usually needs a side-by-side listen with the source. The example only illustrates the two layers; specific terms still go back to the licence text.

## Easy to get wrong

That a free download is free to use commercially; that pitch shifting removes the need to clear; that short samples are always safe.

The first error comes from treating download convenience as the scope of a licence: a free download may permit non-commercial use only, or require credit and share-alike. The second assumes transposition, slicing or effects turn the sound into your own, but processing changes the sound, not the rights, and if it remains recognisable both layers still apply. The third treats duration as a safety line, when there is no universal threshold; the judgement depends on recognisability and the actual terms, not a fixed number of seconds. A related mistake is assuming a public-domain work makes any recording of it free to use, when the recording right needs separate confirmation.

## Actionable steps

1. List every borrowed element in the work, tagging each with its file, source page and download date.
2. For each element split out two layers, who owns the composition and who owns the recording, and find the licence text for each, saving copies.
3. Apply credit, share-alike or non-commercial terms as required and put them in metadata and release notes.
4. Build a clearance list with material, source, licence, obligations and term, checking that territory and duration cover the release.
5. Listen through each sample for recognisability and treat any fragment still traceable after processing as high risk.
6. When terms are unclear, rightsholders unreachable, or commercial use disallowed, replace the material and run the list again.

## A concrete case

Case one: a two-second loop from a free sample pack. Check whether the licence allows commercial release and whether credit is required; if it says only free without naming uses, or excludes commercial use, do not put it in a commercial track.

Case two: a modern recording of a public-domain melody. The composition layer is clear, but the recording layer is still protected, so you need a separate permission from the recording owner or a performance of your own.

Case three: an open arrangement file of a work still in copyright. The arranger's permission covers only their contribution, and the underlying work still needs checking; an open label is not a reason to skip that layer.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| The original is instantly recognisable | Recognisability and both rights layers | Melody or timbre too identifiable | Use material with clear provenance, or obtain the relevant permission |
| It still sounds like the source after processing | Whether it remains traceable | Assuming processing changes ownership | Compare side by side and treat traceable material the same |
| Credit missing after release | Credit obligation in the licence | Credited the author but not the licence | Put both in metadata and release notes as required |
| Commercial release challenged | Whether the licence allows commercial use | Treating a free download as commercially free | Return to the licence terms and replace material if needed |
| Assumed a public melody allows any recording | Recording right confirmed separately | Conflating composition and recording rights | Confirm both layers or use your own performance |
| Fair use treated as a passport | Whether the situation qualifies | Treating a defence as advance permission | Check the specific terms rather than relying on a default |

Check composition rights first, then recording rights, then what the licence permits, and finally credit, territory and term. Until the two layers are separated, any discussion of recognisability is a risk note, not a substitute for clearance.

## Exercises and acceptance

Exercise one: take one borrowed element and split composition and recording into two rows, writing the rightsholder, licence name and permitted use for each. You pass when you can explain why one open layer does not make the other open.

Exercise two: transpose and slice a melody, then compare side by side with the source. You pass when you can say whether it remains traceable and that processing does not change ownership.

Exercise three: draft a clearance list for a hypothetical release with columns for material, source, licence, obligations and term. You pass when you can check commercial use and territory row by row and decide to replace any item with unclear terms.

With these done, a sample you want to use should first be split into two rights layers, then checked against the licence, and only then judged for recognisability. If your first move is to assume processing makes it safe, return to the check table and start at the composition row.

## Related entries

See also: [[glossary:sample-clearance]], [[glossary:music-copyright]], [[glossary:fair-use]], [[glossary:creative-commons]].
:::
