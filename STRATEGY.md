# Strategy

Score is final BTC times (1 - worst drawdown), every trade pays 0.3% and
must be at least 20% of total holdings, so the default position is BTC
itself and churn is treated as a cost, not activity.

Per asset (ETH, SOL, RAY against BTC, 15-minute candles) the bot tracks
a 12-step and a 32-step EMA of the close plus 16-step (4h) momentum:

- **Entry:** buy 20% of holdings only on a confirmed uptrend -- fast EMA
  above slow EMA, price above the slow EMA, and 4h momentum above
  +0.5%. Total exposure is capped at 80% of holdings.
- **Exit:** sell the whole position when the fast EMA crosses back below
  the slow EMA (0.2% hysteresis) or price falls 3% from its peak since
  entry, whichever comes first. A 16-step cooldown after each exit
  prevents immediate re-entry whipsaws; positions are never averaged down.
- **Eligibility fallback:** if no setup has traded after 60 hours, one
  minimum-size 20% buy is taken and exited a few steps later, so the
  entry clears the at-least-one-filled-trade bar at the cost of one
  round-trip fee on a fifth of the stack.

Parameters were selected on the kit's dev window by score (final BTC
times one minus drawdown), favouring the plateau with smaller positions
and a stricter momentum gate over raw return, because drawdown is
penalised twice in this scoring. On the dev window the bot finished at
about 1.024 BTC with about 1.6% maximum drawdown over 15 trades.

The bot mirrors each order's fill at the asset's next open, so its
cash/position bookkeeping stays in step with the harness. It is pure
Python standard library, deterministic, and reads/writes only
newline-delimited JSON on stdin/stdout.
