# Market Data Example

Load root `ibkr-tws-api/references/market-data.md` for canonical market data semantics and permissions.

```python
from ib_async import IB, Stock

ib = IB()
ib.connect("127.0.0.1", 7497, clientId=1, readonly=True)
try:
    contract = Stock("AAPL", "SMART", "USD", primaryExchange="NASDAQ")
    ib.qualifyContracts(contract)

    # Use delayed data if live permissions are unavailable.
    ib.reqMarketDataType(3)

    ticker = ib.reqMktData(contract)
    ib.sleep(2)

    print("bid", ticker.bid, "ask", ticker.ask, "last", ticker.last)
finally:
    ib.cancelMktData(contract)
    ib.disconnect()
```

Notes:

- `reqMktData()` returns immediately; wait for updates before reading fields.
- Some fields can remain unset because of permissions, tick type, or market state.
- Cancel streaming subscriptions when done.
