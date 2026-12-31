---
id: "lab-l14-commercial-delivery"
site: "ai"
cat: "COURSE"
title: "第 14 课 · 商业/非商业使用、署名披露、客户合同与交付边界"
title_en: "Lesson 14 · Commercial and Non-Commercial Use, Attribution, Disclosure, Client Contracts and Delivery Boundaries"
summary: "把授权判断落成交付文件：商业与非商业、署名与 AI 披露、合同、验收与交付包。"
summary_en: "Turn licence decisions into documents: commercial use, attribution and AI disclosure, contract, acceptance and a delivery pack."
level: "page"
tags: ["课程", "商业使用", "署名披露", "客户合同", "交付边界"]
tags_en: ["course", "commercial use", "attribution", "disclosure", "client contracts", "delivery"]
alias: ["AI 音乐实验室第 14 课", "商业交付", "AI披露", "lab l14"]
order: 115
links: []
sources:
  - https://www.copyright.gov/ai/
  - https://stability.ai/license
  - https://suno.com/terms
  - https://creativecommons.org/licenses/
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

很多项目不是「做不出来」而是「交不出去」：客户问「这能商用吗」「版权归我吗」「要不要标 AI」，你拿不出文件；或者交付后客户改了用途、投放平台加了投放预算，你才发现当初的许可/条款不覆盖。这一课把第 13 课的判断转成可签字、可验收、可交接的东西。

> 声明：本课是工作流和条款清单，不是法律意见，也不构成合同模板的最终法律审查。正式合同请由具备执业资格的律师按你所在司法辖区和具体交易审阅。

## 学习目标

- 按实际用途把项目归类为商业/非商业/混合，而不是按「有没有收钱」简单二分；
- 做一份项目商业放行清单，知道每个环节缺什么证据；
- 写清楚署名、AI 使用披露与人类贡献说明，且不夸大/不虚假陈述；
- 列出客户合同中必须确认的核心条款与交付边界；
- 组装一个可验收、可追溯、可移交的交付包，管理后续变更与召回。

## 前置条件

- 完成第 13 课，已有六层授权登记表；
- 选一个真实或模拟项目：例如 30 秒广告曲、短片配乐或歌曲发行；
- 准备 `LICENSE-NOTES.md`、`DELIVERY-CHECKLIST.md` 和一份客户沟通记录。

## 一、先分类用途：商业/非商业不是感觉问题

| 场景 | 通常怎么判定 | 额外注意 |
|---|---|---|
| 个人练习/本地欣赏 | 非商业 | 仍要遵守模型/平台条款；不要公开发布未授权声音/参考 |
| 作品集/求职展示 | 可能算个人非商业，但平台/许可有不同定义 | 看「非商业」定义是否排除职业推广、商业宣传；带广告或变现的作品集按商业审查 |
| 客户项目（收钱交付） | 商业 | 每个模型/平台/素材都要有商业放行结论；合同写清 |
| 广告投放/品牌内容 | 商业 | 投放平台、地域、期限可能超出默认授权；确认音乐授权范围 |
| 流媒体发行/变现视频 | 商业（或平台认定商业） | 平台的付费/免费套餐权利差异、Content ID、AI 披露政策 |
| 企业内部使用/员工培训 | 取决于条款，很多许可视为商业用途 | 不要因为「没对外卖」就默认非商业 |
| 研究/教学 | 可能非商业 | 若与商业项目合作、发表到商业期刊/平台，重新核对 |
| SaaS/产品内置/API 转售 | 高风险的商业分发 | 检查是否允许再分发、服务化、客户子许可，通常需企业许可 |

**三条判断**：

1. 看的是**使用场景**，不是模型本身：同一个模型，个人学习可能允许，广告投放可能不允许；
2. 看的是**当前有效条款/许可版本**，不是别人去年做的教程；
3. 拿不准就按更严格处理，或向权利方/律师书面确认。

## 二、商业放行清单：交付前逐项签字

```
项目：
计划用途（广告/客户交付/流媒体/游戏/SaaS/内部）：
投放地域与期限：
客户/最终使用者：

AC 1 模型与版本：本地权重 / 云端平台，revision 或模型名 + 查阅日期
AC 2 权重许可：商业允许？条件（注册/营收门槛/署名/禁止用途）？
AC 3 平台条款：实际订阅层级？输出商用/下载/客户交付允许？条款日期？
AC 4 输入素材：歌词/参考/采样/人声各有来源与授权？
AC 5 声音同意：真人声音/可识别模仿有书面同意？
AC 6 输出检查：相似度/Content ID/不当模仿/敏感内容已查？
AC 7 署名披露：谁要求署名？是否需要 AI 披露？怎么写？
AC 8 交付范围：母带/伴奏/分轨/工程/元数据哪些包含？哪些不包含？
AC 9 后续变更：客户扩用途/换平台/续期时由谁负责重新核对？
AC 10 合同与证据：登记表、条款截图/PDF、沟通记录已归档？
结论：绿色可交付 / 黄色需客户书面确认 / 红色不可交付
```

