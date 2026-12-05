# Strategy B notes: Mean reversion

## Status
- Since start: -0.59% vs SPY -6.09%, a lead of about 5.5 pts. This week: -0.02% vs SPY -0.02%.
- Holdings: all cash. XOM closed @160.39 for -$4.07 (about -5.3%). The exit came 9 trading days after the time stop and after the 161 stop had been hit. **That loss came from slow execution, not from the setup.**

## Every decision: do these steps in order
1. **Exits first.** For each holding, check price, stop, target, and days held. If any exit has triggered, sell now.
2. **State the gate.** Write "gate open" or "gate closed", with SPY's position vs its 50d MA and its 5-day change.
3. If the gate is open and there is no position, pick the best qualifying candidate and buy it. If no name qualifies, list the 2 names you checked and why each failed.

## Market regime gate
- Risk-off means SPY is below its 50d MA, or down more than 4% over 5 days. While risk-off, make no new entries and do not use the anti-idle rule.
- The gate reopens after 2 up closes in a row with no -3% day.
- Gate open: buy 1 candidate (conf 3, $70-80) on the first decision day. Add at most one new position per day after that.

## Entry setup
- Liquid large cap with a 5-day drop of about 2x its normal move, 60d trend intact, and price near or above its 50d MA.
- A relative-weakness dip also counts: down at least 3% over 1-5 days while SPY is flat or up.
- Skip drops caused by confirmed bad news. Don't skip every dip by calling it "news": a drop counts as news-driven only if there is a specific event (miss, guidance cut, downgrade).

## Deploying cash
- When risk-on: target 2-4 positions and 40-60% invested, spread across sectors.
- Anti-idle rule (risk-on only): if less than 25% is invested and there has been no entry for 3 decision days, buy the best candidate at conf 3, $70-90.

## Costs and orders
- Spread penalties total $5.83. Trade only tight-spread large caps, with each position at least $70.
- Set the limit at or slightly below the last price. Re-base the stop and target on the fill.

## Exits (mechanical, no exceptions)
- From the fill: take profit +5%, stop -5%, time stop 10 trading days.
- For each position, write down the exact calendar date of its time stop.

## Confidence
- Tournament data: conf 1-4 averaged -1.14% (6 buys), 5-7 averaged -4.76% (14), 8-10 averaged -6.25% (2). Higher confidence keeps doing worse.
- Default to conf 3. Never go above 4.
