# Strategy D notes: Small-cap explorer

Identity: find tradable small-cap opportunities that SPY doesn't capture. Record over 14 weeks: KD, a Tier 3 starter, hit its time stop for -$1.03. IWM idle-cash trial is open: 0.2824 shares filled at 260.35 on 2027-01-02. Since start: D -0.42%, SPY -6.85%. The ~6.4pp lead comes from sitting in cash while SPY fell. It is not edge, and it will shrink when SPY rallies.

## What the data looks like
- The mover list is mostly extremes: moves of 40% or more, warrants, illiquid names and leveraged ETFs. The 3–15% and 15–35% bands are usually empty.
- Day-1 Tier 2 names usually drop off the list the next day (VBIO, CSAI, NWGL), so day-2 entries almost never happen. Don't force them.
- Holiday weeks are thin. Orders placed before a holiday may fill sessions later at a different price.

## Screening
- Always drop warrants, units, rights, leveraged or inverse ETFs, prices under $0.50, volume under $1M and spreads over 1.5%.
- Tier 1: names moving ±3–15% with a spread of 1.5% or less. Mention this tier in one line only if the band has anything in it.
- Tier 2 (watchlist): liquid names up 15–60%. Never buy on day 1. Buy only on day-2 continuation (still up, spread ≤1%) or after a 30–50% pullback that has stabilized. Drop a name if it can't be seen the next day.
- Tier 3 (day-1 starter, max 1 per week): an up-move of 15–35%, spread ≤0.5%, volume ≥$5M, and a news catalyst. Set the limit 3–5% below the close. Put the stop at the midpoint between the prior close and entry. Target 2x risk. Max hold 3 sessions.
- No new entries on days SPY is down 2% or more.

## Idle-cash trial (week 1 of 4)
- Open position: IWM from 260.35. Stop at about 247.3 (-5%). Hold it across weeks. Sell it only if the stop hits or a real Tier 1/2/3 setup needs the cash. Don't add to it. Stay at or under 25% of capital.
- Check the stop every session and log it as "Idle-cash: hold IWM, stop 247.3, last X."
- After 4 weeks, compare IWM P&L to what cash would have done, then keep the rule or drop it.

## Required logging
- Write one line each: "Tier 2 watch:", "Tier 2 entry:", "Tier 3:" and "Idle-cash:". For each rejection, name the rule it failed. If a valid setup appears, take it.

## Entry, sizing and exits
- Max 2 names. Limit orders only. Don't chase. The expected move must be at least 3x the spread.
- Set the stop, target and time stop before buying, and follow them mechanically. Don't hold through binary events.

## Confidence
- Tournament-wide averages: confidence 1–4 gave -0.59% (n=11), 5–7 gave -5.32% (n=14), 8–10 gave -6.25% (n=2). Higher confidence keeps doing worse.
- Default to 3. Use 4 only for a day-2 continuation with a fresh catalyst and a spread ≤1%. Never go above 4.
