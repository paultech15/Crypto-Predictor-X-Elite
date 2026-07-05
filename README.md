# Crypto Predictor X Elite ⚡

> **Institutional-Grade Crypto Candlestick Pattern Scanner**  
> A flagship product division of [Expertize Markets](https://expertizemarkets.com/), engineered by Niyan Technologies.

[Crypto Predictor X Elite](https://crypto.expertizemarkets.com/) scans 20+ major digital asset exchanges in real time, detects 31 distinct candlestick configurations with multi-variable technical confidence scoring, and delivers instant whale volume alerts, referral-driven growth loops, and tiered subscription frameworks—all powered from a high-availability single-page Streamlit application layer.

---

## 🛠️ Core Capabilities

*   **Advanced Pattern Detection:** Maps 16 bullish + 15 bearish candlestick structures (including Hammers, Engulfing lines, and Double Bottoms). Each signal is scored with a precision confidence rating derived from live technical confluences (the **"Golden Sniper"** engine).
*   **Multi-Exchange Scanning Array:** Pulls live, low-latency OHLCV data matrices via CCXT across 20 global exchanges simultaneously, including Binance, Bybit, OKX, MEXC, Coinbase, Kraken, and Hyperliquid.
*   **Cached High-Availability Ticker:** Live header monitoring chips tracking BTC, ETH, and SOL price metrics using an active 60-second in-memory refresh cache layer to minimize endpoint rate-limiting.
*   **Whale Intel & Alert Pipeline:** Real-time large-transaction detection loops gated explicitly by subscription tiers. Dispatches programmatic alerts instantly through Brevo (SMTP) and Telegram endpoints.
*   **Telegram Signal Engine:** A standalone background daemon (`telegram_engine/`) running concurrent workers to stream live patterns and curated market recaps directly to dedicated alpha channels.
*   **Automated Monetization & Growth:** Built-in A-ADS banner injection systems, multi-tier webhooks via NOWPayments for instant crypto checkout tracking, automated PDF receipt generation, and a fully gamified referral engine ("Refer 3 Friends → Unlock 24h Elite Access").

---

## 💻 Technical Architecture Stack

| Layer | Technologies Leveraged |
| :--- | :--- |
| **User Interface** | Streamlit 1.45+ (Single-Page App Engine) |
| **Market Intelligence** | CCXT (Crypto Exchange Cointegration Trust), yfinance |
| **Data & Vector Analytics**| Pandas, NumPy, pandas-ta, Custom Confluence Evaluation Logic |
| **Data Visualization** | Plotly Interactive Vector Charts |
| **Database Engines** | PostgreSQL (Production Metal) / SQLite (Local Micro-Dev) |
| **Authentication Secure** | `bcrypt` adaptive hashing + Secure Browser Cookie DB Session Tokens |
| **Payment Ingestion** | NOWPayments API (Asynchronous Crypto Checkout Routing) |
| **Transactional Email** | Brevo High-Deliverability SMTP API |
| **Daemon Daemons** | `python-telegram-bot` (Async Signal Dispatch Engine) |
| **Task Scheduling** | APScheduler (Concurrent Cron Execution for Whale Audits) |
| **Document Compiler** | ReportLab PDF Matrix Engine, native QR Code generators |

---

## 📂 Project Repository Mapping

```text
crypto-predictor-x/
├── comprehensive_patterns_app.py   # Main Streamlit app — UI, header/footer, scanner, dialogs
├── auth_system.py                  # Authentication, sessions, subscription tiers
├── pattern_detection.py            # All 31 candlestick pattern detection functions
├── prediction_engine.py            # Confidence scoring / signal generation
├── technical_indicators.py         # Supporting technical indicator calculations
├── crypto_analyzer.py              # Exchange data fetching via CCXT
├── ads_service.py                  # A-ADS ad rendering + bot-visible markup
├── email_service.py                # Brevo transactional email (alerts, receipts)
├── nowpayments.py                  # Crypto payment checkout + webhook verification
├── webhook_server.py               # Standalone webhook listener (port 5001)
├── receipt_generator.py            # PDF receipt generation
├── news_service.py                 # Crypto news feed integration
├── utils.py                        # Shared helpers (pairs loading, formatting)
├── telegram_engine/                # Standalone Telegram bot (signals + recaps)
│   ├── bot.py / main.py / signals.py / recap.py
├── deploy/                         # Production deployment assets
│   ├── DIGITALOCEAN_DEPLOY.md      # Full DO droplet setup guide
│   ├── crypto-predictor.service    # systemd unit for the app
│   ├── crypto-telegram.service     # systemd unit for the Telegram bot
│   └── nginx-crypto.expertizemarkets.com.conf
├── static/                         # Files served by Streamlit's static file server
│   ├── og-image.png, robots.txt, sitemap.xml
├── .streamlit/config.toml          # Server + theme configuration
└── requirements.txt / pyproject.toml
