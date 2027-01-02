---
id: "model-minimax-music"
site: "ai"
cat: "I"
title: "MiniMax Music"
title_en: "MiniMax Music"
summary: "按账户权限选择服务或开放权重路线，核对版本与导出。"
summary_en: "Check access separately for existing API accounts, MiniMax Audio and open-weight Music 3."
level: standard
tags: ["模型档案", "中文歌曲", "API", "整曲生成"]
tags_en: ["model profile", "Chinese songs", "API", "full-song generation"]
alias: ["MiniMax Music", "MiniMax 音乐", "海螺音乐"]
order: 206
model_vendor: "MiniMax"
model_form: "服务 / 开放权重"
model_input: ["歌词", "文本（其他输入依入口核对）"]
model_output: ["音频"]
model_licence: "在线服务、代码和模型权重分别适用对应条款，使用前核对所选版本"
model_verified: "2026-11-28"
links: ["[[glossary:stems]]", "[[glossary:tempo]]", "[[instrument:polysynth]]"]
instances: []
sources:
  - https://platform.minimax.io/docs/guides/models-intro
  - https://www.minimax.io/blog/minimax-music-3-0-next-generation-open-weights-production-ready-versatile-music-model
updated: 2027-01-02
example_mode: "references"
example_basis: "本页介绍MiniMax音乐服务，需要核对模型版本、API账户开放范围与部署路线；普通MIDI不是服务输出，也不能证明当前接口可向新用户开放或实际生成规格。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 先确认能用哪条路线

官方模型页注明：自 2026 年 8 月 20 日起，音乐和歌词的付费 API 不再向新用户开放；已有付费用户可继续使用，所列免费音乐 API 停用。这是官方声明，新用户应先核对 MiniMax Audio 或开源 Music 3 路线，不能把 API 当作默认可用入口。

| 路线 | 开始前核对 |
|---|---|
| 存量付费 API | 当前账号是否仍有访问权限、端点和模型标识、计费与返回文件 |
| MiniMax Audio | 实际界面的生成与编辑功能、账号可用范围、导出和服务条款 |
| Music 3 开放权重 | 模型卡、代码与权重许可、部署说明和运行资源 |

三个入口不共用一张功能表。某个接口接受参考音频，不代表另一个入口也接受；网页能导出的文件，也不能直接推定为 API 返回内容。档案读法可参照[模型卡怎么读](../model-cards/)。

## 上手操作

1. 写需求单：用途、时长、段落、语言、交付格式与验收人，参见[配乐时间表](../music-brief-template/)。
2. 选路线：按账号权限在三条中选一条，记录入口名称与核验日期。
3. 准备输入：使用有权使用的歌词与描述，保存原文与版本。
4. 生成短样：十五到三十秒，记录实际模型标识、歌词、描述和生成时间。
5. 逐句核对：标出段落进入、漏字、尾音与音色一致性。
6. 检查文件：格式、实际时长、采样率、尾音、可否分轨或导出 MIDI。
7. 决定接续：能进 DAW 修改就归档原始返回，否则换路线重做。

## 图示：三条路线怎么选

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 新用户默认 API 可用：按官方声明改查 MiniMax Audio 或 Music 3，不沿用旧教程。
- 把网页导出当 API 返回：分别检查两个入口的文件属性与参数。
- 把立体声当分轨：逐个打开导出文件，确认是否真有独立轨。
- 重试造成重复任务：重试前先查任务状态与计费规则。
- 权利状态不清：在线服务条款与开放权重许可分别核对；账号能生成，不等于输入和输出用途都已获许可。
- 把条款写成永久承诺：版本、价格、许可与隐私都写核验日，不写成长期不变。

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:tempo]]、[[instrument:polysynth]]。
:::

::: en
## Establish which route is available

The official models page states that from August 20, 2026, paid Music Generation and Lyrics Generation APIs are no longer offered to new users. Existing paying users can continue, while the listed free music APIs are discontinued. This is an official claim: new users should check MiniMax Audio or the open-weight Music 3 route instead of assuming API access.

| Route | Check before starting |
|---|---|
| Existing paid API access | Account eligibility, current endpoint and model identifier, billing and returned files |
| MiniMax Audio | Actual generation and editing controls, account availability, exports and service terms |
| Music 3 open weights | Model card, code and weight licences, deployment instructions and resources |

Do not share one capability table across all three routes. An audio-reference input on one endpoint does not establish that another entry accepts it, and browser exports do not define API responses. Use [how to read a model card](../model-cards/) as a reference for profiles.

## Walkthrough

1. Write the brief: purpose, duration, sections, language, delivery format and acceptance owner; see the [music brief](../music-brief-template/).
2. Pick a route: choose one of the three by account eligibility and record the entry name and verification date.
3. Prepare inputs: use lyrics you are allowed to use and keep the original text and version.
4. Generate a short sample of fifteen to thirty seconds, recording the actual model identifier, lyrics, description and time.
5. Check line by line: mark section entries, missing words, tails and voice consistency.
6. Inspect the file: format, measured duration, sample rate, tails, and whether stems or MIDI are available.
7. Decide the handoff: if it can be edited in a DAW, archive the original response; otherwise change route and retry.

## Diagram: choosing a route

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one short-sample acceptance

A thirty-second Chinese pop sample uses Chinese lyrics. First confirm the account is still on the existing paid API and record the endpoint and model identifier. After generation, check line by line: the second section enters one beat late and one line's tail is cut off, so keep the original response and trim in the DAW instead of rerunning. When checking stems, the current entry returns only stereo, so mark stem delivery as unmet and send the brief back for a scope change.

| Check | Recorded value | Verdict |
|---|---|---|
| Account eligibility | Existing paid API still available | Valid |
| Model identifier | Recorded from actual response | Valid |
| Lyrics | No missing words line by line | Valid |
| Section entry | Second section one beat late | Needs repair |
| Stems | Stereo only | Unmet |

## Troubleshooting

- New users assume the API is available: follow the official statement and check MiniMax Audio or Music 3 instead of reusing old tutorials.
- Browser exports mistaken for API responses: check file properties and parameters at the two entries separately.
- Stereo mistaken for stems: open every exported file and confirm real independent tracks.
- Retries create duplicate jobs: check task state and billing rules before retrying.
- Rights status unclear: check online service terms separately from open-weight licences; account access alone does not clear input material or every intended use.
- Terms written as permanent promises: date version, price, licence and privacy records, and do not present them as fixed forever.

### Related entries

See also: [[glossary:stems]], [[glossary:tempo]], [[instrument:polysynth]].
:::
