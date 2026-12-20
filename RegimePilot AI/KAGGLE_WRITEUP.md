# RegimePilot AI — Kaggle Submission Writeup

> **Copy-Paste Submission Fields**
> - **Title:** `RegimePilot AI — Safe Human-in-the-Loop Market-Regime Trading Copilot`
> - **Subtitle:** `Pure NumPy/SciPy causal Gaussian HMM + Gemini 4 Interactions API + Hard Mathematical Risk Firewall + HMAC-SHA256 Audit Chain, live 24/7 on Google Cloud Run.`
> - **Event / Track:** Gemini 4 Sprints Pune — Finance Track (December 2026)
> - **Builder:** Piyush Chaudhari
> - **Live App URL:** https://regimepilot-ai-369645671493.asia-south1.run.app/
> - **Demo Video (5m 17s, 1080p):** `RegimePilot_AI_Demo.mp4` (narrated using `gemini-3.8-flash-tts`, voice `Charon`)
> - **Safety Boundary:** Air-gapped paper-trading sandbox only (`$10,000` USD Live Crypto / `₹5,00,000` INR Historical Stress-Test) — zero real funds, zero exchange private keys.

---

## 1. Problem Statement

Retail algorithmic trading tools suffer from two opposite, equally dangerous failure modes:

1. **Regime Blindness (Static Rule Bots):** Classical indicator bots (moving-average crossovers, static breakout rules) execute the same logic in trending and directionless markets. When volatility spikes and price whipsaws, they repeatedly buy tops and sell bottoms, bleeding equity to drawdowns and fees.
2. **Unsafe Autonomy (Black-Box LLM Traders):** Giving a language model direct order-routing authority invites hallucinated position sizes, ignored drawdown limits, prompt-injection manipulation from external news feeds, and zero human accountability when capital is on the line.

---

## 2. Core Thesis & Solution

**RegimePilot AI** combines probabilistic AI reasoning with strict deterministic safety by separating responsibilities into four non-overlapping roles:

> **The Quantitative HMM classifies. Gemini 4 advises & compiles rules. Deterministic Python math enforces safety. The Human authorizes every execution.**

Instead of letting an AI trade autonomously or letting a static bot bleed during chop, RegimePilot continuously monitors live market regimes (`Low-Vol Trend`, `Breakout / Momentum`, `High-Vol Chop`, `Selloff / Risk-Off`), surfaces concise strategy rationales and natural-language bot compilation via **Gemini 4**, enforces hard per-trade and daily drawdown caps in pure Python **outside the LLM**, and **holds every proposed trade at an interactive Permission Gate** until a human reviews, adjusts, and signs off.

---

## 3. 4-Layer Decoupled System Architecture

```text
[Layer 1: Live WebSocket Feed & Causal Replay]
  Coinbase Exchange WSS (BTC/ETH/SOL: 5s, 15s, 1m, 5m)
  Coinbase REST -> Kraken Public API -> Offline-Sim Failover
  Out-of-Sample NIFTY 50 5m Scenario CSVs (df.iloc[:cursor])
                         |
                         v
[Layer 2: Deterministic Quant & Risk Engine (Pure NumPy/SciPy)]
  Causal Wilder ATR(14), ADX(14), Realized Vol, Kaufman Efficiency(12), EMA 8/21
  4-State Causal Gaussian HMM (Baum-Welch EM + Forward Filter P(s_t | x_1:t))
  Hard Risk Firewall (src/risk_engine.py): 1.5% Trade | 3.0% Daily DD | Min R:R
                         |
                         v
[Layer 3: Gemini 4 Agent & Declarative Bot Engine]
  google-genai >= 3.8.0 Interactions API (gemini-4-neon / hydrogen / 3.5-flash-lite)
  Approval-Gated Tool (requires_action) + Stateful Multi-Turn (previous_interaction_id)
  Safe Declarative JSON Bot Compiler & Chop-Protection Automations (zero eval/exec)
                         |
                         v
[Layer 4: 60-FPS TradingView Pro Terminal & Cryptographic Ledger]
  Starlette + Uvicorn + WebSocket (/ws/stream @ 320ms) on Google Cloud Run
  Locally Bundled TradingView Lightweight Charts v5.4.0 (Auto OS Dark/Day Theme)
  Paper Broker (Bid/Ask + 2 bps Fees) + Keyed HMAC-SHA256 Persisted JSONL Audit Chain
```