任何一项黄色未关闭，不要以「先交付再说」推进；技术交付可以等，权利问题不能事后补成没事。

## 三、署名与 AI 披露：写事实，不写口号

### 1. 先分清三种不同义务

- **许可要求的署名**：如 CC BY、某些模型/平台条款要求注明来源与许可；按原文写全（名称、版本、作者/提供方、许可链接）；
- **AI 使用披露**：平台/客户/法域政策可能要求标注 AI 参与；写清用了什么工具、用于哪一步（生成/人声/分轨/母带）；
- **人类贡献说明**：写明你做的创作与编辑（歌词、编曲、选段、剪辑、混音、录音等），不要用「纯人工制作」掩盖 AI 参与，也不要把 AI 全包说成「完全原创」。

### 2. 可直接改写的中性模板

**对外发布/平台简介（短版）**：

```
制作说明：本作品使用 AI 工具辅助生成/编辑 [工具名，用于哪一步]，
并经人工完成 [歌词/编曲/剪辑/混音/后期]。
AI 工具的使用不代表对输出内容拥有排他性权利；完整工具与素材清单可按要求提供。
```

**项目内部/客户交付记录（完整版）**：

```
项目：
交付版本/日期：
AI 工具与版本：本地 [模型名 + revision] / 云端 [平台 + 模型名 + 套餐]
使用环节：草稿生成 / 人声 / 分轨 / 修复 / 母带
人类贡献：需求与歌词、选段与剪辑、MIDI 编曲、混音、验收
第三方素材与许可：...
署名/披露要求：...
```

**不要这样写**：

- 「100% 人工原创，无 AI 参与」——与事实不符；
- 「AI 生成所以无版权，随便用」——错误且危险；
- 「永久全球独家买断」——除非你确实拥有并可授予，且合同明确范围。

## 四、客户合同必须确认的核心条款

以下是检查项，不是可直接签的合同模板：

| 条款 | 要确认什么 | 为什么重要 |
|---|---|---|
| 服务范围与交付物 | 时长、版本（30/15/6s）、格式、分轨/工程是否包含、修订轮数 | 防止无限返工与「以为包含工程」 |
| AI 使用与工具清单 | 允许使用 AI 吗？哪些环节？是否需要披露？ | 客户可能有 AI 政策或披露义务 |
| 权利授予 | 授予哪些权利（频道/地域/期限/媒体）、是否独家、是否可转授权；保留哪些权利 | 「版权买断」在 AI 参与下含义复杂；范围写清 |
| 第三方组件 | 模型/采样/音色/字体等许可随附，是否可再分发 | 不能把不允许再分发的权重/素材打进交付包 |
| 交付与验收 | 验收标准（对应 brief 的 P0/P1）、验收期限、视为通过规则 | 避免「感觉不对」无限循环 |
| 修订边界 | 几轮、每轮范围、超范围如何计费/重新排期 | 保护双方 |
| 保密与数据 | 哪些素材不得上传云端、项目文件如何保管/删除 | 与第 3 课数据分级一致 |
| 保证与责任限制 | 不保证输出绝对不侵权/独占/符合特定法域；责任上限 | AI 输出的相似性与版权不确定性不能由你无限兜底 |
| 终止与撤回 | 客户欠费/违法使用/条款变化时的处理；已交付版本的使用边界 | 投放扩大/平台变更时需重新确认 |
| 证据与存档 | 授权登记表、生成日志、版本与交付清单保存多久 | 出问题时可追溯 |

**沟通要点**：如果客户要求「保证商用、保证不侵权、保证版权归你独占、无限次修改」，不要口头答应；把它标成需要法务/保险/重新范围评估的事项。

## 五、交付包：让对方拿到的不是一个神秘 WAV

```
DELIVERABLES/
  01-master/               主母带、短切版、伴奏版（规格见 DELIVERY-SHEET.md）
  02-stems/                原始分轨或注明的分离轨（统一采样率/起点）
  03-session/              DAW 工程（如合同包含）、SESSION-README.md
  04-docs/
    DELIVERY-SHEET.md      文件清单、规格、LUFS/dBTP、日期、版本
    CREDITS-AI-DISCLOSURE.md 署名、AI 使用、人类贡献
    LICENCE-REGISTER.md    代码/权重/平台/素材/输出核对
    BRIEF-FINAL.md         最终需求与验收对照
    CHANGE-LOG.md          版本与修订记录
```

