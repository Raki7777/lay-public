# Story Board Planner · 分镜 / 镜头规划器

中文：AI 视频创作者的分镜表经常散落在文档、表格和聊天记录里——总时长算不清、按每段 10 秒要生成几段靠心算、每镜的提示词没处存、改顺序全靠剪切粘贴。本工具把这件事收进一个单文件网页：多项目、多镜头，时长与段数自动换算，提示词逐镜保存并提醒超限，最后导出 Markdown 分镜表贴回飞书 / Notion。纯前端、零依赖、双击打开，数据只存浏览器本地，不上传。

English: Storyboards for AI video tend to scatter across docs, spreadsheets and chat threads — total runtime is guesswork, "how many 10-second generations is that?" is mental math, per-shot prompts have nowhere to live, and reordering means cut-and-paste. Story Board Planner puts it all in one single-file web page: multiple projects and shots, automatic runtime / segment math, per-shot prompts with over-limit warnings, and Markdown storyboard export. Pure front-end, zero dependencies, just open the file. Data stays in your browser.

## 功能 / Features

- **多项目**：新建 / 复制 / 删除 / 切换项目，侧栏显示每项目镜数与总时长；项目名点开直接改。
  Multiple projects with shot-count and runtime at a glance.
- **多镜头增删改排序**：添加、复制、删除镜头；拖拽 ⠿ 手柄排序，或 ↑↓ 按钮 / `Alt+↑↓` 移动。
  Add, duplicate, delete and reorder shots by drag-and-drop or keyboard.
- **每镜字段**：景别（远景→大特写、航拍）、运镜（固定 / 推 / 拉 / 摇 / 移 / 跟 / 升降 / 环绕 / 手持 / 变焦）、时长、画面描述、生成提示词、状态（待写 / 待生成 / 已生成 / 已定版 / 已废弃）。
  Per-shot fields: shot size, camera movement, duration, description, prompt, status.
- **自动算时长与段数**：总时长、平均每镜、按每段 10 秒（可改）换算生成段数与末段秒数；每镜显示在全片中的时间段。
  Automatic total runtime, per-shot time ranges, and segment count (10s per segment by default, configurable).
- **字数统计与超限提醒**：提示词逐镜计字，可设上限（默认 2000 字），超限标红并显示超出字数；汇总区显示提示词总字数与超限镜头数。
  Per-shot prompt character counts with a configurable limit and over-limit warnings.
- **本地持久化**：所有修改自动存入 `localStorage`，关掉页面不丢；数据损坏时自动回退，不白屏。
  Everything auto-saves to `localStorage`; nothing leaves your machine.
- **JSON 导入 / 导出**：导出全部项目备份或迁移；导入为追加模式，不覆盖现有项目，导入后可撤销。
  Export all projects as JSON; import appends without overwriting.
- **Markdown 分镜表导出**：一键复制或下载 `.md`，含镜号、时间段、景别、运镜、时长、描述、提示词、状态，可直接贴飞书 / Notion / GitHub。
  Copy or download a Markdown storyboard table.
- **搜索与筛选**：按描述 / 提示词 / 景别 / 运镜关键词搜索，按状态、景别筛选（筛选不影响原始镜号）。
  Full-text search plus status / shot-size filters.
- **统计视图**：状态分布、时长分布（≤3s / 3–5s / 5–10s / 10–15s / >15s）、景别分布、运镜分布。
  Stats view: status, duration, shot-size and camera distributions.
- **键盘快捷键**：`Alt+N` 新镜头、`Alt+P` 新项目、`Alt+↑↓` 移动选中镜、`Alt+D` 复制、`Alt+Delete` 删除、`Ctrl/⌘+Z` 撤销、`Ctrl/⌘+S` 导出 JSON、`Ctrl/⌘+Shift+M` 复制 Markdown、`/` 搜索、`?` 快捷键帮助。
  Keyboard-first workflow; press `?` in the app for the full list.

## 用法 / Usage

1. 浏览器打开 `index.html`（双击即可，无需服务器、无需安装）。
   Open `index.html` in any modern browser — no server, no install.
2. 首次打开带一个示例项目，改名或新建项目后逐镜填写景别、运镜、时长、描述与提示词。
   A sample project is included; rename it or start a new one and fill in each shot.
3. 顶部汇总实时显示总时长与生成段数；排完后点「复制 Markdown」贴到你的文档，或导出 JSON 备份。
   Watch total runtime and segment count update live; then copy the Markdown table or export JSON.

> 注意：数据存在当前浏览器的 `localStorage` 里，清浏览器数据会清掉它。重要项目请定期导出 JSON 备份，换电脑时导入即可。
> Note: data lives in this browser's `localStorage`. Export JSON regularly as backup and to move between machines.

## 数据格式 / Data format

导出的 JSON 结构（导入时兼容此结构，也兼容裸的 projects 数组）：

```json
{
  "app": "story-board-planner",
  "version": 1,
  "exportedAt": "2026-12-15T00:00:00.000Z",
  "projects": [
    {
      "id": "…",
      "name": "山海异兽短片",
      "shots": [
        {
          "id": "…",
          "shotSize": "航拍",
          "camera": "推镜",
          "duration": 6,
          "description": "云海之上，群山如岛",
          "prompt": "aerial shot over a sea of clouds…",
          "status": "approved"
        }
      ]
    }
  ],
  "settings": { "promptLimit": 2000, "segmentSeconds": 10 }
}
```

状态枚举 / Status enum: `draft` 待写 · `ready` 待生成 · `generated` 已生成 · `approved` 已定版 · `dropped` 已废弃。
导入时未知字段会被忽略、非法值会被规范化（时长钳制在 0.5–120 秒等），不会因为一份手改的 JSON 把页面弄崩。
Unknown fields are ignored and invalid values normalized on import, so a hand-edited JSON won't break the page.

## 技术说明 / Tech notes

- 单文件 `index.html`，原生 HTML / CSS / JavaScript，零依赖、零构建、零网络请求。
  One file, vanilla HTML/CSS/JS, no dependencies, no build step, no network requests.
- 字段编辑只更新数据与派生统计、不整表重渲染，输入不丢焦点；删除 / 导入等操作支持撤销（`Ctrl/⌘+Z`，最多 50 步）。
  Editing updates derived stats in place without re-rendering, so focus is never lost; undo covers deletes and imports (up to 50 steps).

## License

MIT — see [LICENSE](LICENSE).
