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
4. **Fib:** level 1 = the 2nd low (stop $1 below), **level 0 = the confirmation high**. Levels 1 / 0.65 / 0.5 / 0 / -0.6 / -1.1 / -1.6 / -1.9. Labels: 0.5 = "دخول", 0.65 = "تعزيز", -1.1 = "جني". Level numbers are written on the right, at the last candle.
5. **Filters:** 4h RSI filter (`upRsiTF`, `upRsiMin`) default **off** (0): on the new base it made the 2025-26 test lose (PF 0.43). `minFib` default 0 = off.
- Owner's example (2h, 17 Dec 2026): level 1 = 42,488.8, level 0 = 46,168.9.

## Trade management (UP)
- Entry at **0.5** on the return. Add ("تعزيز") at 0.65.
- After the entry, when price **touches -0.6**, the stop moves to the entry (0.5, "وقف على الدخول"), the "تعزيز" label disappears.
- Everything closes at **-1.1**. If price reaches -1.1 before the entry, there is no trade and the fib ends.
- DOWN fibs are hidden by default (`showDown` = off): the DOWN side lost in every backtest.

## The fib ends (and disappears) when
- The stop is hit (below level 1, or below the entry 0.5 after -0.6), or
- Price reaches -1.1, or
- After -0.6: the **"قاع" line** is broken: price closes below it **and** RSI closes below its value there **on the same candle**.

## "قاع" line inside the fib
- **Start of the count:** the first candle whose low dips below level 0 after the fib is drawn. If price never dips below 0, the count starts at the fib start. A new dip below 0 restarts the count.
- **End of the count:** the first candle that touches -0.6.
- **قاع** = the **latest RSI low** in that range: its RSI is lower than the 5 candles before it and lower than every candle after it up to the -0.6 touch. If there is none, use the lowest RSI in the range.
- Draw a dashed horizontal line at that candle's low with the label "قاع". Show it only after -0.6 is touched.

## Open task (do this first)
On BTCUSDT.P 13m, 23 Nov 2026:
- The قاع should be on the **23 Nov ~06:00 (UTC+3)** candle: low **60,351**, RSI **28.8**.
- The indicator draws it on a nearby candle at about **61,020**.

Read the real candle and RSI values around that time from the chart's data window, find why `f_lastRsiLow` (chart-side block near "قاع: from the return below level 0") picks the other candle, and fix only that. Then show the owner a screenshot.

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
