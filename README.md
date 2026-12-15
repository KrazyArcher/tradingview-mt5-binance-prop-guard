# TradingView + MT5 + Binance Futures Prop-Guard Execution Suite (Public Proof Showcase)

> **Public Showcase Only:** Full production source code (`Pine Script v6`, `FastAPI` live execution bridge, `SQLite` ledger, `MT5` connector, and `MQL5` Expert Advisor) is kept in a **private proprietary repository**. Available for custom client builds, prop-firm risk integrations, and white-label deployments — contact **rajebali45@gmail.com**.

---

## Live Exchange Execution Proof

Below is an unedited `1440x900` capture of the read-only SQLite Proof Ledger dashboard after executing a live HMAC-SHA256 authenticated webhook against **Binance USD-M Futures Demo** (`https://demo-fapi.binance.com`):

![Live Binance Futures Demo Execution Proof](docs/proof_live_binance_order.png)

### What Is Live-Verified vs. Static-Checked

| Verification Scope | Status | Exact Evidence |
| :--- | :--- | :--- |
| **Binance USD-M Futures Demo Order Fill** | **Live-Verified (`HTTP 200`)** | Real exchange `orderId` **`28731769646`** (`clientOrderId: tv_ba6cb1984fc4f4606c187fdf`), `BTCUSDT BUY 0.003` (`OPEN_LONG`), `FILLED`, persisted directly to SQLite. |
| **Atomic SQLite Idempotency Deduplication** | **Live-Verified (`HTTP 409`)** | Replaying the identical signed payload + `idempotency_key` (`BTCUSDT_15_1797340027000_BUY`) returned `409 Conflict` (`DUPLICATE_REJECTED`) with **zero** duplicate exchange order placed. |
| **Prop-Firm Live Equity Drawdown Baseline** | **Live-Verified** | Signed `GET /fapi/v2/account` captured real Demo Futures equity **`$5,000.00`** (`0.00% / 4.00%` daily drawdown limit, status `ARMED`) prior to order routing. |
| **Security, Signing & Drawdown Lock Suite** | **Verified (`12/12` Pytest)** | Integration tests confirm `401` on invalid/missing/replayed HMAC signatures, `503` fail-closed on missing secrets/equity feed, `502` real exchange error propagation (zero fake `200 OK`), `403` hard UTC-day drawdown lock (while permitting risk-reducing `CLOSE`), and hard-blocking of mainnet (`fapi.binance.com`). |
| **MQL5 PropGuard Risk EA (`PropGuardRiskEA.mq5`)** | **Live MetaEditor Compiled (`0 errors, 0 warnings`)** | Compiled via official `MetaQuotes Language 5 Editor` (`metaeditor64.exe` v`5.0.0.6411`, `X64 Regular`, `1451 ms`) -> generated `PropGuardRiskEA.ex5` (`48,544 bytes`, SHA-256 `ec4a67dc2144cc4bf3341b415ccdfbd646051a3dc68391840889d3f24a37cb20`). See [`docs/mql5_compile_proof.txt`](docs/mql5_compile_proof.txt). |
| **Pine Script v6 Strategy (`xau_orb_session_v6.pine`)** | **Static-Checked Only** | Automated contract tests verify strict `//@version=6`, `barstate.isconfirmed`, zero `lookahead_on`, and exact webhook JSON schema. Live chart compilation runs inside TradingView Pine Editor. |

---

## 3-Part Architecture

```text
1. TradingView Strategy (Pine Script v6 — Private Core)
   ├─ Strict barstate.isconfirmed execution (zero lookahead, zero repainting)
   ├─ DST-aware London & New York Opening Range + Previous-Day High/Low (PDH/PDL)
   └─ Dynamic ATR SL/TP + deterministic idempotency_key JSON webhook payload
          │
          ▼
2. FastAPI + SQLite Live Execution Bridge (Private Core)
   ├─ Auth Gate: X-Webhook-Signature HMAC-SHA256 / constant-time secret + replay window
   ├─ Atomic SQLite Idempotency Gate: UNIQUE(idempotency_key) -> 409 Conflict on retries
   ├─ Prop-Firm Daily Drawdown Guard: live equity check -> hard UTC-day 403 lock
   ├─ Venue Routers: Binance USD-M Futures (HMAC-SHA256) + optional MetaTrader 5 & Telegram
   └─ Read-Only Proof Dashboard: displays strictly persisted SQLite order IDs & audit logs
          │
          ▼
3. MetaTrader 5 Native Risk Guardian (MQL5 Expert Advisor — Private Core)
   ├─ Dynamic risk-% lot sizing with broker step floor & OrderCalcMargin validation
   ├─ Hard Daily Drawdown Kill-Switch (GlobalVariable persistence across restarts,
   │  auto-closes open positions & pending orders, locks until next broker server day)
   └─ Spread filter (points) + London / New York session filter
```

---

## Included Showcase Artifacts

- [`docs/proof_live_binance_order.png`](docs/proof_live_binance_order.png) — Live read-only dashboard capture displaying persisted Binance Demo `orderId` `28731769646`, `DUPLICATE_REJECTED` audit row, and `$5,000.00` live equity drawdown guard.
- [`docs/mql5_compile_proof.txt`](docs/mql5_compile_proof.txt) — Sanitized MetaEditor 5 (`v5.0.0.6411`) compile verification showing `0 errors, 0 warnings`, `.ex5` byte size (`48,544 bytes`), and SHA-256 hash.
- [`sample_webhook_payload.json`](sample_webhook_payload.json) — Sanitized example of the TradingView confirmed-bar webhook JSON schema consumed by the execution bridge.
- [`COPYRIGHT.txt`](COPYRIGHT.txt) — Proprietary notice.

---

## Custom Builds & Client Inquiries

Need a custom TradingView -> Binance / Bybit / MetaTrader 5 execution bridge, prop-firm equity drawdown guardian, or non-repainting Pine Script v6 / MQL5 conversion?

- **Author:** Rajab Ali (`@KrazyArcher`)
- **Email:** [rajebali45@gmail.com](mailto:rajebali45@gmail.com)
