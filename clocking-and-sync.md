---
id: clocking-and-sync
site: prod
cat: A4
title: 时钟与同步
title_en: Clocking and Sync
summary: 多台数字设备各自计时就会错位，全场只跟一个主时钟
summary_en: Digital devices that keep their own time will drift apart. One master clock, everyone else follows.
level: core
tags: [录音, 时钟, 同步]
tags_en: [recording, clock, sync]
alias: [字时钟, 主时钟, 时钟同步, 时钟漂移, word clock, clock sync, jitter]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:latency]]"
  - "[[instrument:organ]]"
instances:
  - mutopia-000180 | 持续音的音乐参照，不包含设备失锁或时钟抖动记录 | Sustained musical notes without a device lock-loss or clock-jitter recording
  - groove-000775 | 鼓组节拍参照，不能据此判断数字接口同步 | Drum-beat reference that does not establish digital-interface synchronisation
  - m21-000030 | 多声部同时进入的谱面参照，不是独立设备时钟的测量 | A scored entry of multiple voices, not a measurement of independent device clocks
sources:
  - "https://archiv.rme-audio.de/old/english/download/wcm_e.pdf"
  - Watkinson, The Art of Digital Audio, clocking and interfacing chapters
  - AES Convention paper on word clock distribution and jitter
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要至少两台通过数字接口相连的设备，能看到它们的锁定指示与采样率设置，并能录一段持续信号后回放检查；不需要测量仪器或昂贵的独立时钟，但要能逐根检查线缆和每台设备的同步源。读完应当会做四件事：说清 Word Clock、MIDI Clock 与 MTC 各管什么；为一个同步域指定唯一主时钟并让其余设备跟随；按锁定指示、采样率和错误记录而不是主观音质判断同步状态；在出现爆音或失锁时沿信号链逐段排查。下面的拓扑规则是起点，不是保证音质的承诺，先把这条立住，后面才不会把时钟问题当成音色问题。

## 问题

直接交换数字音频的设备需要兼容的采样率和同步关系，否则可能发生样点丢失、重复、爆音或失锁。通常在一个同步域内选一台主时钟，其余设备跟随；带异步采样率转换的接口可以连接不同的时钟域。问题之所以难查，是因为它看起来像别的东西：一次丢锁会听成一次爆音，重复样点会听成轻微的失真，持续漂移会让两条本来对齐的轨慢慢错开。把这些现象都归到"时钟不好"同样不对，先确认有没有失锁记录，再谈音质。一个同步域只能有一个主时钟，两个设备都认为自己主时，数字流就会互相打架；跨时钟域则要靠采样率转换，而不是硬把两台设备塞进同一个域。

## 信号链

主时钟可以是转换器、声卡或独立时钟，经字时钟、ADAT 或嵌入的数字流分发。每台从设备锁定之后，采样点才落在同一张时间网格上。分发方式决定排查路径：走字时钟就查那根同轴线与终结电阻，走 ADAT 就查光纤与接口设置，走嵌入流就查主设备本身的设置。锁定不是一次性的动作，设备重启、线缆松动或采样率切换后都可能重新失锁；所以每次开录前都要看一眼指示。把信号链画成一张图，标清哪台是主、哪台跟随、经什么介质分发，排查时沿着图逐段走，比凭印象换线有效得多。

## 摆位与参数

