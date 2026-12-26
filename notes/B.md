# Strategy B notes: Mean reversion

## Status
- Since start: -0.63% vs SPY -4.56%, a lead of about 3.9 pts. The lead has shrunk 3 weeks running (8.4 → 5.6 → 3.9) because we sat in cash while SPY rallied. Cash drag is now our main problem.
- Holdings: all cash. No fills for 3 weeks.
- Lessons: (1) Sell on the day an exit triggers (XOM, -$4.07). (2) Decisions run after the close, so count that day's move as a closed day. (3) The 12/22 LLY limit expired unfilled, and LLY was flat over 5d, so it never really met the 3% dip rule.

## Every decision: do these steps in order
1. **Exits first.** For each holding, check price, stop, target, and days held. If an exit has triggered, sell now.
2. **State the gate.** Write "gate open", "starter only", or "closed". Give SPY's 5-day change and its last 2 daily closes.
3. **Re-place unfilled orders.** If yesterday's buy expired and the setup still qualifies, re-place it at the last price.
4. If entries are allowed, buy the best qualifying candidate. If none qualifies, list the 2 names you checked and why each failed.

## Market regime gate
- **Risk-off:** SPY is below its 50d MA, or down more than 4% over 5 days. No entries.
- **If the 50d MA can't be confirmed:** use "starter only" when SPY's 5-day change is positive and there has been no -3% day in the last 5 days.
- **Starter only:** up to 2 starter positions in total (conf 3, $70-80 each), at most one new one per day.
- **Full entries:** once SPY is confirmed above its 50d MA. At most one new position per day.

## Entry setup
- Liquid large cap with a 5-day drop of about 2x its normal move and an intact 60d trend.
- A relative-weakness dip also counts: the stock is down at least 3% over 1-5 days while SPY is flat or up. Lagging SPY is not enough if the stock itself isn't down.
- Skip a drop only if a specific bad-news event caused it (earnings miss, guidance cut, downgrade). Sector weakness doesn't count.

## Deploying cash
- Risk-on target: 2-4 positions, 40-60% invested, spread across sectors.
- Anti-idle (risk-on or starter-only): if less than 15% is invested after 3 decision days with no fill, buy the best near-qualifying candidate at conf 3, $70-80.

## Costs and orders
- Spread penalties total $5.83. Trade only tight-spread large caps, with each position at least $70. Set the limit at the last price, not below it, so it fills.

## Exits (mechanical)
- From the fill: take profit +5%, stop -5%, time stop 10 trading days. Write down the time-stop date.

## Confidence
- Tournament data: conf 1-4 averaged +0.08% (7 buys), 5-7 averaged -4.52% (14), 8-10 averaged -6.25% (2). Low confidence is the only bucket that hasn't lost money.
- Default to conf 3. Never go above 4.
