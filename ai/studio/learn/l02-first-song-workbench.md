---
id: "studio/learn/l02-first-song-workbench"
site: "ai"
cat: "M"
title: "AI 音乐入门 02：用在线工作台做第一首歌"
title_en: "AI Music 101, Lesson 02: make your first song in the online workbench"
summary: "五步做分镜、字幕、素材与导出：不登录不上传，输出720p视频和项目JSON。"
summary_en: "Walk project, shots, subtitles, assets and export in five steps: no login, no uploads, export a 720p MP4 and project JSON."
level: "core"
tags: ["AI音乐工坊", "入门课程", "在线工作台", "导出", "AI 音乐"]
tags_en: ["ai music studio", "beginner course", "workbench", "export", "AI music"]
alias: ["第一首歌", "工作台五步", "L02"]
order: 932
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/music-studio/workbench
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/README.md
updated: "2026-12-30"
example_mode: "references"
example_basis: "步骤、按钮、校验与导出行为依据 workbench/src/app.js 与线上 studio.midicn.com/workbench（2026-12-30 复核）。"
---

::: zh

这一课不要求你安装任何模型。我们直接用现成素材，在 `studio.midicn.com/workbench/` 里把“主题 → 分镜 → 字幕 → 配乐与画面 → 720p MP4”完整走一遍。整个工作台是纯前端页面：**不需要登录，不上传项目文件，不调用后台生成**；项目自动保存在本机浏览器，也可随时导出 JSON。

```image
{"src":"assets/images/studio-workbench-flow.svg","alt":"在线工作台五步流程图：项目、分镜、字幕、素材、导出，以及配乐与画面四条素材通道和导出前校验。","alt_en":"The five-step workbench flow — project, shots, subtitles, assets and export — with four asset channels and export validation.","caption":"自绘示意图：工作台五步与四条素材通道；切通道会清旧源状态，pending_review 素材不可导出。","caption_en":"Original diagram: the five workbench steps and four asset channels; switching clears old source state, and pending_review assets cannot be exported.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 进入项目：先看顶部摘要栏

打开 `https://studio.midicn.com/workbench/?theme=1-01`，或从素材库点“用作配乐”进入。页面加载后，顶部摘要栏会显示项目名与五个 chip：主题、管线、模板、配乐、画面；左侧是 5 步导航与当前步骤的计数徽标。**每次只显示当前步骤的卡片**，切换步骤不会丢数据。

想从现成示例开始，用 `?demo=demo-1-01`；想空白开始，在 01 项目里点“新建空白项目”。网址参数还支持 `?pipeline=<管线id>`、`?model=<模型slug>`、`?asset=<素材id>`、`?mv=<主题id>` 与 `?panel=model`（直接跳到第 04 步素材）。如果网址里的素材是 `pending_review`，工作台会明确提示并拒绝载入。

## 五步操作：从主题到可导出

**01 项目**：选主题、示范管线、分镜模板，填项目名与分辨率。切换主题会清空旧的配乐/画面/LLM 状态，并尝试恢复该主题的公开首选配乐；切换模板会保留你已经写好的场景描述。

**02 分镜**：设置每个镜头的时长与场景描述。改总时长或镜头时长后，字幕时间会自动 clamp 在片长内，避免越界字幕。

**03 字幕**：编辑逐句文本、起止时间与字体样式。核心流程**不需要 LLM**；“生成字幕建议”是可选按钮，只有填入你自己的 Base URL、模型名与 Key 并主动点击才会发请求，不采纳时来源记录仍写 template。

**04 素材**：配乐与画面各有四个通道——站点现成素材、本地上传、第三方 API（BYOK）、本地引擎端点。同通道重复点击不会清空当前素材；切换通道会清理旧源状态与旧的本地媒体引用，避免“显示的素材”和“实际导出的素材”串源。

**05 导出**：先看导出前校验。校验会检查主题、分镜、字幕、配乐、画面与许可状态；任一缺失会列出来并禁止导出。校验通过后导出 720p MP4（H.264，带字幕与简单动效）与 `.midicn-project.json`，来源记录写进项目文件。

## 本机存储与隐私边界

- 草稿存在 `localStorage`，刷新后自动恢复上次项目，并给出“新建空白项目”按钮。
- 本地上传的音频/视频/图片只存在当前浏览器的内存与对象 URL，不进入服务器；**刷新会丢**，重要本地素材请先导出项目 JSON，或在导出前尽快完成。
- API Key 只存 `sessionStorage`（当前标签页会话），关闭标签页即失效；工作台不代收费、不存 Key、不做代理转发。
- 切换中英文前会先保存草稿，再重载页面；重载后会忽略一次性网址参数，避免旧链接覆盖你改过的内容。
- 导出为了浏览器性能使用 720p 默认档；更高分辨率/更长时间需要更长编码时间，移动端可能内存不足。

## 本课动作：导出第一条 720p 短片

