# 📈 OpenCharts Forex

**A free forex chart website — TradingView-style charts, no subscription needed.**

🔗 **Live website:** https://chinmoyhub.github.io/opencharts-forex/

## Features

- **7 forex pairs:** EURUSD, GBPUSD, USDJPY, AUDUSD, USDCHF, USDCAD, XAUUSD (Gold)
- **Live prices** updated every 60 seconds (Twelve Data free plan)
- **Timeframes:** 1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w
- **Indicators:** SMA, EMA, RSI, MACD, Bollinger Bands, ATR, Stochastic, VWAP
- **Drawing tools:** trend lines, Fibonacci, rectangles, horizontal lines, text
- **Paper trading:** $100,000 virtual balance, market/limit/stop orders with SL/TP
- **Session replay:** replay past charts to practice
- **Trade journal:** log your trades with notes

## How to use

1. Open the website: https://chinmoyhub.github.io/opencharts-forex/
2. On first visit it asks for a **Twelve Data API key**.
   Get a free key here: https://twelvedata.com/pricing (Basic free plan, no card required)
3. Paste the key — it is saved only in your browser, never sent to any server.
4. Pick a pair and start charting. Practice with paper trading.

> ⚠️ For learning and practice only. Paper trading uses virtual money —
> no real orders are placed. Understand the risk before trading real money in forex.

## Free plan limits

- Twelve Data free plan: 800 requests/day, 8 requests/minute
- That is why prices update every 60 seconds instead of tick-by-tick
- Leaving the chart open all day can use up the daily limit;
  it resets at midnight UTC

## Tech

- Built on [OpenCharts](https://github.com/dylanpersonguy/OpenCharts) (MIT)
- Charts: TradingView Lightweight Charts
- Data: Twelve Data API with a custom forex adapter
- Hosting: GitHub Pages

## License

MIT. OpenCharts and Lightweight Charts keep their original licenses in their repositories.
