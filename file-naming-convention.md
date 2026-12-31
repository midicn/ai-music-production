---
id: file-naming-convention
site: prod
cat: B5
order: 384
title: 文件命名规范
title_en: File Naming Conventions
summary: 文件名是唯一跟到底的元数据，字段顺序决定它能不能排序。
summary_en: A filename is the metadata that survives every transfer; field order decides whether it sorts.
level: core
tags: [命名, 交付, 版本, 工程整理]
tags_en: [naming, delivery, versioning, organisation]
alias: [文件命名, 命名规范, 交付命名, file naming]
links:
  - "[[glossary:stems]]"
  - "[[glossary:bus]]"
  - "[[glossary:isrc]]"
  - "[[glossary:daw]]"
instances:
  - pdmx-000600 | 《拉德茨基进行曲》声部多，导出后最容易出现同名不同版本（C1）
  - mutopia-000514 | 交响曲乐章多，按乐章与声部编号才不会错配（C1）
  - oga-000001 | 分层配乐音色多，按功能命名比按音源命名更容易找（C1）
  - pdmx-000407 | 《春》的合奏编制整齐，适合练同一套字段贯穿分轨（C1）
sources:
  - Avid Pro Tools Reference Guide，片段、文件与导出命名规则（产品文档）
  - DDEX ERN 标准，电子发行元数据字段与版本（标准）
  - EBU Tech 3293 EBUCore，音视频元数据与标识（标准）
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你做过一次分轨或混音导出，知道交付里至少要区分曲目、声部、版本与日期，也能打开一个文件夹看文件名排序。不需要先了解某个发行元数据的完整字段集，但要明白压缩包一旦发出，对方能看到的主要就是文件名。读完你应该能回答四件事：为什么文件名是唯一跟到底的元数据；字段顺序为什么决定排序结果；版本号与状态为什么必须分开写；同名不同内容会造成什么后果。更重要的是，你要能为一个多声部、多乐章的工程写出一套贯穿始终的命名规则，并在交接前逐项检查。文中的字段顺序与写法是起点，接收方有模板时以模板为准。

## 交付之后只剩文件名

工程里的轨道名、总线名、备注，到对方手里多半看不见；能跟着文件走完整个流程的，只有文件名。命名规范的目的不是整齐，而是让陌生人在不打开工程的情况下，知道这是哪首、哪段、哪一版、哪一组。

把这一点放到真实交接里看：对方可能同时收到混音、分轨、参考版与几份旧版，工程文件未必随包发送，即使发了也不一定用同样的软件打开。文件名于是成了唯一可靠的索引。它要回答四个问题：哪首歌、哪一段或哪一组、哪一版、以及是什么性质的文件。若这四件事只能靠打开音频听出来，交接就变成了猜谜，而且每一次猜错都可能让后期在错误的版本上做决定。命名规范解决的正是这四个问题，不是为了让目录看起来整齐。

## 字段顺序就是排序规则

| 顺序 | 字段 | 写法 | 例子 |
|---|---|---|---|
| 1 | 项目或曲目代码 | 短、唯一、无空格 | PRJ07 |
| 2 | 内容 | 段落或乐器组 | CH02_DRUMS |
| 3 | 版本 | v01 起，两位补零 | v03 |
| 4 | 日期 | YYYYMMDD | 20261031 |
| 5 | 状态 | MIX、STM、MST、REF | MIX |
| 6 | 处理标记 | 可选，采样率与位深 | 48k24b |

把版本放在日期前面，同一段落的所有版本会排在一起；把日期放前面，则按时间排。两种都能用，关键是整批一致。空格、中文、括号与井号在跨系统传输时会被替换或截断，用下划线或连字符，ASCII 字母数字最稳。

表中的字段顺序是起点，不是必须照抄的格式。重要的是整批使用同一顺序，否则排序会把不同含义的字段混在一起。项目代码要短而唯一，不要在同一批里既写曲目名又写客户名；内容字段按段落或乐器组固定写法，分轨才能按组聚在一起；版本从 v01 起两位补零，v10 才会排在 v09 后面；日期用 YYYYMMDD，字典序就等于时间序；状态字段用固定缩写，混音、分轨、母带、参考各有位置。跨系统传输时，空格、中文、括号与井号可能被替换或截断，下划线与连字符加 ASCII 字母数字最稳。字段不是越多越好：对方用不到的字段只会让名字变长，也更容易超长。

