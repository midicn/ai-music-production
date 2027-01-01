---
id: bit-depth-delivery
site: prod
cat: B5
order: 380
title: 交付位深
title_en: Delivery Bit Depth
summary: 位深由接收方决定，抖动只在最后一次降位时加。
summary_en: Delivery depth follows the receiver, and dither belongs only on the final reduction.
level: standard
tags: [位深, 交付, 抖动, 母带]
tags_en: [bit depth, delivery, dither, mastering]
alias: [交付位深, 导出位深, 24 位交付, bit depth delivery]
links:
  - "[[glossary:bit-depth]]"
  - "[[glossary:dither]]"
  - "[[glossary:noise-floor]]"
  - "[[glossary:true-peak]]"
instances:
  - atepp-000195 | 钢琴弱奏素材，可另制16位导出并测量结果（C1） | Quiet-piano material for a separate 16-bit export and measurement (C1)
  - giantmidi-003263 | 和弦尾音的参照，不包含加/不加抖动的两个版本（C1） | A chord-tail reference without dithered and undithered versions (C1)
  - musicnet-000265 | 室内乐声部参照，不能据此决定交付所需位深（C1） | Chamber-music parts that do not determine required delivery depth (C1)
sources:
  - "https://downloads.izotope.com/docs/rx6/39-dither/index.html"
  - Audio Engineering Society, AES3-2009，数字音频接口的字长与传输规定（标准）
  - Ken C. Pohlmann, Principles of Digital Audio，量化、抖动与噪声整形（教材）
  - BBC 交付技术规范，音频交付文件的位深与文件形态要求（机构规范）
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
交付位深是个容易凭直觉做错的选择：既然 24 位比 16 位高，交 24 位总不会错吧？答案取决于接收方要什么。把位深当成音质档位往上堆，既可能不符合规范，也可能把降位与抖动的责任推给下游。

## 读者前提与学习目标

读这一条前，应已知道位深描述每个样点的幅度精度，也明白把 16 位材料转成 24 位不会凭空恢复细节。不必亲手设计抖动算法，但要能分清原始素材位深、内部运算格式和最终交付格式。读完应能做到：按书面要求确定交付格式；说明抖动为什么只放在最后一次降位；在导出后核对文件属性、真峰值和头尾。相关术语可回查 [[glossary:bit-depth]]、[[glossary:dither]]、[[glossary:noise-floor]] 与 [[glossary:true-peak]]。

## 位深不是音量档位

未处理的16位整数 PCM 转存24位时，不会恢复原录音细节；但后续增益或混音运算可以产生需要更高精度保存的结果。应区分原始素材位深、内部运算格式和最终交付格式。

这三种格式各自回答不同问题：源素材位深是史实，内部运算格式决定处理过程的精度余量，交付格式是接收方的要求。把它们混成一件事，就会出现把升位当修复、或者用最终有损文件当母版的错误。内部用高精度运算是合理的，因为多次增益和混音会累积误差；但高精度不等于交付也用高精度，交付要按规范走。

## 接收方决定交什么

| 用途 | 先核对的要求 | 输出检查 |
|---|---|---|
| 音乐发行 | 发行方接受的PCM格式、位深与采样率 | 文件属性、真峰值、完整头尾 |
| CD母版 | 16位、44.1 kHz及制作方格式要求 | 最终量化与抖动、曲目衔接 |
| 影视/广播 | 项目指定的采样率、位深和响度规范 | 通道布局、时间起点、响度报告 |
| 工程交换/分轨 | 双方支持的整数或浮点格式 | 等长、同起点、命名与素材完整性 |

表里的位深不是音质排名。接收方要 16 位，就交 16 位；交 24 位让对方自己转，等于把降位与抖动的责任推给下游。

这张表要当核对清单用，而不是当推荐排序读。音乐发行和影视广播的差别不只在位深，还在通道布局、时间起点和响度报告，漏掉任何一项都可能被退回。工程交换的关键是等长、同起点和命名一致，否则对方导入后素材对不上。把要求写成书面清单再导出，比凭记忆操作可靠得多。

