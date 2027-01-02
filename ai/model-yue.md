---
id: "model-yue"
site: "ai"
cat: "I"
title: "YuE"
title_en: "YuE"
summary: "先区分 YuE-v1 与 YuE2，再核对部署、文件与权重许可。"
summary_en: "Separate YuE-v1 from YuE2 before checking deployment, files and weight licensing."
level: standard
tags: ["模型档案", "开源权重", "歌词生歌", "本地部署"]
tags_en: ["model profile", "open weights", "lyrics to song", "local deployment"]
alias: ["YuE", "乐", "歌词生歌"]
order: 200
model_vendor: "YuE 项目（M-A-P / 中国香港科技大学）"
model_form: "本地模型 / 项目在线入口"
model_input: ["歌词", "文本"]
model_output: ["音频"]
model_licence: "代码与模型权重分别授权；原始 YuE、YuE2 及公司商用按对应版本许可核对"
model_verified: "2026-11-28"
links: ["[[glossary:strophic-form]]", "[[glossary:timbre]]", "[[glossary:stems]]"]
instances: []
sources:
  - https://github.com/multimodal-art-projection/YuE
  - https://github.com/multimodal-art-projection/YuE/blob/main/MODEL_LICENSE
updated: 2027-01-02
example_mode: "references"
example_basis: "本页介绍YuE系列，需要区分原始YuE与YuE2代码、权重及许可版本；普通MIDI不是这些模型的生成结果，不能证明实际显存、运行速度、长曲质量或权重授权。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 先选择版本

当前官方主分支介绍 YuE2，原始 YuE 的代码、文档与许可保存在 YuE-v1 分支。两代的输入流程、脚本和运行要求不能混用。阅读安装教程前，先记录仓库分支、提交或发布版本，以及所用模型文件。

本地部署与项目列出的在线入口也应分别测试。在线能运行，不代表同一配置能在自己的显卡上运行；某个社区量化方案能启动，也不代表它保留官方版本的全部行为。

| 版本 | 要看的分支 | 须记录 |
|---|---|---|
| YuE2 | 官方主分支 | 提交号、模型文件、当前说明 |
| 原始 YuE | YuE-v1 分支 | 对应文档与许可文件 |
| 在线入口 | 项目列出的入口 | 账号、时长与导出限制 |

## 上手操作

1. 定版本：写明用 YuE2 还是原始 YuE，记录分支、提交与模型文件。
2. 准备歌词：使用有权使用的歌词与明确的制作需求，保存原文。
3. 跑短样：按所选版本文档完成一次短样，记录显存占用、运行时间与失败日志。
4. 逐句核对：标出漏字、重复、音节位置与目标语种的发音时间点。
5. 查结构：核对段落是否完整，转接与收尾是否满足需求单。
6. 查文件：实际导出了什么；起点、尾音、可编辑范围，以及 DAW 导入是否要拉伸。
7. 归档许可：保存代码 LICENSE、MODEL_LICENSE、模型版本与素材来源，参见[可复现](../reproducibility/)。

## 图示：选型先分路线

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 把两代混用：输入流程、脚本与运行要求按分支分开，先记录版本再读教程。
- 在线能跑就当本地能跑：分别测试在线入口与本地配置，不互相推断。
- 量化方案当官方行为：能启动不等于保留官方版本全部行为，逐项核对输出。
- 用一个显存数字概括系列：按实测记录显存、时间与输出长度，并标核验日。
- 生成完成当交付：生成不等于达到混音或发行标准，逐句核对漏字与尾音。
- 许可只存仓库首页：代码 LICENSE 与 MODEL_LICENSE 分开保存，个人变现、学术非商用与公司商用按对应版本核对；平台许可不等于著作权，也不等于不侵权。

## 相关条目

进一步对照：[[glossary:strophic-form]]、[[glossary:timbre]]、[[glossary:stems]]。
:::

::: en
## Select a version first

The current official main branch documents YuE2, while original YuE code, documentation and licensing remain on the YuE-v1 branch. Do not mix generations of input workflows, scripts and runtime requirements. Record the branch, commit or release and model files before following an installation guide.

Test local deployment separately from online entries listed by the project. An online run does not establish that the same configuration fits your GPU, and a community quantization setup starting successfully does not establish full equivalence with the official version.

| Version | Branch to read | Record |
|---|---|---|
| YuE2 | Official main branch | Commit, model files, current instructions |
| Original YuE | YuE-v1 branch | Matching documentation and licence |
| Online entry | Entry listed by the project | Account, duration and export limits |

## Walkthrough

1. Set the version: state YuE2 or original YuE and record branch, commit and model files.
2. Prepare lyrics: use lyrics you are allowed to use with a clear brief and keep the original text.
3. Run a short sample: follow the selected version's instructions and record VRAM use, runtime and failure logs.
4. Check line by line: mark missing or repeated words and syllable placement with time points for the target language.
5. Check structure: confirm complete sections and transitions and ending against the brief.
6. Check files: what was actually exported, the start, tails, editing scope and whether DAW import needs stretching.
7. Archive licences: save code LICENSE, MODEL_LICENSE, model version and material sources; see [reproducibility](../reproducibility/).

## Diagram: choose a route first

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one two-generation comparison

Use the same lyrics you are allowed to use and run one short sample on the YuE2 main branch, then switch to the YuE-v1 branch and run another with its own instructions, keeping commit, model files and raw outputs for each. YuE2 returns complete structure but repeats one lyric line; YuE-v1 has steadier pronunciation but needs a separate environment because runtime requirements differ. Record VRAM and runtime from each measurement rather than applying one figure to the whole family. If a version provides symbolic files or stems, accept them as actual files rather than inferring them from another version's description.

| Object | YuE2 | YuE-v1 |
|---|---|---|
| Branch and commit | Main branch, recorded | v1 branch, recorded |
| Lyrics | One repeated line | Steadier pronunciation |
| Structure | Complete | Complete |
| Runtime setup | Current instructions | Separate environment |
| Licence files | Per corresponding version | Per corresponding branch |

## Troubleshooting

- Mixing generations: keep input workflows, scripts and runtime requirements per branch, and record the version before reading a guide.
- Online run mistaken for local capability: test the online entry and local configuration separately and do not infer one from the other.
- Quantization mistaken for official behaviour: starting successfully does not preserve all official behaviour, so check outputs item by item.
- One VRAM figure for a family: record VRAM, runtime and output length from measurements and date them.
- Completed generation mistaken for delivery: generation does not establish mix or release readiness, so check missing words and tails line by line.
- Only a repository homepage saved as licence: keep code LICENSE and MODEL_LICENSE separate, and check individual monetization, academic noncommercial and company commercial terms per version; a platform licence is not copyright and does not establish non-infringement.

### Related entries

See also: [[glossary:strophic-form]], [[glossary:timbre]], [[glossary:stems]].
:::
