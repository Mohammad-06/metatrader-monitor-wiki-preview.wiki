# Broker Connection

## What we need for each account

| Item | Notes |
|---|---|
| Account login | The MT5 account number |
| Investor password | The read-only password; the trading (master) password is never needed |
| Server name | The broker's MT5 server, as it appears in MetaTrader 5 |
| Server address | Optional — the trade server's address, if the broker provides one |

## How the terminal logs in

The terminal logs in exactly as a trader would in MetaTrader 5, using the account number, the investor password and the server:

1. If a server address was given, the terminal connects to that address first.
2. If there is no address, or the address does not work, it connects using the broker's **server name**.

After it logs in, the terminal stays connected. It does not log in again for each reading.

## Finding a broker's servers

A new MetaTrader 5 terminal does not know every broker's servers. When we add the first account from a new broker, the system uses the broker search built into MetaTrader 5 (the "Find your company" step in the "Open an Account" window). This downloads the broker's official server list from MetaQuotes, which is the same thing a person does when adding a broker by hand. This usually happens only once per broker. After that, every account at that broker connects by server name.

## Read-only by design

- The investor password gives view-only access. MetaTrader rejects any trade request made with it.
- Our software has no trading functions. It never sends, changes or closes orders.
- Investor passwords stay on our server. They are never shown on our dashboard or returned by our API.
