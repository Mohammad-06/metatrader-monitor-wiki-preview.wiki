# How It Works

```mermaid
graph LR
    Broker["Broker's MT5 trade server"]
    subgraph Ours["Our server"]
        T["MT5 terminal<br/>one per account, investor login"]
        Core["Monitoring service"]
        DB[("Database")]
    end
    Apps["Our dashboard and apps"]

    T <-->|standard MT5 connection| Broker
    T -->|account and market data| Core
    Core --> DB
    Core --> Apps
```

1. **An account is added.** We enter its login number, its investor password and the broker's server name.
2. **A terminal starts for it.** The service starts a separate MetaTrader 5 terminal for that account and logs it in with the investor password. The terminal stays connected, just like an MT5 terminal left open on a computer. See [Broker Connection](Broker-Connection).
3. **Data is read.** The service reads the account's data from that terminal through MetaTrader 5's official interface for external programs. See [Data We Collect](Data-We-Collect).
4. **Data is saved and shown.** Each reading is saved in our database and shown live on our dashboard. Chart history is also saved, so a chart is loaded from our database and is not requested from the broker again and again.
5. **The system checks itself.** If a terminal disconnects or stops responding, the service restarts it, waiting longer after each failed try. When many terminals start together, for example after a server restart, they start a few at a time.
