# Setup and Client

## Use When

Working on imports, connection lifecycle, notebooks, asyncio integration, request IDs, startup sync, or general `IB` usage.

## Wrapper Concepts

- Import style in examples is often `from ib_async import *`; production code may prefer explicit imports such as `from ib_async import IB, Stock`.
- `IB` is the high-level facade. It owns `ib.client` (`Client`) and `ib.wrapper` (`Wrapper`).
- `IB.connect()` is blocking; `IB.connectAsync()` is awaitable.
- After `IB.connect()`/`connectAsync()` completes, the client is synchronized and ready; wrapper code generally does not wait manually for `nextValidId`.
- Use `ib.client.getReqId()` when manually assigning order IDs or building low-level request flows.
- In notebooks, call `util.startLoop()` before using blocking APIs.

## Common Patterns

```python
from ib_async import IB

ib = IB()
ib.connect("127.0.0.1", 7497, clientId=1)
try:
    ...
finally:
    ib.disconnect()
```

```python
import asyncio
from ib_async import IB

async def main():
    ib = IB()
    await ib.connectAsync("127.0.0.1", 7497, clientId=1)
    try:
        ...
    finally:
        ib.disconnect()

asyncio.run(main())
```

## Lifecycle Notes

- Default examples use TWS port `7497`; IB Gateway examples often use `4001`. Confirm the target environment.
- `clientId` must be unique for simultaneous API clients. `clientId=0` has special behavior around binding manual TWS orders.
- `readonly=True` on connect is useful for code paths that must not manage orders.
- `fetchFields` can limit startup synchronization of positions, orders, account updates, and executions.
- `disconnect()` clears session state in the wrapper.

## Event Loop Gotchas

- Do not use `time.sleep()` while connected; use `ib.sleep()` or await async operations.
- Blocking `IB` methods keep the framework spinning, but long CPU work in user code can starve socket processing.
- Avoid placing new requests directly inside event handlers unless you understand the recursion/backpressure risk.

## Root Skill Links

- Load root `connection-lifecycle.md` for canonical TWS/Gateway connection readiness, client IDs, reconnect behavior, and startup messages.
- Load root `errors.md` for connection error codes such as duplicate client ID or API port failures.
