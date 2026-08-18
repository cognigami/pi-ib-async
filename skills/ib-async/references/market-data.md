# Market Data

## Use When

Working with real-time quotes, `Ticker`, snapshots, generic ticks, delayed/frozen data, market data subscriptions, DOM, or ticker events.

## Wrapper Concepts

- `ib.reqMktData(contract, genericTickList="", snapshot=False, regulatorySnapshot=False)` returns a `Ticker` immediately.
- A streaming `Ticker` starts mostly empty and is gradually updated by socket messages.
- `Ticker.updateEvent` fires for updates to that ticker.
- `IB.pendingTickersEvent` emits the set of tickers updated during the latest network packet.
- Use `ib.cancelMktData(contract)` to unsubscribe from a streaming level-1 ticker.
- `ib.reqTickers(*contracts)` requests snapshots and returns a list of populated `Ticker` objects after completion.
- `ib.reqMarketDataType(1|2|3|4)` selects live, frozen, delayed, or delayed-frozen data.

## Common Pattern

```python
from ib_async import IB, Stock

ib = IB()
ib.connect("127.0.0.1", 7497, clientId=1)

contract = Stock("AAPL", "SMART", "USD", primaryExchange="NASDAQ")
ib.qualifyContracts(contract)
ib.reqMarketDataType(3)  # delayed, if live permissions are unavailable

ticker = ib.reqMktData(contract)
ib.sleep(2)
print(ticker.bid, ticker.ask, ticker.last)

ib.cancelMktData(contract)
ib.disconnect()
```

## `Ticker` Fields

Common fields include `bid`, `ask`, `last`, `bidSize`, `askSize`, `lastSize`, `volume`, `open`, `high`, `low`, `close`, `markPrice`, option greeks, DOM lists, raw `ticks`, and `tickByTicks`.

Treat unset or not-yet-received fields carefully; they may be wrapper default/unset values rather than meaningful market values.

## Gotchas

- Market data permissions and exchange subscriptions are account/environment issues; wrapper code cannot solve them.
- Snapshot and streaming requests have different lifecycles and pacing implications.
- Regulatory snapshots can incur fees; preserve explicit user intent.
- Generic tick lists are comma-separated numeric IDs and map to specific `Ticker` fields.
- Do not assume a `Ticker` is populated immediately after `reqMktData()`.

## Root Skill Links

Load root `market-data.md` for canonical market data types, subscriptions, tick semantics, delayed/frozen behavior, and permissions. Load root `pacing-limits.md` before adding retries or bulk subscriptions.
