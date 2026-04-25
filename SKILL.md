---
name: vc-market-intelligence
description: Daily autonomous market intelligence for an early-stage VC investor focused on AI applications, smart hardware/embodied AI, and Web3 (especially agentic payment infrastructure). Triggers when the user asks for "daily report", "market intelligence", "investment digest", "行业日报", "投资日报", "每日调研", or when scheduling daily research on AI/hardware/Web3 markets. Generates a structured daily brief with funding rounds, product launches, regulatory updates, and thesis-aligned signals, saved as markdown + docx to the user's output directory.
---

# VC Market Intelligence — Daily Brief Generator

## Purpose
Generate a focused, high-signal daily investment intelligence brief aligned with the user's three-pillar thesis (AI apps / smart hardware / Web3) and core philosophy: "products that make humans dumber and agents smarter."

## Pre-Flight Checklist (Before Starting Research)

1. Read `references/thesis.md` to internalize the user's investment philosophy, discipline rules, and geographic allocation.
2. Read `references/search-queries.md` to get the day's search query templates.
3. Check today's date and determine the target date range for searches (last 24–48 hours).

## Research Workflow

### Phase 1: Parallel Intelligence Gathering (High Freedom)

Launch 3–4 parallel SearchWeb calls covering the three pillars. Use the query templates from `references/search-queries.md` but adapt keywords to the current date and any recent context from prior briefs.

**Recommended parallel search bundles:**

- **Bundle A — AI Applications** (4–5 queries):
  - `AI agent startup funding [this week/month]`
  - `vertical AI legal healthcare finance raise 2026`
  - `coding agent Cursor competitor launch 2026`
  - `consumer AI product viral growth 2026`
  - `enterprise AI workflow automation deal`

- **Bundle B — Smart Hardware / Robotics** (3–4 queries):
  - `humanoid robot funding embodied AI 2026`
  - `robotics brain model VLA 2026`
  - `AI glasses earbuds consumer hardware launch`
  - `China robotics startup IPO funding 2026`

- **Bundle C — Web3 / Agentic Payment** (3–4 queries):
  - `agentic payment x402 ERC-8004 stablecoin 2026`
  - `RWA tokenization real world asset funding 2026`
  - `crypto VC funding AI web3 convergence`
  - `DePIN AI compute network launch`

- **Bundle D — VC Market Meta** (2–3 queries):
  - `top VC funding rounds this week AI crypto`
  - `a16z Sequoia new investment thesis 2026`
  - `AI unicorn valuation IPO 2026`

Also run Chinese-language queries in parallel for domestic market coverage. Chinese queries are essential for smart hardware/robotics and some AI application segments.

### Phase 2: Signal Filtering & Prioritization

For each result, apply the **Signal Quality Filter**:

| Priority | Signal Type | Action |
|----------|-------------|--------|
| **P0** | New funding round ($5M+) in thesis-aligned sector | Include with full details |
| **P0** | Product launch / GA from portfolio-relevant company | Include with analysis |
| **P0** | Regulatory change affecting stablecoins, RWA, AI, or robotics | Include immediately |
| **P1** | Strategic partnership (big tech + startup) | Include if thesis-relevant |
| **P1** | M&A / acquisition in focus sectors | Include with valuation |
| **P1** | New thesis publication from tier-1 VC (a16z, Sequoia, etc.) | Include key insight |
| **P2** | General market commentary, opinion pieces | Summarize briefly or skip |
| **P2** | Non-thesis sectors (general SaaS, fintech without AI/Web3 angle) | Skip unless exceptional |

Apply the user's **Three Discipline Rules** as a second filter:
1. Does this represent "subtraction" (reducing user cognitive load) or "addition"?
2. Does it have a closed commercial loop, or is it just a tool?
3. Does it have a data flywheel effect?

### Phase 3: Deep Dives (Conditional)

For any P0 signal that is ambiguous or requires more context, use FetchURL to read the full article, or use additional targeted SearchWeb queries to fill gaps. Do NOT deep-dive on every signal — only those that could meaningfully shift the investment landscape or reveal a new company worth tracking.

If the user has granted browser access and a specific source (e.g., x.com, Crunchbase, 36kr) requires dynamic content, use the webbridge (kimi-webbridge) to navigate and extract. Otherwise stick to SearchWeb + FetchURL.

## Report Structure

Generate a markdown file named `VC_Daily_Brief_YYYYMMDD.md` with the following structure:

```markdown
# VC投资日报 — YYYY年MM月DD日

> 本期核心信号：[一句话总结当天最重要的1-3个发现]

---

## 一、AI应用层信号

### 🔥 高优先级
[Funding rounds, product launches, regulatory changes — with amount, lead investor, thesis alignment analysis]

### 📌 中优先级
[Partnerships, acquisitions, notable thesis publications]

### 💡 观察
[Interesting but not actionable signals]

## 二、智能硬件/具身智能信号

### 🔥 高优先级
...

### 📌 中优先级
...

### 💡 观察
...

## 三、Web3 / Agentic Payment信号

### 🔥 高优先级
...

### 📌 中优先级
...

### 💡 观察
...

## 四、一级市场风向标

[Top VC moves, new fund closings, valuation trends, IPO/market exit signals]

## 五、今日值得跟踪的新公司/项目

| 公司 | 领域 | 轮次/阶段 | 亮点 | 下一步动作 |
|------|------|----------|------|-----------|

## 六、第一性原理快评

[1-2 paragraphs applying the user's philosophy to today's signals. What does this mean for the "humans dumber, agents smarter" thesis? Any Web3/agentic payment infrastructure implications?]

---

*本日报由自主调研生成，不构成投资建议。*
```

### Report Quality Standards

- **Concise**: Each signal should be 2–4 sentences, not a full article rewrite.
- **Actionable**: Every P0 signal must include "Why it matters for your thesis" context.
- **Quantified**: Include funding amounts, valuations, user numbers, revenue metrics when available.
- **Bilingual**: Company names and key terms should include English + Chinese where relevant.
- **Honest**: If a day has no high-priority signals, say so. Do not inflate low-quality news.

## Output & Delivery

1. Save the markdown file to: `/Users/dingzhaohang/Desktop/高榕/日报/VC_Daily_Brief_YYYYMMDD.md`
2. Convert to docx using pandoc:
   ```bash
   pandoc "/Users/dingzhaohang/Desktop/高榕/日报/VC_Daily_Brief_YYYYMMDD.md" \
     -o "/Users/dingzhaohang/Desktop/高榕/日报/VC_Daily_Brief_YYYYMMDD.docx" \
     --toc --toc-depth=2
   ```
3. Confirm both files exist and report file sizes to the user.
4. Present a brief executive summary (3–5 bullets) of the day's top signals in the chat.

## Scheduling (Optional / User-Managed)

This skill is designed for daily use. The user can invoke it manually each morning, or set up a system cron/scheduler to trigger Kimi CLI with a prompt like:

```bash
kimi "Run my daily VC market intelligence brief"
```

The skill itself does not manage scheduling — it provides the workflow for generating the brief when invoked.

## Anti-Patterns to Avoid

- Do NOT spend more than 15–20 minutes on research. Speed beats comprehensiveness for a daily brief.
- Do NOT include general tech news unrelated to the three pillars.
- Do NOT write lengthy summaries of articles — extract the signal, discard the noise.
- Do NOT duplicate yesterday's signals. Focus on what is NEW.
- Do NOT generate speculative price predictions or trading advice.
