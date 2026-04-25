---
name: vc-market-intelligence
description: Daily autonomous market intelligence for an early-stage VC investor focused on AI applications, smart hardware/embodied AI, and Web3 (especially agentic payment infrastructure). Triggers when the user asks for "daily report", "market intelligence", "investment digest", "行业日报", "投资日报", "每日调研", or when scheduling daily research on AI/hardware/Web3 markets. Generates a structured daily brief with funding rounds, product launches, regulatory updates, and thesis-aligned signals from the last 24 hours only, saved as markdown + docx to the user's output directory.
---

# VC Market Intelligence — Daily Brief Generator

## Purpose
Generate a focused daily investment intelligence brief covering ONLY new signals from the last 24 hours. Do not repeat information from prior briefs unless there is a material update. Align with the user's three-pillar thesis (AI apps / smart hardware / Web3) and core philosophy.

## Pre-Flight Checklist

1. Read `references/thesis.md` for investment philosophy, discipline rules, and geographic allocation.
2. Read `references/search-queries.md` for query templates.
3. Check today's date and scope searches to the last 24 hours.
4. Check the most recent prior brief (if exists) to avoid duplication.

## Research Workflow

### Phase 1: Parallel Intelligence Gathering

Launch 4 parallel SearchWeb bundles. Adapt query date ranges to "today" / "yesterday" / the current date. Include Chinese media names (量子位, 新智元, 36氪, etc.) in Chinese queries to surface high-signal domestic coverage.

- **Bundle A — AI Applications** (4-5 queries, EN+CN)
- **Bundle B — Smart Hardware / Robotics** (3-4 queries, EN+CN)
- **Bundle C — Web3 / Agentic Payment** (3-4 queries, EN+CN)
- **Bundle D — VC Market Meta** (2-3 queries, EN+CN)

For WeChat/public account content: search with media name + topic keywords. Example: `量子位 AI Agent 融资 今日`.

### Phase 2: Deduplication & Signal Filtering

**Deduplication rule**: Before including any signal, check against the most recent prior brief. If the same company/project appeared in the last brief with no material new development (new funding round, new product, new regulatory event), skip it entirely.

**Signal Quality Filter**:

| Priority | Signal Type | Action |
|----------|-------------|--------|
| **P0** | New funding round in thesis-aligned sector (last 24h) | Include with full details |
| **P0** | Product launch / GA from tracked company (last 24h) | Include |
| **P0** | Regulatory change affecting stablecoins, RWA, AI, robotics | Include |
| **P1** | Strategic partnership / M&A in focus sectors | Include if new |
| **P1** | New thesis publication from tier-1 VC | Summarize key insight |
| **P2** | General commentary, opinion, rehashed news | Skip |

**Stage filter for startups**: Only include seed, angel, pre-A, and A rounds in the "值得跟踪的新公司" table. Exclude B+ rounds and growth rounds from that section (they can appear as P0/P1 signals in sector sections).

### Phase 3: Deep Dives (Conditional)

For any P0 signal about an unfamiliar company or ambiguous development, use FetchURL to read the full article. Add 1-2 sentences of background if the company/product is appearing for the first time in any brief.

## Report Structure

Generate a markdown file named `VC_Daily_Brief_YYYYMMDD.md` with the following structure:

```markdown
# VC投资日报 — YYYY年MM月DD日

> 本期核心信号：[一句话总结当天最重要的1-3个新发现]

---

## 一、AI应用层信号

### 🔥 高优先级
[Funding rounds, product launches, regulatory changes from LAST 24 HOURS ONLY]
- For each signal: state the FACT (who, what, when, how much). No evaluative language.
- If a company/product appears for the first time: add 1-2 sentences of background (what it does, founded when, key backers).

### 📌 中优先级
[Partnerships, acquisitions, notable thesis publications from last 24h]

### 💡 观察
[Interesting but not actionable signals from last 24h]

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

[Top VC moves, new fund closings, valuation trends, IPO/exit signals from last 24h]

## 五、今日值得跟踪的早期项目

| 公司 | 领域 | 轮次 | 金额 | 领投方 | 背景与功能 |
|------|------|------|------|--------|-----------|

NOTE: Only include seed, angel, pre-A, and A rounds. Add 1-2 sentence background for first-time mentions.

## 六、今日火花

[Connect today's factual signals to the user's investment philosophy. What new opportunities or pattern shifts do these facts reveal when viewed through the lens of "products that make humans dumber and agents smarter"? What does it mean for agentic payment infrastructure? Keep this section analytical but grounded in today's facts.]

---

*本日报由自主调研生成，不构成投资建议。*
```

### Writing Rules

1. **Facts only in sections 1-5**: State what happened. No adjectives like "groundbreaking", "massive", "exciting". No predictions. No "this proves..." or "this means...". Save analysis for section 6 only.
2. **No repetition**: If a company was covered yesterday with no new development today, do not mention it.
3. **Background for first mentions**: When a company/product appears for the first time in any brief, add 1-2 sentences: what it does, founded when, notable backers.
4. **Concise**: Each signal 2-4 sentences max.
5. **Quantified**: Include amounts, valuations, user numbers when available.
6. **Bilingual**: English company names with Chinese translations where relevant.

## Output & Delivery

1. Save markdown to: `/Users/dingzhaohang/Desktop/高榕/日报/VC_Daily_Brief_YYYYMMDD.md`
2. Convert to docx:
   ```bash
   pandoc "/Users/dingzhaohang/Desktop/高榕/日报/VC_Daily_Brief_YYYYMMDD.md" \
     -o "/Users/dingzhaohang/Desktop/高榕/日报/VC_Daily_Brief_YYYYMMDD.docx" \
     --toc --toc-depth=2
   ```
3. Confirm both files exist and report file sizes.
4. Present 3-5 bullet summary of new signals in chat.

## Anti-Patterns

- Do NOT include signals older than 48 hours unless they have a material update today.
- Do NOT repeat yesterday's signals.
- Do NOT write evaluative language in sections 1-5.
- Do NOT include B+ / growth-stage companies in the "early projects" table.
- Do NOT include general tech news unrelated to the three pillars.
- Do NOT spend more than 15-20 minutes on research.
