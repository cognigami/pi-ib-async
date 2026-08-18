# Order Lifecycle Example

Order code is safety-sensitive. Before adapting this, load root `ibkr-tws-api/references/safety.md`, `orders.md`, and `executions-commissions.md`. Prefer a paper account and explicit user approval before live placement.

```python
from ib_async import IB, Stock, LimitOrder

PLACE_ORDER = False  # keep false unless explicitly reviewed for paper/live use

ib = IB()
ib.connect("127.0.0.1", 7497, clientId=7, readonly=False)
try:
    contract = Stock("AAPL", "SMART", "USD", primaryExchange="NASDAQ")
    ib.qualifyContracts(contract)

    order = LimitOrder("BUY", 1, 100.00)

    # Optional pre-flight margin/commission estimate; does not place the order.
    state = ib.whatIfOrder(contract, order)
    print("what-if status", state.status, "warning", state.warningText)

    if PLACE_ORDER:
        trade = ib.placeOrder(contract, order)
        while not trade.isDone():
            ib.sleep(1)
            print("status", trade.orderStatus.status, "filled", trade.orderStatus.filled)

        for fill in trade.fills:
            print("fill", fill.execution.execId, fill.execution.shares, fill.execution.price)
    else:
        print("Dry run only; order was not submitted")
finally:
    ib.disconnect()
```

Notes:

- `placeOrder()` returns a `Trade` that updates from order status, execution, and commission callbacks.
- Cancellation and fills can race; do not assume a cancel request prevents execution.
- Preserve `orderId`, `permId`, `execId`, raw error codes, and advanced reject data in production logs.
