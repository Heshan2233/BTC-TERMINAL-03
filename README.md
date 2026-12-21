# Crypto Impact Desk v2.5 — Full-Width BTC Chart, Drawing Tools, Indicators & Multi-Exchange Terminal

Zero-lookahead, GitHub Pages-ready quantitative BTC & crypto terminal featuring an **enlarged full-width main chart** (`560px` + `⛶ Fullscreen` mode, with side news clutter removed), **interactive TradingView-style Drawing Tools**, **9 causal Technical Indicators + Heikin Ashi mode**, **3 top exchange tabs** (`BINANCE`, `ALL`, `COINBASE`), a **Separate Live BTC Price Line Chart**, and **5 numbered institutional BTC panels** across `5M · 15M · 1H · 4H · 1D` timeframes.

## Main Chart Workspace (v2.5)
- **Full-Width Enlarged Chart + Fullscreen Toggle (`⛶ Full` / `⊡ Fit`):** Removed the right-side news sidebar and shock pin overlays so the chart spans the full 1440px layout at `560px` height (or full viewport in fullscreen).
- **Candle Modes:** Switch cleanly between standard **`Candles`** and causal **`Heikin Ashi`** momentum candles (while keeping all quant regime metrics anchored to true raw OHLC prices).
- **9 Causal Technical Indicators:** `Kalman` Fair Value, `EMA 20`, `EMA 50`, `EMA 200`, Session `VWAP`, `BB (20,2)`, in-chart `Volume` histogram, zero-lookahead `SMC / HH-LL` swing structure + `BSL / SSL` liquidity levels, and toggleable `Key Levels`.
- **Interactive Drawing Tools Dock (Saved per coin in `localStorage`):**
  - `↖` Cursor (Pan/Zoom), `✋` Edit/Move/Delete handles, `╱` Trendline, `↗` Extended Ray, `━` Horizontal S/R Line, `⎯` Forward Horizontal Ray, `Fib` Fibonacci Retracement (with shaded `0.5–0.618` Golden Zone), `▭` SMC Zone Box (with `50%` CE midline), `▲R` Long R:R Position, `▼R` Short R:R Position, `📏` Measure Ruler, `🧲` OHLC Magnet Snap, `🔒` Lock Tool, `●` Color Picker, `↩` Undo (`Ctrl+Z`), and `🗑` Clear.

## Local Run
```bash
python -m http.server 8080 --directory docs
```
Then open `http://localhost:8080` in Chrome or Edge.
