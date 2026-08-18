# Errors and Pacing

## Use When

Working with `errorEvent`, `RequestError`, warning/error classification, request failures, connection messages, pacing violations, wrapper throttling, timeouts, retries, or reconnect symptoms.

## Wrapper Concepts

- `IB.errorEvent(reqId, errorCode, errorString, contract)` exposes raw TWS error data through an event.
- `Wrapper.error(...)` classifies some codes as warnings and some as errors, and may update `Trade` state.
- `IB.RaiseRequestErrors=False` means some request failures return empty results; `True` raises `RequestError` for request-scoped failures.
- `RequestError` carries `reqId`, `code`, and `message`.
- `ib.setTimeout(seconds)` and `timeoutEvent(idlePeriod)` help detect idle connections.
- `Client` has automatic request throttling with defaults `MaxRequests=45` per `RequestsInterval=1` second.
- `client.throttleStart` and `client.throttleEnd` are available events.

## Common Diagnostic Pattern

```python
from ib_async import IB

ib = IB()
ib.RaiseRequestErrors = True

def on_error(reqId, code, msg, contract):
    print(f"IBKR error reqId={reqId} code={code} msg={msg} contract={contract}")

ib.errorEvent += on_error
```

## Warning and Order Gotchas

- Some validation warnings can leave orders live. Inspect `Trade.orderStatus`, `Trade.log`, and root order semantics before retrying or deleting state.
- `advancedOrderRejectJson` may be stored on `trade.advancedError` for order rejects; preserve it in logs.
- Do not fail a workflow merely because `errorEvent` fired; classify the code and request context.
- Request-scoped failures, farm status messages, connection loss, pacing, permission errors, and order rejects need different responses.

## Pacing Notes

- Wrapper throttling smooths outgoing requests; it is not a substitute for official IBKR pacing rules.
- Historical data, market data, scanners, and order actions have different constraints.
- Avoid retry storms. Add bounded backoff, cancellation, and observability.
- For bulk historical downloads, chunk deliberately and persist progress.

## Root Skill Links

Load root `errors.md` for canonical error code interpretation and root `pacing-limits.md` for official pacing guidance. Load the topic-specific root card for the failing request type.