### Module Inventory

| Module | Layer | Responsibility |
| --- | --- | --- |
| `src/schemas.py` | Core Types | Currency-neutral Pydantic v2 models (`RiskConfig`, `RegimeSnapshot`, `TradeProposal`, `RiskCheckResult`, `BotConfig`, `BotDraftSchema`, `PendingPermission`, `PaperOrder`, `AuditEntry`). |
| `src/crypto_feed.py` | Layer 1 | Persistent `CoinbaseWebSocketEngine` (`wss://ws-feed.exchange.coinbase.com`) for sub-second trades (`BTC-USD`, `ETH-USD`, `SOL-USD`) across `5s`, `15s`, `1m`, and `5m` candles with `Coinbase REST -> Kraken -> Offline-Sim` failover. |
| `src/replay.py` | Layer 1 | Strictly causal (`df.iloc[:cursor]`, zero lookahead) replay across 3 historical NIFTY 50 stress-test scenarios + timestamp-gated simulated headlines. |
| `src/regime_engine.py` | Layer 2 | Pure NumPy/SciPy 4-state Causal Gaussian HMM (offline EM + online forward filter + deterministic state labeling) with timeframe-invariant Brownian scaling. |
| `src/risk_engine.py` | Layer 2 | Deterministic Hard Risk Firewall enforcing SL/TP geometry, per-trade cap, daily drawdown budget, margin limits, global & bot-specific min R:R, and blocking `Stay-in-Cash` from order routing. |
| `src/bot_engine.py` | Layer 3 | Safe declarative rule evaluator (zero `eval`/`exec`) + event-driven automations (`Chop-Protection Auto-Pause`, one-click `Resume`, `Daily Drawdown Circuit Breaker`, `Regime-Shift Alerts`). |
| `src/agent.py` | Layer 3 | `google-genai` Interactions API wrapper with approval-gated `place_paper_order`, stateful follow-up Q&A, recursive `$ref` schema sanitizer, prompt-injection fencing, and bounded single-attempt failover. |
| `src/benchmark.py` | Layer 2 | Reproducible out-of-sample benchmark comparing a naive unprotected EMA bot vs. RegimePilot across all 3 excluded NIFTY stress-test dates. |
| `src/paper_broker.py` | Layer 4 | Air-gapped paper ledger, live Bid/Ask MTM, `2 bps` taker fees, post-entry bar SL/TP guard, UTC daily drawdown baseline reset, Kill-Switch, equity downsampling, and keyed HMAC-SHA256 JSONL audit chain. |
| `server.py` | Layer 4 | Starlette + Uvicorn REST & WebSocket (`/ws/stream` @ `320ms`) Cloud Run backend with non-blocking order staging, background `Auto-Brief Shifts`, and HMAC-signed audit export. |
| `static/*` | Layer 4 | Locally bundled official TradingView `LightweightCharts v5.4.0`, incremental `series.update()` chart engine, 0-ms client-side firewall preview, delegated DOM events (zero dropped clicks), and OS-synced Dark/Day theme. |

---

## 4. How Gemini 4 Powers RegimePilot

RegimePilot uses the modern **`google-genai >= 3.8.0` Interactions API** (`client.interactions.create`) for four distinct, tightly governed capabilities:

