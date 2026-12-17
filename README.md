# PropGuard Execution Engine — Self-Hosted TradingView, MT5 & Binance Risk Firewall (Public Proof Showcase)

> **Live Interactive Semi-3D Showcase:** **[https://propguard-engine.pages.dev](https://propguard-engine.pages.dev)**
>
> **Public Showcase Only:** Full production source code (`Pine Script v6`, `FastAPI` live execution bridge, `SQLite` ledger, `MT5` connector, and `MQL5` Expert Advisor) is kept in a **private proprietary repository**. Available for custom client builds, prop-firm risk integrations, and white-label deployments — 100% async written spec via **rajebali45@gmail.com**.

---

## Live Interactive Showcase (`https://propguard-engine.pages.dev`)

![PropGuard Execution Engine Live Showcase](docs/proof_propguard_live_site.png)

---

## Self-Hosted Risk Firewall vs. Cloud AI Trading Bots

Cloud AI trading apps hold your exchange keys on third-party servers and can let unguarded prompts or retried webhooks blow up funded accounts. **PropGuard sits on your own private server as a fail-closed execution and prop-firm risk firewall** behind **TradingView alerts, custom Python strategies, or AI/Claude signal workflows**:

| Capability | PropGuard Self-Hosted Risk Firewall | Cloud AI Bots & SaaS Bridges |
| :--- | :--- | :--- |
| **Exchange API Key Custody** | **Local keys only** — keys never leave your private VPS or machine | Cloud-held keys on third-party servers |
| **Signal Source Compatibility** | **TradingView, custom Python, or AI/Claude workflows** (single hardened gateway) | Vendor-locked connectors or unguarded prompt routing |
| **Webhook Authentication** | **HMAC-SHA256** (`X-Webhook-Signature`) / constant-time secret + replay window | Often static URL tokens without replay protection |
| **Duplicate Alert Protection** | **Atomic SQLite `HTTP 409 Conflict` shield** (`UNIQUE(idempotency_key)`) | Retries can silently double-size live orders |
| **Daily Drawdown Kill-Switch** | **Hard live-equity daily drawdown kill-switch** (`403` UTC-day lock; allows risk-reducing `CLOSE`) | No native pre-trade live-equity drawdown firewall |
| **Ongoing SaaS Rent** | **`$0/mo` SaaS rent** — own your private build outright | Recurring monthly subscriptions (`$600–$2,400+/yr`) |

---

## Live Exchange Execution Proof

Below is an unedited `1440x900` capture of the read-only SQLite Proof Ledger dashboard after executing a live HMAC-SHA256 authenticated webhook against **Binance USD-M Futures Demo** (`https://demo-fapi.binance.com`):

![Live Binance Futures Demo Execution Proof](docs/proof_live_binance_order.png)

### What Is Live-Verified vs. Static Contract-Verified

| Verification Scope | Status | Exact Evidence |
| :--- | :--- | :--- |
| **Binance USD-M Futures Demo Order Fill** | **Live-Verified (`HTTP 200`)** | Real exchange `orderId` **`28731769646`** (`clientOrderId: tv_ba6cb1984fc4f4606c187fdf`), `BTCUSDT BUY 0.003` (`OPEN_LONG`), `FILLED`, persisted directly to SQLite. |
| **Atomic SQLite Idempotency Deduplication** | **Live-Verified (`HTTP 409 Conflict`)** | Replaying the identical signed payload + `idempotency_key` (`BTCUSDT_15_1797340027000_BUY`) returned `409 Conflict` (`DUPLICATE_REJECTED`) with **zero** duplicate exchange order placed. |
| **Prop-Firm Live Equity Drawdown Baseline** | **Live-Verified** | Signed `GET /fapi/v2/account` captured real Demo Futures equity **`$5,000.00`** (`0.00% / 4.00%` daily drawdown limit, status `ARMED`) prior to order routing. |
| **Security, Signing & Drawdown Lock Suite** | **Verified (`12/12` pytest)** | Integration tests confirm `401` on invalid/missing/replayed HMAC signatures, `503` fail-closed on missing secrets/equity feed, `502` real exchange error propagation (zero fake `200 OK`), `403` hard UTC-day drawdown lock (while permitting risk-reducing `CLOSE`), and hard-blocking of mainnet (`fapi.binance.com`). |
| **MQL5 PropGuard Risk EA (`PropGuardRiskEA.mq5`)** | **Live MetaEditor Compiled (`0 errors, 0 warnings`)** | Compiled via official `MetaQuotes Language 5 Editor` (`metaeditor64.exe` `v5.0.0.6411`, `X64 Regular`, `1451 ms`) -> generated `PropGuardRiskEA.ex5` (`48,544 bytes`, SHA-256 `ec4a67dc2144cc4bf3341b415ccdfbd646051a3dc68391840889d3f24a37cb20`). See [`docs/mql5_compile_proof.txt`](docs/mql5_compile_proof.txt). |
| **Pine Script v6 Strategy (`xau_orb_session_v6.pine`)** | **Static Contract-Verified** | Automated contract checks verify strict `//@version=6`, `barstate.isconfirmed`, zero `lookahead_on`, and exact webhook JSON schema. Live chart compilation runs inside TradingView Pine Editor. |

---

## 3-Part Fail-Closed Architecture

```text
1. Signal Layer (TradingView Pine Script v6 / Custom Python / AI/Claude Workflow)
   ├─ Strict barstate.isconfirmed execution (zero lookahead, zero repainting)
   ├─ DST-aware London & New York Opening Range + Previous-Day High/Low (PDH/PDL)
   └─ Dynamic ATR SL/TP + deterministic idempotency_key JSON webhook payload
          │
          ▼
2. FastAPI + SQLite Self-Hosted Risk Firewall (Private Core)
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

## Included Showcase Artifacts (6 Zero-IP Files)

- [`README.md`](README.md) — Architecture, Cloud AI Risk Firewall comparison, verified proofs, and custom build packages.
- [`docs/proof_propguard_live_site.png`](docs/proof_propguard_live_site.png) — Live `1440x900` capture of the interactive Semi-3D showcase at `https://propguard-engine.pages.dev`.
- [`docs/proof_live_binance_order.png`](docs/proof_live_binance_order.png) — Live read-only dashboard capture displaying persisted Binance Demo `orderId` `28731769646`, `DUPLICATE_REJECTED` audit row, and `$5,000.00` live equity drawdown guard.
- [`docs/mql5_compile_proof.txt`](docs/mql5_compile_proof.txt) — Sanitized MetaEditor 5 (`v5.0.0.6411`) compile verification showing `0 errors, 0 warnings`, `.ex5` byte size (`48,544 bytes`), and SHA-256 hash.
- [`sample_webhook_payload.json`](sample_webhook_payload.json) — Sanitized example of the confirmed-bar webhook JSON schema consumed by the execution bridge.
- [`COPYRIGHT.txt`](COPYRIGHT.txt) — Proprietary ownership notice.

---

## Fixed-Price Custom Build Tiers (100% Async-First — Written Spec)

**Workflow:** Written spec -> Fixed-price milestone -> Verified live Demo/Testnet proof before handover.
**Terms:** 50% upfront / 50% on verified Demo delivery via **USDT, USDC, or Invoice**. `$0/mo` SaaS rent.

| Tier | Package | Price (One-Time) | Core Scope |
| :--- | :--- | :--- | :--- |
| **Tier 01** | **Self-Hosted Bridge** | **`$250`** | FastAPI + SQLite webhook bridge, HMAC-SHA256 auth + replay protection, atomic HTTP `409` duplicate shield, Binance Futures **or** MT5 routing, Telegram alerts, read-only audit dashboard. |
| **Tier 02** | **Full PropGuard Stack** | **`$350`** | Everything in Tier 1 + custom non-repainting Pine Script v6 / alert payload integration, live-equity daily drawdown kill-switch (`403` UTC lock), mainnet/demo guard, private VPS + HTTPS setup, verified Demo handover. |
| **Tier 03** | **Institutional Prop Suite** | **`$500`** | Everything in Tier 2 + custom MQL5 PropGuard Risk EA (dynamic risk-% lots, spread & session filter, emergency flatten), multi-account routing (Binance Futures + MT5), custom SL/TP & drawdown calibration, pytest regression suite, written handover docs. |

---

## Direct Async Contact

- **Author:** Rajab Ali (`@KrazyArcher`)
- **Email:** [rajebali45@gmail.com](mailto:rajebali45@gmail.com)
- **Live Showcase:** [https://propguard-engine.pages.dev](https://propguard-engine.pages.dev)
