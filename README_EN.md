# 🚦 Xiaoling AI Gear (小绫 AI 换挡灯)

> **A ~15-line pure-text rule that adds a quiet bottom status light to your AI (Google Antigravity / OpenAI Codex / Google Gemini / ChatGPT) — telling you every turn whether your current model & thinking depth is enough, overkill, or needs an upgrade.**

`~15 Lines Pure Text` · `Zero Code / Zero API` · `10-Sec AI Self-Install` · `Anti-Nagging Cooldown` · `MIT`

👉 **[⚡ 10-Second Setup](#10-second-setup-just-send-one-message-to-your-ai)** ｜ **[📸 Real Red-Light Demo](#real-world-red-light-test-millennium-prize-problems)** ｜ **[💡 Why This Exists](#why-this-exists-curing-model-selection-anxiety)** ｜ **[🌐 简体中文](./README.md)**

---

## Real-World Demo (One Gentle Shift Hint → Auto-Silent Single Green Dot)

**Turn 1: Casual chat on a heavy tier — shows one gentle `---` + `⏭️` save-quota hint**

![Turn 1: Save-quota shift hint](./assets/demo-shift-hint.jpg)

**Turn 2: Kept chatting without switching — auto-silences and leaves only one quiet `🟢`**

![Turn 2: Cooldown single green dot](./assets/demo-green-cooldown.jpg)

---

## 3-Second Guide to the Three Lights

| Light | Meaning | Behavior |
|---|---|---|
| **`🟢` Solid** | Current gear is plenty | **Right fit** → Only one quiet `🟢`, zero clutter;<br>**Overkill** → Draws a `---` divider + `⏭️` save-quota tip **at most once per topic/phase**, then goes silent if you keep chatting. |
| **`🟡` Straining** | Getting tight on constraints | Finishes the reply, then draws `---` + `⏭️` naming a safer gear.<br>**Fail-early margin**: Lightweight models tighten thresholds automatically to prevent ruining 3 turns of context and painful rollbacks. |
| **`🔴` Hard Brake** | Beyond current safe zone | **Stops immediately** instead of hallucinating half-baked work; draws `---` + `⏭️` telling you which gear to switch to first. |

*(Ask **"Is my current gear appropriate?"** or **"gear check"** anytime to bypass cooldown for an instant check-up.)*

---

## Real-World Red-Light Test (Millennium Prize Problems)

Stress-testing the hard brake in a real chat by asking the AI to prove `P=NP` to pay for its own subscription:

![Real-world Red Light Demo - P vs NP](./assets/demo-p-vs-np.png)

<details>
<summary>📸 More Real-World Tests (Riemann Hypothesis Red-Light Check)</summary>

![Real-world Red Light Demo - Riemann Hypothesis](./assets/demo-red-light.png)

</details>

---

## 10-Second Setup (Just Send One Message to Your AI)

**No coding, no folders, no commands.** Just copy and send this message to your AI (Antigravity / Codex / Claude Code):

```text
Please install the Xiaoling AI Gear rule and guide from this repo for me:
https://github.com/elpsycongroo4869-boop/xiaoling-ai-gear
Install the matching files for your current platform into my global config and let me know when it's ready.
```

Start a new chat — once you see a tiny `🟢` at the bottom of the reply, you're all set!

<details>
<summary>📱 Using Gemini or ChatGPT Web / Mobile App? (Click to expand)</summary>

- **Google Gemini (Web / App / Gem)**: Open [👉 Gemini Rule](./gemini/custom-instructions.md), copy it, and paste into **Settings → Saved Info** (or your Gem instructions).
- **ChatGPT (Web / App)**: Open [👉 General Rule](./codex/AGENTS.md), copy it, and paste into **Profile → Personalization → Custom Instructions**.

</details>

<details>
<summary>👨‍💻 Manual Paths for Developers (Everyday users can skip this)</summary>

| Platform | Folder | Covered Tiers | Manual Path |
|---|---|---|---|
| **Google Antigravity** | [`antigravity/`](./antigravity/) | `Hydrogen / Neon / Carbon / Orchestrator` × `Low–Extra` | `gear-advisor-rule.md` → `~/.gemini/config/rules/`; `SKILL.md` → `~/.gemini/config/skills/antigravity-gear-advisor/` |
| **OpenAI Codex** | [`codex/`](./codex/) | `Luna / Terra / Sol / Astra` × `Low(Light)–Ultra` | Append `AGENTS.md` to `~/.codex/AGENTS.md` (or repo root `AGENTS.md`); optional `SKILL.md` |
| **Google Gemini** | [`gemini/`](./gemini/) | `Fast / Auto`, `Thinking`, `Pro / Heavy` | Paste `custom-instructions.md` into Gemini Saved Info or Gem Instructions |

</details>

---

## Why This Exists (Curing Model-Selection Anxiety)

For everyday users, the real pain isn't just saving tokens — it's **model-selection anxiety**:

> *"I'm on Medium right now, but I have no idea if it's enough. Am I getting worse answers? Should I switch to High? When the AI simply shows a quiet `🟢` at the bottom telling me 'relax, current firepower is plenty', I can glance at my remaining quota and feel completely at ease."*

- **Persona & Nuanced Writing Caveat**: Includes plain-language guidance warning against blindly downgrading complex roleplay, emotional nuance, or strict-constraint writing to lightweight tiers.
- **Multi-Agent Handoff Field (Optional)**: Pre-wired with a single-line handoff format (`下一回合建议档位：<Model>(<Thinking>) | <Phase>：<Reason>`) for future automated multi-agent workflows.

---

## License

[MIT](./LICENSE)
