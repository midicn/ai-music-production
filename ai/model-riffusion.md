---
id: "model-riffusion"
site: "ai"
cat: "I"
title: "Riffusion（早期频谱模型）"
title_en: "Riffusion (early spectrogram model)"
summary: "介绍早期riffusion-hobby的频谱扩散与音频还原"
summary_en: "This entry covers early riffusion-hobby spectrogram diffusion and audio reconstruction, not later online products."
level: standard
tags: ["模型档案", "频谱生成", "循环", "低保真"]
tags_en: ["model profile", "spectrogram", "loops", "lo-fi"]
alias: ["Riffusion", "频谱生成", "循环生成"]
order: 5
model_vendor: "Riffusion"
model_form: "早期本地研究项目（riffusion-hobby）"
model_form_en: "Early local research project (riffusion-hobby)"
model_input: ["文本", "该实现支持的初始化频谱与采样设置"]
model_input_en: ["Text", "Initialization spectrogram and sampling settings supported by that implementation"]
model_output: ["频谱表示", "还原音频"]
model_output_en: ["Spectrogram representations", "Reconstructed audio"]
model_licence: "riffusion-hobby 代码为 MIT；模型权重许可及后续在线条款分别核对"
model_licence_en: "riffusion-hobby code is MIT; check model-weight licences and later online-service terms separately"
model_verified: "2026-11-28"
links: ["[[glossary:sampler]]", "[[glossary:tempo]]", "[[instrument:electronic-drums]]"]
instances:
  - atepp-000001 | 用固定音符的短动机做频谱重建对照，检查首尾接缝与瞬态是否被抹平。
  - atepp-000002 | 保留原 MIDI 的节奏与音高，便于比较不同采样参数下织体是否偏离。
  - atepp-000003 | 作为工程内参照，检验生成片段接回 DAW 后速度与调性能否对齐。
sources:
  - https://github.com/riffusion/riffusion-hobby
  - https://riffusion.com/
updated: 2027-01-02
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 用武之地

Riffusion 这个名称曾用于频谱图扩散生成音频的开源项目，也被用于后续在线音乐产品。讨论模型结构前，应先写清仓库或服务版本。早期 riffusion-hobby 适合研究文本、频谱与音频转换，不能据此推断当前在线产品只能生成短循环。

早期开源项目以文本条件生成频谱表示，再把它转换为音频。使用时保存仓库版本、模型权重、提示和采样参数；生成出来的声音是否能循环，需要另查首尾。后续在线产品的输入、分轨和导出能力应另按其当前文档核验，不能从旧模型结构直接推断。

## 上手操作

1. 定版本：写明用 riffusion-hobby 还是在线产品，记录仓库版本、权重与核验日。
2. 查许可：早期代码为 MIT，模型权重许可与后续在线条款分别核对。
3. 备输入：保存文本提示、初始化频谱与采样设置，逐项记录。
4. 生成候选：同一输入保留不同采样参数的结果，比较织体与瞬态。
5. 查伪影：听频谱重建的金属声、模糊与瞬态丢失，标出时间点。
6. 查循环：把首尾接起来听，记录接缝处的调性、织体与咔哒声。
7. 进工程：把候选放进实际工程检验速度、长度与接续，不因短片段成功就认定可交付。

## 图示：路线怎么分

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 把早期项目当在线产品：讨论结构前先写清仓库或服务版本，不跨代推断能力。
- 把频谱重建伪影写成产品特性：金属声、模糊与瞬态丢失只对当前模型与参数成立，不写成整个产品的恒定属性。
- 短片段成功当可交付：放进实际工程检验速度、长度与接缝，不因生成成功就认定适合交付。
- 跨代音质排名：没有公开对照测试，不写比多数模型更对味或人声完全不能用这类通用结论。
- 许可混用：早期代码与模型许可、后续在线服务条款分别核对，先确定用的是哪一个项目。
- 把平台许可当著作权：检查生成文件的下载、修改与再分发条件；平台许可不等于著作权，也不等于不侵权。

