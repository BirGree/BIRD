# Bird币 (BIRD/USDT) — Simulated Exchange

A single-file, single-player crypto exchange simulator for a fictional coin, **Bird币 (BIRD)**. You trade as a player and also run the market as the house (庄家). It is just for fun. No real money, no server and no network calls are involved.

The UI is in Chinese and follows Binance / TradingView conventions.

## Running it

Open `index.html` in a browser. There is nothing to build or install.

To keep your game between sessions, serve the file from a fixed origin, because state is stored in `localStorage` per origin. For example:

```
python -m http.server 8766 --directory bird-coin-kline
```

Then open `http://localhost:8766`. You can also host it on any static host, such as GitHub Pages, Cloudflare Pages or Netlify, to play on a phone.

## Features

### Chart
- Candlestick chart (1m, 5m, 15m, 1h, 4h, 1D) and a 分时 line view. The line is green or red compared with the price 24 hours ago.
- TradingView-style indicators: MA or Bollinger Bands on the main chart, a volume pane, and MACD, Stochastic or RSI in the sub-pane.
- Candles are aligned to UTC, with a timezone picker. The chart follows the real clock.
- **Shift + wheel** zooms. A horizontal swipe pans. A plain wheel scrolls the page.
- On a phone, pinch with two fingers to zoom (moving both fingers also pans), and drag with one finger to pan.
- Price decimals adapt to the price level, from large prices down to micro-cap.
- Chart lines show position entries, liquidation prices, and take-profit / stop-loss prices.

### Shared, deterministic market
- The price path is generated from a fixed seed, a fixed start time (2026-08-07 00:00 UTC) and the list of admin events. Everyone who opens the page sees the same prices at the same moment, reloading reproduces the same history, and time spent offline is filled in when you return.
- Admin events (pumps, dumps, spikes, volatility changes) are saved only in your own browser, so using them moves your market away from everyone else's. **恢复公共行情** in admin mode clears them and returns you to the shared market.
- The price moves in 10-second steps with one-second ticks.

### Trading (player mode)
- **Spot:** limit and market orders against a live order book (5/20/50 levels).
- **最新成交 (recent trades):** a live list of trades with price, size and time, green for buyer-initiated and red for seller-initiated. Your own fills show up in it. When the house pumps or dumps, large market orders appear in that direction; a spike shows one huge order at its tip, followed by large orders the other way as the price snaps back.
- **Isolated-margin leverage (逐仓):** market long and short. The player picks the leverage, and the margin, maintenance rate and liquidation price follow from it:
  - maintenance margin rate = q / leverage
  - warning at 80% margin ratio, liquidation at 100%
  - add margin or close manually at any time
  - optional take-profit and stop-loss prices, set when opening or later from the positions table. They trigger on the last price (including a tick's high and low), close the whole position at the trigger price with the normal fee, and cancel each other. A stop placed before the liquidation price is reached first.
- Default trading fee is 0.1%.

### Bank of Bird (鸟银)
- Every player starts with a fixed 100,000 USDT and can borrow from the bank at 0.3% per day.
- The credit line follows net worth: net worth rounded to its first digit, times 10 (163,000 → 200,000 → 2,000,000), so big players can gamble with more. At 100,000 or below it is fixed at 1,000,000 USDT. Borrowed money does not count. If the line falls below the debt, nothing is called in, but no more can be borrowed.
- The bank and the exchange are independent, like borrowing from relatives to trade. The bank cannot see or touch the exchange account: it never liquidates anything, even when net worth is negative. Only the exchange liquidates, and only isolated-margin positions.
- Interest accrues in real time, including while offline. It is added to the debt and never taken from the balance; repay manually.
- **翻本 (comeback):** when assets fall below 1% of the loan, the money counts as lost and the loan becomes old debt (旧债). If credit remains, you can borrow again. A player who had borrowed more than 1,000,000 always gets this chance: that old debt does not use up the basic 1,000,000 line (it is still owed and bears interest).
- **Game over:** assets are gone and no credit is left. **认输重开** ends a game early. Restarting resets the account to 100,000 USDT.

### House controls (admin mode)
- **Volatility:** presets (calm 0.5× / normal 1× / meme 3× / mad dog 10×) and a 0.2–20× slider.
- **Jumps:** frequency and size.
- **Pump/dump (拉盘/砸盘):** move to a target price over N minutes.
- **Spike (插针):** wicks up or down by a chosen percentage.
- **Order book depth:** 0.1–100×.
- **Spoof walls (假挂单):** put a large buy or sell wall at a chosen order-book level for N minutes. It follows the price. A fake wall is pulled the moment an order reaches its level; a real one fills and shrinks.
- **Wash trading (对倒刷量):** volume ×2–50 for N minutes while price volatility drops to about a third. The recent-trades list shows matched buy/sell pairs.
- **News (新闻快讯):** post bullish, bearish or neutral headlines. They show in a strip at the top of the page in both modes.
- **Close painting (画线收盘):** push the price so the current 1h, 4h or daily candle closes at a chosen price, starting 30 s to 5 min before the close, and optionally snap back afterwards.
- **Leverage settings:** max leverage (default 3×, up to 500×), q (default 50%), fee and borrow APR. Before saving a change to q, the panel previews which positions it would liquidate.
- **庄家视图 (house view):**
  - House income: fees, bank interest, leverage interest, confiscated margin and bad-debt losses.
  - A table of every liquidation line and every take-profit / stop-loss price, with one-click "spike to this line" and "spike to nearest" buttons.
- Account reset.
- **恢复公共行情:** clear your admin events and go back to the shared market.

## Storage

All state is kept in the browser's `localStorage` under the key `birdk-v2`. This includes settings, the account, orders, positions, the market event list and house income. Clearing site data starts a fresh market.

## Limitations

- No server. Everyone sees the same base market, but each browser has its own account, and admin events stay local.
- Admin mode is open to anyone who opens the page.
- Not financial software. Prices are synthetic and controlled by you.