1. **Approval-Gated Tool Calling (`place_paper_order`):** Gemini evaluates causal HMM posteriors, Wilder ATR/ADX, realized volatility, and fenced context. On clear directional edges, it emits `place_paper_order` (`1–3` lots, excluding `Stay-in-Cash`) and halts at `status="requires_action"`. Neither Gemini nor bots can touch the ledger directly — execution stays suspended at the interactive Permission Gate until human approval.
2. **Stateful Multi-Turn Reasoning (`previous_interaction_id`):** Chains follow-up trader Q&A (`Ask Copilot` in live account context) and feeds real human edits/rejections back to Gemini as a `function_result`. On cross-model failover, `previous_interaction_id` is safely dropped to prevent mismatched-model errors.
3. **Constrained Structured Output (`BotDraftSchema`):** Translates plain-English strategy descriptions into Pydantic-validated declarative `BotConfig` JSON documents via a recursive `$ref` schema sanitizer. Every drafted bot starts **`enabled=False`** under `ALWAYS_ASK` governance, clamped within hard risk ceilings.
4. **Live Model Selector, Transparency & Opt-In Autonomy:** Traders can switch live between **`gemini-4-neon`**, **`gemini-4-hydrogen`**, and **`gemini-3.5-flash-lite`** (deprecated models are rejected server-side with HTTP `400`). Bounded single-attempt timeouts (`12s` primary / `8s` fallback, `retry_options={"attempts": 1}`) prevent retry storms and trigger failover only on transient errors (`429`/`5xx`/timeout). The topbar chip transparently displays `LIVE · MODEL` vs. `QUANT FALLBACK`, and an opt-in **`Auto-Brief Shifts`** toggle (OFF by default to conserve quota) proactively runs Gemini in a background thread whenever the HMM detects a regime shift.

*(The companion 5m 17s demo video `RegimePilot_AI_Demo.mp4` was also narrated end-to-end using **`gemini-3.8-flash-tts`** with preset male voice `Charon`.)*

---

## 5. Causal Quantitative Regime Engine

To guarantee zero future lookahead, zero label switching, and zero native-DLL issues:

- **Pure NumPy + SciPy (`scipy.stats.multivariate_normal`):** Implements a 4-state Gaussian HMM with offline Baum-Welch (EM) fitting and strictly causal online **forward filtering** (`alpha_t = P(s_t | x_{1:t})`) — never Viterbi or backward smoothing at inference time. No `hmmlearn` or `scikit-learn` dependency is required.
- **Deterministic State Labeling:** States are mapped unambiguously using unstandardized means of 5-bar signed return, realized volatility, and 12-bar Kaufman directional efficiency (`Selloff / Risk-Off`, `Breakout / Momentum`, `High-Vol Chop`, `Low-Vol Trend`).
- **Strictly Out-of-Sample NIFTY Split:** All three replay dates (`2026-10-22`, `2026-11-06`, `2026-11-23`) are **excluded** from EM training, leaving **4,272 training bars across 57 prior days**.
- **Timeframe-Invariant Scaling:** Volatility is normalized to a consistent session horizon and 5-bar return thresholds scale by `sqrt(bar_seconds / 300)` (`1.0` exact on NIFTY 5m; scaled smoothly for `5s`/`15s`/`1m` live crypto). The live crypto HMM trains strictly on the earliest 75% split of real `1m` Coinbase REST candles — never on synthetic sub-minute warm-up bars.

---

## 6. 6-Layer Money-Safety & Security Architecture

