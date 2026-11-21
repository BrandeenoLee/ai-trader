# Strategy E: Claude's pick: S&P core with a small QQQ tilt, very few trades

## Approach
Since the start we are -15.6% vs SPY -10.5%. Most of the gap came from the early META loss and from QQQ's higher beta in tech-led selloffs. This week we tracked SPY almost exactly (-7.80% vs -7.74%), so the low-turnover core is working. The aim is to stay close to SPY, keep costs near zero, keep cash idle as little as possible, and use only a modest QQQ tilt for upside when the trend turns up. Don't chase the gap. Panic selling after a big down week locks in losses and pays spread twice.

## Target allocation (check once per week; act only if more than 7 points off target)
- **SPY below its 50-day average (or can't verify): QQQ about 50%, S&P 500 ETFs about 45%, cash 5% or less.** Reach this through new buys and cash sweeps, not by selling QQQ.
- SPY above its 50-day on 3 consecutive verified closes: QQQ about 65%, S&P ETFs about 30%.
- S&P exposure can sit in SPY **and IVV or VOO** (same index). If the per-position cap blocks more SPY, buy IVV/VOO instead of leaving cash.
- Current holdings: QQQ 0.376 sh and SPY 0.211 sh. Check the cash balance first. If cash is above 8%, make one buy of IVV (or VOO) at conf 5 to sweep it. Otherwise HOLD.
- Never sell QQQ just to fit under the cap. Caps limit buys, not existing holdings.

## Single stocks
- None. Revisit only after 3 verified closes above the 50-day, and then at most 10% of equity in one large-cap name, with no earnings report within 5 trading days.

## Orders
- Limit price: last to +0.3%. If an order expires twice, drop it. No trades under $25.
- Sale proceeds take a day to settle. Plan sell→buy as a 2-day sequence.

## Confidence
- Confidence is a size knob tied to the code caps, not a measure of conviction. Use conf 5 for any index/ETF buy the allocation calls for, and never go above 5. Tournament-wide, higher-confidence buys keep doing worse: 1-4 averaged -1.2%, 5-7 -6.5%, 8-10 -6.3%.

## Habits
- The default is HOLD. 0-1 trades per week. Log a one-line reason for each trade.
- Don't react to one bad week. Volatility is the market, not a signal.
