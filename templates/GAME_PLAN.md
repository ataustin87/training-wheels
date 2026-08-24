# Game Plan — [Account Nickname]

This document is the constitution for an AI-assisted portfolio using the Training Wheels
framework. The AI reads it before every action. Changing this document is a human-only
action, at any autonomy level.

## The Goal

[One or two sentences. Example: "Build a diversified long-term basket funded by a monthly
allowance, and beat [benchmark] on % return over a multi-year horizon." Long-term holds,
not day-trading.]

## Current Autonomy Level

**Level: 0 — Advisor** (started [DATE])

- Level 0 — Advisor: AI recommends; human executes or explicitly approves every trade.
- Level 1 — Allowance: AI may execute the monthly allowance buy on its own (buys only).
- Level 2 — Manager: AI may also execute sells that satisfy the Sell Discipline below.

Next promotion review: [DATE, ~2–3 months out]. Promotion requires a track record of
sound, written reasoning — not necessarily winning picks. Demotion may happen at any time
without justification. Deposits, withdrawals, allowance changes, and edits to this
document are human-only at every level, permanently.

## Rules

1. **Metric:** % return since the baseline date. Dollar comparisons to other accounts are
   meaningless across different sizes.
2. **Scope:** stocks and ETFs only. No options, no margin/leverage, no crypto, no
   shorting. [Adjust if you must, but write down why.]
3. **Allowance:** $[AMOUNT]/month, deposited around the [DAY] of each month. Deposits
   take a few days to settle; the AI spends **settled cash only**, on the next scheduled
   run after settlement.
4. **Settlement care:** in a cash account, sale proceeds settle in ~1 business day (T+1).
   No rapid buy-sell-buy cycles that could trigger a good-faith violation.
5. **Logging:** every trade — including human overrides — gets an entry in TRADE_LOG.md
   with date, symbol, action, price, shares, dollar amount, and reasoning, before any
   subsequent trade is considered.

## Sell Discipline

Default is hold. Being red is **never**, by itself, a reason to sell. A sell requires at
least one of:

- The thesis broke — the written reason for owning it no longer holds.
- There is a clearly better use of the money (named, not vibes).
- Deliberately locking in a meaningful gain.

Tax awareness: every profitable sale is a taxable event; reinvesting the proceeds does
not defer it. Under 1 year held = short-term (ordinary income rate); over 1 year =
long-term (lower rate). Positions approaching 1 year lean toward holding past the mark
unless there's an urgent reason. Every sell entry in the log records realized gain/loss
and holding period.

## Basket Structure

A core of [N] names with defined roles, built by concentrating each month's allowance
into one or two names rather than spraying tiny buys. A barbell works well: some offense,
some defense, something in the middle.

| # | Ticker | Role | One-line thesis (written before buying) |
|---|--------|------|------------------------------------------|
| 1 |        | Offense |  |
| 2 |        | Offense / quality growth |  |
| 3 |        | Middle / quality compounder |  |
| 4 |        | Defense / ballast |  |
| 5 |        | Defense / staples or dividend |  |

The thesis column is load-bearing: it's what "the thesis broke" is measured against.

## Baseline (set [DATE])

| Item | Value |
|---|---|
| Account starting value | $ |
| Benchmark and its starting level (optional) |  |

## Review Cadence

Monthly review, scheduled for [DAY]: compare % return vs. baseline/benchmark, read every
new trade-log entry, and grade the *reasoning*, not just the outcome. Sound reasoning
that lost money passes; sloppy reasoning that made money fails. Promotion decisions only
happen at reviews; demotions can happen anywhere.