```audiolab
{"type":"instrument","gm":"Electric Bass (finger)","synth":"plucked","phrase":["E2","E2","G2","A2","E2","D2","E2","G2"],"label":"短贝斯乐句","label_en":"Short bass phrase","hint":"这是固定音符的循环素材参照，没有经过 Riffusion 的频谱生成或还原流程。","hint_en":"This fixed-note bass phrase is a loop reference, not output from Riffusion spectrogram generation or reconstruction."}
```

## 相关条目

进一步对照：[[glossary:sampler]]、[[glossary:tempo]]、[[instrument:electronic-drums]]。
:::

::: en
## Where it earns its place

Riffusion has named both an open-source spectrogram-diffusion audio project and later online music products. Identify the repository or service version before describing architecture. The earlier riffusion-hobby project is useful for studying text, spectrograms and audio conversion; it does not establish that a current online product is limited to short loops.

The earlier open-source project generates a spectrogram representation from text conditioning and converts it to audio. Preserve repository version, weights, prompt and sampling settings; test loop boundaries separately. Inputs, stems and exports of later online products need their current documentation rather than inference from the old model architecture.

## Walkthrough

1. Set the version: state riffusion-hobby or an online product and record repository version, weights and verification date.
2. Check licences: the early code is MIT while model-weight licences and later online terms are checked separately.
3. Prepare inputs: save text prompts, initialisation spectrograms and sampling settings item by item.
4. Generate candidates: keep results from different sampling settings for one input and compare texture and transients.
5. Check artifacts: listen for metallic tone, blur and lost transients from spectrogram reconstruction and mark time points.
6. Check looping: join the tail to the head and record key, texture and clicks at the seam.
7. Enter the session: test tempo, duration and joins in an actual project rather than treating successful clip generation as proof of delivery suitability.

## Diagram: how the routes divide

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one spectrogram comparison

Use a fixed-note bass phrase as a reference and run two sampling settings for the same text prompt. Setting A has clear transients but clicks at the seam; setting B has a smoother texture with no obvious seam. Both are aligned to tempo in a session: A is usable after repairing the ends, while B is rejected for lost transients. The judgement applies only to this model and these parameters, not to the whole product. The fixed-note phrase below is a process reference only and has not passed through Riffusion spectrogram generation or reconstruction.

| Check | Setting A | Setting B |
|---|---|---|
| Transients | Clear | Lost |
| Loop seam | Clicks | No obvious seam |
| Texture | Dry | Blurry |
| Session alignment | Usable | Rejected |

```audiolab
{"type":"instrument","gm":"Electric Bass (finger)","synth":"plucked","phrase":["E2","E2","G2","A2","E2","D2","E2","G2"],"label":"Short bass phrase","label_en":"Short bass phrase","hint":"This fixed-note bass phrase is a loop reference, not output from Riffusion spectrogram generation or reconstruction.","hint_en":"This fixed-note bass phrase is a loop reference, not output from Riffusion spectrogram generation or reconstruction."}
```

## Troubleshooting

- Early project mistaken for an online product: state the repository or service version before describing architecture and do not infer abilities across generations.
- Reconstruction artifacts written as product properties: metallic tone, blur and lost transients apply only to the current model and parameters, not to the whole product.
- Successful short clip mistaken for delivery: test tempo, duration and joins in an actual session instead of assuming success from generation.
- Cross-generation sound-quality ranking: without a published comparison, avoid claims such as more in tune than most models or vocals are unusable.
- Licences mixed together: check early code and model licences separately from later online-service terms, and identify the actual project first.
- Platform licence mistaken for copyright: check download, modification and redistribution conditions; a platform licence is not copyright and does not establish non-infringement.

### Related entries

See also: [[glossary:sampler]], [[glossary:tempo]], [[instrument:electronic-drums]].
:::
