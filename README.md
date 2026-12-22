# PulseMobile Trader

PulseMobile Trader is a mobile-first, single-file HTML5 trading simulator and charting workspace designed for practising Indian market setups (`NIFTY 50`, `BANKNIFTY`, `FINNIFTY`, `RELIANCE`, `HDFCBANK`, `TCS`) with a resilient canvas chart, multi-factor confluence forecasting, risk-based position sizing, and local paper-trade tracking.

---

## Key Features & Facilities

### 1. Sticky Ticker Header & Live Simulation Controls
- **Symbol Switcher:** Switch between `NIFTY 50`, `BANKNIFTY`, `FINNIFTY`, `RELIANCE`, `HDFCBANK`, and `TCS` with symbol-specific volatility presets.
- **Live Price & % Change:** Real-time simulated ticks with a green/red percentage readout from the session baseline.
- **Play / Pause Toggle:** Pause the tick loop at any time to inspect candle structure without price drift.
- **Timeframe Selector:** Switch between `1m`, `5m`, `15m`, and `1H` synthetic candle series.
- **Quick Risk Badge:** Displays the active rupee risk budget (`Risk: ₹500`) and jumps straight to the **Trade** tab.

### 2. Resilient HTML5 Canvas Chart & Overlays
- **Trade-Safe Rendering:** Uses a responsive HTML5 `<canvas>` renderer with `devicePixelRatio` scaling and `ResizeObserver`/resize redraws so the chart remains visible after placing, auto-closing, or manually closing a trade or switching tabs.
- **Toggleable Chart Overlays:**
  - **EMA 20** (trend bias)
  - **EMA 50** (medium baseline)
  - **VWAP** (volume-weighted average reference)
  - **10:15 Zones** (recent swing roof/floor reference lines)
  - **Entry / SL / TGT** (visual lines for the active open position)
- **Quick Buy / Sell Strip:** One-tap `BUY` and `SELL` actions from the Chart tab.

### 3. Multi-Factor Forecast & Confluence Card
- **Confluence Scoring:** Combines EMA 20/50 alignment, VWAP position, MACD histogram momentum, RSI (14), ATR (14) volatility, and basic candlestick patterns (`DOJI`, `HAMMER`, `SHOOTING_STAR`, `BULL_ENGULF`, `BEAR_ENGULF`).
- **One-Tap Ticket Fill (`Use Forecast`):** Copies the suggested direction, ATR-based Stop Loss, and Target into the **Trade** tab.

### 4. Confluence Rules & Risk Filters (`Rules` Tab)
- **Require Multi-Factor Confluence ($\ge 65\%$):** Flags/filters low-alignment setups.
- **Block RSI Extremes:** Warns against chasing overbought (`> 72`) or oversold (`< 28`) moves.
- **Auto-Close on SL or Target Hit:** Simulates automatic exits on live ticks in paper mode.

### 5. Paper Order Ticket & Position Journal (`Trade` Tab)
- **Risk-Based Quantity Calculation:** Computes position size from **Max Risk (₹)** and Stop Loss distance, with configurable **R:R Ratio (`1:X`)**.
- **ATR Auto-Fill & Auto-Track:** Optionally updates Entry, Stop Loss, and Target on incoming ticks.
- **Live Position Banner & Card:** Tracks unrealised P&L in real time with manual close support.
- **Closed Trades History:** Persists completed trades (entry, exit, reason, P&L) in `localStorage` with a **Clear** option.

### 6. Session Notes (`Notes` Tab)
- Stores a broker label and session observations (e.g., 10:15 AM Roof/Floor notes) locally in `localStorage`.

---

## Associating Your Groww Demat / Trading Account

> **Important Security & Architecture Note:** Your selected `index.html` build is currently a **client-side paper-trading app** (it does not yet include a `LIVE` mode toggle, direct Groww API request logic, or a backend proxy). Never paste live API secrets into public repositories or untrusted browsers. For real demat/order execution, official broker APIs require authenticated server-side/proxy handling and strict IP/CORS compliance.

### Step 1: Verify Demat & API Eligibility on Groww
1. Log in to your **Groww** account and confirm your demat/trading profile is active and KYC-compliant.
2. Check Groww's developer/API portal or SDK documentation for current API access eligibility, permitted segments (Equity/F&O), and token generation rules.

### Step 2: Generate & Store Credentials Safely
1. Create your API key / access token inside Groww's developer settings (avoid long-lived or overly broad permissions if scopes are supported).
2. Store the token in a local environment variable or `.env` file (excluded via `.gitignore`) rather than inside `index.html`.

### Step 3: Connect via a Local/Private Proxy Bridge (Recommended)
Because browser apps hosted statically (such as GitHub Pages) can hit CORS restrictions or expose tokens if calling broker endpoints directly:
1. Run a small personal backend bridge (for example, FastAPI/Node on your machine or private VPS) that holds `GROWW_ACCESS_TOKEN` in memory/environment variables.
2. Expose authenticated endpoints (e.g., `/health`, `/order`) restricted to your origin.

### Step 4: Wire Live Execution into PulseMobile Trader (Before Trading Real Funds)
1. Add a **Broker / API** configuration panel and an explicit **PAPER / LIVE** mode guard in `index.html` (defaulting to **PAPER**).
2. Require confirmation before sending any live order, map `symbol`, `side`, `qty`, and `order_type` to Groww's schema, and log broker order IDs separately from paper trades.
3. Test first with minimum quantity (e.g., 1 share in Delivery/CNC) and verify fills inside the Groww app.

---

## Disclaimer
This project is for educational, charting, and paper-trading purposes only. It is not SEBI-registered investment advice. Always verify prices, margins, and order status on your official Groww terminal.
