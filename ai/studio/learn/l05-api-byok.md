---
id: "studio/learn/l05-api-byok"
site: "ai"
cat: "M"
title: "AI 音乐入门 05：用第三方 API（BYOK）在线出歌"
title_en: "AI Music 101, Lesson 05: generate with a third-party API (BYOK)"
summary: "配乐卡填服务地址、模型名与 Key 测连接；不存 Key，生成后上传该通道。"
summary_en: "Enter Base URL, model and key in the score card to test the connection; the browser stores no key; upload provider-generated audio to that channel."
level: standard
tags: ["AI音乐工坊", "入门课程", "BYOK", "第三方 API", "CORS"]
tags_en: ["ai music studio", "beginner course", "BYOK", "third-party API", "CORS"]
alias: ["第三方 API", "BYOK", "API Key", "L05"]
order: 935
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/music-studio/workbench
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/README.md
updated: 2027-01-02
example_mode: "references"
example_basis: "BYOK 字段、测试连接、上传回填与 Key 存储行为依据 workbench/src/app.js 与 Studio 工作台页面（2026-12-31）；不推广任何特定服务商。"
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: article
---

::: zh
没有独显，或者不想在本地维护几十 GB 环境，最直接的路径是 **BYOK（Bring Your Own Key）**：你自己向模型服务商购买额度，把服务端点填进在线工作台，由**你的浏览器直接请求服务商**。midicn 不代收费、不保存你的 Key、不做请求中转。

```image
{"src":"assets/images/studio-workbench-flow.svg","alt":"在线工作台三步流程的第 2 步“配乐画面”：配乐卡里的第三方 API（BYOK）与素材库、本地 AI 生成、上传音频并列。","alt_en":"Step 2 “Score & visual” in the three-step workbench: the BYOK card sits alongside library assets, local AI generation and audio upload.","caption":"自绘示意图：BYOK 是第 2 步配乐卡的四条通道之一；Key 只存在当前标签页会话，浏览器直连服务商。","caption_en":"Original diagram: BYOK is one of the four score channels in step 2; keys live in the tab session and the browser calls the provider directly.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 你要准备什么

1. **服务商与额度**：选一个提供音乐生成 API 的服务商，在其后台开通 API 权限并充值少量额度（先不要买大包）。
2. **Base URL**：服务商 API 的基础地址，通常形如 `https://api.example.com/v1`，不要带结尾斜杠。
3. **模型名**：服务端文档给出的模型标识，比如具体版本字符串；不同服务商命名不同，按文档原样填。
4. **API Key**：只给最小权限、能随时撤销的 Key；不要使用主账号的长期密钥或共享 Key。

## 在配乐卡里怎么接：三步测试连接

打开 `studio.midicn.com/workbench/?panel=model` 会直接跳到第 2 步“配乐画面”。在配乐卡把通道切到“第三方 API”，依次填写 Base URL、模型名、API Key，然后点“**测试连接**”。工作台会带着 `Authorization: Bearer <key>` 向 `${Base URL}/models` 发起一次 GET；返回成功或 4xx 时会显示状态与耗时。

这套设计有三个边界：

- **浏览器直连**：请求从你的浏览器发往服务商，不经过 midicn 服务器。因此服务商必须允许浏览器跨域（CORS）；如果测试连接失败且浏览器控制台提示 CORS 或 `Failed to fetch`，说明服务端未开放跨域或端点写错，不是工作台能替你绕过的。
- **Key 只存在会话里**：Key 写入 `sessionStorage`，关闭标签页即失效；工作台不把它写进导出的项目 JSON，也不上传到任何统计。
- **连接成功不等于生成成功**：当前工作台在这个通道提供的是连接测试与结果回填，不会替你调用各家私有的音乐生成协议。请用你的服务商后台或脚本按对方协议生成音频，下载后回到同一张配乐卡，用“上传该通道生成的音频（用于浏览器导出）”载入，再进入第 3 步导出。不要把“测试连接成功”当作“已经支持一键生成”。

## LLM 要不要用：可选的“字幕建议”

工作台的核心流程**不调用语言大模型**：主题、模板、分镜、字幕、视频预览和 MP4 导出都能离线完成。“可选调整 → 歌词字幕”里的“✨ 生成字幕建议”是可选功能，需要你另外填 Base URL、模型名与 Key（同样只存当前标签页会话）。只有你主动点击按钮才会发请求；结果会显示在可编辑文本框里，你确认“采纳为字幕”后才会写入项目，来源记录也会随之改变；不采纳时 provenance 保持 `template`。

建议只在以下情况使用 LLM：你已经有一版字幕、想扩写或换语气；或者想快速得到 4 句短字幕草稿。不要让 LLM 决定歌词事实、版权判断或许可结论。

## 费用、隐私与安全清单

- **费用**：在线工作台不代收费，也不抽成；你在服务商后台自行付费。先用小额度测试，设好预算提醒与消费上限。
- **数据**：你输入的主题、歌词与提示词会发给服务商，按对方隐私条款处理；敏感或未公开的商业主题先评估是否适合发出。
- **Key 泄露应急**：如果怀疑泄露，立即在服务商后台撤销该 Key；不要在工作台截图里保留 Key。
- **公共电脑**：不要在公共或共享浏览器填真实 Key；用完关闭标签页并退出服务商后台。
- **许可**：你使用的第三方模型或服务有其自身条款；把输出用于发行前，自行核对商业使用、署名与内容政策。midicn 站内素材的许可见 [许可与使用](../../license-and-use/)。

