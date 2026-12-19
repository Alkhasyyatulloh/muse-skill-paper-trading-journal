# Examples

## Example 1: Weekly review of an EMA/RSI paper bot

**Prompt**

> Paper bot, $1,000 start, EMA9/21 cross + RSI 45-70, max 3 positions,
> daily kill-switch at -3%. After two weeks equity is $920, 14 trades
> closed, 5 wins. Review it, be blunt.

**Output (abridged)**

```text
Paper journal review — 14 days — SIMULATED, not financial advice
Capital: $1,000 -> Equity: $920 (PnL -$80, -8.0%)
Trades: 14 closed, 0 open | Win rate: 36% | Avg win/loss: +$18/-$19
Expectancy/trade after costs: -$5.70 | Max drawdown: -9.4%
Kill-switch: tripped twice | Rule violations: 0
Verdict: NO EDGE SHOWN so far — expectancy is negative and wins do
not outsize losses. Sample is small (14 trades), so this is not a
final proof, but nothing here justifies real money.
Next: keep paper running to 40+ trades unchanged, or change one
parameter and start a new segment. Do not widen the kill-switch.
```

## Example 2: Kill-switch trip report

**Prompt**

> Bot stopped taking signals at 14:00. Why?

**Output (abridged)**

> Daily drawdown reached -3.1% at 13:58 (two stop-losses, one open position underwater), so the kill-switch blocked new entries for the rest of the day. Three later signals were logged as skipped. The switch did its job; the question for the review is why three positions were correlated enough to draw down together.

## Example 3: "Can I go live now?"

**Prompt**

> Paper is up 6% this month. Time to use real money?

**Output (abridged)**

> The journal shows +6% over 11 closed trades with zero fees assumed. With realistic fees and slippage it is +3.8%, and 11 trades cannot separate edge from luck — the verdict stays UNPROVEN. This skill does not recommend real-money trading. If you decide anything, decide it knowing the paper record is encouraging but thin, and that paper fills are kinder than real ones.
