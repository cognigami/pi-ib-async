# Historical Data Example

Load root `ibkr-tws-api/references/historical-data.md` and `pacing-limits.md` before adding bulk download loops.

```python
from ib_async import IB, Stock, util

ib = IB()
ib.connect("127.0.0.1", 7497, clientId=1, readonly=True)
try:
    contract = Stock("SPY", "SMART", "USD", primaryExchange="ARCA")
    ib.qualifyContracts(contract)

    bars = ib.reqHistoricalData(
        contract,
        endDateTime="",
        durationStr="5 D",
        barSizeSetting="5 mins",
        whatToShow="TRADES",
        useRTH=True,
        formatDate=2,
    )

    df = util.df(bars)
    print(df.tail())
finally:
    ib.disconnect()
```

Notes:

- `formatDate=2` is often easier for intraday work because it returns UTC-aware datetimes.
- Do not loop aggressively over historical requests; add pacing-aware chunking and backoff.
