# 🚦 小绫 AI 换挡灯（Xiaoling AI Gear）

> **一段 ~15 行的纯文本规则，给你的 AI（Google Antigravity / OpenAI Codex / Google Gemini / ChatGPT）加上一颗底部状态灯：每轮自动帮你判断当前选的模型和思考深度够不够用、该省油降档还是赶紧升档。**

`纯文本 ~15 行` · `零代码 / 零 API` · `10 秒让 AI 自己装` · `防唠叨静音` · `MIT 开源`

👉 **[⚡ 10 秒小白安装](#10-秒小白安装复制一句话发给-ai-就行)** ｜ **[📸 实机红灯测试](#实机红灯测试拿千禧年数学难题硬撞)** ｜ **[💡 设计初衷](#为什么做它治好选模型焦虑的定心丸)** ｜ **[🌐 English](./README_EN.md)**

---

## 一眼看懂实机效果（省油只提 1 次 · 后续自动静音只留一颗绿灯）

**第 1 轮：闲聊挂高档略贵，拉横线 + `⏭️` 温柔提醒省油 1 次**

![第 1 轮：省油温柔提醒](./assets/demo-shift-hint.jpg)

**第 2 轮：未换档继续聊，自动进入防唠叨静音，只留一颗安静的 `🟢`**

![第 2 轮：静音冷却只留单颗绿灯](./assets/demo-green-cooldown.jpg)

---

## 3 秒看懂三颗灯

| 状态灯 | 含义 | 它会怎么做 |
|---|---|---|
| **`🟢` 稳拿捏** | 当前档位完全够用 | **刚好合适** → 只安静亮一颗 `🟢`，零废话；<br>**明显开贵了** → 在灯下拉横线配 `⏭️` 温柔提醒省油，**同一话题只提 1 次**，你没换档继续聊就彻底静音。 |
| **`🟡` 略吃力** | 约束偏多或开始吃紧 | 正常把活交完，在灯下拉横线配 `⏭️` 点名换哪一档更稳。<br>**弱档从严**：轻量模型下主动留提前量，宁可早亮 1 轮黄灯，绝不写脏 3 轮上下文逼你痛苦回档。 |
| **`🔴` 撑不住** | 超出当前档位安全区 | **直接踩刹车**：不硬干、不瞎糊弄半成品，灯下拉横线配 `⏭️` 点名升档，等你切好再开工。 |

*(任何时候随口问一句 **“帮我查一下现在的档位合不合适”**，都会无视静音立刻给你做一次档位体检。)*

---

## 实机红灯测试（拿千禧年数学难题硬撞）

下面是在真实对话里，故意让 AI 证明世界级数学难题 `P=NP` 触发红灯硬刹车的效果——不仅诚实亮 `🔴` 拉线对齐，连幽默人设都没破：

![Real-world Red Light Demo - P vs NP](./assets/demo-p-vs-np.png)

<details>
<summary>📸 查看更多实机测试（拿“黎曼猜想”压力测试红灯）</summary>

![Real-world Red Light Demo - Riemann Hypothesis](./assets/demo-red-light.png)

</details>

---

## 10 秒小白安装（复制一句话发给 AI 就行）

你**不用懂代码、不用找任何文件夹**，直接把下面这句话复制发给你的 AI（Antigravity / Codex / Claude Code 等），让它自己装好就行：

```text
请帮我安装这个开源项目里的「小绫 AI 换挡灯」规则和说明书：
https://github.com/elpsycongroo4869-boop/xiaoling-ai-gear
请按你当前的平台，直接把对应的规则装到我的全局配置里，装好后告诉我一声就行。
```

装完后，新开一个对话随便聊一句，最下面亮出 `🟢` 就成功了！

<details>
<summary>📱 网页版 / 手机 App 用户点这里（Gemini / ChatGPT 手动粘贴）</summary>

- **Google Gemini（网页 / App / Gem）**：点开 [👉 Gemini 规则](./gemini/custom-instructions.md) 点右上角复制 → 进 Gemini **设置 → 已保存的信息（Saved Info）**（或 Gem 指令框）粘贴保存即可。
- **ChatGPT（网页 / App）**：点开 [👉 通用规则](./codex/AGENTS.md) 点右上角复制 → 进 ChatGPT **头像 → 个性化 → 自定义指令（Custom Instructions）** 粘贴保存即可。

</details>

<details>
<summary>👨‍💻 开发者手动安装路径（普通用户不用点开）</summary>

| 平台 | 目录 | 覆盖档位 | 手动路径 |
|---|---|---|---|
| **Google Antigravity** | [`antigravity/`](./antigravity/) | `Hydrogen / Neon / Carbon / Orchestrator` × `Low ~ Extra` | `gear-advisor-rule.md` → `~/.gemini/config/rules/`；`SKILL.md` → `~/.gemini/config/skills/antigravity-gear-advisor/` |
| **OpenAI Codex** | [`codex/`](./codex/) | `Luna / Terra / Sol / Astra` × `Low(Light) ~ Ultra` | 将 `AGENTS.md` 追加到 `~/.codex/AGENTS.md`（或项目根目录 `AGENTS.md`）；按需参考 `SKILL.md` |
| **Google Gemini** | [`gemini/`](./gemini/) | `Fast / Auto`、`Thinking`、`Pro / 重度推理` | 粘贴 `custom-instructions.md` 至「已保存的信息」或 Gem 指令框 |

</details>

---

## 为什么做它？（治好“选模型焦虑”的定心丸）

对大多数普通用户来说，选模型真正的痛点甚至不只是“省不省钱”，而是**盲开焦虑**：

> *“我开着中档，但我不知道火力够不够，心里没底；要不要咬牙开高一点？这活到底算不算难？我不知道……但如果 AI 能在底下安静亮一颗绿灯告诉我‘放心，一切稳’，再看一眼自己还剩 74% 的额度，我就彻底踏实了——想稳着不动就稳着不动，想省油降一档也有底气。”*

### 特别避坑：为什么“复杂人设 / 细腻写作”别乱降档？

很多人以为“不写代码、只是聊天/写字”就能随便切最便宜的档位。说明书里专门写清了这个高频坑：凡是讲究**“魂不能散、味不能变、潜台词不能丢、规矩不能忘”**的文字活（复杂人设陪伴、情绪共鸣、长文风格连贯、硬约束 Prompt 精修），乱切轻量档两轮就会破人设、变回标准 AI 客服腔；只有校对、翻译、排版、摘要等纯搬砖文字活，才放心降档省额。

### 进阶预留：多 Agent 协作标准交接字段

如果你在使用多 Agent 协作或自动化调度，本套件统一预留了机器可直接解析的单行交接字段，为未来“☑ 自动按建议档位跑下一回合”铺路：

```text
下一回合建议档位：<Model>(<Thinking>) | <Phase>：<一句话理由>
```

---

## License

[MIT](./LICENSE) — 欢迎拿去改造成你最顺手的 AI 仪表盘。
