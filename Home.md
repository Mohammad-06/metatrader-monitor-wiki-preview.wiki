# MetaTrader Real-Time Monitor

MetaTrader Real-Time Monitor follows **MetaTrader 5** trading accounts live. It logs in to each account with the account's **investor (read-only) password**, reads the account's data every second, and shows it on our dashboard and internal systems.

It only **reads** data. It cannot open, change or close trades, and it never needs an account's trading (master) password.

## At a glance

- **Read-only access** — it logs in with the investor password, which MetaTrader itself limits to viewing.
- **Standard MetaTrader 5 terminal** — every account gets its own copy of the regular MT5 desktop terminal on our server. The terminal connects to the broker in the same way as a trader's terminal on their own computer.
- **One terminal per account** — accounts are kept apart. If one terminal stops, it restarts on its own and the other accounts keep running.
- **Live data** — balance, equity, margin, open positions, pending orders, trade history, symbol prices and chart candles.
- **MetaTrader 5 only** — MetaTrader 4 is not supported.

## Pages

| Page | What it explains |
|---|---|
| [How It Works](How-It-Works) | The whole process, from adding an account to delivering its data |
| [Broker Connection](Broker-Connection) | What we need for an account and how the terminal logs in to the broker |
| [Data We Collect](Data-We-Collect) | Which data is read, and how often |
