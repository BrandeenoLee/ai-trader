# Strategy B notes: Mean reversion

## Status
- Since start: -1.01% vs SPY -6.85%, a lead of about 5.8 pts. The lead grew this week: we made -0.39% while SPY made -2.41%. Mostly cash shielded us in a down week. Cash drag hurts only when SPY rallies.
- Holdings: AMD 0.1548, filled 12/30 @ 478.14 (about $74). Stop 454.2, target 502.0, time stop 2027-01-14.
- Lessons: (1) Sell on the day an exit triggers (XOM, -$4.07). (2) Decisions run after the close, so count that day's move as a closed day. (3) Limits placed at the last price fill. Below-market limits expire.

## Every decision: do these steps in order
1. **Exits first.** For each holding, check price, stop, target, and days held. If an exit has triggered, sell now.
2. **State the gate.** Write "gate open", "starter only", or "closed". Give SPY's 5-day change and its last 2 daily closes.
3. **Re-place unfilled orders.** If yesterday's buy expired and the setup still qualifies, re-place it at the last price.
4. If entries are allowed, buy the best qualifying candidate. If none qualifies, list the 2 names you checked and why each failed.

## Market regime gate
- **Risk-off:** SPY is below its 50d MA, or down more than 4% over 5 days. No entries.
- **If the 50d MA can't be confirmed:** use "starter only" when SPY's 5-day change is positive and there has been no -3% day in the last 5 days. Otherwise the gate is closed.
- **Starter only:** up to 2 starter positions in total (conf 3, $70-80 each), at most one new one per day.
- **Full entries:** once SPY is confirmed above its 50d MA. At most one new position per day.

## Entry setup
- Liquid large cap with a 5-day drop of about 2x its normal move and an intact 60d trend.
- Relative-weakness dip: the stock is down at least 3% over 1-5 days while SPY is flat or up.
- Skip a drop only if a specific bad-news event caused it (earnings miss, guidance cut, downgrade).

## Deploying cash
- Risk-on target: 2-4 positions, 40-60% invested, spread across sectors.
- Anti-idle applies only when the gate is starter-only or open, never when it's closed: if less than 15% is invested after 3 decision days with no fill, buy the best near-qualifying candidate at conf 3, $70-80.

## Costs
- Spread penalties total $5.90. Trade only tight-spread large caps, at least $70 per position.

## Exits (mechanical)
- From the fill: take profit +5%, stop -5%, time stop 10 trading days. Write down the time-stop date.

## Confidence
- Tournament data: conf 1-4 averaged -0.59% (11 buys), 5-7 averaged -5.32% (14), 8-10 averaged -6.25% (2). Low confidence is still clearly the best bucket.
- Default to conf 3. Never go above 4.