交付时做三件事：

1. **逐个打开检查**：母带、伴奏、分轨、短切、工程（若含）都能播放/打开，采样率/时长/起点一致；
2. **确认不含不该交付的东西**：禁止再分发的权重、未授权参考、客户保密素材的云端缓存链接、带个人信息/密钥的日志；
3. **让客户签收**：签收单列明交付版本、文件清单、验收日期；后续扩用途/换平台触发重新核对。

## 六、非商业场景也别踩线

- **作品集/比赛**：先看比赛规则与平台条款是否允许 AI 参与、是否要求披露；某些比赛禁止 AI 生成，哪怕非商业也不能用；
- **教学/研究**：用非商用权重做教学可以按许可范围，但把课做成付费课程、带广告上传或打包卖给机构，可能转为商业使用；
- **个人流媒体**：若开启变现、广告分成或商业投放，按平台和许可条款重新评估；
- **免费素材分享**：分享输出音频可能涉及模型条款的再分发/披露要求；不要把他人声音/参考混进「免费分享」。

## 七、变更管理与召回

- **条款/模型更新**：记录查阅日期；大型商业项目在发布前复核一次模型卡/平台条款；
- **客户扩用途**：从个人发布改为广告投放、从国内平台改为海外发行，属于用途扩大，重新过商业放行清单；
- **相似度投诉/Content ID**：保留工程、生成记录与创作过程，按平台流程回应；必要时替换段落并重新检查；
- **问题召回**：若发现使用了错误许可的模型/未授权素材，立即停止分发、通知客户、替换素材并重新交付；不要沉默处理。

## 本课练习

为你的模拟项目写三份文件：一页 `LICENCE-REGISTER.md`、一页 `CREDITS-AI-DISCLOSURE.md`、一页 `DELIVERY-SHEET.md`；再写三条你认为客户最可能提出的要求，以及你会怎样在合同中限定范围与责任。

## 本课验收

- [ ] 我按实际用途完成了项目分类，并识别至少一个可能被误判为「非商业」的场景；
- [ ] 我的商业放行清单每项都有证据来源或明确的黄色待确认项；
- [ ] 我写了事实性的署名/AI 披露模板，没有虚假声称「全人工」或「无版权」；
- [ ] 我列出合同应确认的范围、授权、验收、修订、保密与责任条款；
- [ ] 我组装了结构清楚的交付包，并检查了文件可打开、规格一致、不含禁发内容；
- [ ] 我写了变更/召回处理流程，没有把课程内容当正式法律意见。

下一课是毕业项目：把 0–14 课串成一次从 brief 到成品交付的完整实战，用同一套档案和验收表收束整门课。

返回[栏目目录](../lab-index/)；上一课：[第 13 课 · 授权地图](../lab-l13-licence-map/)。

## 交付前的拍点与时长核对

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q q q", "bpm": 100, "label": "交付核对拍点", "label_en": "Delivery check pulse", "hint": "浏览器合成示意；按约定速度数完完整段落，核对切点、尾音与命名的时长。", "hint_en": "Browser-synthesised illustration; count full sections at the agreed tempo to check cuts, tails and stated duration."}
```

:::

::: en

Many projects fail not at "making it" but at "delivering it": the client asks "can this be used commercially?", "do I own the copyright?" or "must AI be labelled?" and you have no document; or the client expands the use or ad spend and the original licence/terms do not cover it. This lesson turns Lesson 13 judgements into something signable, verifiable and handoff-ready.

> Statement: this is a workflow and clause checklist, not legal advice and not a final legal review of a contract. Have formal contracts reviewed by a qualified lawyer in your jurisdiction and for the specific deal.

## Learning goals

- Classify each project as commercial/non-commercial/mixed by actual use, not simply "did money change hands";
- Build a commercial release checklist and know what evidence each step needs;
- Write factual attribution, AI-use disclosure and human-contribution notes without false claims;
- List the core contract clauses and delivery boundaries to confirm with clients;
- Assemble a verifiable, traceable, transferable delivery pack and manage later changes or recalls.

## Prerequisites

- Lesson 13 complete, with a six-layer licence register;
- A real or simulated project: 30-second ad cue, short-film score or song release;
- `LICENSE-NOTES.md`, `DELIVERY-CHECKLIST.md` and a client communication record.

## 1. Classify use first: commercial/non-commercial is not a feeling

| Scenario | Usual classification | Extra caution |
|---|---|---|
| Personal practice/local listening | Non-commercial | Still follow model/platform terms; do not publish unauthorised voices/references |
| Portfolio/job applications | May be personal non-commercial, depending on definitions | Read whether "non-commercial" excludes professional promotion; portfolio with ads/monetisation is reviewed as commercial |
| Client project (paid delivery) | Commercial | Every model/platform/asset needs a commercial verdict; put it in the contract |
| Ad campaigns/brand content | Commercial | Platforms, territory and term may exceed default grant; confirm music licence scope |
| Streaming release/monetised video | Commercial (or platform-defined) | Plan rights differ; Content ID; AI disclosure policies |
| Internal enterprise use/training | Often commercial under terms | "Not sold externally" does not automatically mean non-commercial |
| Research/teaching | Possibly non-commercial | Recheck if partnered with commercial work or published on commercial platforms |
| SaaS/embedded product/API resale | High-risk commercial distribution | Check redistribution, service use and client sublicensing; usually enterprise licence |

**Three rules**:

1. It is the **use scenario**, not the model: personal study may be allowed while ad delivery is not;
2. It is the **current licence/terms version**, not last year's tutorial;
3. When unsure, treat more strictly or get written confirmation from the rights holder/lawyer.

## 2. Commercial release checklist: sign off before delivery

```
Project:
Intended use (ad / client delivery / streaming / game / SaaS / internal):
Territory and term:
Client/end user:

