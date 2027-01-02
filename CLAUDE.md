# BTC-ALL: Fibonacci strategy on TradingView (Pine Script v6)

Main file: `pine/BTC-ALL.pine`. It merges BTC-UP, BTC-DOWN and RSI into one indicator.
Symbol: **BTCUSDT.P** (Binance perpetual). Calculation timeframe: **13 minutes**.

## How to work with the owner (must follow)
- Reply in **Arabic (Saudi dialect)**, short and clear.
- **Don't change anything that wasn't asked for.** No new panels, tables, boxes, "كسر" text or red X marks.
- **Agree the points first, then edit once.**
- **Don't anticipate the market.** Wait for the market to give the signal, then act.
- Leave wave analysis to the owner.
- For any strategy or indicator the owner sends, evaluate it with this template and don't change code unless asked: وش يسوّي، نقاط القوة، نقاط الضعف، التحسينات المقترحة، تقييم سريع.
- Before saying an edit works, **check it on the real chart** in TradingView Desktop (screenshot, data window values).
- Don't run Claude Code with `--dangerously-skip-permissions`.

## Current UP rules (the mirror of DOWN; the owner, 2 Jan 2027)
1. **Positive divergence:** 2nd low = price pivot low (`divPiv` = 5 each side); 1st low = any earlier pivot low within `divMax` (200) candles with a higher price and a lower RSI (bottom of the RSI bar); the RSI line between the two lows is not cut by the RSI close of any candle in between. Nearest 1st low wins.
2. **التأكيد (confirmation)** = the candle with the highest high between the two lows, with its RSI (top of its RSI bar).
3. **Break** = price wick above the confirmation high and RSI wick above its RSI, any candles after the 2nd low, any order. Price below the 2nd low − stopOff before the break cancels the setup. Each new confirmed setup replaces the previous fib.
4. **Fib:** level 1 = the 2nd low (stop $1 below), **level 0 = the confirmation high**. Levels 1 / 0.65 / 0.5 / 0 / -0.6 / -1.1 / -1.6 / -1.9. Labels: 0.5 = "دخول", 0.65 = "تعزيز", -0.6 = "إغلاق". Level numbers are written on the right, at the last candle.
5. **Filters:** 4h RSI filter (`upRsiTF`, `upRsiMin`) default **off** (0): on the new base it made the 2025-26 test lose (PF 0.43). `minFib` default 0 = off.
- Owner's example (2h, 17 Dec 2026): level 1 = 42,488.8, level 0 = 46,168.9.

## Trade management (UP; the owner, 2 Jan 2027)
- Entry at **0.5** on the return. Add ("تعزيز") at 0.65. Stop $1 below level 1.
- The trade closes when price **touches -0.6** ("إغلاق"). If price touches -0.6 before the entry, there is no trade and the fib ends. (A DOWN-style path 1 was tested for UP and made less: $572 vs $772.)
- Finished fibs stay on the chart as history (thin lines from level 1 to the end, level numbers at the end, max 250 lines); the running fib is drawn in full with labels on the right.
- DOWN fibs are hidden by default (`showDown` = off): the DOWN side lost in every backtest.
- The old "قاع" line exit of UP is removed (the trade now closes at -0.6).

## DOWN rules (agreed with the owner, 2 Jan 2027)
- Negative divergence: 2nd high = price pivot high (`divPiv` = 5 each side); 1st high = any earlier pivot high within `divMax` candles with lower price and higher RSI; the RSI line between the two highs is not cut by the RSI close of any candle in between. No line check on price (the owner's example line crosses candles; a price check found no divergence on it). Nearest 1st high wins.
- قاع = the candle with the lowest low between the two highs, with its RSI (bottom of its RSI bar).
- Break = price wick below the قاع low and RSI wick below the قاع RSI, any candles after the 2nd high, any order, no distance limit. Confirmed on the candle that completes both. If price goes above the 2nd high + stopOff before the break, the setup is cancelled (2 Jan 2027).
- Fib: level 1 = the 2nd high (stop $1 above), level 0 = the low of the قاع candle (the break level; the owner, 2 Jan 2027). Levels 1 / 0.65 / 0.5 / 0 / -0.6 / -1.1 / -1.6 / -1.9 (the lower ones stay drawn without labels). Labels: 0.5 = "دخول" (on the return), 0.65 = "تعزيز", -0.6 = "إغلاق".
- Management: price returns to 0.5 before -0.6 → entry at 0.5, add at 0.65, trade closes when price touches -0.6. Path 1: -0.6 touched before the return to 0.5 → still valid, entry at 0.5 with no add ("تعزيز" hidden), "إغلاق" moves to -1.1 and the trade closes when price touches -1.1; after entry, a candle closing below level 0 moves the stop to the entry with a 0.2% margin (entry × 0.998, "وقف على الدخول"). Path 2: -1.1 touched before the return to 0.5 → no trade, the fib ends. The fib also ends when the stop is hit.
- No moving averages anywhere in BTC-ALL (angle condition, orange/red lines and angle numbers removed for UP and DOWN). UP draws the fib as soon as step 1 completes.
- RSI pane: smoothing is display only (`rs_smooth`, default 3); calculations use the normal RSI.

## Later
- After that: paper trading, then a backtest version, then alerts.
