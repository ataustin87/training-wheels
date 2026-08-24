# Setup Guide

The fastest way through this guide is to not read it alone. Paste the starter prompt below
into your AI assistant and let it walk you through each step, ask you the questions, and
fill in the templates with you. That's the intended experience — the AI is the setup
wizard.

## The starter prompt

Copy this into a new conversation with your AI assistant:

> I want to set up the Training Wheels framework from this repo to let you help manage a
> small real-money portfolio. Start by showing me VISUAL_GUIDE.pdf so I can see the whole
> system on one page. Then walk me through SETUP_GUIDE.md step by step: ask me the
> questions one at a time, fill in templates/GAME_PLAN.md with my answers, and start me at
> autonomy Level 0. Don't skip the safety questions.

The rest of this document is what the AI will walk you through.

---

## Step 1 — Prerequisites (human-only, ~15 minutes)

You need three things before the AI can do anything useful:

1. **A brokerage account the AI is allowed to see.** If your brokerage offers an official
   AI connector (Robinhood offers agentic account access for eligible customers), enable
   it through the **brokerage's own setup flow** — in their app or website, on their
   terms. This framework contains no API keys, tokens, or connection code, and never will.
   The brokerage and your AI provider handle authentication between themselves; if any
   guide asks you to paste a secret key into a chat window, close the guide.
2. **A separate account or sub-account for the experiment.** Never point this framework at
   your main portfolio. The whole design assumes the AI's sandbox is money you can lose.
3. **A folder your AI assistant can read and write** (most desktop AI apps let you connect
   a local folder). This is where the game plan and trade log will live.

## Step 2 — Copy the templates

Put `templates/GAME_PLAN.md` and `templates/TRADE_LOG.md` into that folder. These two
files are the entire system: one is the constitution, one is the paper trail.

## Step 3 — Fill in the game plan (with the AI, ~30 minutes)

Work through `GAME_PLAN.md` top to bottom. The AI should ask you, at minimum:

- **What's the monthly allowance?** Pick a number that would sting slightly but change
  nothing if it went to zero. For most people that's $25–$200/month. Smaller is smarter
  at the start — the framework works identically at $25 and $2,000, and you can raise it
  later as trust builds.
- **What's in scope?** We recommend stocks and ETFs only: no options, no margin, no
  crypto, no shorting. Boring is the point.
- **What's the basket structure?** A small core of names (5 is a good number) with
  defined roles — some offense, some defense — rather than a new idea every month.
- **What's the sell discipline?** Copy the template's default unless you have a strong
  reason not to: red is not a reason to sell, and every sell gets its tax consequence
  written down.
- **When are reviews?** Monthly at minimum. Put it on a calendar.

## Step 4 — Record the baseline

Before any trade, write down the account's starting value and the date in the game plan's
Baseline section. If you want a benchmark to compare against (an index, or another account
of yours), record its starting value too. Performance claims without a baseline are
storytelling.

## Step 5 — Start at Level 0

The AI's first job is **recommendations only**. For at least the first month or two:

- The AI researches and proposes what to do with each month's allowance, in writing,
  with reasoning.
- **You** place the trades (or explicitly approve each one, if your connector supports
  order placement).
- Every executed trade gets an entry in `TRADE_LOG.md` — date, symbol, action, price,
  amount, and the reasoning. No exceptions, including your own overrides.

This period isn't busywork. It's where you learn how the AI reasons, and the AI learns
your risk tolerance — and it produces the track record that justifies (or doesn't) the
next step.

## Step 6 — The monthly rhythm (optional scheduled task)

Once you're comfortable, most AI assistants can run a scheduled task. Set one up to run a
few days after your monthly deposit (deposits take a few days to settle — the task should
spend settled cash, not pending deposits). The task's job, in plain language:

> Check settled cash in the account. Research the best use of it consistent with
> GAME_PLAN.md — first complete the core basket, then top up the best value among
> existing holdings. At Level 0–1: buys only, never sell. Review the order before
> placing, then log it in TRADE_LOG.md with reasoning. If no cash has settled, do
> nothing and note that instead. Finish every run by generating a one-page PDF report
> card in my folder: current holdings, % return vs. baseline, what you did and why,
> and what you're watching for next run.

At Level 0, change "place it" to "draft it and wait for my approval."

The report card is a built-in part of the loop, not an extra. It turns the paper trail
into something you'll actually read — and stacking them up over months gives you the
evidence file for promotion decisions. Ask your AI to match the report's look to
VISUAL_GUIDE.pdf so the whole system feels like one product.

## Step 7 — Promotions (and demotions)

At each scheduled review, look at the trade log and ask: were the reasons sound, even for
the picks that lost money? Sound reasoning that lost is acceptable; sloppy reasoning that
won is not. After 2–3 months of sound process:

- **Level 0 → 1:** the AI may execute the monthly allowance buy on its own via the
  scheduled task. Everything else still requires your go-ahead.
- **Level 1 → 2:** the AI may also execute sells that satisfy the game plan's sell
  discipline, each logged with realized gain/loss and tax note.

Demotion is instant and requires no justification. It's your money. And some things never
get delegated at any level: deposits, withdrawals, changing the allowance, and editing
the rules themselves are human-only, permanently.

## Troubleshooting honesty

Two failure modes to watch for, because they're the common ones:

- **The AI gets agreeable.** If every review concludes "great month, promote me," make it
  argue the bear case for its own picks. A manager who can't criticize their own book
  isn't managing.
- **You get bored.** The framework's value is the discipline, and discipline is boring by
  design. If you find yourself wanting to hand over full control because reviewing is
  tedious, that's the moment the training wheels matter most.
