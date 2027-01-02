---
id: "opt-out-robots"
site: "ai"
cat: "G"
title: "退出、robots 与抓取"
title_en: "Opt-Out, Robots and Crawling"
summary: "robots 是请求不是锁，退出要落到合同与证据"
summary_en: "robots.txt is a request, not a lock; opt out in writing and keep evidence"
level: standard
tags: ["训练退出", "robots", "抓取", "授权边界"]
tags_en: ["opt-out", "robots", "crawling", "licensing boundaries"]
alias: ["训练退出", "robots.txt", "抓取限制"]
order: 155
links: ["[[glossary:music-copyright]]", "[[glossary:sample-clearance]]", "[[glossary:public-domain]]"]
instances: []
sources:
  - https://www.rfc-editor.org/rfc/rfc9309.html
  - https://suno.com/privacy/
updated: 2027-01-02
example_mode: "references"
example_basis: "退出抓取与平台数据处理依赖协议规则、账户设置和适用条款；一段音频的播放结果无法显示爬虫是否遵守规则或数据是否用于训练，故用可核查的规则、设置步骤与自绘清单作证据。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
把作品集挂在自己站上、页脚写"禁止 AI 训练"，不会拦住任何爬虫。本页不提供曲目试听，因为播放结果无法显示爬虫是否遵守规则、数据是否用于训练；判断只取自协议规则、账户设置、适用条款与下面这些可核查的操作步骤。

## 问题：页脚声明拦不住爬虫

退出至少分三种：平台内的训练退出、站点侧的抓取规则、合同里的授权边界。它们分别对平台、对爬虫、对合作方说话，混成一句就谁也管不住。robots.txt 是请求，不是门锁；真正想限制商用抓取，要回到许可文本。

## 三种退出，对象不同

| 手段 | 能管什么 | 管不住什么 |
|---|---|---|
| robots.txt | 自愿遵守规则的爬虫 | 不读规则的抓取、已经存在的索引副本 |
| UA 与 IP 封禁 | 已知来源的访问 | 换标识、分布式抓取 |
| 登录与付费墙 | 未获账号的访问 | 有账号者的批量下载 |
| 合同与许可 | 签过字的合作方 | 无法识别的第三方 |

robots.txt 写清哪些路径不希望被抓，但遵守与否取决于对方。条款写得越具体，出事时越好说明：允许谁用、用来做什么、能不能再分发、能不能用于训练。

## 上手操作

1. 站点侧：在根目录写 robots.txt，点名不希望被抓的路径与已知 AI 爬虫；按 RFC 9309 的写法表达，不把它当访问控制。
2. 平台侧：逐个生成平台关闭训练开关，截图保存日期与账号；设置会变，按当前版本核对。
3. 合同侧：授权书里单列"是否允许训练"，不要只写"复制与发行"；写明地域、期限与能否再分发。
4. 上传前：确认自己有权处理参考音频、干声与 demo；无权处理的素材不要上传。
5. 留证：发现抓取后保留访问日志、快照与时间；重要作品另存本地与离线副本，不把唯一版本放在公开页面。
6. 争议时：先看条款文本与适用法域，再决定要不要发函或咨询律师；本页清单不构成法律保证。

## 图示：权利核验清单

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 以为页脚声明能拦爬虫：改用 robots.txt 与合同，并明白两者都不是门锁。
- 把 robots.txt 当访问控制：它只约束自愿遵守者，敏感内容要放到登录墙后。
- 授权书只写"复制与发行"：单列训练条款、地域、期限与再分发边界。
- 平台开关没留证：逐个关闭并保存带日期与账号的截图，因为设置会变。
- 以为退出能撤回旧数据：旧索引、第三方镜像与已训练数据通常难以撤回，把退出当降低概率的动作。

## 相关条目

进一步对照：[[glossary:music-copyright]]、[[glossary:sample-clearance]]、[[glossary:public-domain]]。
:::

::: en
Putting your portfolio online with a "no AI training" footer stops no crawler. This page offers no track audition, because playback cannot show whether a crawler obeys rules or whether data was used for training; the judgement rests on protocol rules, account settings, applicable terms and the checkable steps below.

## The problem: a footer notice stops no crawler

Opting out is at least three separate acts: turning off training inside a platform, setting crawl rules on your own site, and writing licence boundaries into contracts. They speak to a platform, to crawlers and to partners respectively. Blended into one sentence, none of them works. robots.txt is a request, not a lock; limiting commercial crawling means returning to the licence text.

## Three opt-outs, three audiences

| Measure | What it governs | What it cannot stop |
|---|---|---|
| robots.txt | Crawlers that choose to follow it | Crawlers that ignore it, index copies already made |
| User-agent and IP blocks | Access from known sources | Changed identifiers, distributed crawling |
| Login and paywall | Access without an account | Bulk downloads by account holders |
| Contract and licence | Partners who signed | Unidentified third parties |

robots.txt states which paths you would rather not have crawled, and compliance depends on the other side. Specific terms are easier to point to when something goes wrong: who may use the work, for what, whether they may redistribute it, and whether they may train on it.

## Walkthrough

1. Site: write a robots.txt at the root that names the paths and known AI crawlers you want excluded, following RFC 9309, and do not treat it as access control.
2. Platforms: turn off training switches platform by platform and save a dated screenshot of each account; settings change, so check the current version.
3. Contracts: put a separate training clause in licences instead of folding it into reproduction and distribution; state territory, term and redistribution.
4. Before upload: confirm you hold the rights to any reference audio, dry vocal or demo; do not upload material you cannot process.
5. Evidence: if crawling is detected, keep access logs, snapshots and timestamps; keep an offline copy of important work and never leave the only version on a public page.
6. Disputes: read the terms and applicable jurisdiction first, then decide whether to send a notice or consult a lawyer; this checklist is not legal advice.

## Diagram: the rights checklist

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: responding to a crawl

Suppose a crawler repeatedly fetches your release page. First check whether robots.txt explicitly names the path and the user agent; then confirm source and frequency from access logs; if the traffic comes from a contracted partner, return to the licence to see whether it exceeds the scope; only then consider a notice. The sequence below is a teaching workflow, not legal advice.

| Step | Action | Evidence |
|---|---|---|
| Check rules | Are path and UA named in robots.txt | Snapshot of the current file |
| Check source | Origin and frequency in access logs | Timestamped logs |
| Check contract | Did a partner exceed the licence scope | Licence text and signature record |
| Platform settings | Are training switches off | Dated screenshots |
| Escalation | Notice or legal consultation | Terms and jurisdiction notes |

## Troubleshooting

- Assuming a footer notice stops crawlers: use robots.txt and contracts, and understand that neither is a lock.
- Treating robots.txt as access control: it only binds voluntary followers; keep sensitive content behind a login.
- A licence that only says reproduction and distribution: add a separate training clause with territory, term and redistribution limits.
- Platform switches with no evidence: switch off each one and keep a dated screenshot, because settings change.
- Expecting opt-out to withdraw old data: old indexes, third-party mirrors and trained data are usually hard to withdraw; treat opt-out as lowering a probability.

### Related entries

See also: [[glossary:music-copyright]], [[glossary:sample-clearance]], [[glossary:public-domain]].
:::
