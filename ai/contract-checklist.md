---
id: "contract-checklist"
site: "ai"
cat: "G"
title: "AI 合同清单"
title_en: "AI Contract Checklist"
summary: "一份能落地的清单，把范围、披露、权利、修改与退出写清楚"
summary_en: "A working checklist covering scope, disclosure, rights, revisions and exit"
level: standard
tags: ["合同", "清单", "交付", "修改轮次"]
tags_en: ["contract", "checklist", "delivery", "revisions"]
alias: ["AI 合同", "项目清单", "contract checklist"]
order: 11
links: ["[[glossary:sync-license]]", "[[glossary:termination-right]]", "[[glossary:work-for-hire]]"]
instances: []
sources:
  - https://www.wipo.int/web-publications/rights-clearance-a-guide-for-independent-filmmakers/en/3-rights-assessed-during-clearance.html
  - https://www.wipo.int/en/web/ipday/2015/creating_value_from_music
updated: 2027-01-02
example_mode: "references"
example_basis: "本页给出合同谈判与交付验收的可核查清单，结论来自条款结构、交付规格与版本记录；固定曲目试听不能证明授权范围、赔偿条款或验收规则有效。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题：AI 项目为什么把旧合同撑破

旧模板假设作者是人、交付是成品、修改是有限次的。现在这三条都松动了，争议集中在三处：这算一次修改还是新做一版，交付的是分轨还是混好的立体声，客户能不能拿交付物去做训练数据。合同的作用不是预测所有情况，而是把可预见的歧义提前定死，让事后有据可查。

## 六张要逐项写清的条款

| 条款 | 要写清什么 | 可核对的证据 |
|---|---|---|
| 范围 | 几首、多长、编制、是否含分轨与 MIDI | 交付清单与文件规格 |
| 披露 | 是否允许使用生成工具、成片是否标注 | 工具条款快照与标注位置 |
| 权利 | 授权还是转让、是否独家、能否转授或训练 | 授权文本与地域期限 |
| 修改 | 几轮、每轮包含什么、超出如何计费 | 修改记录与判定标准 |
| 责任 | 相似性争议、下架、第三方索赔由谁处理 | 通知流程与联系人 |
| 退出 | 中止时已付款项与已交付文件如何处理 | 中止条件与归档记录 |

每一条都要区分「官方声明 / 编辑实测 / 编辑推断」：工具能力取官方条款，交付流程取本页实测，风险判断属于编辑推断。版本、价格、许可与隐私条款都标核验日 2026-11-28，不写永久承诺。跨境项目另见[跨境使用与权利](../cross-border-rights/)。

## 上手操作

1. 收集需求单、工具清单、目标用途与投放地区，作为合同附件。
2. 写交付物清单：格式、采样率、声道、分轨数量、是否含工程文件，参照[交付清单：文件、规格与版本记录](../delivery-manifest-template/)。
3. 写披露条款：列明工具名称、版本与条款快照日期，约定成片标注方式。
4. 写权利条款：授权范围、地域、期限、是否独家、能否转授，明确不得用于训练，如需另议。
5. 写修改条款：定义「一轮」的判定，例如同一段落的结构调整计一轮，音量与平衡不计。
6. 写验收条款：验收期、逾期视为通过的规则、退回条件与复交时限。
7. 写责任与退出：争议处理人、通知时限、中止时文件与款项的处理。
8. 律师审阅后签字；每次变更用修订记录留痕，不用口头约定替代。

## 图示：合同清单的六个门

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 只写「交付音乐」：改为逐项列出文件类型、规格、分轨数与工程文件。
- 修改轮次无定义：补上判定标准，区分结构调整与电平平衡。
- 把平台许可当著作权：把授权来源、地域与期限单列；平台许可不等于不侵权。
- 披露条款只写「可用 AI」：写明工具名称、版本、条款快照日期与标注位置。
- 验收期缺失：写明天数与逾期规则，并约定退回后的复交时限。
- 跨境只用「全球」：按地区拆行核对，见[跨境使用与权利](../cross-border-rights/)。
- 中止无约定：补上已付款项、已交付文件与归档责任的处理方式。

