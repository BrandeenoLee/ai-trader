# Strategy B notes: Mean reversion

## Status
- Since start: -0.60% vs SPY -8.97%, a lead of about 8.4 pts. This week: -0.01% vs SPY -3.07%.
- Holdings: all cash. There were no trades this week. With the gate closed, staying in cash protected the lead.
- Earlier lesson (XOM, -$4.07): the loss came from a late exit. Exits must be executed on the day they trigger.

## Every decision: do these steps in order
1. **Exits first.** For each holding, check price, stop, target, and days held. If any exit has triggered, sell now.
2. **State the gate.** Write "gate open" or "gate closed", with SPY's position vs its 50d MA and its 5-day change.
3. If the gate is open and there is no position, buy the best qualifying candidate. If no name qualifies, list the 2 names you checked and why each failed.

## Market regime gate
- Risk-off means SPY is below its 50d MA, or down more than 4% over 5 days. While risk-off, make no new entries and do not use the anti-idle rule.
- **Reopen exception:** SPY may still be below its 50d MA after a selloff. If SPY then has 2 up closes in a row with no -3% day, the gate opens for **one starter** (conf 3, $70-80). The starter must be a quality name that dropped well beyond normal. Make full entries only once SPY reclaims its 50d MA.
- Gate open: add at most one new position per day.

## Entry setup
- Liquid large cap with a 5-day drop of about 2x its normal move and an intact 60d trend.
- A relative-weakness dip also counts: down at least 3% over 1-5 days while SPY is flat or up.
- Skip a drop only if a specific bad-news event caused it: an earnings miss, a guidance cut, or a downgrade.

## Deploying cash
- When fully risk-on: target 2-4 positions and 40-60% invested, spread across sectors.
- Anti-idle rule (risk-on only): if less than 25% is invested and there has been no entry for 3 decision days, buy the best candidate at conf 3, $70-90.

## Costs and orders
- Spread penalties total $5.83. Trade only tight-spread large caps, with each position at least $70. Set the limit at or slightly below the last price.

## Exits (mechanical, no exceptions)
- From the fill: take profit +5%, stop -5%, time stop 10 trading days. Write down the calendar date of each time stop.

## Confidence
- Tournament data: conf 1-4 averaged -1.14% (6 buys), 5-7 averaged -5.75% (14), 8-10 averaged -6.25% (2). Higher confidence keeps doing worse.
- Default to conf 3. Never go above 4.
