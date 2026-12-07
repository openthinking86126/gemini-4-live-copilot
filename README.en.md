<p align="center">
  <img src="./assets/01_cover.png" alt="Gemini 4 Live Desktop Copilot" width="100%" />
</p>

<h1 align="center">Gemini 4 Live Desktop Copilot</h1>

<p align="center">
  <b>Turn Gemini 4 Live (0.39s voice + Proactive Video) into a zero-chatter desktop AI copilot in 3 minutes</b><br/>
  <sub>5 battle-tested System Instructions (EN & CN) for Google AI Studio</sub>
</p>

<p align="center">
  <a href="./README.md">中文说明</a> ·
  <a href="https://x.com/LandingX86126/status/2129883192706662772">Original X Article</a> ·
  <a href="https://x.com/LandingX86126">@LandingX86126 on X</a>
</p>

---

## Why This Repo?

Most people try **Gemini 4 Live (`gemini-4-live`)** for spoken language practice — and miss its real superpower: **Proactive Video** (screen watching that speaks up only when something breaks or matters) combined with **0.39s Time-to-First-Audio** and adjustable `thinking_level`.

Share a single app window instead of switching tabs, taking screenshots, and typing walls of context.

## 5 Ready-to-Paste Prompts (Anti-Chatter Built In)

Each prompt file includes both **English** and **Chinese** versions with strict brevity rules so the copilot stays quiet until you actually need it:

| # | Use Case | Recommended `thinking_level` | Google Search | Prompt File |
| :---: | :--- | :---: | :---: | :--- |
| 01 | **Live Code / Debug Pair Programmer** | `MEDIUM` / `HIGH` | Optional | [01-code-debug.md](./prompts/01-code-debug.md) |
| 02 | **Step-by-Step Software Coach** (Figma / Excel / Blender) | `MINIMAL` | Off | [02-software-coach.md](./prompts/02-software-coach.md) |
| 03 | **Brutally Honest Deck / Resume / Draft Reviewer** | `LOW` / `MEDIUM` | Off | [03-doc-reviewer.md](./prompts/03-doc-reviewer.md) |
| 04 | **Docs / Earnings / Web Research Copilot** | `MEDIUM` | **On** | [04-research-reader.md](./prompts/04-research-reader.md) |
| 05 | **Silent Focus & Anti-Distraction Buddy** | `MINIMAL` + Proactive Video | Off | [05-focus-buddy.md](./prompts/05-focus-buddy.md) |

## Quick Setup (3 Minutes, Free in AI Studio)

1. Open [`aistudio.google.com/live`](https://aistudio.google.com/live) and select **`gemini-4-live`**.
2. Click **Share Screen** (**share a single app window only — never Entire Screen**) and toggle **Proactive Video** ON.
3. Paste one of the System Instructions from `prompts/`, pick your `thinking_level`, and start working hands-free.

### 3 Pitfalls to Avoid
- **Prevent rambling**: Keep the hard limit (`<= 2-3 sentences`, stay silent unless needed) inside your System Instruction.
- **Protect privacy**: Always share a single Window or Tab so notifications and passwords never appear on screen.
- **Don't max `HIGH` by default**: Use `MINIMAL` for snappy real-time navigation; switch to `MEDIUM`/`HIGH` only for hard bugs or complex analysis.

If you find this useful, leave a **Star ⭐** and feel free to open a PR with your favorite live screen-copilot prompts!
