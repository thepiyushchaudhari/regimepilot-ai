# RegimePilot AI — Institutional Agentic Trading Terminal

![RegimePilot AI — Live Institutional Agentic Trading Terminal](kaggle_thumbnail.png)

> **Gemini 4 Sprints Pune — Finance Track (Dec 2026)**  
> **Builder:** Piyush Chaudhari  
> **Live Cloud Run App:** [https://regimepilot-ai-369645671493.asia-south1.run.app/](https://regimepilot-ai-369645671493.asia-south1.run.app/)  
> **Docs:** [SPEC.md](SPEC.md) · [KAGGLE_WRITEUP.md](KAGGLE_WRITEUP.md)  
> **Mode:** Air-Gapped Paper-Trading Sandbox ONLY (`$10,000` USD Live Crypto / `₹5,00,000` INR Stress-Test — zero real-money execution)

**RegimePilot AI** is a **Human-in-the-Loop (HITL) Market-Regime Trading Copilot & Declarative Bot Platform** combining continuous real-time Coinbase Exchange WebSocket market data, official **TradingView Lightweight Charts (`v5.4.0`)**, pure NumPy/SciPy causal Gaussian HMM regime classification, Gemini 4 strategy & bot compilation, and deterministic money-safety guardrails.

> **The Quantitative HMM classifies. Gemini 4 advises. Deterministic Python math enforces. The Human authorizes.**

---

## Out-of-Sample Stress-Test Benchmark (3 Replay Dates Excluded From HMM Fit)

Trained on **4,272 bars (57 days)** strictly excluding `2026-10-22`, `2026-11-06`, and `2026-11-23` (`₹5,00,000` capital, `2 bps` taker fee/side, conservative post-entry bar fills):

| Out-of-Sample Scenario | Naive Unprotected EMA Bot (4 lots) | RegimePilot Protected (HMM + Chop-Pause + 1.5% Cap, 2 lots) |
|---|---:|---:|
| **Trending Breakout (`2026-11-06`)** | 2 trades · `+₹457` · Max DD `1.76%` | 1 trade · `-₹4,190` · Max DD `1.34%` |
| **High-Vol Chop (`2026-10-22`)** | 5 trades · `-₹20,753` · Max DD `7.02%` | **2 trades · `-₹7,792` · Max DD `2.00%`** |
| **Selloff / Risk-Off (`2026-11-23`)** | 1 trade · `-₹8,793` · Max DD `1.76%` | 1 trade · `-₹4,396` · Max DD `0.88%` |
| **Combined 3-Scenario Result** | **8 trades · `-₹29,089` · Peak DD `7.02%`** | **4 trades · `-₹16,378` · Peak DD `2.00%` (`-5.02%` DD, `₹12,711` saved)** |

*Honest note on scope & simulations:* This is a **paper-trading sandbox only (not financial or investment advice)**. Paper fills use live Bid/Ask spreads + `2 bps` taker fees per side with trigger-level SL/TP checks (no order-book slippage model). On Live Crypto `5s`/`15s` charts, the initial warm-up bars deterministically bridge real `1m` Coinbase REST OHLC envelopes (`is_seed=True`, zero random noise) and roll off as real Coinbase WebSocket trades arrive; the crypto HMM trains strictly on real `1m` REST candles.

---

## Architecture

```mermaid
flowchart LR
    A["Coinbase Live WS + Historical CSVs"] --> B["Causal 4-State Gaussian HMM (NumPy/SciPy)"]
    B --> C["Gemini 4 Copilot & Bot Compiler (Interactions API)"]
    B --> D["Declarative Bot & Guardrail Engine"]
    C -->|"requires_action (place_paper_order)"| E["Human-in-the-Loop Permission Gate"]
    D -->|"ALWAYS_ASK Signal"| E
    E -->|"60-FPS Parameter Review"| F["Hard Mathematical Risk Firewall"]
    F -->|"PASS Only"| G["Paper Broker + HMAC-SHA256 Audit Chain"]
```

### 4 Decoupled Layers
1. **Live 24/7 Crypto WebSocket & Stress-Test Replay (`src/crypto_feed.py`, `src/replay.py`)** —
   - Persistent `wss://ws-feed.exchange.coinbase.com` live trade stream (`BTC-USD`, `ETH-USD`, `SOL-USD`) on continuous `5s Live`, `15s`, `1m`, and `5m` candlesticks (`Coinbase -> Kraken -> Offline-Sim` failover).
   - Strictly causal (`df.iloc[:cursor]`, zero lookahead) NIFTY 50 stress-test replay across `trending_day.csv`, `choppy_day.csv`, and `selloff_day.csv`.
2. **Quantitative Regime & Hard Risk Firewall (`src/regime_engine.py`, `src/risk_engine.py`)** —
   - Wilder ATR(14), ADX(14), realized volatility, directional efficiency + pure `numpy`/`scipy` **4-state causal Gaussian HMM** (`Low-Vol Trend`, `Breakout / Momentum`, `High-Vol Chop`, `Selloff / Risk-Off`).
   - Deterministic Python Risk Firewall enforcing `1.5%` max risk per trade, `3.0%` daily drawdown circuit breaker, margin limits, SL/TP geometry, and minimum R:R ratio.
3. **Gemini 4 Copilot & Declarative Bot Compiler (`src/agent.py`, `src/bot_engine.py`)** —
   - Powered by **`google-genai` >= 3.8.0** Interactions API (`client.interactions.create`), live model selector (`gemini-4-neon`, `gemini-4-hydrogen`, `gemini-3.5-flash-lite`) with bounded transient failover, opt-in **`Auto-Brief Shifts`** toggle (`OFF` by default), approval-gated `place_paper_order` tool, stateful follow-up Q&A (`previous_interaction_id`), and Pydantic `BotDraftSchema` structured output.
   - Event-driven safety automations: automatic **Chop-Protection suspension** (+ one-click **Resume**) and **Daily Drawdown lockout**.
4. **60-FPS TradingView Pro Web Terminal & HMAC-SHA256 Ledger (`server.py`, `static/`, `src/paper_broker.py`)** —
   - Starlette + Uvicorn + WebSocket (`/ws/stream`) server pushing continuous `320ms` real-time updates into locally bundled **TradingView Lightweight Charts (`v5.4.0`)** with auto-synced OS Dark/Day theme.
   - Non-blocking order staging, live Bid/Ask mark-to-market + `2 bps` taker fee modeling, Emergency Kill-Switch, and **tamper-evident keyed HMAC-SHA256 hash-chained Audit Trail** persisted as JSONL and exportable as JSON.

---

## Quickstart (Local)

```powershell
# 1. Copy .env.example to .env and add GEMINI_API_KEY=your_key
# 2. Launch the WebSocket terminal (opens http://localhost:8000 automatically)
.venv\Scripts\python.exe server.py

# 3. Run the automated safety & zero-lookahead test suite (19/19 tests)
.venv\Scripts\python.exe -B -m unittest discover -s tests -v
```

### Deploy on Google Cloud Run

```bash
gcloud run deploy regimepilot-ai \
  --source=. \
  --region=asia-south1 \
  --allow-unauthenticated \
  --memory=1Gi --cpu=1 \
  --min-instances=0 --max-instances=1 \
  --timeout=3600 \
  --set-env-vars="GEMINI_API_KEY=YOUR_KEY,AUDIT_HMAC_SECRET=YOUR_SECRET"
```

---

## 3-Minute Judge Demo Flow
1. **Scenario Stress-Test (`NIFTY 50` Out-of-Sample, 45s):** Lead with `High-Vol Chop (2026-10-22)` → click **Auto-Play 4x** to watch **Chop-Protection** suspend active bots to limit whipsaw bleed (then click **Resume Chop-Paused** after chop clears).
2. **Live 24/7 Markets (`BTC-USD` `5s Live`, 35s):** Show real Coinbase WebSocket trades streaming into continuous `5s` candles alongside timeframe-scaled causal 4-state HMM posteriors (`1m` REST fit).
3. **Gemini 4 Analysis + Hard Risk Firewall Proof (55s):** Click **Analyze Market** (watch the topbar pill confirm `LIVE · GEMINI-4-NEON` or active failover model) → click **`10L (Max)`** to show the **Risk Firewall blocking oversized risk in red**, then click **`2L`** (`PASS`) → **Authorize Paper Order** and watch live Bid/Ask P&L tick cleanly (even while hovering/clicking **Close**).
4. **Plain-English → Bot Compiler & HMAC Audit (45s):** Open **Strategy Bots** → **Compile Bot Specification** → deploy declarative JSON bot → open **Ledger & HMAC Audit** → click **Verify HMAC-SHA256 Chain** and **Export HMAC-Signed JSON**.

---

## Attributions & Disclaimer
- Charts powered by [TradingView Lightweight Charts](https://www.tradingview.com/).
- **SIMULATED PAPER-TRADING SANDBOX ONLY · NOT FINANCIAL OR INVESTMENT ADVICE.** Zero real funds or live exchange credentials are used.