## 本课动作：完成一次连接测试

1. 在工作台第 2 步“配乐画面”的配乐卡切到“第三方 API”。
2. 填 Base URL 与模型名，再填一个最小额度的 Key。
3. 点“测试连接”，记录成功耗时或失败提示；如果失败，先检查 URL 结尾斜杠与 CORS。
4. 把 Base URL 与模型名关闭页面后再打开，确认配置仍按通道保留、Key 已清空（会话存储已结束）。
5. 用一句话记下：本次是否真的产生了新音频？如果服务商只返回音频文件，用配乐卡下方的“上传该通道生成的音频”载入，再走第 3 步导出。

## 接下来

看 [第 06 课：对比与母带](../l06-compare-and-master/)，学会判断一个生成的音频到底“过没过门”；或回到 [第 02 课](../l02-first-song-workbench/) 用现成素材练熟三步工作台。
:::

::: en
With no discrete GPU, or without appetite for maintaining tens of gigabytes of local environment, the direct route is **BYOK (Bring Your Own Key)**: you buy credit from a model provider, enter the endpoint in the online workbench, and **your browser calls the provider directly**. midicn does not charge, store your key or proxy requests.

```image
{"src":"assets/images/studio-workbench-flow.svg","alt":"Step 2 “Score & visual” in the three-step workbench: the BYOK card sits alongside library assets, local AI generation and audio upload.","alt_en":"Step 2 “Score & visual” in the three-step workbench: the BYOK card sits alongside library assets, local AI generation and audio upload.","caption":"Original diagram: BYOK is one of the four score channels in step 2; keys live in the tab session and the browser calls the provider directly.","caption_en":"Original diagram: BYOK is one of the four score channels in step 2; keys live in the tab session and the browser calls the provider directly.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What you need

1. **Provider and credit**: choose a provider with a music-generation API, enable API access and top up a small amount first.
2. **Base URL**: the API base, usually like `https://api.example.com/v1`, without a trailing slash.
3. **Model name**: the exact model identifier from the provider's docs; naming differs between providers.
4. **API key**: a least-privilege key you can revoke at any time; never a long-lived master key or a shared key.

## Connecting in the score card: test in three steps

Open `studio.midicn.com/workbench/?panel=model` to jump straight to step 2, Score & visual. Switch the score card to “Third-party API”, fill Base URL, model name and API key, then press **Test connection**. The workbench sends a GET to `${Base URL}/models` with `Authorization: Bearer <key>`; it reports status and timing on success or 4xx.

Three boundaries matter:

- **Browser direct**: requests go from your browser to the provider, never through midicn servers. The provider must allow cross-origin browser requests (CORS). If the test fails with a CORS error or `Failed to fetch`, the endpoint is wrong or CORS is closed; the workbench cannot bypass that.
- **Session-only keys**: keys go to `sessionStorage` and disappear when the tab closes; they are not written into exported project JSON or uploaded.
- **Connection success is not generation success**: this channel in the workbench provides a connection test and result upload; it does not call each provider's private music-generation protocol. Generate the audio with your provider console or script, download it, then return to the same score card and use “Upload audio produced by this channel (for export)” before going to step 3. Do not read “test connection passed” as “one-click generation is supported”.

## Do you need an LLM? The optional subtitle suggestion

The core workbench **does not call an LLM**: topics, templates, shots, subtitles, video preview and MP4 export work offline. “Suggest subtitles” under “Optional → Lyrics” is optional and asks for a separate Base URL, model name and key (also session-only). Nothing is sent until you click; the result appears in an editable box, and only after you choose “Adopt as subtitles” is it written into the project — provenance changes accordingly. If you do not adopt it, provenance stays `template`.

Use an LLM only when you already have subtitle lines and want expansion or a different tone, or want a quick four-line draft. Never let an LLM decide lyric facts, copyright or licence conclusions.

## Cost, privacy and safety checklist

- **Cost**: the workbench charges nothing and takes no cut; you pay the provider directly. Start small, set budget alerts and spending caps.
- **Data**: topics, lyrics and prompts are sent to the provider under their privacy terms; assess sensitive or unreleased themes before sending.
- **Key leak**: revoke the key in the provider console immediately; keep keys out of screenshots.
- **Shared computers**: never enter a real key on a public or shared browser; close the tab and log out of the provider afterwards.
- **Licences**: third-party models and services have their own terms; verify commercial use, attribution and content policy before release. Site asset terms are in [Licence and use](../../license-and-use/).

## Lesson action: complete one connection test

1. Switch the score card in step 2 “Score & visual” to “Third-party API”.
2. Enter Base URL and model name, then a low-limit key.
3. Press “Test connection” and note latency or the error; if it fails, check trailing slashes and CORS first.
4. Close and reopen the page: confirm the Base URL and model are retained per channel and the key is gone (the tab session ended).
5. Write one sentence: did this actually generate new audio? If the provider only returns an audio file, load it with “Upload audio produced by this channel” on the score card, then go to step 3 to export.

## Next

Read [Lesson 06: comparison and mastering](../l06-compare-and-master/) to judge whether a generated track passes the gates, or return to [Lesson 02](../l02-first-song-workbench/) to master the three workbench steps with ready assets.
:::