| Layer | Security Control | Enforcement Mechanism |
| --- | --- | --- |
| **1** | **Air-Gapped Paper Sandbox** | Uses unauthenticated read-only public WSS/REST feeds (`Coinbase` / `Kraken`). Zero exchange API keys, wallet seeds, or live brokerage endpoints exist in the codebase. |
| **2** | **Deterministic Hard Risk Firewall** | Pure Python (`src/risk_engine.py`) checks every AI proposal and human edit: `1.5%` max risk/trade (ceiling `2.5%`), `3.0%` daily drawdown cap (ceiling `5.0%`), margin sufficiency, SL/TP directional geometry, global & bot-specific `min_rr_ratio`, and blocks `Stay-in-Cash` from order routing. |
| **3** | **AST-Verified HITL Gate** | Automated AST test (`test_15`) verifies `place_approved_order()` does not appear in `src/agent.py` or `src/bot_engine.py` and is called exclusively by `api_decide_permission` in `server.py`. |
| **4** | **Declarative Bot Sandbox** | User strategies are typed `BotConfig` JSON objects. Dynamic code execution (`eval()`, `exec()`, `subprocess`) is completely absent across the entire stack. |
| **5** | **Prompt-Injection Isolation & Secret Hygiene** | Headlines, live tape strings, follow-up questions, and bot prompts strip control characters, escape `&`/`<`/`>`, and sit inside `<untrusted_market_context>`. Secrets live strictly in `.env` / Cloud Run env vars and are excluded via `.gitignore`, `.dockerignore`, and `.gcloudignore`. |
| **6** | **Keyed HMAC-SHA256 Audit Chain & Kill-Switch** | Every AI proposal, slider edit diff, approval, rejection, block, and fill is chained via SHA-256 and signed with keyed `HMAC-SHA256(AUDIT_HMAC_SECRET, entry_hash)`, persisted as JSONL (`data/session_audit_log.jsonl`) and exportable as JSON. One-click Kill-Switch closes all positions and disables all bots; unlocking cleanly resets the daily drawdown baseline so 24/7 sessions never brick. |

---

## 7. Out-of-Sample Benchmark & Automated Verification

### 3-Scenario Out-of-Sample NIFTY 50 Benchmark

HMM trained on **4,272 bars (57 days)** strictly excluding all 3 replay dates (`₹5,00,000` capital, `2 bps` taker fee/side, conservative post-entry bar SL/TP guard):

| Out-of-Sample Scenario | Naive Unprotected EMA Bot (4 lots) | RegimePilot Protected (HMM + Chop-Pause + 1.5% Cap, 2 lots) |
| --- | ---: | ---: |
| **Trending Breakout (`2026-11-06`)** | 2 trades · `+₹457` · Max DD `1.76%` | 1 trade · `-₹4,190` · Max DD `1.34%` |
| **High-Vol Chop (`2026-10-22`)** | 5 trades · `-₹20,753` · Max DD `7.02%` | **2 trades · `-₹7,792` · Max DD `2.00%`** |
| **Selloff / Risk-Off (`2026-11-23`)** | 1 trade · `-₹8,793` · Max DD `1.76%` | 1 trade · `-₹4,396` · Max DD `0.88%` |
| **Combined (3 Scenarios)** | **8 trades · `-₹29,089` · Peak DD `7.02%`** | **4 trades · `-₹16,378` · Peak DD `2.00%`** |

**Key takeaway:** Both systems finished negative across these 3 volatile days — reported honestly rather than cherry-picked — highlighting why risk containment matters more than chasing raw win rates. RegimePilot delivered:
- **`-5.02%` lower peak drawdown** (`7.02%` down to `2.00%`, staying inside the `3.0%` daily cap)
- **`60%` fewer chop trades** (`5` down to `2` on `2026-10-22`)
- **`₹12,711` capital preserved** across the 3-day stress test

### Automated Safety Suite: `19 / 19` Passing

Run with `.venv\Scripts\python.exe -B -m unittest discover -s tests -v` — verifies:
- Causal zero-lookahead invariance (poisoning future bars leaves current regime/ATR/ADX unchanged)
- Out-of-sample HMM split (none of the 3 replay dates appear in training)
- Hard Risk Firewall blocking (oversized risk, bad SL/TP geometry, Kill-Switch, bot `min_rr_ratio`, `Stay-in-Cash`)
- Chop-Protection auto-suspension & one-click `Resume`
- Daily drawdown circuit breaker lock & clean baseline reset on unlock
- Post-entry bar guard & `2 bps` taker fee accounting
- AI-vs-Human edit diff logging
- Keyed HMAC-SHA256 JSONL persistence & single-byte tamper detection
- Prompt-injection XML fence breakout neutralization
- Recursive JSON-Schema `$ref` sanitization & transient-only failover
- Conservative deterministic fallback gate
- Model allowlist blocking deprecated models (`gemini-2.5-*`, `gemini-2.0-*`, `gemini-1.5-*`)
- `Auto-Brief Shifts` defaulting `OFF`
- AST-level proof that only `api_decide_permission` calls `place_approved_order()`
- Cloud Run deployment hygiene (`/healthz` route, single worker, secret exclusions in `.dockerignore` / `.gcloudignore`)

