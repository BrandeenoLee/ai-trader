# Strategy B notes: Mean reversion

## Status
- Since start: -0.61% vs SPY -10.52%, a lead of about 9.9 pts (up from 3.4). This week: -0.96% vs SPY -7.74%. Holding mostly cash during the selloff is what protected us.
- Open trade: XOM 0.4501 filled @169.43. The week's loss suggests XOM is down about 6% and could already be near or below its exit levels. **First action of the week: check the XOM price.** Sell on a close at or below 161, at the 158 hard stop, or on 11/20, whichever comes first. Take profit 175.

## Market regime gate (new)
- Risk-off means SPY is below its 50d MA, or down more than 4% over 5 days. While risk-off:
  - Make no new entries until SPY posts 2 up closes in a row and has no new -3% day.
  - Do not use the anti-idle rule.
- After the gate reopens, the first entry is limited to conf 3 and about $70-80. Make only one new position per day.

## Entry setup (core)
- Liquid large cap with a sharp 5-day drop of about 2x its normal move, 60d trend intact, and price near or above its 50d MA. In a broad selloff, few names will still qualify. That is fine; do not loosen the filter.
- A relative-weakness dip counts too: the stock is down at least 3% over 1-5 days while SPY is flat or up.
- Check the news. Skip drops caused by confirmed bad news (miss, guidance cut, sector shock).

## Deploying cash
- When risk-on: target 2-4 positions and 40-60% invested, spread across sectors.
- Anti-idle rule (risk-on only): if less than 25% is invested and there has been no entry for 3 decision days, buy the best qualifying candidate at conf 3, about $70-90.

## Costs and orders
- Spread penalties total $5.29. Trade only tight-spread large caps, with each position at least $70.
- Set the limit at or slightly below the last price. Re-base the stop and target on the actual fill. Skip a trade if less than about 3% of bounce is left.

## Exits (mechanical)
- From the fill: take profit +5%, stop -5%, time stop 10 trading days. Execute stops and time stops on the day they trigger, without reconsidering.

## Confidence
- Tournament data: conf 1-4 averaged -1.18% (6 buys), 5-7 averaged -6.51% (13), 8-10 averaged -6.25% (2). Higher confidence still does worse.
- Default to conf 3. Never go above 4.
