# 🚲 Training Wheels

**A fail-safe framework for giving an AI agent a real brokerage account — without letting it crash.**

Training Wheels is not a trading bot. There is no code in this repo, no API keys, no
credentials, and nothing that executes trades. It is a **governance template**: a set of
plain-markdown documents that define the rules, limits, and trust ladder for letting an AI
assistant (like Claude with the Robinhood connector) manage a small, real-money portfolio.

The AI does the research and the paperwork. You keep the keys. Autonomy is earned, never
assumed.

## The core ideas

**1. The Allowance.**
You fund the account with a fixed monthly amount — small enough that losing all of it is a
lesson, not a disaster. The AI decides how to invest each month's allowance within the
rules you set. It never touches money outside the account.

**2. The Training Wheels (autonomy ladder).**
The AI starts with zero authority and earns more through a documented track record:

| Level | What the AI may do on its own | Everything else |
|-------|-------------------------------|-----------------|
| 0 — Advisor | Nothing. Research and recommendations only. | You place every trade. |
| 1 — Allowance | Invest each month's deposit (buys only) via a scheduled task. | Sells and one-off trades need your explicit go-ahead. |
| 2 — Manager | Buys and rule-bound sells. | Withdrawals, deposits, and rule changes stay human-only, forever. |

Promotion between levels is your call, made at a scheduled review after a defined period
(we suggest 2–3 months per level). Demotion can happen any time, for any reason.

**3. The Paper Trail.**
Every trade gets logged with its reasoning *before* the next one happens. Every scheduled
run ends with the AI producing a one-page **PDF report card** — holdings, % return vs.
baseline, what it did and why, and what it's watching. If the AI can't explain a decision
in writing, it doesn't make the decision.

**4. Sell Discipline.**
Being down is never, by itself, a reason to sell. Selling requires a broken thesis, a
clearly better use of the money, or a deliberate decision to lock in a gain — and the tax
consequences get written down every time.

## The system at a glance

```mermaid
flowchart LR
    A[Level 0<br/>Advisor] -->|2–3 months of<br/>sound reasoning| B[Level 1<br/>Allowance]
    B -->|2–3 months of<br/>sound reasoning| C[Level 2<br/>Manager]
    C -.->|demotion: instant,<br/>any time, no reason| A
```

```mermaid
flowchart LR
    D[Deposit<br/>allowance] --> S[Settle<br/>a few days] --> R[Research<br/>vs. game plan] --> B[Buy<br/>1–2 names] --> L[Log<br/>reasoning] --> P[Report card<br/>PDF] --> V[Review<br/>human] --> D
```

## What's in this repo

```
training-wheels/
├── README.md              ← you are here
├── SETUP_GUIDE.md         ← step-by-step setup, designed for the AI to walk you through
├── VISUAL_GUIDE.pdf       ← one-page visual overview; the AI shares this on first run
└── templates/
    ├── GAME_PLAN.md       ← the constitution: rules, autonomy level, basket, baseline
    └── TRADE_LOG.md       ← the paper trail: one entry per trade, reasoning required
```

## Quick start

1. Read `SETUP_GUIDE.md` — or better, paste its starter prompt into your AI assistant and
   let it walk you through setup conversationally. That's the intended experience.
2. Copy the two templates into a folder your AI assistant can read and write.
3. Fill in the game plan together, set your monthly allowance, and start at **Level 0**.

No developer tools, no API keys, no code. If your brokerage offers an official AI
connector (Robinhood does, for eligible accounts), the brokerage's own setup flow handles
the connection — this framework only assumes your AI can see the account and, at higher
levels, place orders you've authorized.

## Why so cautious?

Because the interesting problem isn't whether an AI can trade — it's whether you can
build a trust structure around it that survives the AI being wrong. Markets guarantee it
will sometimes be wrong. A framework that only works when the AI is right isn't a
framework; it's a coin flip with extra steps.

Training Wheels is designed so that the worst realistic outcome is losing a small monthly
allowance slowly, with a written record of exactly why — which is also how you'd want a
human junior money manager to fail, if they were going to.

## Disclaimer

This is an educational template, not financial advice. Nothing here recommends any
security, strategy, or brokerage. AI assistants make mistakes, markets lose money, and you
are responsible for every trade in your account regardless of who — or what — suggested
it. Only use money you can afford to lose, and read your brokerage's terms for AI/agentic
account access before connecting anything.

## License

MIT — copy it, fork it, adapt it. See `LICENSE`.
