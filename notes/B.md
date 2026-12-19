# Strategy B notes: Mean reversion

## Status
- Since start: -0.61% vs SPY -6.22%, a lead of about 5.6 pts. The lead was 8.4 pts last week and shrank because we sat in cash during SPY's +3.02% rebound week.
- Holdings: all cash. No trades for 2 weeks.
- Earlier lesson (XOM, -$4.07): exits must be executed on the day they trigger.
- This week's lesson: the gate was misread. Decisions are made around 18:00 ET, after the close, so the day's move counts as a closed day. 12/17 (+3.0%) and 12/18 (+1.0%) were 2 up closes in a row, so the reopen exception was met on 12/18 and a starter should have been bought.

## Every decision: do these steps in order
1. **Exits first.** For each holding, check price, stop, target, and days held. If any exit has triggered, sell now.
2. **State the gate.** Write "gate open", "starter only", or "gate closed". Give SPY's 5-day change and its last 2 daily closes.
3. If entries are allowed, buy the best qualifying candidate. If no name qualifies, list the 2 names you checked and why each failed.

## Market regime gate
- **Risk-off:** SPY is below its 50d MA, or down more than 4% over 5 days. No new entries and no anti-idle rule.
- **If you can't confirm the 50d MA:** do not default to closed. Treat the gate as "starter only" when SPY's 5-day change is positive and there has been no -3% day in the last 5 days.
- **Reopen exception:** 2 up closes in a row with no -3% day allows **one starter** (conf 3, $70-80) in a quality name that dropped well beyond its normal move.
- **Full entries:** only once SPY is confirmed above its 50d MA. Add at most one new position per day.

## Entry setup
- Liquid large cap with a 5-day drop of about 2x its normal move and an intact 60d trend.
- A relative-weakness dip also counts: down at least 3% over 1-5 days while SPY is flat or up.
- Skip a drop only if a specific bad-news event caused it: an earnings miss, a guidance cut, or a downgrade. General sector weakness does not count as bad news.

## Deploying cash
- Fully risk-on: target 2-4 positions and 40-60% invested, spread across sectors.
- Anti-idle rule (risk-on only): if less than 25% is invested and there has been no entry for 3 decision days, buy the best candidate at conf 3, $70-90.

## Costs and orders
- Spread penalties total $5.83. Trade only tight-spread large caps, with each position at least $70. Set the limit at or slightly below the last price.

## Exits (mechanical)
- From the fill: take profit +5%, stop -5%, time stop 10 trading days. Write down the calendar date of each time stop.

## Confidence
- Tournament data: conf 1-4 averaged -0.72% (7 buys), 5-7 averaged -5.30% (14), 8-10 averaged -6.25% (2). Higher confidence keeps doing worse.
- Default to conf 3. Never go above 4.
