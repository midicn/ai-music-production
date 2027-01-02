---
id: "studio/learn/l02-first-song-workbench"
site: "ai"
cat: "M"
title: "AI 音乐入门 02：用在线工作台做第一首歌"
title_en: "AI Music 101, Lesson 02: make your first song in the online workbench"
summary: "三步做一首AI音乐短片：选主题、备配乐画面、预览导出720p MP4与工程。"
summary_en: "Three steps to an AI music video: pick a topic or demo, prepare score and visual, preview and export a 720p MP4 plus project JSON."
level: standard
tags: ["AI音乐工坊", "入门课程", "在线工作台", "导出", "AI 音乐"]
tags_en: ["ai music studio", "beginner course", "workbench", "export", "AI music"]
alias: ["第一首歌", "工作台三步", "L02"]
order: 932
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/music-studio/workbench
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/README.md
updated: 2027-01-02
example_mode: "references"
example_basis: "步骤、按钮、校验与导出行为依据 workbench/src/app.js 与线上 studio.midicn.com/workbench（2026-12-31 复核）。"
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: article
---

::: zh
这一课不要求你安装任何模型。我们直接用现成素材，在 `studio.midicn.com/workbench/` 里按三步界面把“主题 → 配乐与画面 → 720p MP4”完整走一遍：**1 选主题或示例、2 准备配乐与画面、3 预览并导出成片**；分镜和歌词字幕默认已配好，收在“可选调整”里，需要时再微调。工作台是纯前端页面：**不需要登录，不上传项目文件，不调用后台生成**；草稿和本地素材保存在本机浏览器，也可以随时导出 JSON。

```image
{"src":"assets/images/studio-workbench-flow.svg","alt":"在线工作台三步流程图：1 选主题或示例、2 准备配乐与画面、3 预览并导出成片；分镜与歌词字幕作为可选调整，配乐与画面各有四条通道。","alt_en":"Three-step workbench flow — 1 pick a topic or demo, 2 prepare score and visual, 3 preview and export — with shots and lyrics as optional adjustments and four channels for both score and visual.","caption":"自绘示意图：工作台三步主流程与可选调整；本地素材保存在浏览器 IndexedDB，刷新后自动恢复，pending_review 素材不可导出。","caption_en":"Original diagram: the three main workbench steps and optional adjustments; local media persists in browser IndexedDB across refreshes, and pending_review assets cannot be exported.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 进入项目：先看顶部摘要栏

打开 `https://studio.midicn.com/workbench/?theme=1-01`，或从素材库点“用作配乐”进入。页面加载后，顶部摘要栏会显示当前项目名与状态 chip：主题（含时长）、配乐、画面；左侧是三步导航“1 选主题 / 2 配乐画面 / 3 导出成片”，下方还有“可选调整：分镜、歌词字幕”。**每次只显示当前步骤的卡片**，切换步骤不会丢数据。

想从现成示例开始，用 `?demo=demo-1-01`，或在第 1 步点“打开示例看看”；想空白开始，在第 1 步或顶部点“新建”。网址参数还支持 `?pipeline=<管线id>`、`?model=<模型slug>`、`?asset=<素材id>`、`?mv=<主题id>` 与 `?panel=model`（直接跳到第 2 步“配乐画面”）。如果网址里的素材是 `pending_review`，工作台会明确提示并拒绝载入。

## 三步操作：从主题到可导出

**1 选主题或示例**：从已发布的主题卡片里选一个主题，工作台会自动套用分镜、时长和配乐；也可以先点“打开示例看看”感受完整流程。项目名、示范管线、分镜模板、其他示例与导入导出都收在“高级设置”折叠区里。切换主题会清空旧的配乐/画面/LLM 状态，并尝试恢复该主题的公开首选配乐；切换模板会保留你已经写好的场景描述。

**2 配乐画面**：配乐与画面各有四条素材通道——配乐是“从素材库选 / 本地 AI 生成 / 上传音频文件 / 第三方 API”，画面是“站点 MV 预告 / 本地 AI 生成视频 / 上传视频 / 上传图片”；另外还可以直接使用主题模板背景，不用准备素材。同通道重复点击不会清空当前素材；切换通道会清理旧源状态与旧的本地媒体引用，避免“显示的素材”和“实际导出的素材”串源。本地 AI 生成需要先在电脑上启动 Runner，详见 [第 04 课](../l04-local-deploy/)。