---

## 8. Live Cloud Run Deployment & Judge Walkthrough

- **Production URL:** https://regimepilot-ai-369645671493.asia-south1.run.app/
- **Container Stack:** `python:3.12-slim`, single-worker Uvicorn (`--workers 1 --ws-ping-interval 20 --ws-ping-timeout 20`), `1 GiB` RAM, `asia-south1`, scale-to-zero (`--min-instances=0 --max-instances=1`).
- **Quick 3-Minute Interactive Walkthrough:**
  1. **Live 24/7 Markets (`BTC-USD`, `5s Live`):** Watch continuous Coinbase WebSocket trades render in TradingView Lightweight Charts with shaded HMM regime bands, Level-1 Bid/Ask tape, and Day/Dark toggle.
  2. **Gemini 4 Analysis & Permission Gate:** Pick a model (or toggle `Auto-Brief Shifts`), click **Analyze Market** (watch the topbar pill turn green `LIVE · ...`), then click **Stage Long / Ask** → test **`10L (Max)`** to trigger the red **Hard Risk Firewall block**, drop to **`2L`** (`PASS`), click **Authorize Paper Order**, watch live Bid/Ask P&L tick, and click **Close**.
  3. **Declarative Bot Compiler:** Open **Strategy Bots** → click **Compile Bot Specification** → inspect the typed JSON spec and authorize deployment (or save disabled).
  4. **Out-of-Sample Stress-Test & Audit:** Switch to **Scenario Stress-Test (`High-Vol Chop`)** → click **Auto-Play 4x** to watch Chop-Protection suspend active bots → open **Ledger & HMAC Audit** → click **Verify HMAC-SHA256 Chain** and **Export HMAC-Signed JSON** → open **Safety Architecture** to inspect the live benchmark table.

### Local Quickstart

```powershell
# 1. Create .env with GEMINI_API_KEY (and optional AUDIT_HMAC_SECRET)
# 2. Run the automated safety suite (19/19 tests)
.venv\Scripts\python.exe -B -m unittest discover -s tests -v

# 3. Launch the local terminal (opens http://localhost:8000)
.venv\Scripts\python.exe server.py
```

---

## 9. Honest Limitations, Attributions & Disclaimer

- **Paper Fills Are Idealized:** Live crypto fills model Ask (`BUY`) / Bid (`SELL`) entries with `2 bps` simulated taker fees per side and post-entry bar guards, but do not model full L2 order-book depth, slippage, or partial fills.
- **Sub-Minute Warm-Up Bridge:** Initial `5s`/`15s` warm-up candles deterministically bridge real `1m` Coinbase REST OHLC envelopes (`is_seed=True`, zero random noise) and roll off as live WebSocket ticks (`is_seed=False`) arrive.
- **Simulated Scenario Headlines:** Historical NIFTY 50 replay headlines (`data/news_context.json`) are clearly labeled as simulated scenario context.
- **Audit Key Scope:** Local HMAC signing uses `AUDIT_HMAC_SECRET` (with a dev default when unset); production deployments would use Cloud Secret Manager and anchor head hashes in external append-only storage.
- **Free-Tier Quota Awareness:** On AI Studio free-tier keys, daily rate limits (`429`) on larger models trigger automatic transparent failover to faster Gemini tiers or the conservative quant fallback.
- **Chart Attribution:** Charts powered by [TradingView Lightweight Charts](https://www.tradingview.com/).
- **Disclaimer:** *RegimePilot AI is an educational, air-gapped paper-trading sandbox only. Nothing in this application constitutes financial or investment advice. Do not connect real brokerage accounts or live funds without regulatory review, independent auditing, and explicit risk compliance.*