## 抖动只加在最后一次降位

抖动用于控制重新量化的失真，通常放在最终定点量化处；不能把24位一概列为“禁止抖动”。24位的量化误差往往低于素材本底，是否使用以及噪声整形强度应按处理器说明与交付要求决定。若之后还要改增益或限幅，应保留高精度母版，完成修改后重新生成最终交付，而不是认为旧抖动能保护后续任意处理。

抖动的用途是打破量化误差与信号的相关性，让失真变成较不刺耳的低电平噪声。它解决的是重新量化带来的失真，不是音质 enhancer。24 位下量化误差常低于素材本底，所以是否加、加多少要按处理器说明和交付要求来，不要一概禁止也不要一概添加。最重要的纪律是：加过抖动的文件不是母版；之后还要改增益或限幅，就从高精度母版重做交付，旧抖动不会保护后续任意处理。

```image
{"src":"assets/images/prod-bit-depth-delivery.svg","alt":"交付位深的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Delivery Bit Depth: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 拿到接收方的书面格式要求，逐项记录位深、采样率、通道和响度规范。
2. 保存高精度母版，记录最终量化与抖动的设置。
3. 按规范导出一份交付文件，不附加母版不需要的处理。
4. 导出后核对文件属性、头尾、声道、峰值与真峰值。
5. 在文件名和清单里注明采样率、位深与版本。
6. 若要求变更，回到母版重新导出，不在交付文件上直接改。

## 导出前的五项核对

- 按书面要求确定格式，不用文件体积判断音质
- 保存高精度母版，记录最终量化和抖动设置
- 导出后核对文件属性、头尾、声道和峰值
- 不重复添加不必要的抖动
- 文件名和清单注明采样率、位深与版本

这五项是操作清单，不是理论要点：每一项都能在交付前用几分钟完成，却能在出问题时省下大量返工。文件体积常被误用为音质指标，实际上它与编码方式和位深都有关，单独看说明不了问题。记录抖动设置的目的是让下一次导出可复现，而不是靠回忆。

## 具体案例

atepp-000195 是钢琴弱奏素材，适合另制 16 位导出并测量结果：弱奏最容易暴露重新量化的失真，用它检验抖动设置是否合适，比用响亮素材更敏感，可按 ID 检索核对。

giantmidi-003263 是和弦尾音的参照，本身不包含加或不加抖动的两个版本，所以不能拿它宣称抖动有效；它的用途是作为听音材料，检验尾音在导出后是否自然。musicnet-000265 是室内乐声部参照，不能据此决定交付所需位深——声部素材不携带交付要求，要求只来自接收方。三条素材都真实存在，都只能当测试材料，不能替代规范。

## 会坏在哪

容易出错的是把升位深当作修复信息、只留最终有损文件、忘记记录抖动设置，或在交付文件上继续修改却不重新检查。加过抖动不等于噪声必然随音乐起伏；噪声调制、量化误差与编码伪影需要分别检查。

最隐蔽的错误是在交付文件上继续微调，然后直接发出，结果文件带着两次量化且抖动设置不明。另一个误区是把噪声随音乐起伏一律归咎于抖动，其实噪声调制、量化误差和有损编码伪影各有机制，要分别排查。把母版与交付文件分开存放、命名清楚，能挡住大部分这类事故。

下面这段弱奏素材用来选测试片段，交付位深仍应按规范确定；这里没有 16/24 位开关，也没有抖动对照。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["E4","G4","B4","E5"],"label":"交付前的弱奏参照","label_en":"Quiet-passage delivery reference","hint":"弱奏可帮助选择测试片段，交付位深仍应按规范确定。这里没有16/24位开关，也没有抖动对照。","hint_en":"Quiet passages can help choose test material; delivery depth follows the specification. There is no 16/24-bit switch or dither comparison here."}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 把16位转24位后以为细节变多 | 源素材位深是否未变 | 承认无恢复，别把它当修复 |
| 交付文件被接收方退回 | 位深、采样率、通道、响度是否合规范 | 按书面要求重导，逐项核对 |
| 弱奏处量化失真明显 | 抖动设置、是否最后一次降位 | 从母版重导，在最终量化处加抖动 |
| 抖动加了两次 | 处理链里是否重复插入 | 只保留最终一次，重导 |
| 导出后改了增益却直接发旧文件 | 是否回到母版重做 | 从高精度母版重新生成交付 |
| 噪声随音乐起伏被一律归因于抖动 | 噪声调制、编码伪影是否排查 | 分开检查三类机制 |

## 练习与验收标准

做三个练习。第一，取一段钢琴弱奏，导出 16 位两份，一份不加抖动一份按处理器说明加抖动，匹配电平后比较尾音，记录能否可靠分辨。第二，按一份虚构的交付清单逐项导出，再用文件属性和峰值检查核对每一条。第三，故意在交付文件上改一次增益再导出，观察量化被重复的次数，然后从母版重做一遍。

验收标准是：能说清位深、采样率、抖动分别由谁决定；能在拿到交付要求时列出必须核对的清单；能解释为什么加过抖动的文件不能当母版继续使用。做到这三点，交付就从凭经验点导出变成了按规范执行。
:::

::: en
Delivery depth is a choice that intuition often gets wrong: since 24 bits is more than 16, sending 24 must be safe, surely? The answer depends on what the receiver asks for. Stacking depth as if it were a quality grade can both miss the specification and push the reduction and dither downstream.

```image
{"src":"assets/images/prod-bit-depth-delivery-en.svg","alt":"交付位深的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Delivery Bit Depth: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that depth describes the amplitude precision of each sample, and that converting 16-bit material to 24 bits restores no detail. You need not design a dither algorithm, but you should separate source depth, internal processing format and final delivery format. By the end you should be able to: set the delivery format from a written requirement; explain why dither belongs only on the final reduction; and check properties, true peak and boundaries after export. Revisit [[glossary:bit-depth]], [[glossary:dither]], [[glossary:noise-floor]] and [[glossary:true-peak]] for terminology.

## Bit depth is not a volume setting

Converting unprocessed 16-bit integer PCM to 24 bits does not restore recording detail. Later gain or mixing can nevertheless produce results worth saving at higher precision. Distinguish source depth, internal processing format and final delivery format.

The three formats answer different questions: source depth is a fact about the material, internal format provides precision margin during processing, and delivery format is what the receiver requires. Conflating them produces the familiar mistakes of treating upconverted depth as restoration or a final lossy file as a master. Working at high internal precision is reasonable because gain and mixing accumulate error; high internal precision does not mean high delivery depth, which follows the specification.

## The receiver decides

| Use | Confirm first | Check output |
|---|---|---|
| Music distribution | Accepted PCM format, depth and rate | Properties, true peak and complete boundaries |
| CD master | 16-bit/44.1 kHz and authoring requirements | Final quantisation, dither and transitions |
| Film/broadcast | Project rate, depth and loudness specification | Channels, time origin and loudness report |
| Session/stem exchange | Mutually supported integer or float format | Length, start, naming and complete media |

The table is not a ranking of sound quality. If the receiver asks for 16 bits, send 16 bits; sending 24 and letting them convert pushes the reduction and the dither downstream.

Use this table as a checklist, not a recommendation ladder. Music distribution and film broadcast differ not only in depth but also in channel layout, time origin and loudness reporting, and missing any item can get a delivery rejected. Session exchange hinges on equal length, shared start and consistent naming, or the material will not line up at the other end. Turning the requirements into a written checklist before export is far more reliable than working from memory.

## Dither once, on the last reduction

Dither controls requantisation distortion, normally at final fixed-point quantisation; it is not universally forbidden at 24 bits. Error at 24 bits often lies below source noise, so follow processor documentation and delivery requirements for dither and shaping. Keep a high-precision master if gain or limiting will change, then regenerate final delivery rather than treating earlier dither as protection for arbitrary later processing.

Dither breaks the correlation between quantisation error and signal, turning distortion into less objectionable low-level noise. It addresses requantisation distortion, not general sound improvement. At 24 bits the error often sits below the source noise floor, so whether and how much to add follows the processor's documentation and the delivery spec — neither blanket bans nor blanket additions. The key discipline: a dithered file is not a master; if gain or limiting will change, regenerate delivery from the high-precision master, since old dither cannot protect later arbitrary processing.

## Actionable steps

1. Obtain the receiver's written format requirements and log depth, rate, channels and loudness.
2. Keep a high-precision master and record the final quantisation and dither settings.
3. Export one delivery file to spec, with no processing the master does not need.
4. After export, check properties, boundaries, channels, peak and true peak.
5. Label rate, depth and version in the filename and inventory.
6. If requirements change, re-export from the master; never edit the delivery file directly.

## Five checks before export

- Follow written format requirements rather than file size as a quality ranking
- Keep a high-precision master and log final quantisation and dither
- Check file properties, boundaries, channels and peaks after export
- Avoid unnecessary repeated dither
- Label rate, depth and version in filenames and inventories

These five are an operating checklist, not theory: each takes a few minutes before delivery and saves extensive rework when something goes wrong. File size is often mistaken for a quality measure, yet it depends on coding and depth, neither of which alone explains anything. Logging dither settings makes the next export reproducible instead of a matter of memory.

## Concrete cases

atepp-000195 is quiet-piano material, suitable for a separate 16-bit export and measurement: quiet passages expose requantisation distortion most readily, making this more sensitive than loud material for judging dither settings. It can be checked by ID.

giantmidi-003263 is a chord-tail reference containing no dithered and undithered versions, so it cannot prove dither works; its use is as listening material to check whether tails remain natural after export. musicnet-000265 is a chamber-music part reference and cannot determine required delivery depth — parts carry no delivery requirements, which come only from the receiver. All three are real entries, usable as test material but not as substitutes for a specification.

## Where it breaks

Common errors include treating increased depth as restored information, keeping only a final lossy file, losing dither settings, or editing delivery files without rechecking. Dither does not inherently make noise pump with the music; noise modulation, quantisation error and codec artifacts are separate issues.

The sneakiest error is tweaking a delivery file and sending it as is, leaving two quantisations and unclear dither behind. Another mistake blames dither for every case of noise pumping, when noise modulation, quantisation error and lossy coding artifacts each have their own mechanism. Keeping masters and delivery files separate with clear names prevents most of these accidents.

The quiet passage referenced above helps choose test material; delivery depth still follows the specification. There is no 16/24-bit switch and no dither comparison here.

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| 16-to-24 conversion mistaken for more detail | Whether source depth stayed the same | Accept no restoration; stop calling it a fix |
| Delivery rejected by receiver | Depth, rate, channels, loudness against spec | Re-export to the written requirements, check each |
| Audible quantisation distortion in quiet passages | Dither settings, whether on the final reduction | Re-export from master with dither at final quantisation |
| Dither added twice | Whether the plug-in appears twice in the chain | Keep only the final instance, re-export |
| Gain changed after export but old file sent | Whether you returned to the master | Regenerate delivery from the high-precision master |
| Pumping noise blamed entirely on dither | Noise modulation and codec artifacts checked? | Examine the three mechanisms separately |

## Exercises and acceptance criteria

Run three exercises. First, export a quiet piano passage at 16 bits twice, one without dither and one with dither per the processor's instructions, compare at matched level and record whether you can reliably tell them apart. Second, export against a sample delivery checklist and verify each item with file properties and peak readings. Third, deliberately change the gain on a delivery file and re-export, observe how many quantisations occur, then redo it from the master.

The acceptance criteria are these: you can say who decides depth, sample rate and dither respectively; you can produce a checklist of items to verify when a delivery requirement arrives; and you can explain why a dithered file cannot serve as a continuing master. Reach that point and delivery turns from experienced clicking into specification-driven work.
:::