**3 导出成片**：先看三项检查清单（主题与分镜、配乐、画面）；缺失的本地文件会列出来并禁止导出，未选配乐仍可静音导出。校验通过后点“导出 720p MP4 视频”，等待进度条走完保存文件；导出时会同时下载 `provenance.json` 来源记录，也可以展开“导出说明、来源记录与许可提示”单独重导。点“导出工程 JSON”可另存 `.midicn-project.json`。

**分镜 / 歌词字幕（可选调整）**：默认分镜与字幕已经配好，不改也能直接导出。想微调镜头时长、场景文字、转场或字幕样式时，再点左侧“可选调整”；改总时长或镜头时长后，字幕时间会自动 clamp 在片长内。“生成字幕建议”是可选 LLM 功能，只有填入你自己的 Base URL、模型名与 Key 并主动点击才会发请求，不采纳时来源记录仍写 template。

## 本机存储与隐私边界

- 草稿存在 `localStorage`，刷新后自动恢复上次项目，并给出“新建空白项目”按钮。
- 本地上传的音频/视频/图片以及本地生成结果保存在浏览器 IndexedDB（`midicn-studio-media-v1`），不上传服务器，**刷新后会自动恢复**；页面运行时只在内存中保留对象 URL。清除浏览器数据、换浏览器或隐私模式仍可能丢失，重要素材请同时保留原文件并导出项目 JSON。
- API Key 只存 `sessionStorage`（当前标签页会话），关闭标签页即失效；工作台不代收费、不存 Key、不做代理转发。
- 切换中英文前会先保存草稿，再重载页面；重载后会忽略一次性网址参数，避免旧链接覆盖你改过的内容。
- 导出使用 720p 档（横屏 1280×704 / 竖屏 704×1280，24 fps）；视频越长编码越久，移动端可能内存不足。

## 本课动作：导出第一条 720p 短片

1. 从 `?theme=1-01` 或素材库进入，确认摘要栏有主题、配乐和画面。
2. 第 1 步可点“打开示例看看”载入 15 秒示例；选 1-01 主题则会套用 12 镜 48 秒模板。
3. 第 2 步确认配乐是 open 状态（例如 1-01 的公开首选素材），画面可用“站点 MV 预告”或“上传图片”；想改镜头与字幕，到左侧“可选调整”里保留 6–10 个镜头、写 4–8 句短句。
4. 第 3 步点“导出 720p MP4 视频”，等进度条走完保存 MP4 与同批下载的 `provenance.json`；再点“导出工程 JSON”保存项目。
5. 用播放器打开 MP4，检查字幕是否在安全边距内、声音与画面是否匹配；再刷新页面确认草稿与素材仍在，并把 JSON 导入一次确认能恢复。

导出前请遵守 [许可与使用](../../license-and-use/) 的署名与 AI 标注建议；素材为 `pending_review` 时不要绕过锁定。

## 接下来

进入 [第 03 课：提示词与 seed](../l03-prompt-and-seed/) 学习如何写同题 brief；如果你打算用自己的模型，直接看 [第 04 课：本地部署](../l04-local-deploy/) 或 [第 05 课：第三方 API](../l05-api-byok/)。
:::

::: en
This lesson needs no local model. Using ready assets in `studio.midicn.com/workbench/`, we will walk the three-step interface from topic to score, visual and a 720p MP4: **1 pick a topic or demo, 2 prepare score and visual, 3 preview and export**. Shots and lyrics are pre-filled under “Optional adjustments” for fine-tuning. The workbench is a pure front-end page: **no login, no project uploads, no backend generation**; drafts and local media stay in your browser, and you can export JSON at any time.

```image
{"src":"assets/images/studio-workbench-flow.svg","alt":"Three-step workbench flow — 1 pick a topic or demo, 2 prepare score and visual, 3 preview and export — with shots and lyrics as optional adjustments and four channels for both score and visual.","alt_en":"Three-step workbench flow — 1 pick a topic or demo, 2 prepare score and visual, 3 preview and export — with shots and lyrics as optional adjustments and four channels for both score and visual.","caption":"Original diagram: the three main workbench steps and optional adjustments; local media persists in browser IndexedDB across refreshes, and pending_review assets cannot be exported.","caption_en":"Original diagram: the three main workbench steps and optional adjustments; local media persists in browser IndexedDB across refreshes, and pending_review assets cannot be exported.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Entering a project: read the summary bar first

Open `https://studio.midicn.com/workbench/?theme=1-01`, or come from the library via “use as score”. The top summary bar shows the project name and status chips: topic (with duration), score and visual; the left rail has three steps “1 Topic / 2 Score & visual / 3 Export”, followed by “Optional: shots, lyrics”. **Only one step card is visible at a time**, and switching never discards your data.