## 相关条目

进一步对照：[[glossary:sync-license]]、[[glossary:termination-right]]、[[glossary:work-for-hire]]。
:::

::: en
AI speeds up production while contracts stay on old templates. This page turns the ambiguous points into a checkable list and reproducible acceptance steps. It is not legal advice: platform terms are not copyright ownership and not a guarantee of non-infringement. Have a lawyer review before signing.

## The problem: why AI projects strain old contracts

Old templates assume a human author, a finished deliverable and a finite number of revisions. All three assumptions have loosened. Disputes settle on whether a change is a revision or a new version, whether delivery means stems or a mixed stereo file, and whether the client may train models on the delivery. A contract cannot predict everything, but it can fix foreseeable ambiguities in writing.

## Six clauses to write down

| Clause | What to specify | Checkable evidence |
|---|---|---|
| Scope | Count, length, instrumentation, stems and MIDI | Delivery list and file specifications |
| Disclosure | Whether generation is allowed and how work is labelled | Terms snapshot and label placement |
| Rights | Licence or assignment, exclusivity, sublicensing and training | Licence text, territory and term |
| Revisions | Number of rounds, contents of a round and overrun fees | Revision log and classification rule |
| Liability | Who handles similarity claims, takedowns and third-party demands | Notice process and contacts |
| Exit | Payment and delivered files if the project stops | Termination conditions and archive record |

Label each item as an official statement, an editorial test or an editorial inference: tool capability comes from official terms, workflow from this page's testing, risk judgement is inference. Record version, price, licence and privacy checks with a verification date of 2026-11-28 instead of a permanent promise. For cross-border work see [Cross-Border Rights](../cross-border-rights/).

## Walkthrough

1. Collect the brief, tool list, intended use and target territories as attachments.
2. List deliverables: formats, sample rate, channels, stem count and whether project files are included, following the [Delivery Manifest Template](../delivery-manifest-template/).
3. Write disclosure: tool names, versions, term-snapshot dates and the agreed on-screen label.
4. Write rights: scope, territory, term, exclusivity and sublicensing; state that training is excluded unless separately agreed.
5. Write revisions and define a round, for example a structural change to one section counts, level and balance do not.
6. Write acceptance: review window, deemed-approval rule, return conditions and resubmission deadline.
7. Write liability and exit: who handles disputes, notice deadlines and what happens to files and payments on termination.
8. Have a lawyer review, then sign; record every change in a revision log instead of relying on verbal agreement.

## Diagram: six gates of a contract checklist

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: clause table for a 30-second ad

The following is a fictional teaching project; the amounts and revision counts are examples, not quotations or industry norms.

| Item | Written term | Example value | Verdict |
|---|---|---|---|
| Deliverables | Stereo mix + 4 stems + MIDI | 48 kHz / 24 bit | Checkable |
| Revisions | Structural change counts as a round | 2 rounds, 300 CU extra after | Agreed |
| Disclosure | Tool name in end credits | One line | Agreed |
| Rights | Licence for placement, no training | 12 months, one territory | Agreed |
| Acceptance | Five working days after delivery | Deemed approval | Checkable |
| Unknown | Whether client may sublicense | Pending | Hold signature |

The table splits "can we use it" into six rows: five checkable, one pending, so the contract should not be signed yet. A checklist reduces ambiguity but is not a legal guarantee; keep tool term snapshots with [How to Read a Model Card](../model-cards/).

## Troubleshooting

- Only "deliver music": list file types, specifications, stem count and project files explicitly.
- Undefined revision rounds: add a classification rule separating structural change from level balancing.
- Platform terms treated as copyright: record the licence source, territory and term separately; platform terms are not non-infringement.
- Disclosure limited to "AI used": name the tool, version, term-snapshot date and label placement.
- No acceptance window: state the number of days, the deemed-approval rule and the resubmission deadline.
- "Worldwide" for a cross-border project: split by territory, see [Cross-Border Rights](../cross-border-rights/).
- No termination clause: add how payments, delivered files and archiving are handled.

### Related entries

See also: [[glossary:sync-license]], [[glossary:termination-right]], [[glossary:work-for-hire]].
:::