AC 1 Models and versions: local weights / cloud platform, revision or model name + date checked
AC 2 Weight licence: commercial allowed? conditions (registration/revenue threshold/attribution/prohibited uses)?
AC 3 Platform terms: actual plan? output commercial use/download/client delivery allowed? terms date?
AC 4 Input assets: lyrics/references/samples/voices each have source and rights?
AC 5 Voice consent: written consent for real or identifiable imitation?
AC 6 Output checks: similarity/Content ID/improper imitation/sensitive content checked?
AC 7 Attribution/disclosure: who requires attribution? AI disclosure needed? wording?
AC 8 Delivery scope: master/instrumental/stems/session/metadata included or excluded?
AC 9 Later changes: who rechecks when the client expands use/platform/term?
AC 10 Contract and evidence: register, terms copies, communication archived?
Verdict: green deliverable / yellow needs written client confirmation / red not deliverable
```

Do not proceed while any yellow is open on "deliver first, fix later"; technical delivery can wait, rights issues cannot be fixed by pretending.

## 3. Attribution and AI disclosure: state facts, not slogans

### 1. Three different duties

- **Attribution required by licence**: CC BY or some model/platform terms require source and licence; write them fully (name, version, author/provider, licence link);
- **AI-use disclosure**: platform/client/local policy may require labelling AI involvement; state which tool and which stage (generation/vocals/stems/mastering);
- **Human contribution**: describe your creative and editing work (lyrics, arrangement, selection, editing, mixing, recording); do not hide AI behind "100% human-made", nor call an AI-driven result "wholly original".

### 2. Neutral templates

**Public release/platform bio (short)**:

```
Production note: AI tools were used for [stage] with [tool names].
Human work included [lyrics/arrangement/editing/mixing/post].
AI use does not imply exclusive rights over the output; the full tool and asset list is available on request.
```

**Internal/client delivery record (full)**:

```
Project:
Version/date:
AI tools and versions: local [model + revision] / cloud [platform + model + plan]
Stages: draft generation / vocals / stems / repair / mastering
Human contribution: brief and lyrics, selection and editing, MIDI arrangement, mixing, acceptance
Third-party assets and licences: ...
Attribution/disclosure duties: ...
```

**Never write**:

- "100% human-made, no AI involved" — false;
- "AI-generated, so no copyright, use freely" — wrong and dangerous;
- "perpetual worldwide exclusive buyout" — unless you truly own and can grant it, with a clearly defined contract.

## 4. Core clauses to confirm with clients

A checklist, not a signable contract template:

| Clause | What to confirm | Why |
|---|---|---|
| Scope and deliverables | Duration, versions (30/15/6s), formats, stems/session included, revision rounds | Avoid unlimited rework and "I thought the session was included" |
| AI use and tool list | Is AI allowed? Where? Disclosure needed? | Clients may have AI policies or disclosure duties |
| Grant of rights | Which rights (channel/territory/term/media), exclusive or not, sublicensing; what you retain | "Copyright buyout" is complex with AI involvement; define scope |
| Third-party components | Model/sample/sound/font licences attached; redistributable? | Do not pack weights/assets that cannot be redistributed |
| Delivery and acceptance | Criteria (brief P0/P1), review period, deemed-acceptance rule | Avoid endless "doesn't feel right" loops |
| Revision boundary | How many rounds, scope per round, overage fees/rescheduling | Protects both sides |
| Confidentiality and data | What may not be uploaded, how files are stored/deleted | Aligns with Lesson 3 data routing |
| Warranties and liability | Do not warrant non-infringement/exclusivity/compliance in every jurisdiction; liability cap | AI similarity and copyright uncertainty cannot be an unlimited promise |
| Termination and withdrawal | Non-payment/unlawful use/term changes; use of delivered versions | Expanded use/platform changes need recheck |
| Evidence and archive | How long registers, generation logs, versions and delivery sheet are kept | Traceability |

**Communication tip**: if a client asks to "guarantee commercial use, guarantee no infringement, guarantee exclusive copyright ownership, unlimited revisions", do not agree verbally; flag it for legal/insurance/scope re-evaluation.

## 5. Delivery pack: not one mysterious WAV

```
DELIVERABLES/
  01-master/               main master, cutdowns, instrumental (spec in DELIVERY-SHEET.md)
  02-stems/                original stems or documented separated stems (same rate/start)
  03-session/              DAW session (if contracted), SESSION-README.md
  04-docs/
    DELIVERY-SHEET.md      file list, specs, LUFS/dBTP, date, version
    CREDITS-AI-DISCLOSURE.md attribution, AI use, human contribution
    LICENCE-REGISTER.md    code/weights/platform/assets/output checks
    BRIEF-FINAL.md         final brief and acceptance comparison
    CHANGE-LOG.md          versions and revisions
