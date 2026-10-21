# Data We Collect

All data is read from the account's own terminal through MetaTrader 5's official interface. Nothing is ever written back to the account.

| Data | How often it is read |
|---|---|
| Account summary, open positions, pending orders | Every second |
| Symbol prices and details | Every 5 seconds |
| Trade history | Every minute (deals from the last 24 hours) |
| Chart candles | Only when a chart needs bars we have not saved yet |

## Account summary

Login, name, server, currency, leverage, **balance**, **equity**, **margin**, **free margin**, **margin level** and floating **profit**.

## Open positions

Ticket, symbol, direction (buy / sell), volume, open price, current price, stop loss, take profit, profit, swap and open time.

## Pending orders

Ticket, symbol, order type (buy limit, sell stop, …), volume, price, stop loss, take profit and time placed.

## Trade history

Buy and sell deals, with ticket, time, symbol, direction, volume, price, profit, commission and swap. Deposits, withdrawals and credit entries are skipped. Each new deal is saved, so over time the account's full trade history is kept.

## Symbols and prices

The tradeable symbols on the account, each with:

- **Prices** — bid, ask, last, and the spread as the broker reports it
- **Day range** — the day's high and low, and the change since the day's open in %
- **Swap** — swap long, swap short and the swap type
- **Contract details** — digits, contract size, minimum / maximum / step volume, base / profit / margin currency and trade mode

Disabled symbols are always skipped. The list can also be limited to the terminal's Market Watch, or switched off for an account.

## Chart candles

Open, high, low, close and volume (OHLCV) for any symbol and timeframe, in the format that TradingView charts use. Candles are read from the terminal only the first time they are needed. After that, they come from our database.
