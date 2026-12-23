# Polymarket CLOB Arbitrage Engine

## Overview

A Python-based Polymarket market-monitoring and arbitrage detection system built around the Central Limit Order Book (CLOB).

The project monitors active prediction markets in real time, streams order-book updates through WebSockets, and identifies potential split-arbitrage opportunities by comparing the combined cost of YES and NO positions.

It includes a paper-trading engine that simulates hypothetical profits, tracks account balances, records detected opportunities, and sends automated Telegram notifications.

An accompanying Streamlit dashboard provides an interface for monitoring market activity and reviewing trading performance.

## Key Features

- **Real-Time Market Monitoring:** Retrieves active Polymarket markets and monitors their order books through WebSocket connections.
- **Arbitrage Detection:** Identifies potential YES/NO split-arbitrage opportunities when combined asking prices fall below $1.00.
- **Configurable Edge Threshold:** Allows the minimum arbitrage edge to be adjusted.
- **Paper Trading:** Simulates hypothetical trades without executing real-money transactions.
- **Profit Simulation:** Calculates potential returns and updates a simulated trading balance.
- **SQLite Database:** Stores detected opportunities, simulated profits, balances, and bot configuration.
- **Telegram Notifications:** Sends automated alerts when qualifying opportunities are detected.
- **Streamlit Dashboard:** Provides a visual interface for monitoring the engine and reviewing opportunities.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Asyncio | Asynchronous event processing |
| WebSockets | Real-time order-book streaming |
| Requests | Market data retrieval and API communication |
| SQLite | Persistent storage |
| Pandas | Data manipulation and presentation |
| Streamlit | Interactive dashboard |
| Telegram Bot API | Automated notifications |
| Python-dotenv | Environment variable management |

## How It Works

The system follows a continuous market-monitoring workflow:

1. **Market Discovery:** Retrieves active Polymarket markets through the Gamma API.
2. **Token Mapping:** Identifies the YES and NO token IDs associated with each market.
3. **Order Book Streaming:** Establishes a WebSocket connection to receive market updates.
4. **Price Analysis:** Tracks the best available YES and NO asking prices.
5. **Opportunity Detection:** Calculates the combined acquisition cost.

   \[
   C = P_{\text{YES}} + P_{\text{NO}}
   \]

   When the combined cost is below $1.00, the system evaluates the potential arbitrage edge.

6. **Edge Calculation:**

   \[
   Edge(\%) = \frac{1-C}{C}\times100
   \]

7. **Paper Trade Simulation:** Estimates hypothetical profits and updates the simulated balance.
8. **Persistence and Notifications:** Saves opportunities to SQLite and sends Telegram alerts.

## Project Structure

```text
polymarket-clob-engine/
│
├── bot_engine.py       # Market monitoring and arbitrage detection
├── dashboard.py        # Streamlit monitoring dashboard
├── requirements.txt    # Python dependencies
├── .gitignore          # Git exclusion rules
│
└── state.db            # Generated runtime database
```

## Installation

### Prerequisites

- Python 3.10+
- Internet connection
- Telegram bot (optional, for notifications)

### 1. Clone the Repository

```bash
git clone https://github.com/sirgunga/polymarket-clob-engine.git
```

```bash
cd polymarket-clob-engine
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the project directory:

```env
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id

ADMIN_PASSWORD=your_admin_password
WHOP_CHECKOUT_URL=your_checkout_url
```

Telegram credentials are optional if notifications are not required.

### 4. Run the Trading Engine

```bash
python bot_engine.py
```

### 5. Launch the Dashboard

In a separate terminal:

```bash
streamlit run dashboard.py
```

## Risk Management and Limitations

- The current implementation operates in paper-trading mode.
- No live orders are submitted to Polymarket.
- Simulated profits are hypothetical and do not account for every execution cost.
- Actual arbitrage opportunities depend on available liquidity, execution prices, fees, and market conditions.
- A detected price discrepancy does not guarantee a risk-free or executable profit.
- API and WebSocket availability may affect monitoring continuity.

## Learning Objectives

This project demonstrates practical experience in:

- Asynchronous Python programming.
- Real-time data ingestion using WebSockets.
- REST API integration.
- Financial market data analysis.
- Arbitrage opportunity detection.
- Algorithmic trading logic and paper-trading simulations.
- SQLite database design and persistence.
- Building interactive dashboards with Streamlit.
- Automated notifications and background processes.

## Author

**Emmanuel Gunga**

[GitHub Profile](https://github.com/sirgunga)

---

*An independent project exploring algorithmic trading, prediction markets, real-time financial data, and Python automation.*