```

Three actions at handoff:

1. **Open everything**: master, instrumental, stems, cutdowns, session (if included) all play/open, with consistent rate/duration/start;
2. **Remove what must not ship**: non-redistributable weights, unauthorised references, cloud cache links to confidential client material, logs with personal data/keys;
3. **Get sign-off**: a receipt listing delivered versions, files and acceptance date; later scope/platform changes trigger recheck.

## 6. Non-commercial work still has lines

- **Portfolios/competitions**: check competition rules and platform terms on AI use and disclosure; some competitions ban AI-generated work even for non-commercial entries;
- **Teaching/research**: non-commercial weights may cover teaching within scope, but a paid course, ad-supported upload or institutional sale may become commercial;
- **Personal streaming**: monetisation, ad share or paid promotion triggers reassessment under platform and licence terms;
- **Free asset sharing**: sharing outputs may engage model redistribution/disclosure terms; never mix others' voices/references into "free downloads".

## 7. Change management and recall

- **Term/model updates**: keep check dates; recheck model cards/platform terms before release on large commercial projects;
- **Client expands use**: personal release → ad campaign, domestic → international are scope expansions; rerun the commercial checklist;
- **Similarity complaints/Content ID**: keep session, generation logs and creative process; respond via platform process; replace sections and recheck if needed;
- **Recall**: if a wrong-licence model or unauthorised asset is found, stop distribution, notify the client, replace and redeliver; do not stay silent.

## Exercise

For your simulated project write three one-page documents: `LICENCE-REGISTER.md`, `CREDITS-AI-DISCLOSURE.md`, `DELIVERY-SHEET.md`. Then list three requirements a client is most likely to raise and how you would bound scope and liability in the contract.

## Self-check

- [ ] I classified the project by actual use and identified one scenario often misread as non-commercial;
- [ ] Every commercial checklist line has evidence or an explicit yellow open item;
- [ ] I wrote factual attribution/AI disclosure without "all human" or "no copyright" falsehoods;
- [ ] I listed contract checks for scope, rights, acceptance, revisions, confidentiality and liability;
- [ ] I assembled a clear delivery pack and verified files open, specs match and nothing forbidden is included;
- [ ] I wrote a change/recall process and did not treat course content as formal legal advice.

Next is the capstone: connect Lessons 0–14 into one real brief-to-delivery project, closing the whole course with the same archive and acceptance sheet.

Back to [the catalogue](../lab-index/); previous: [Lesson 13 · Licence Map](../lab-l13-licence-map/).

## Beat and duration check before delivery

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q q q", "bpm": 100, "label": "交付核对拍点", "label_en": "Delivery check pulse", "hint": "浏览器合成示意；按约定速度数完完整段落，核对切点、尾音与命名的时长。", "hint_en": "Browser-synthesised illustration; count full sections at the agreed tempo to check cuts, tails and stated duration."}
```

:::
