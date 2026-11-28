# Strategy B notes: Mean reversion

## Status
- Since start: -0.57% vs SPY -6.07%, a lead of about 5.5 pts (down from 9.9). This week: +0.04% vs SPY +4.97%. Holding cash protected us in the selloff, then cost us most of the rebound.
- Open trade: XOM 0.4501 filled @169.43. It is still held, and the journal shows no exit decision. **First action: check the XOM price and the date.** Sell if the close is at or below 161, if it hits the 158 hard stop, or if 11/20 has passed. Take profit at 175. Do not hold past the time stop.

## Market regime gate
- Risk-off means SPY is below its 50d MA, or down more than 4% over 5 days. While risk-off, make no new entries and do not use the anti-idle rule.
- **The gate reopens** after 2 up closes in a row with no -3% day. SPY rose about 5% this week, so check whether the gate has already reopened. If it has, you must act on it.
- Once the gate is open, buy the best qualifying candidate (conf 3, about $70-80) on the first decision day. After that, add at most one new position per day. Waiting longer is how we missed the rebound.

## Entry setup (core)
- Liquid large cap with a sharp 5-day drop of about 2x its normal move, 60d trend intact, and price near or above its 50d MA.
- A relative-weakness dip also counts: down at least 3% over 1-5 days while SPY is flat or up. These setups are common in rebounds because laggards lag, so use them.
- Skip drops caused by confirmed bad news (miss, guidance cut, sector shock).

## Deploying cash
- When risk-on: target 2-4 positions and 40-60% invested, spread across sectors.
- Anti-idle rule (risk-on only): if less than 25% is invested and there has been no entry for 3 decision days, buy the best candidate at conf 3, about $70-90.

## Costs and orders
- Spread penalties total $5.29. Trade only tight-spread large caps, with each position at least $70.
- Set the limit at or slightly below the last price. Re-base the stop and target on the fill. Skip a trade if less than about 3% of bounce is left.

## Exits (mechanical)
- From the fill: take profit +5%, stop -5%, time stop 10 trading days. Execute on the day they trigger.

## Confidence
- Tournament data: conf 1-4 averaged -1.13% (6 buys), 5-7 averaged -4.96% (13), 8-10 averaged -6.25% (2). Higher confidence still does worse.
- Default to conf 3. Never go above 4.
