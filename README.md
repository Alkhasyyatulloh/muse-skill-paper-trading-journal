# Muse Skill: Paper Trading Journal + Risk Review

**Tier: High** — a discipline skill. It keeps a paper-trading journal honest: every simulated trade logged with its signal, size, and exit reason; equity tracked against starting capital; and a kill-switch that stops new signals after a defined daily drawdown. The point is learning whether a strategy works before real money is anywhere near it.

## When to use it

- You run a paper bot or manual simulated trades (for example an EMA9/EMA21 crossover with an RSI filter).
- Equity is drifting down and you need to know if it is variance or a broken strategy.
- You want a daily/weekly review that says plainly whether the strategy is winning, losing, or unproven.
- You are tempted to go live and need the evidence laid out first.

## What it does

1. Logs each paper trade: instrument, direction, entry/exit, size, signal values (EMA, RSI), and exit reason (take-profit, stop-loss, signal flip, kill-switch).
2. Maintains equity, realized/unrealized PnL, win rate, average win/loss, and max drawdown.
3. Enforces risk rules stated up front: position cap, per-trade risk, daily drawdown kill-switch.
4. Reviews honestly: sample size warnings, fee/slippage realism, and a clear verdict — edge shown, edge absent, or not enough data.

## Install as a Muse skill

Copy this folder into your Muse skills directory, keeping the folder name:

```text
~/workspace/custom-skills/muse-skill-paper-trading-journal/
  SKILL.md
  README.md
  examples.md
  LICENSE
```

Muse reads `SKILL.md` frontmatter (`name` + `description`) to decide when the skill activates. Text only — no scripts, no broker connections, no order placement of any kind.

## Use

Describe your paper setup once (capital, strategy rules, risk limits), then report trades or ask for a review:

> Review my paper journal: equity, drawdown, win rate, and whether the EMA/RSI rules are actually working. Be blunt.

See `examples.md` for worked prompts and outputs.

## Guardrails

- Paper trading only. This skill never places, sizes, or recommends real-money trades, and it is not financial advice.
- Simulated results are labelled simulated, with fees and slippage assumptions stated; paper fills flatter every strategy.
- No profit claims, no return promises, no encouragement to scale up. A losing paper record is reported as losing.
- Kill-switch breaches are reported, never quietly reset.

## License

MIT, copyright 2026 Alkhasyyatulloh. See `LICENSE`.


## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!


When Muse installs this skill, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