1. 从 `?theme=1-01` 或素材库进入，确认摘要栏有主题与配乐。
2. 在 02 分镜保留 6–10 个镜头，每个 4 秒左右；在 03 字幕写 4–8 句短句，时间不要超出片长。
3. 04 素材确认配乐是 open 状态（例如 1-01 的公开首选素材），画面可用主题 MV 预告或上传一张自己的图。
4. 05 导出点“导出 MP4”，等进度条走完，保存文件；再点“导出项目 JSON”。
5. 用播放器打开 MP4，检查字幕是否在安全边距内、声音与画面是否匹配；再把 JSON 导入一次，确认能恢复。

导出前请遵守 [许可与使用](../../license-and-use/) 的署名与 AI 标注建议；素材为 `pending_review` 时不要绕过锁定。

## 接下来

进入 [第 03 课：提示词与 seed](../l03-prompt-and-seed/) 学习如何写同题 brief；如果你打算用自己的模型，直接看 [第 04 课：本地部署](../l04-local-deploy/) 或 [第 05 课：第三方 API](../l05-api-byok/)。

:::

::: en

This lesson needs no local model. Using ready assets in `studio.midicn.com/workbench/`, we will walk the full route from theme to shots, subtitles, score and visuals, and a 720p MP4. The workbench is a pure front-end page: **no login, no project uploads, no backend generation**; the project is saved in your browser and can be exported as JSON at any time.

```image
{"src":"assets/images/studio-workbench-flow.svg","alt":"The five-step workbench flow — project, shots, subtitles, assets and export — with four asset channels and export validation.","alt_en":"The five-step workbench flow — project, shots, subtitles, assets and export — with four asset channels and export validation.","caption":"Original diagram: the five workbench steps and four asset channels; switching clears old source state, and pending_review assets cannot be exported.","caption_en":"Original diagram: the five workbench steps and four asset channels; switching clears old source state, and pending_review assets cannot be exported.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Entering a project: read the summary bar first

Open `https://studio.midicn.com/workbench/?theme=1-01`, or come from the library via “use as score”. The top summary bar shows the project name and five chips: topic, pipeline, template, score and visual; the left rail lists five steps with counts on the current step. **Only one step card is visible at a time**, and switching never discards your data.

For a demo use `?demo=demo-1-01`; for a blank start choose “New blank project” in step 01. Query parameters also accept `?pipeline=<id>`, `?model=<slug>`, `?asset=<id>`, `?mv=<theme-id>` and `?panel=model` (jump straight to step 04). If a linked asset is `pending_review`, the workbench explains why and refuses to load it.

## Five steps: from theme to export

**01 Project**: choose topic, demo pipeline and storyboard template; set name and resolution. Changing topic clears stale score, visual and LLM state and restores that theme's public best-pick score when available. Changing template keeps your scene descriptions.

**02 Shots**: set duration and scene text per shot. After changing total or shot durations, subtitle times are clamped to the timeline.

**03 Subtitles**: edit per-line text, start/end times and style. The core flow **does not need an LLM**. “Suggest subtitles” is optional: it only sends a request after you enter your own Base URL, model name and key and click the button; if not adopted, provenance stays as template.

**04 Assets**: score and visual each have four channels — ready site assets, local upload, third-party API (BYOK) and local engine endpoint. Clicking the active channel again keeps the current asset; switching channels clears old source state and local media references so the shown asset and exported asset cannot diverge.

**05 Export**: check export validation first. It verifies topic, shots, subtitles, score, visual and licence status, lists anything missing and blocks export until complete. Then export a 720p MP4 (H.264 with subtitles and simple motion) and a `.midicn-project.json`; provenance is written into the project file.

## Local storage and privacy boundaries

- Drafts live in `localStorage`; after reload the last project is restored with a “New blank project” button.
- Uploaded audio, video and images stay in browser memory and object URLs — never uploaded to a server. **They vanish on reload**, so export the project JSON first or finish exporting before refreshing.
- API keys live only in `sessionStorage` for the tab session; the workbench does not charge, store keys or proxy requests.
- Switching language saves the draft, reloads, and then ignores the one-time URL query so old links cannot overwrite your edits.
- Export defaults to 720p for browser performance; higher resolutions or longer videos take longer and may exhaust memory on mobile.

## Lesson action: export your first 720p clip

1. Enter from `?theme=1-01` or the library and confirm the summary bar shows a topic and score.
2. Keep 6–10 shots of about four seconds each in step 02; write 4–8 short lines in step 03 within the duration.
3. In step 04 confirm the score is open (for example theme 1-01's public pick); use the MV teaser or upload your own image as visual.
4. In step 05 click “Export MP4”, wait for the progress bar and save the file; then export the project JSON.
5. Play the MP4 and check subtitle margins and audio/visual sync; import the JSON once to confirm it restores.

Follow the attribution and AI-label guidance in [Licence and use](../../license-and-use/); never bypass the lockdown on `pending_review` assets.

## Next

Continue to [Lesson 03: prompts and seeds](../l03-prompt-and-seed/) to write a shared brief; if you plan to use your own model, go straight to [Lesson 04: local deployment](../l04-local-deploy/) or [Lesson 05: third-party API](../l05-api-byok/).

:::
