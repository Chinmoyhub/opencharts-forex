# 📈 OpenCharts Forex

**Free forex chart website — TradingView jaisa chart, bina subscription ke.**

🔗 **Live website:** https://chinmoyhub.github.io/opencharts-forex/

## Kya-kya hai

- **7 forex pair:** EURUSD, GBPUSD, USDJPY, AUDUSD, USDCHF, USDCAD, XAUUSD (Gold)
- **Live price** har 60 second me update (Twelve Data free plan)
- **Timeframe:** 1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w
- **Indicators:** SMA, EMA, RSI, MACD, Bollinger Bands, ATR, Stochastic, VWAP
- **Drawing tools:** trend line, Fibonacci, rectangle, horizontal line, text
- **Paper trading:** $100,000 nakli paisa, market/limit/stop order, SL/TP ke saath
- **Session replay:** purana chart chala kar practice
- **Trade journal:** apne trade note karo

## Kaise use karein

1. Website kholo: https://chinmoyhub.github.io/opencharts-forex/
2. Pehli baar **Twelve Data API key** mangega.
   Free key yahan se milegi: https://twelvedata.com/pricing (Basic free plan, card nahi lagta)
3. Key dalo — wo sirf tumhare browser me save hogi, server par nahi jati.
4. Pair chuno aur chart dekho. Paper trading se practice karo.

> ⚠️ Ye sirf seekhne/practice ke liye hai. Paper trading me nakli paisa hai,
> asli order nahi lagta. Forex trading me asli paisa lagane se pehle risk samjho.

## Free plan ki limit

- Twelve Data free: roz 800 request, minute me 8
- Isiliye price har 60 second me update hota hai, tick-by-tick nahi
- Chart zyada der khula rakho to din ki limit khatm ho sakti hai;
  limit khatm ho to agle din (UTC midnight) phir chalega

## Tech

- [OpenCharts](https://github.com/dylanpersonguy/OpenCharts) (MIT) par bana hai
- Chart: TradingView Lightweight Charts
- Data: Twelve Data API (forex adapter khud banaya gaya hai)
- Hosting: GitHub Pages

## License

MIT. OpenCharts aur Lightweight Charts ke original license unke repo me hain.
