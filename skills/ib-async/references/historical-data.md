# Historical Data

## Use When

Working with `reqHistoricalData`, bar sizes, duration strings, schedules, historical ticks, `keepUpToDate`, data chunking, or historical pacing issues.

## Wrapper Concepts

- `ib.reqHistoricalData(...)` is blocking and returns a `BarDataList`.
- `ib.reqHistoricalDataAsync(...)` is the awaitable form.
- `endDateTime=""` means now. Date/time objects and IB-style strings are also accepted.
- `formatDate=2` returns timezone-aware UTC datetimes for intraday bars.
- `keepUpToDate=True` starts a live-updating bar subscription; `endDateTime` must be empty.
- Cancel a live-updating historical subscription with `ib.cancelHistoricalData(bars)`.
- `ib.reqHistoricalSchedule(...)` is used for trading schedule data.
- `ib.reqHeadTimeStamp(...)` can find the earliest available historical point.

## Common Pattern

```python
from ib_async import IB, Stock, util

ib = IB()
ib.connect("127.0.0.1", 7497, clientId=1)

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
ib.disconnect()
```

## Common Parameters

- `durationStr`: examples include `60 S`, `30 D`, `13 W`, `6 M`, `1 Y`.
- `barSizeSetting`: examples include `1 min`, `5 mins`, `1 hour`, `1 day`.
- `whatToShow`: common values include `TRADES`, `MIDPOINT`, `BID`, `ASK`, `BID_ASK`.
- `useRTH`: regular trading hours only when true.
- `timeout`: blocking request timeout; on timeout wrapper cancellation may return an empty series.

## Gotchas

- Historical data is heavily paced by IBKR. Wrapper convenience does not remove official limits.
- Chunk long histories deliberately and add backoff; avoid tight loops that hammer TWS/Gateway.
- Timezone handling depends on `formatDate`, TWS login timezone, and instrument session rules.
- `whatToShow`, RTH, bar size, and duration combinations affect availability.
- Always qualify or otherwise disambiguate contracts before investigating historical failures.

## Root Skill Links

Load root `historical-data.md` for canonical request semantics and root `pacing-limits.md` for limits, chunking, and retry design.