## 版本号与状态分开写

v01、v02 是修改次数，MIX、STM、MST 是文件性质，两者不能互相代替。final 不是版本号，三个月后会出现 final2 与 final_final；用 v 加数字，旧版保留，交给对方的压缩包里只放当前版和一份变更说明。客户回稿用 REF 标记，避免与正式混音混在一起。

把两条轴线分开，就不会出现"final 的第几版"这种问题。版本号回答改了几次，状态回答这个文件是什么；它们各自独立变化，一个 MIX 可以从 v01 走到 v07，一个 STM 也可以从 v01 重新开始。final 之所以危险，是因为它没有下一步：修改之后只能加数字或加词，三个月后就会出现 final2 与 final_final，再也无法从名字判断顺序。做法是用 v 加两位数字，保留旧版供回溯，但交付包里只放当前版与一份变更说明。客户回稿标记为 REF，让参考文件永远不和正式混音并排出现。这两条线的分工要写进团队约定，而不是靠每个人自己理解。

## 交接前的检查

- 同一批文件的字段顺序、分隔符、大小写一致
- 版本号连续，没有跳号或重号
- 日期是导出日，不是工程创建日
- 采样率、位深、声道数写在名字里或随附清单里
- 压缩包内没有系统缓存文件、缩略图与旧版混入
- 名字长度在对方系统限制内，路径不要太深

这份清单是起点，按交付对象可增减。第一条最容易在多人协作里破功：一个人用下划线、一个人用连字符，排序立刻分成两堆。第二条要在导出前数一遍，跳号说明中间有版本被丢弃，重号说明有人覆盖了旧文件。第三条之所以强调导出日，是因为工程创建日不随这次导出变化，用它排序会把旧版本排到最新位置。第四条的技术信息可以写在名字里，也可以写在随附清单里，关键是这批文件采用同一种方式。第五条要在打包后打开压缩包再看一遍，系统缓存与缩略图常常在导出后才生成。第六条与对方系统有关，路径太深或名字太长会在某些平台上被截断，宁可缩短代码字段也不要超长。

## 命名救不了的事

命名不能补上缺失的元数据，也不能替代交付清单；ISRC、版权归属、联系人仍要单独给。对方若有固定模板，先按对方模板，再谈统一。最危险的是看起来一样的文件：同名不同内容，或同内容不同名，都会让后期在错误版本上做决定。

