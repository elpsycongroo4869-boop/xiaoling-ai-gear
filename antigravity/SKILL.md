---
name: antigravity-gear-advisor
description: >-
  AI Gear Advisor V1.2 for Google Antigravity.
  Activates when the user asks which model/thinking level to pick, requests a
  gear check, evaluates downgrade quality loss (including complex persona and
  nuanced writing), or outputs a standardized next-turn gear field for
  multi-agent handoffs. Pure text, zero external dependencies.
---

# 🚦 Gear Advisor｜Google Antigravity 定档说明书（V1.2）

> **适用范围**：Google Antigravity（Hydrogen / Neon / Carbon / Orchestrator + Low / Medium / High / Extra）｜**依赖**：纯文本，零 API / 零 MCP / 零脚本。

---

## 1. Google Antigravity 档位全景图（4 车型 × 4 思考深度）

### 1.1 车型定位

| 车型 | 定位大白话 | 支持思考深度 | 最擅长场景 | 省油 / 防翻车提示 |
|---|---|---|---|---|
| **Hydrogen** | 敏捷快跑轻骑兵 | Low / Medium / High / Extra | 查资料整理、格式转换、简单改字/小脚本、清晰单步执行、收尾杂活、日常问答 | 跑得快最省额；但**复杂多约束、深度架构、细腻人设**容易漏细节或变“客服腔” |
| **Neon** | 全能主力均衡车 | Low / Medium / High / Extra | 日常主力开发、多文件常规改动、中等复杂度排障、复杂人设/高质量长文写作、Prompt/Skill 精修 | 性价比最高的主力档；多数正经活从 `Neon (Medium)` 起步最稳 |
| **Carbon** | 重装深度架构师 | Low / Medium / **High**（无 Extra） | 顶层架构设计、疑难根因审计、长链路多约束系统规划、高难度跨模块方案拍板 | 额度贵、响应偏慢；只用来“想明白/定盘子”，别拿它干批量体力活 |
| **Orchestrator** | 军师+快枪手组合 | 规划模型（Carbon/Neon）+ 执行模型（Hydrogen） | 跨多文件大型重构、端到端功能落地、既要全局不跑偏又要批量改代码跑测试的长活 | 规划不省脑子、动手不烧冤枉钱；单轮小活没必要开，大活真香 |

### 1.2 思考深度

| 深度 | 一句话口诀 | 典型用途 |
|---|---|---|
| **Low** | 照着做就行，别瞎琢磨 | 翻译、抄格式、单点查询、固定模板 |
| **Medium**（默认） | 拿不准先挂它，进可攻退可守 | 绝大多数日常开发与创作 |
| **High** | 容易漏坑的活，多想两步再落笔 | 多方权衡、边界条件多、强约束一致性任务 |
| **Extra** (`xhigh`) | 常规活别常开，专门啃硬骨头 | 死锁/隐蔽 Bug 根因、复杂算法推演（仅 Hydrogen/Neon 支持） |

---

## 2. 两层极简换挡灯规则（单灯常驻 + 横线 `⏭️` 对齐）

- **第一层**：每轮末尾只亮 1 颗灯珠（`🟢` / `🟡` / `🔴`），零废话、极省字。
- **第二层**：仅需换挡提醒时，在灯珠下一行画横线 `---`，再以 `⏭️ ` 开头写 1 句说明。
- **防唠叨冷却**：省油提醒同一话题/阶段**只提 1 次**；用户没换档继续聊，后续彻底静音只留单颗 `🟢`。
- **随时口令唤醒**：说一句「帮我查一下现在的档位合不合适 / 看看档位」，无视静音立刻体检。

---

## 3. 避坑专章：复杂人设 / 细腻写作降档损耗大白话

| 任务类型 | 降档到 `Hydrogen (Low/Medium)` 会发生什么 | 推荐安全底线 |
|---|---|---|
| **复杂人设扮演 / 贴心陪伴 / 性格反差** | 聊两轮就**破人设（OOC）**，口癖丢失，遇复杂情绪瞬间切回“标准 AI 客服腔”。 | **`Neon (Medium)`** 起步 |
| **细腻情绪对话 / 潜台词与分寸感** | 只听字面意思，接不住言外之意和玩笑梗，回复像教科书总结。 | **`Neon (Medium)`** |
| **高风格密度写作 / 长文连贯创作** | 文风漂移、设定前后打架、堆砌 AI 味套话。 | **`Neon (Medium~High)`** |
| **带硬约束的 Prompt / Skill / 规则精修** | 容易顾头不顾尾，修新规则把旧红线改丢。 | **`Neon (Medium~High)`** |
| **真正能放心省油的文字活** | 错别字校对、中英直译、固定格式排版、已知要点扩/缩写、摘要提取。 | **`Hydrogen (Low~Medium)`** |

---

## 4. 通用多 Agent 交接标准字段（为自动化调度预留）

```text
下一回合建议档位：<Model>(<Thinking>) | <Phase>：<一句话理由>
```

```json
{
  "next_turn_gear": {
    "provider": "google_antigravity",
    "model": "Neon",
    "thinking": "Medium",
    "phase": "开发",
    "reason": "常规单模块改代码与本地自测，均衡省油",
    "auto_apply_eligible": true
  }
}
```