选一台最稳定的设备做主时钟，其余设为外部同步。全场采样率必须一致，48 kHz 工程里不要留 44.1 kHz 设备。时钟线尽量短，避免过长的菊花链；等锁定指示灯稳定再开录。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q","bpm":120,"label":"规则节拍","label_en":"Regular pulse","hint":"这里只演示规则节拍，不改变设备的字时钟或模拟失锁。时钟同步应查看实际设备的锁定状态。","hint_en":"This demonstrates a regular pulse, not Word Clock changes or loss of lock. Check actual device lock status for sample-clock synchronisation."}
```

这些是拓扑起点，不是音质保证。一台设备做主，意味着它的采样率决定整个同步域；其余设备设为外部同步后，自己的晶振不再决定采样时刻。时钟线短、菊花链短，是为了减少反射与累积延迟；长链上越靠后的设备越容易先失锁。48 kHz 工程里混进 44.1 kHz 设备通常直接报采样率不符，少数接口会做转换，但那已经属于跨时钟域，不能当成同一条链。等锁定指示稳定再录，是因为锁定过程本身需要时间；在指示灯闪烁时开录，前几秒素材可能不可用。

```image
{"src":"assets/images/prod-clocking-and-sync.svg","alt":"时钟与同步的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Clocking and Sync: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把同步设置写成固定流程。第一步，画出拓扑图：列出所有数字设备、连接介质和当前采样率，标出哪台是主、哪些跟随。第二步，选主时钟：挑一台最稳定的设备，通常是接口或转换器，而不是随便一台外接设备；把它的采样率设为工程值。第三步，把其余设备设为外部同步，确认同步源指向主设备分发出来的那一路；不要在两台设备上同时开主。第四步，统一采样率：把整个同步域设到同一数值，48 kHz 工程里不留 44.1 kHz 设备；确需混用时按设备说明启用采样率转换。第五步，检查物理连接：时钟线尽量短，避免过长菊花链，接线端子与终结方式按设备说明设置。第六步，等锁定指示稳定，记录采样率与错误计数，再开录。第七步，录一段持续信号并回放，检查是否丢锁、出现不连续样点或爆音；发现异常沿拓扑图逐段排查，而不是凭高频或低频的主观印象下结论。

## 具体案例

库里的三条都是可核查的音乐参照，但都不包含同步测量记录。持续音那条适合练"先录后查"：用设备在同样拓扑下录一段长音，边录边看锁定指示，回放时逐秒听有没有突然的爆音；这条参照本身不含设备失锁或抖动记录，所以它只提供可演奏的材料。鼓组节拍那条不能用来判断数字接口同步：拿它当节拍素材，在自己的系统里录一遍，比较录音里的鼓点是否出现不规则的微小时长变化，判断依据是设备的错误记录而不是谱面。多声部同时进入那条不是独立设备时钟的测量：用谱面安排同时进入的声部，录下来后检查各轨起点是否仍然对齐；如果逐渐错开，先查同步源设置，再查线材。这些参照只能说明音乐内容，不能替你判断设备是否锁定。

## 听什么

先看设备的 Sync/Lock 指示、采样率和数字输入错误记录，再沿信号链逐段排查。持续录一段音频，检查是否丢锁、出现不连续样点或爆音；不要只凭"高频发毛"或"低频松散"判断时钟优劣。普通 MIDI 试听不会改变音频接口的物理时钟，也不能模拟这类故障。锁定之后仍要听：在录音里找那些没有理由出现的瞬态，把那一段单独循环，看它是否对应某次设备的指示变化。错误记录比耳朵更早发现问题，养成开录前后各看一次的习惯。若只听到音质变化却查不到错误记录，问题更可能在处理链或摆位，而不是时钟；这也是为什么这条不写"高频发毛就是时钟差"这种永久承诺。

## 失败案例与排查

下面几种情形是同步设置常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 录音里出现零星爆音 | 某台设备一度失锁 | 查看错误记录，沿拓扑图逐段查同步源 |
| 两条轨逐渐错开 | 采样率不一致或各自计时 | 确认全场同一采样率、只有一个主时钟 |
| 锁定指示灯闪烁 | 线缆过长或终结不当 | 缩短时钟线，按说明检查终结方式 |
| 48 kHz 工程里有设备报错 | 混入了 44.1 kHz 设备 | 统一采样率，或按说明启用采样率转换 |
| 换了好时钟音质没变 | 原问题不在时钟 | 先查拓扑、终结与锁定设置，再谈设备 |
| 用 MIDI 试听判断时钟 | MIDI 不改变接口物理时钟 | 改看设备锁定状态与音频错误记录 |
| 长录音末尾开始不稳 | 菊花链累积延迟 | 改成星形分发或缩短链路 |
| 只在重启后出错 | 开录时锁定尚未稳定 | 等指示稳定后再录，并记下错误计数 |

## 常见误解

Word Clock 管采样同步，MIDI Clock 管节拍，MTC 管时间位置，三者不可混称。外接昂贵时钟不保证改善音质，先保证拓扑、终端和锁定设置正确。带采样率转换的数字输入应按设备说明设置，不能强套单一主从规则。还需要补两条：锁定指示稳定只是开录条件，不是音质保证；音质上的主观描述不能替代错误记录，找到记录再谈原因。把这些分清，时钟才不会被当成玄学。

## 练习与验收标准

验收看动作，不看说法。第一，能说出 Word Clock、MIDI Clock、MTC 各自负责什么。第二，能为一个同步域画出拓扑图并指定唯一主时钟。第三，能把全场采样率统一，并解释为什么 48 kHz 工程不留 44.1 kHz 设备。第四，能在开录前检查锁定指示、采样率与错误记录。第五，能用持续录音排查丢锁与不连续样点，而不是凭主观音质判断。第六，能在表格八种症状里认出至少三种并给出动作。六项里独立做到五项，就可以把这套流程用到自己的系统；做不到的回到对应那一节。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:latency]]、[[instrument:organ]]。
:::