这一节要划清命名的边界。文件名能回答哪首、哪段、哪版、什么性质，但回答不了版权归属、ISRC、联系人与具体授权范围，这些必须另附清单。对方有固定模板时，模板优先于你的统一规则；先按对方要求交付，再在团队内部讨论标准化。最危险的情况是"看起来一样"：同名不同内容会让对方以为手上就是最新版，同内容不同名会让同一处理结果被当成两个版本。两者都会让后期在错误版本上做决定，而且往往直到对方反馈才被发现。命名是低成本的保险，但不是万能的元数据系统，这一点在交接说明里也要写明。下面这串完全相同的落点，正好用来想一想：如果每一版都叫 final，第三版要怎么找回来。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":100,"label":"八下一样的落点","label_en":"Eight identical hits","hint":"先听这串重复，再想每一版都叫 final 时，怎么找回第三版","hint_en":"Hear the repeat, then imagine every version named final and how you would find take three"}
```

```image
{"src":"assets/images/prod-file-naming-convention.svg","alt":"文件命名规范的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for File Naming Conventions: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，向接收方确认是否有固定模板、字段顺序、长度限制与必填技术信息；有模板就先按模板。第二步，为本批确定字段顺序与分隔符，写下每个字段的取值规则，项目代码保持短、唯一、无空格。第三步，为每个文件填入曲目代码、内容、版本、导出日期、状态与可选技术标记，逐项对照规则。第四步，导出前检查版本号连续、无重号，日期用导出日而非工程创建日。第五步，打包后打开压缩包复核，确认没有缓存文件、缩略图与旧版混入。第六步，随包附一份清单，写清版权归属、ISRC、联系人与变更说明，这些不塞进文件名。第七步，让第二个人按文件名猜出这是哪首、哪段、哪一版与什么性质；猜不出来就改名字，不要靠口头解释补。

## 具体案例

库里的四条都是编制或乐章较多的作品，适合练习同一套字段贯穿多个文件，它们本身不是命名模板。

第一个场景对应《拉德茨基进行曲》那条：声部多，导出后最容易出现同名不同版本。做法是先定一个短项目代码，再为每个声部固定内容字段，版本号从 v01 起两位补零；交付前用文件名排序，看同一声部的各版是否排在一起。

第二个场景对应交响曲那条：乐章多，按乐章与声部编号才不会错配。做法是把乐章号放进内容字段，并保持与声部字段的顺序一致；排序后应先按乐章聚合，再按声部聚合，若顺序错乱就调整字段位置，而不是给文件加备注。

第三个场景对应分层配乐那条：音色多，按功能命名比按音源命名更容易找。做法是用鼓、贝斯、铺底等功能词作为内容字段，音源信息放到随附清单；这样即使更换音源，文件名仍然指向同一个功能位置。

第四个场景对应《春》那条：合奏编制整齐，适合练同一套字段贯穿分轨。做法是让每个分轨都使用同样的字段顺序与分隔符，再随机抽三份让陌生人仅凭名字说出段落与声部；说不出来就统一写法再导一次。

## 失败案例与排查

| 看到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 排序后版本散落各处 | 字段顺序 | 日期在版本前或顺序不一致 | 统一顺序，让同一段落的版本相邻 |
| 出现 final2、final_final | 版本号写法 | final 不是版本号 | 改用 v 加两位数字，保留旧版 |
| 同名不同内容 | 内容与版本字段 | 导出覆盖了旧文件 | 按规则补版本号并保留回溯版 |
| 同内容不同名 | 写法一致性 | 不同人用了不同分隔符 | 统一分隔符与大小写后重导 |
| 最新版本排在最前之外 | 日期字段 | 用了工程创建日 | 改成导出日并重新排序检查 |
| 技术参数对不上 | 技术标记或清单 | 采样率位深没写全 | 在名字或清单里补全并复核 |
| 压缩包里混入旧版 | 打包后复核 | 打包后才生成缓存文件 | 打开压缩包逐项清理再发 |
| 对方打不开或名字被截断 | 长度与字符集 | 名字过长或含空格中文 | 缩短代码字段，改用 ASCII 与下划线 |

排查顺序建议固定为：接收方模板、字段顺序、版本号、日期、状态、技术信息、压缩包内容、长度与字符集。先在文件管理器里按名字排序，看它是否已经回答了四个基本问题。

## 练习与验收标准

练习一：为一个多乐章、多声部工程写出字段顺序，并导出三份分轨。验收标准是你能否让同一乐章的文件排在一起，并说明每个字段的含义。

练习二：把一组 final 系列文件改成 v 加两位数字，并写出变更说明。验收标准是你能否从名字判断修改顺序，而不打开音频。

练习三：打包一次交付并打开压缩包复核。验收标准是你能否排除缓存文件、缩略图与旧版，并确认技术信息在名字或清单里。

练习四：让陌生人只看文件名回答哪首、哪段、哪一版、什么性质。验收标准是四个问题都能答出；答不出就改命名再测。

完成这些后，你应该能让文件名在交接中真正代替口头解释。做不到时，回到字段顺序重新统一整批。

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:bus]]、[[glossary:isrc]]、[[glossary:daw]]。
:::

::: en