For a demo use `?demo=demo-1-01` or click “Open demo” in step 1; for a blank start choose “New” in step 1 or the top bar. Query parameters also accept `?pipeline=<id>`, `?model=<slug>`, `?asset=<id>`, `?mv=<theme-id>` and `?panel=model` (jump straight to step 2, Score & visual). If a linked asset is `pending_review`, the workbench explains why and refuses to load it.

## Three steps: from topic to export

**1 Pick a topic or demo**: choose a published topic card and the workbench auto-fills shots, timing and score; or click “Open demo” to see the full flow first. Project name, demo pipeline, storyboard template, other demos and import/export live under “Advanced”. Changing topic clears stale score, visual and LLM state and restores that theme's public best-pick score when available; changing template keeps your scene descriptions.

**2 Score & visual**: both sides have four asset channels — score: “From library / Local AI generate / Upload audio / Third-party API”; visual: “Site MV teaser / Local AI generate video / Upload video / Upload image”. You can additionally use the themed template background, which needs no asset. Clicking the active channel again keeps the current asset; switching channels clears old source state and local media references so the shown asset and exported asset cannot diverge. Local AI generation needs the Runner running on your computer; see [Lesson 04](../l04-local-deploy/).

**3 Export**: check the three-item list first (topic & shots, score, visual). Missing local files are listed and block export; with no score you can still export a silent video. Once ready, click “Export 720p MP4”, let the progress bar finish and save the file; the export also downloads `provenance.json`, or you can expand “Export notes, provenance & licence” to download it again separately. Click “Export project JSON” to save `.midicn-project.json`.

**Shots / lyrics (optional adjustments)**: default shots and subtitles are ready — you can export without editing. Adjust shot timing, scene text, transitions or subtitle style under “Optional” only if you want to. Changing total or shot durations clamps subtitle times to the timeline. “Suggest subtitles” is an optional LLM feature: it only sends a request after you enter your own Base URL, model name and key and click the button; if not adopted, provenance stays as template.

## Local storage and privacy boundaries

- Drafts live in `localStorage`; after reload the last project is restored with a “New blank project” button.
- Uploaded audio/video/images and local generation results live in browser IndexedDB (`midicn-studio-media-v1`), never uploaded to a server, and **are restored automatically after refresh**; the page keeps object URLs in memory while running. Clearing browser data, switching browsers or private mode can still lose them, so keep the originals and export the project JSON for important media.
- API keys live only in `sessionStorage` for the tab session; the workbench does not charge, store keys or proxy requests.
- Switching language saves the draft, reloads, and then ignores the one-time URL query so old links cannot overwrite your edits.
- Export uses 720p (landscape 1280×704 / portrait 704×1280 at 24 fps); longer videos take longer to encode and may exhaust memory on mobile.

## Lesson action: export your first 720p clip

1. Enter from `?theme=1-01` or the library and confirm the summary bar shows topic, score and visual.
2. In step 1 click “Open demo” for a 15-second project, or pick topic 1-01 for the 12-shot, 48-second template.
3. In step 2 confirm the score is open (for example theme 1-01's public pick); for visual choose “Site MV teaser” or “Upload image”. To tweak shots or subtitles, open “Optional” and keep 6–10 shots and 4–8 short lines.
4. In step 3 click “Export 720p MP4”, wait for the progress bar and save the MP4 plus the co-downloaded `provenance.json`; then click “Export project JSON”.
5. Play the MP4 and check subtitle margins and audio/visual sync; refresh to confirm draft and media persist, then import the JSON once to confirm it restores.

Follow the attribution and AI-label guidance in [Licence and use](../../license-and-use/); never bypass the lockdown on `pending_review` assets.

## Next

Continue to [Lesson 03: prompts and seeds](../l03-prompt-and-seed/) to write a shared brief; if you plan to use your own model, go straight to [Lesson 04: local deployment](../l04-local-deploy/) or [Lesson 05: third-party API](../l05-api-byok/).
:::