::: en

```image
{"src":"assets/images/prod-clocking-and-sync-en.svg","alt":"时钟与同步的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Clocking and Sync: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need at least two devices linked by a digital interface, access to their lock indicators and sample-rate settings, and the ability to record and replay a sustained signal; no measurement gear or expensive dedicated clock is required, but you must be able to trace each cable and each device's sync source. By the end you should be able to say what Word Clock, MIDI Clock and MTC each carry; give one sync domain a single master and set the rest to follow; judge sync state from lock indicators, sample rates and error logs rather than from subjective tone; and troubleshoot clicks or lost lock along the signal chain. The topology rules below are starting points, not promises of better sound — fix that idea first or clocking will keep being confused with tone.

## The problem

Devices exchanging digital audio need compatible sample rates and synchronisation. Otherwise samples may be lost or repeated, causing clicks or loss of lock. A typical synchronisation domain has one master and followers; an asynchronous sample-rate converter can bridge different clock domains. The problem is hard to trace because it looks like something else: a lost lock sounds like a click, repeated samples like mild distortion, and slow drift makes two aligned tracks part company. Blaming everything on bad clocking is just as wrong — check for a loss-of-lock log before discussing tone. One domain can have only one master; two devices both claiming that role make the digital streams fight. Crossing domains calls for sample-rate conversion, not forcing both devices into one chain.

## Signal chain

The master can be a converter, an interface or a dedicated clock, distributed over word clock, ADAT or an embedded digital stream. Once each slave locks, its samples fall on the same time grid. The distribution method decides the troubleshooting path: word clock means the coax and termination, ADAT means the optical cable and interface settings, an embedded stream means the master's own settings. Locking is not a one-time event — a restart, a loose cable or a sample-rate change can release it, so check the indicator before every take. Draw the chain as a diagram showing which device is master, which follow and over what medium; tracing the diagram is far more effective than swapping cables from memory.

## Placement and settings

Choose the most stable device as master and set the rest to external sync. Every device must run the same rate; do not leave a 44.1 kHz unit in a 48 kHz session. Keep clock cables short, avoid long daisy chains, and wait for lock before recording.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q","bpm":120,"label":"Regular pulse","label_en":"Regular pulse","hint":"This demonstrates a regular pulse, not Word Clock changes or loss of lock. Check actual device lock status for sample-clock synchronisation.","hint_en":"This demonstrates a regular pulse, not Word Clock changes or loss of lock. Check actual device lock status for sample-clock synchronisation."}
```

These are topology starting points, not sound-quality guarantees. One master means its sample rate sets the domain; once followers are set to external sync, their own oscillators no longer decide when samples occur. Short cables and short chains reduce reflections and accumulated delay; in a long chain the last device tends to lose lock first. A 44.1 kHz device in a 48 kHz session usually reports a rate mismatch, and a few interfaces will convert — but that is already a cross-domain case, not one chain. Wait for lock because the process itself takes time; recording while the light flashes can make the first seconds unusable.

## Executable steps

