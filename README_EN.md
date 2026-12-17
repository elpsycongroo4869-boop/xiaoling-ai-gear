# 🚦 AI Gear Advisor — A Two-Layer Minimal Gear Indicator

> **One quiet green dot at the bottom of every reply to cure your model-selection anxiety.**  
> *Pure text. Zero dependencies. Works with Google Antigravity, OpenAI Codex, and Google Gemini.*  
> 🌐 **Language**: [简体中文](./README.md) | English

---

## Live Demo (Stress-Testing Red Light with Millennium Prize Problems)

![Real-world Red Light Demo - Riemann Hypothesis](./assets/demo-red-light.png)

![Real-world Red Light Demo - P vs NP](./assets/demo-p-vs-np.png)

---

## Why This Exists

Most "model picker" projects go to one of two extremes: heavyweight API routing gateways (useless inside desktop/web chat apps) or long static checklists you forget to read mid-conversation.

For everyday users, the real pain isn't just saving tokens — it's **model-selection anxiety**:
> *"I'm on Medium right now, but I have no idea if it's enough. Am I getting worse answers? Should I switch to High? When the AI simply shows a quiet `🟢` at the bottom telling me 'relax, current firepower is plenty', I can glance at my remaining quota and feel completely at ease."*

**AI Gear Advisor** is a ~15-line pure-text semi-automatic dashboard:
- **Zero API, zero MCP, zero scripts** — copy-paste in 10 seconds, negligible context overhead.
- **Human stays in control** — calm visual feedback instead of opaque auto-switching.

---

## Two-Layer Minimal Design

### Layer 1: Quiet Single Dot (Default / Cooldown)
> *(Normal reply text...)*
>
> 🟢

### Layer 2: Horizontal Divider + `⏭️` Aligned Suggestion (Only When Needed)
> *(Normal reply text...)*
>
> 🟢
>
> ---
> ⏭️ Casual chat on a heavy tier is overkill — switch to **Hydrogen (Low)** next turn to save quota (or ignore and keep chatting; no repeat reminders).

### Core Guardrails
- **Anti-Nagging Cooldown**: Save-quota hints appear **at most once per topic/phase**. If you keep chatting without switching (maybe you have plenty of quota or just want a strong model for a rough day), it goes silent and leaves only the single `🟢`.
- **Weak-Model Safety Margin (Fail Early)**: Lightweight models tend to be overconfident. On weak tiers (`Hydrogen`, `Luna/Terra`, `Fast`, or `Low`), thresholds tighten automatically — **better to flash `🟡` one turn early than ruin 3 turns of context and force a painful rollback**.
- **Hard Brake (`🔴`)**: When a task clearly exceeds current capability, stop immediately instead of hallucinating a half-baked answer.
- **On-Demand Wake-Up**: Ask *"Is my current gear appropriate?"* / *"gear check"* anytime to bypass cooldown for an instant check-up.
- **Persona & Nuanced Writing Caveat**: Includes plain-language rules warning against blindly downgrading complex roleplay, emotional nuance, or strict-constraint writing to lightweight tiers.

---

## 30-Second Setup (Zero Coding, No Folders Needed)

Pick the AI app you use and follow the simple clicks below:

### Option 1: Using Google Antigravity or OpenAI Codex (Let Your AI Install It!)

You **don't need to touch any folders or commands**. Just copy and send this message to your AI:

```text
Please install the AI Gear Advisor rule and guide from this repo for me:
https://github.com/elpsycongroo4869-boop/ai-gear-advisor
Install the matching files for your current platform into my global config and let me know when it's ready.
```

Start a new chat — once you see a tiny `🟢` at the bottom of the reply, you're all set!

---

### Option 2: Using Google Gemini (Web / Mobile App)

1. Click here to open the rule: [👉 Open Gemini Rule](./gemini/custom-instructions.md), then click the **Copy** button at the top-right.
2. Open Gemini → go to **Settings → Saved Info** (or open your favorite **Gem → Edit instructions**).
3. **Paste and Save** — done!

---

### Option 3: Using ChatGPT (Web / Mobile App)

1. Click here to open the rule: [👉 Open Rule](./codex/AGENTS.md), then click the **Copy** button at the top-right.
2. Open ChatGPT → click your profile icon → **Personalization → Custom Instructions**.
3. **Paste and Save** — done!

---

<details>
<summary>👨‍💻 Manual Paths for Developers (Everyday users can skip this)</summary>

| Platform | Folder | Covered Tiers | Manual Path |
|---|---|---|---|
| **Google Antigravity** | [`antigravity/`](./antigravity/) | `Hydrogen / Neon / Carbon / Orchestrator` × `Low–Extra` | `gear-advisor-rule.md` → `~/.gemini/config/rules/`; `SKILL.md` → `~/.gemini/config/skills/antigravity-gear-advisor/` |
| **OpenAI Codex** | [`codex/`](./codex/) | `Luna / Terra / Sol / Astra` × `Low(Light)–Ultra` | Append `AGENTS.md` to `~/.codex/AGENTS.md` (or repo root `AGENTS.md`); optional `SKILL.md` |
| **Google Gemini** | [`gemini/`](./gemini/) | `Fast / Auto`, `Thinking`, `Pro / Heavy` | Paste `custom-instructions.md` into Gemini Saved Info or Gem Instructions |

</details>

---

## Multi-Agent Handoff Field (Optional)

Pre-wired with a machine-parseable single-line handoff format for future automated multi-agent workflows:

```text
下一回合建议档位：<Model>(<Thinking>) | <Phase>：<One-line reason>
```

---

## License

[MIT](./LICENSE)