```image
{"src":"assets/images/prod-file-naming-convention-en.svg","alt":"文件命名规范的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for File Naming Conventions: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

This assumes you have exported stems or a mix, know that a delivery must distinguish song, part, version and date, and can open a folder and check how filenames sort. You do not need the full field set of a distribution metadata standard first, but you should understand that once a package is sent, the filename is mostly all the receiver can see. By the end you should answer four questions: why a filename is the metadata that survives every transfer; why field order decides sort order; why version and status must be separate; and what same-name-different-content causes. More importantly, you should write one naming rule that runs through a multi-part, multi-movement session and check it item by item before handoff. The field order and forms here are starting points; follow the receiver's template when one exists.

## After delivery, only the filename remains

Track names, bus names and notes inside the session rarely reach the other studio. The filename is what travels through the whole chain. A convention is not about tidiness; it lets a stranger tell which song, section, version and group a file belongs to without opening anything.

In a real handoff, the receiver may get mixes, stems, reference bounces and several old versions at once. The session may not be included, and even if it is, it may not open in the same software. The filename becomes the only reliable index. It must answer four questions: which song, which section or group, which version, and what kind of file. If all of that requires listening to each file, handoff turns into guesswork and every wrong guess can let post production decide on the wrong version. A naming convention solves those four questions; it is not about making a folder look tidy.

## Field order is sort order

| Order | Field | Form | Example |
|---|---|---|---|
| 1 | Project or song code | Short, unique, no spaces | PRJ07 |
| 2 | Content | Section or instrument group | CH02_DRUMS |
| 3 | Version | From v01, two digits | v03 |
| 4 | Date | YYYYMMDD | 20261031 |
| 5 | Status | MIX, STM, MST, REF | MIX |
| 6 | Technical tag | Optional rate and depth | 48k24b |

Put the version before the date and every version of one section sorts together; put the date first and the batch sorts by time. Either works if the whole batch agrees. Spaces, Chinese characters, brackets and hash marks get replaced or truncated across systems, so use underscores or hyphens and plain ASCII letters and digits.

The order in the table is a starting point, not a format to copy blindly. What matters is that one batch uses one order; otherwise sorting mixes fields with different meanings. Keep the project code short and unique, and do not mix song names and client names in one batch. Use a fixed form for content by section or instrument group so stems cluster together. Start versions at v01 with two digits so v10 sorts after v09. Use YYYYMMDD so dictionary order equals time order. Status uses fixed abbreviations for mix, stems, master and reference. Fields are not the more the better: extra fields only lengthen names and invite truncation. Across systems, spaces, Chinese characters, brackets and hash marks may be replaced or cut, so underscores, hyphens and ASCII letters and digits are safest.

## Version numbers and status are different things

v01 and v02 count revisions; MIX, STM and MST describe what the file is. One cannot stand in for the other. "Final" is not a version, and within three months there will be final2 and final_final. Number with v, keep the old versions, and put only the current one plus a change note in the package you send. Mark client reference bounces as REF so they never sit beside a real mix.

Keep the two axes separate and the question of which version of final disappears. A version number counts changes; a status says what the file is. They vary independently: a MIX can go from v01 to v07, and an STM can start again at v01. Final is dangerous because it has no next step: after a revision you can only add a digit or a word, and three months later there is final2 and final_final with no way to tell the order from the name. Use v with two digits, keep old versions for traceability, and put only the current version plus a change note in the delivery package. Mark client bounces as REF so reference files never sit beside real mixes. Write this division into the team agreement instead of leaving it to each person's interpretation.

## Checks before handoff

- Field order, separators and capitalisation agree across the batch
- Version numbers run without gaps or repeats
- The date is the export date, not the session creation date
- Sample rate, bit depth and channel count appear in the name or the accompanying list
- No system cache files, thumbnails or old versions inside the archive
- Names fit the receiver's length limit and paths stay shallow

This list is a starting point that can be extended for the destination. The first item breaks easily in teamwork: one person uses underscores and another hyphens, and sorting splits into two piles. The second needs a count before export: a gap means a version was dropped and a repeat means someone overwrote an older file. The third matters because the session creation date does not change with this export and would sort an old version into the newest position. The fourth allows technical data in either the name or the list, as long as one batch uses one method. The fifth needs a second look after packaging, since cache files and thumbnails are often created during export. The sixth depends on the receiver's system: deep paths or long names can be truncated on some platforms, so shorten the code field rather than exceeding the limit.

## What naming cannot fix

A filename does not supply missing metadata or replace a delivery sheet; ISRCs, rights and contacts still travel separately. If the receiver has a fixed template, follow it first and argue about standardisation later. The dangerous case is files that look alike: same name with different content, or the same content under different names, either of which lets post make decisions on the wrong version.

Draw the boundary clearly. A name can tell which song, section, version and kind of file, but not rights ownership, ISRC, contact details or licensing scope; those need a separate sheet. When the receiver has a template, the template outranks your internal rule: deliver as asked, then discuss standardisation internally. The worst case is files that look alike. Same name with different content makes the receiver believe the file in hand is current; the same content under different names makes one result look like two versions. Both lead to decisions on the wrong version, often discovered only after the receiver reports back. Naming is cheap insurance, not a complete metadata system, and that belongs in the delivery note as well. A row of identical hits is a prompt to think: if every version were called final, how would you find take three?

## Executable steps

First, ask the receiver whether there is a fixed template, field order, length limit and required technical information; follow the template when one exists. Second, fix the field order and separator for this batch and write the rules for each field, keeping the project code short, unique and free of spaces. Third, fill each filename with song code, content, version, export date, status and optional technical tag, checking each against the rules. Fourth, before export, check that version numbers run without gaps or repeats and that dates are export dates rather than session creation dates. Fifth, after packaging, open the archive and check for cache files, thumbnails and old versions. Sixth, attach a sheet with rights, ISRCs, contacts and a change note; do not push those into filenames. Seventh, ask a second person to name the song, section, version and file type from the filename alone; if they cannot, change the name instead of explaining it verbally.

## Concrete cases

The four library entries are works with many parts or movements, suited to practising one rule across many files; they are not naming templates themselves.

For the Radetzky March entry: many parts make same-name-different-version the likely error. Fix a short project code, give each part a fixed content field, and start versions at v01 with two digits; sort by filename before delivery and check that versions of one part sit together.

For the symphony entry: many movements require movement and part numbering to avoid mismatches. Put the movement number in the content field and keep its order relative to the part field consistent; sorting should group by movement first and part second, and if it does not, change field order rather than adding notes.

For the layered score entry: many timbres make function names easier to find than source names. Use functional words such as drums, bass and bed as the content field and put source details in the accompanying list; the name then points to a functional slot even when the source changes.

For The Spring entry: the tidy ensemble suits one field set across all stems. Give every stem the same order and separators, then ask a stranger to name the section and part from three random files; if they cannot, unify the form and export again.

## Failure cases and checks

| What you see | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Versions scattered after sorting | Field order | Date before version or inconsistent order | Unify order so one section's versions group together |
| final2 and final_final appear | Version form | Final used as a version | Switch to v with two digits and keep old versions |
| Same name, different content | Content and version fields | Export overwrote an older file | Add version numbers per rule and restore traceability |
| Same content, different names | Consistency | Different people used different separators | Unify separators and capitals and re-export |
| Newest version not sorted first | Date field | Session creation date used | Use export date and re-check the sort |
| Technical data does not match | Technical tag or list | Rate and depth incomplete | Complete them in the name or the list and verify |
| Old versions in the archive | Post-package check | Cache created during packaging | Open the archive and clear it before sending |
| Receiver cannot open or names truncated | Length and character set | Long names or spaces and Chinese characters | Shorten the code field and use ASCII with underscores |

Keep the order fixed: receiver template, field order, version, date, status, technical information, archive contents, length and character set. Sort by filename first and see whether it already answers the four basic questions.

## Exercises and acceptance

Exercise one: write a field order for a multi-movement, multi-part session and export three stems. You pass when files of one movement sort together and you can explain every field.

Exercise two: convert a set of final files to v with two digits and write a change note. You pass when you can tell the revision order from names without opening audio.

Exercise three: package a delivery and open the archive to check it. You pass when you remove cache files, thumbnails and old versions and confirm technical data in the name or the list.

Exercise four: ask a stranger to name the song, section, version and kind of file from names alone. You pass when all four answers are correct; otherwise rename and test again.

After these, your filenames should replace verbal explanation during handoff. If not, go back to field order and unify the whole batch.

## Related entries

See also: [[glossary:stems]], [[glossary:bus]], [[glossary:isrc]], [[glossary:daw]].
:::