Make sync setup a fixed routine. First, draw the topology: list every digital device, the connection medium and current sample rate, and mark which one is master and which follow. Second, choose the master — the most stable device, usually an interface or converter, not an arbitrary external box — and set it to the session rate. Third, set the rest to external sync with their source pointing to the path distributed by the master; never let two devices both claim master. Fourth, unify sample rates across the domain; do not leave a 44.1 kHz unit in a 48 kHz session, and if mixing is unavoidable follow the manual for sample-rate conversion. Fifth, check the physical layer: keep clock cables short, avoid long daisy chains, and set connectors and termination as the manual specifies. Sixth, wait for the lock indicator to settle, record the sample rate and error counts, then start. Seventh, record a sustained signal and play it back, listening for lost lock, discontinuities or clicks; if something is wrong, trace the diagram section by section instead of trusting impressions about highs or lows.

## Concrete cases

The three references in the library are checkable musical material, none of them a sync measurement. The sustained-note reference is for the record-then-check routine: with your own topology, record a long note while watching the lock indicator, then listen second by second for unexplained clicks; the reference itself contains no loss-of-lock or jitter record, so it only supplies something to play. The drum-beat reference cannot establish digital-interface synchronisation: use it as a timing source in your own system and listen for irregular micro-variations in the recorded hits, judging from the device's error log rather than from notation. The scored entry of multiple voices is not a measurement of independent device clocks: stage a simultaneous entry, record it and check whether the tracks still start together; if they drift apart, check the sync source before the cables. These references describe music only; they cannot tell you whether your devices are locked.

## What to listen for

Check Sync/Lock indicators, sample rate and digital-input error reports before listening impressions. Record a sustained signal and inspect for lock loss, discontinuities or clicks. Descriptions such as gritty highs or loose bass do not identify a clock fault by themselves. Ordinary MIDI playback neither changes an interface's physical clock nor simulates these faults. After locking, still listen: find transients with no musical reason, loop the passage and see whether it matches a change in the device indicators. Error logs notice trouble earlier than the ear, so check them both before and after a take. If you hear a tonal change but find no error log, the fault is more likely in processing or placement — which is why this page avoids any claim that gritty highs prove a bad clock.

## Failure cases and troubleshooting

These are common detours in sync setup. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Isolated clicks in a recording | A device lost lock briefly | Read the error log and trace the sync source section by section |
| Two tracks drift gradually apart | Rate mismatch or independent timing | Confirm one rate and a single master for the domain |
| Lock indicator flickers | Cable too long or termination wrong | Shorten the clock cable and check termination per the manual |
| A device errors in a 48 kHz session | A 44.1 kHz unit is still connected | Unify rates, or enable conversion as the manual describes |
| A pricier clock changed nothing | The fault was not the clock | Check topology, termination and lock settings first |
| MIDI audition used to judge clocking | MIDI does not change an interface's physical clock | Check device lock status and audio error records instead |
| A long take destabilises at the end | Accumulated delay in a daisy chain | Use star distribution or shorten the chain |
| Trouble appears only after a restart | Lock had not settled at take start | Wait for the indicator and note the error count |

## Common misconceptions

Word Clock synchronises samples, MIDI Clock conveys beat timing, and MTC conveys position. An expensive external clock does not guarantee better sound; correct topology, termination and lock settings come first. Follow the manual for inputs with sample-rate conversion rather than forcing one master/follower rule onto every design. Two more: a stable lock light is a precondition for recording, not a guarantee of tone; and subjective descriptions cannot replace an error log — find the record before naming the cause. Keep these separate and clocking stops being a mystery.

## Practice and acceptance criteria

Judge actions, not claims. One: say what Word Clock, MIDI Clock and MTC each carry. Two: draw the topology of a sync domain and name a single master. Three: unify the sample rates and explain why a 48 kHz session leaves no room for a 44.1 kHz unit. Four: check lock indicator, sample rate and error records before a take. Five: use a sustained recording to look for lost lock and discontinuities rather than judging by tone. Six: recognise at least three of the eight symptoms and give an action for each. Manage five of the six independently and the routine is ready for your system; revisit the relevant section for the rest.

## Related entries

See also: [[glossary:sample-rate]], [[glossary:latency]], [[instrument:organ]].
:::
