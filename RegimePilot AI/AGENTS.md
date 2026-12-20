# RegimePilot AI — Workspace Guidelines for Antigravity

Project: **RegimePilot AI** (Human-in-the-Loop Market-Regime Trading Copilot)  
Event: **Gemini 4 Sprints Pune** — Finance Track (Dec 19, 2026)  
Builder: Piyush Chaudhari  
Full spec: [SPEC.md](SPEC.md)

## Architecture (4 Decoupled Layers)
Keep the web layer (`server.py` + `static/`) decoupled from core quantitative and safety logic in `src/`:
1. **Live Crypto Stream & Market Replay (`src/crypto_feed.py`, `src/replay.py`)** — Continuous Coinbase WebSocket stream (`BTC-USD`, `ETH-USD`, `SOL-USD`) + causal candle-by-candle cursor (`df.iloc[:cursor]`, zero future lookahead) over cached NIFTY 50 CSVs in `data/`:
   - `data/trending_day.csv`
   - `data/choppy_day.csv`
   - `data/selloff_day.csv`
   - Paired curated/simulated macro & earnings headlines in `data/news_context.json` (always label headlines as simulated scenario context in the UI).
2. **Quant Regime & Risk Engine (`src/regime_engine.py`, `src/risk_engine.py`)** —
   - Compute rolling realized volatility, ATR, ADX, and HMM regime states (`Low-Vol Trend`, `High-Vol Chop`, `Breakout / Momentum`, `Selloff / Risk-Off`).
   - **No lookahead / no label switching:** Use **pure `numpy` + `scipy` (`scipy.stats.multivariate_normal`)** to implement a causal Gaussian HMM (offline Baum-Welch / EM fit on `data/nifty_5m_history.csv` + online forward-filter probabilities per candle). **Do NOT use `hmmlearn`** (no Python 3.15 Windows wheel; requires MSVC Build Tools) and **do NOT import `scikit-learn`** (`_cyutility.pyd` is blocked by Windows Application Control policy on this PC). Deterministically sort/map states by volatility and mean return.
   - Deterministic position-sizing & guardrail calculator: margin required, INR risk at SL, reward-to-risk ratio, max risk per trade (`1.5%` of capital), and **max daily drawdown cap** (`3.0%` of capital).
3. **Gemini Strategy & HITL Agent (`src/agent.py`)** —
   - Use **`google-genai` >= 3.8.0** and the **Interactions API** (`client.interactions.create`).
   - Default model: **`gemini-4-neon`** (frontier-level intelligence with fast end-to-end task completion). Never use deprecated models (`gemini-2.5-*`, `gemini-2.0-*`, `gemini-1.5-*`) or deprecated `google-generativeai`.
   - Use Pydantic structured outputs + an **approval-gated** `place_paper_order` tool. When the model returns a `function_call` (`requires_action`), **HOLD execution** at the Permission Gate; never auto-execute.
   - Only trigger Gemini on regime transitions, key events, or explicit user click (never on every candle tick).
   - For `High-Vol Chop` / unfavorable setups, prefer `Stay-in-Cash` without emitting an order.
4. **Interactive Web Terminal & Paper Broker (`server.py`, `static/`, `src/paper_broker.py`)** —
   - Institutional Dark / Day theme synced with OS `prefers-color-scheme` + manual toggle.
   - Official TradingView `LightweightCharts v5.4.0` candlestick chart with HMM regime bands and Entry/SL/TP overlays.
   - Editable **Permission Gate** (Lot Size, Stop-Loss, Take-Profit sliders updating risk, margin, R:R, and Hard Risk Firewall checks live).
   - Paper-only simulated broker with **Order Book**, **Session P&L**, and **SHA-256 Hash-Chained Audit Log** recording the diff between *AI proposal* and *human-edited approved/rejected order*.

## Risk Defaults (Configurable in UI / `src/schemas.py`)
- Starting paper capital: `₹5,00,000`
- Max risk per trade: `1.5%` (`₹7,500`)
- Max daily drawdown cap: `3.0%` (`₹15,000`)
- Allowed playbooks: `Momentum Breakout`, `Mean Reversion`, `Defensive Short / Hedge`, `Stay-in-Cash`
- Safety: **Paper trading sandbox ONLY.** Never connect to live brokerage APIs or real funds.

## Environment
- Run commands using `.venv\Scripts\python.exe` (or activated `.venv`).
- Secrets live in `.env` (`GEMINI_API_KEY`); never commit `.env`.
