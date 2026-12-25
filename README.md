# Gold Desk: XAUUSD SMC/ICT analysis agent

Reads live XAUUSD prices from your logged-in MetaTrader 5 terminal, looks for Smart Money Concepts setups (H1 bias, M15 setup), checks the US economic calendar, and shows BUY, SELL or WAIT with entry, stop, targets and reasons. **It only produces signals and never sends an order.**

> **Backtest result: this strategy lost money.** Over four years of this broker's history (October 2022 to December 2026) it made 469 trades and lost 42R after costs, an average of −0.09R per trade.
> Use it as an analysis tool, not as a reason to trade. Details are under [Backtest](#backtest).

## Install (Windows 10/11)

You need:

- MetaTrader 5, logged in to a broker that offers gold
- Python 3.12, 64-bit, from python.org
- Node.js 20.19+ or 22.12+

Then, in PowerShell in this folder:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup.ps1
```

This installs the packages, downloads PostgreSQL 16 into `.runtime` (about 320 MB, no admin rights, no Windows service), creates `backend\.env` with random passwords and creates the database. You can run it again safely.

## Start and stop

1. Open MetaTrader 5 and log in.
2. Run:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\start.ps1
```

3. Sign in at http://localhost:4300. The user is `admin`; the password is `ADMIN_PASSWORD` in `backend\.env`.

The backend and the dashboard run in two separate windows. Close a window to stop that server. Stop the database with `scripts\db.ps1 stop`.

To run them separately, use `scripts\start-backend.ps1` and `scripts\start-frontend.ps1`.

## MetaTrader 5 connection

- The app attaches to the terminal at `MT5_PATH` and uses the account you are logged in to. It needs no account number or password.
- The gold symbol is detected automatically (`XAUUSD`, `XAUUSD+`, `XAUUSDm`, `GOLD`...). Set `MT5_SYMBOL` to force one.
- Server time is assumed to be New York + 7 hours, which is common for brokers that show GMT+2/+3. For other brokers set `BROKER_TIME_MODE=FIXED` and `BROKER_UTC_OFFSET_HOURS`. If the clock does not match live ticks, signals are blocked and System health says why.
- Algo Trading in MT5 can stay off.

## Settings

| Where | What |
|---|---|
| `backend\.env` | Password, database, MT5, news, LLM provider. Every option is listed in `backend\.env.example` |
| `.env` in this folder | Your existing LLM and Tavily keys. `backend\.env` overrides it |
| Strategy configuration page | Score weights, minimum score, risk, news blackout, Silver Bullet windows, detection thresholds |

`LLM_PROVIDER` can be `openai`, `anthropic`, `deepseek`, `gemini`, `groq` or `none`. With `none`, everything still works; headlines are labelled by keywords, with low confidence.

Keep both `.env` files private. They are excluded by `.gitignore`.

## Using the signals

- The agent decides once per M15 close. WAIT is the normal answer, and the page lists what is missing.
- "Entry triggered" means the market reached the planned price. It does not mean you have a trade.
- If you take the trade in MT5, press **I took this trade** and enter your real fill price. Performance can then show only your own trades.
- The score measures how many conditions agree. It is not a probability of winning.

## Backtest

```powershell
powershell -ExecutionPolicy Bypass -File scripts\backtest.ps1            # add -Refresh to download new history
```

It runs the live decision code bar by bar on your broker's M15 history and takes 10 to 20 minutes. The **Backtest** page lists each trade of the last 3, 6, 8 or 12 months (or all) with entry price, exit price and P&L. The Performance page shows the full robustness report under **Backtest**.

Result on STARTRADER `XAUUSD+`, 14 Oct 2022 to 16 Dec 2026, after costs. 1R is the amount risked on one trade.

| | Trades | Win rate | Average per trade | Net | Profit factor | Max drawdown |
|---|---|---|---|---|---|---|
| Default settings, all data | 469 | 45% | −0.09R (95% interval −0.19 to +0.01) | −42.2R | 0.84 | 60.6R |
| First 70% | 309 | 43% | −0.16R | −48.4R | 0.73 | 60.6R |
| Last 30% | 160 | 49% | +0.04R | +6.2R | 1.08 | 12.9R |
| Walk-forward, unseen quarters | 206 | 47% | −0.06R (95% interval −0.21 to +0.10) | −12.5R | 0.89 | 17.6R |

All six setting variants lost money (−0.08R to −0.16R per trade). A score of 85 or more did no better than 75 to 84. Another 682 signals never reached their entry.

### Improved profile (optional, not proven)

About 50 rule changes were tried on data before 16 June 2025. None was profitable there. The closest one was then checked once on later data: enter at the market price, hold for 3R, skip the Asian session, skip quiet markets (volatility below 0.75 of the median).

| | Original | Improved |
|---|---|---|
| Before 16 Jun 2025, used to choose | 281 trades, −0.17R each | 225 trades, −0.02R each |
| Since 16 Jun 2025, one check | 188 trades, +0.03R each | 135 trades, +0.18R each (95% interval −0.12 to +0.48) |
| All data | −42.2R, drawdown 60.6R | +20.6R, drawdown 48.7R |
| Last 8 months | −0.3R | −2.4R |

It wins only 27% of trades and once lost 20 in a row. The interval includes zero, so the gain may be luck. Live signals use the original settings until you press **Load improved profile** and then **Save and apply** on the Strategy configuration page.

What the backtest does not cover:

- **News blackout.** There is no free historical calendar, so the past includes trades that the live agent would have skipped.
- **M5 confirmation.** This option is off by default and has not been backtested.
- **Order inside a bar.** When stop and target fall in the same M15 bar, the stop is counted first.
- **Real fills.** The spread is the lowest MT5 recorded for each bar, with a floor of 0.20. Slippage is 0.05 on stops and commission is $7 per lot.

The variants were chosen before seeing results. Some small subgroups look positive, but picking them afterwards would be overfitting.

## Tests

```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest
```

They take about three to four minutes. The API tests use the separate `smc_agent_test` database and are skipped if PostgreSQL is stopped. Test data is synthetic and is never loaded by the app.

## Troubleshooting

| You see | Do this |
|---|---|
| `Disconnected` at the top | Open MT5, log in, and check System health. The app retries every 5 seconds |
| "No gold symbol found" | Set `MT5_SYMBOL` in `backend\.env` to the exact name in Market Watch and restart the backend |
| "Broker clock differs from the expected time" | Synchronise the Windows clock, then check `BROKER_TIME_MODE` |
| "Economic calendar is unavailable" or stale | Check the internet connection. Signals stay blocked by design; you can change this under News protection |
| Actual values "Not supplied" | The free calendar has no actuals. Only CPI, payrolls and unemployment are filled in, from the US Bureau of Labor Statistics |
| "Database unavailable" | Run `scripts\db.ps1 start`; the log is `.runtime\postgres.log` |
| Port already in use | Change `API_PORT` (and `frontend\src\environments`), or the port in `frontend\angular.json` (and `CORS_ORIGINS`) |
| "Too many failed attempts" | Wait one minute |
| AI explanation fails | Check the provider and key. A text containing prices that are not in the analysis is rejected on purpose, so try again |
| Anything else | System health shows recent messages; the full log is `backend\logs\agent.log` |

## Folders

```
backend\app\smc          FVG, Order Block, liquidity, structure, premium/discount, Silver Bullet detection
backend\app\engine       Score, decision, entry/stop/targets, risk, signal tracking
backend\app\backtest     Backtest and report
backend\app\mt5          Read-only MT5 connection
backend\app\news, llm    Calendar, headlines, LLM providers
backend\app\services     Live agent, WebSocket hub, performance
backend\app\api, db      REST and WebSocket routes, PostgreSQL models
backend\app\execution    Placeholder for automated orders: disabled, not implemented
backend\alembic          Database migrations
backend\tests            Automated tests
frontend\src\app         Angular dashboard: pages, shared, core
scripts                  Setup, start, database, backtest
docs\ARCHITECTURE.md     How it works, API list, design rules
```
