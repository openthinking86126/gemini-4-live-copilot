<p align="center">
  <img src="./assets/01_cover.png" alt="Gemini 4 Live Desktop Copilot" width="100%" />
</p>

<h1 align="center">Gemini 4 Live Desktop Copilot</h1>

<p align="center">
  <b>别只拿 Gemini 4 Live 练英语了：用「0.39 秒语音 + 主动看屏」，3 分钟搭一台免费的 AI 桌面副驾</b><br/>
  <sub>5 套调好「防话痨约束」的 System Instruction（中英双语）· Google AI Studio 免费上手</sub>
</p>

<p align="center">
  <a href="./README.en.md">English README</a> ·
  <a href="https://x.com/LandingX86126/status/2129883192706662772">阅读 X 完整长文</a> ·
  <a href="https://x.com/LandingX86126">关注作者 @LandingX86126</a>
</p>

---

## 为什么做这个仓库？

很多人刚试 **Gemini 4 Live (`gemini-4-live`)** 时，第一反应都是拿它练口语；但真正把效率拉满的，是它的 **Proactive Video（主动看屏）** + **0.39 秒极低延迟语音** + **可调思考深度 (`thinking_level`)**。

把单个工作窗口共享给它之后，不用切屏、不用截屏打字，它就像旁边坐了个随时待命的搭子，发现报错或卡壳直接开口提醒。

<p align="center">
  <img src="./assets/02_compare.png" alt="Chat AI vs Proactive Screen Copilot" width="90%" />
</p>

---

## 5 大高频场景 & 一键复制指令

每套 System Instruction 都内置了**防话痨规则**（限制句数、无异常保持安静），点进对应文件即可直接复制（含中英双语版）：

<p align="center">
  <img src="./assets/03_scenarios.png" alt="5 Copilot Scenarios" width="90%" />
</p>

| # | 场景 | 推荐 `thinking_level` | 联网搜索 | 指令文件 |
| :---: | :--- | :---: | :---: | :--- |
| 01 | **代码报错 / Debug 结对搭子** | `MEDIUM` / `HIGH` | 可选 | [01-code-debug.md](./prompts/01-code-debug.md) |
| 02 | **陌生软件手把手领路教练**（剪映 / Figma / Excel / Blender） | `MINIMAL` | 关 | [02-software-coach.md](./prompts/02-software-coach.md) |
| 03 | **PPT / 简历 / 长文毒舌审稿人** | `LOW` / `MEDIUM` | 关 | [03-doc-reviewer.md](./prompts/03-doc-reviewer.md) |
| 04 | **网页 / 财报 / 长文档速读参谋** | `MEDIUM` | **开** | [04-research-reader.md](./prompts/04-research-reader.md) |
| 05 | **静默陪跑防摸鱼搭子** | `MINIMAL` + 主动视觉 | 关 | [05-focus-buddy.md](./prompts/05-focus-buddy.md) |

---

## 3 分钟上手 & 避坑速查

<p align="center">
  <img src="./assets/04_setup_cheatsheet.png" alt="3-Step AI Studio Setup" width="90%" />
</p>

1. 打开 Google AI Studio Live：[`aistudio.google.com/live`](https://aistudio.google.com/live)，确认右侧模型选中 **`gemini-4-live`**。
2. 点击底部 **Share Screen**（**只选单个应用窗口，千万别共享整个桌面防隐私弹窗**），并打开右侧 **Proactive Video（主动视觉）**。
3. 把 `prompts/` 里对应场景的 System Instruction 贴进系统提示词框，调好 `thinking_level` 即可开口对话。

### 实测 3 条避坑经验
- **防话痨**：一定要在系统指令里写死“没明确问题保持安静，每次回复不超过 2–3 句”。
- **保隐私**：只共享 IDE / PPT / 浏览器单个窗口，避免微信弹窗、密码框误入画面。
- **别全程拉满 `HIGH`**：日常指路和陪跑开 `MINIMAL` 最跟手，遇到棘手 Bug 或复杂数据再切 `MEDIUM` / `HIGH`。

---

## 欢迎贡献 / Star

如果你调出了更好玩的 Gemini 4 Live 看屏场景或指令，欢迎提 PR 或在 [X 原文评论区](https://x.com/LandingX86126/status/2129883192706662772) 分享，我会持续实测并收录进本仓库。

觉得有帮助的话，顺手点个 **Star ⭐** 支持一下！
