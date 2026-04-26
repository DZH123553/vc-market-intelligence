---
name: vc-market-intelligence
description: Daily autonomous market intelligence for an early-stage VC investor focused on AI applications, smart hardware/embodied AI, and Web3 (especially agentic payment infrastructure). Triggers when the user asks for "daily report", "market intelligence", "investment digest", "行业日报", "投资日报", "每日调研", or when scheduling daily research on AI/hardware/Web3 markets. Generates a structured daily brief with funding rounds, product launches, regulatory updates, and thesis-aligned signals, saved as markdown + docx.
---

# VC Market Intelligence — Daily Brief Generator

## Purpose
Generate a focused daily brief covering new signals from the last 24 hours across three pillars (AI apps / smart hardware / Web3). Do not repeat information from prior briefs unless there is a material update.

## Pre-Flight Checklist

1. Read `references/thesis.md` for investment philosophy.
2. Read `references/search-queries.md` for query templates.
3. Check today's date and scope searches to the last 24 hours.
4. Check the most recent prior brief to avoid duplication.

## Research Workflow

### Phase 1: Parallel Intelligence Gathering

Launch 4 parallel SearchWeb bundles:

- **Bundle A — AI Applications** (4-5 queries, EN+CN)
- **Bundle B — Smart Hardware / Robotics** (3-4 queries, EN+CN)
- **Bundle C — Web3 / Agentic Payment** (3-4 queries, EN+CN)
- **Bundle D — VC Market Meta** (2-3 queries, EN+CN)

### Phase 2: Deduplication & Signal Filtering

**Deduplication**: Check against the most recent prior brief. Skip signals with no material new development.

**Signal Quality Filter**:

| Priority | Signal Type | Action |
|----------|-------------|--------|
| **P0** | New funding round in thesis-aligned sector (last 24h) | Include with full details |
| **P0** | Product launch / GA from tracked company (last 24h) | Include |
| **P0** | Regulatory change | Include |
| **P1** | Strategic partnership / M&A | Include if new |
| **P1** | Tier-1 VC thesis publication | Summarize |
| **P2** | General commentary, rehashed news | Skip |

**Stage filter for early projects table**: Only seed, angel, pre-A, and A rounds.

### Phase 3: Deep Dives (Conditional)

For unfamiliar companies or ambiguous developments, use FetchURL to read full articles.

## Report Structure

Generate `VC_Daily_Brief_YYYYMMDD.md`:

```markdown
# VC投资日报 — YYYY年MM月DD日

> 本期核心信号：[1-3句话总结当天最重要的新发现]

---

## 一、AI应用层信号

### 🔥 高优先级
[Funding rounds, product launches, regulatory changes from LAST 24H ONLY]
- For EVERY company/product appearing for the FIRST TIME in any brief: add 1-2 sentences of background (what it does, founded when, key backers).
- For early-stage funding (seed/angel/pre-A/A): always list investors. If undisclosed, write "投资方未披露".
- State facts only. No evaluative language.

### 📌 中优先级
[Partnerships, acquisitions, notable thesis publications from last 24h]
- Same rule: first-time companies get background intro.
- Early-stage funding must list investors or "未披露".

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

[Top VC moves, new fund closings, valuation trends from last 24h]

## 五、今日值得跟踪的早期项目

| 公司 | 领域 | 轮次 | 金额 | 领投方 | 背景与功能 |
|------|------|------|------|--------|-----------|

RULES for this table:
- Only seed, angel, pre-A, and A rounds.
- Always list lead investor(s). If undisclosed, write "未披露".
- Add 1-2 sentence background for first-time mentions.

## 六、今日火花

[Connect today's factual signals to the user's investment philosophy. What new opportunities or pattern shifts do these facts reveal? Keep analytical but grounded in facts.]

---

*本日报由自主调研生成，不构成投资建议。*
```

### Writing Rules

1. **First-time company background**: Every company/product appearing for the first time in ANY brief must have 1-2 sentences: what it does, founded when, notable backers.
2. **Investor disclosure for early rounds**: For seed/angel/pre-A/A rounds, always list investors. If not disclosed, explicitly write "投资方未披露".
3. **Facts only in sections 1-5**: No evaluative language. No predictions. No "this proves...". Save analysis for section 6.
4. **No repetition**: Skip signals already covered in prior briefs with no material update.
5. **Concise**: Each signal 2-4 sentences max.
6. **Bilingual**: English company names with Chinese translations.

## Output & Delivery

1. Save markdown to: `/Users/dingzhaohang/Desktop/高榕/日报/一级/VC_Daily_Brief_YYYYMMDD.md`
2. Convert to docx:
   ```bash
   pandoc "/Users/dingzhaohang/Desktop/高榕/日报/一级/VC_Daily_Brief_YYYYMMDD.md" \
     -o "/Users/dingzhaohang/Desktop/高榕/日报/一级/VC_Daily_Brief_YYYYMMDD.docx" \
     --toc --toc-depth=2
   ```
3. Confirm both files exist and report file sizes.
4. Present 3-5 bullet summary in chat.

## Anti-Patterns

- Do NOT skip investor names for early-stage rounds.
- Do NOT skip background intros for first-time company mentions.
- Do NOT include signals older than 48 hours unless materially updated today.
- Do NOT repeat yesterday's signals.
- Do NOT write evaluative language outside section 6.
- Do NOT include B+ / growth companies in the early projects table.
- Do NOT spend more than 20 minutes on research.
