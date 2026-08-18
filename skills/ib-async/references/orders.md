# Orders

## Use When

Working with `Order`, helper order classes, `Trade`, `placeOrder`, `cancelOrder`, `whatIfOrder`, bracket orders, OCA, order status events, or any live order-affecting code.

## Safety First

Before editing order placement, modification, cancellation, bracket, or transmit logic, load root `ibkr-tws-api/references/safety.md` and `orders.md`. Assume code can affect a live brokerage account unless explicitly guarded as paper/simulation/read-only.

## Wrapper Concepts

- Helper classes include `MarketOrder`, `LimitOrder`, `StopOrder`, and `StopLimitOrder`; `Order` exposes the full dataclass fields.
- `ib.placeOrder(contract, order)` submits a new order or modifies a tracked open order, returning a live-updated `Trade`.
- If `order.orderId` is not set, `placeOrder` gets one from `ib.client.getReqId()`.
- Reusing an existing tracked open order ID is interpreted as modification; do not accidentally change IDs.
- `Trade` combines `contract`, `order`, `orderStatus`, `fills`, `log`, `advancedError`, and events.
- `ib.cancelOrder(order)` requests cancellation and returns the corresponding `Trade` when known.
- `ib.whatIfOrder(contract, order)` estimates margin/commission impact without placing the order.

## Events and State

Useful `IB` events:

- `newOrderEvent`, `orderModifyEvent`, `cancelOrderEvent`
- `openOrderEvent`, `orderStatusEvent`
- `execDetailsEvent`, `commissionReportEvent`

Useful `Trade` helpers:

- `trade.isWaiting()`
- `trade.isWorking()`
- `trade.isActive()`
- `trade.isDone()`

## Bracket Orders

`ib.bracketOrder(action, quantity, limitPrice, takeProfitPrice, stopLossPrice, **kwargs)` returns a `BracketOrder` containing parent, take-profit, and stop-loss orders. The helper assigns order IDs and parent IDs, sets the parent and take-profit `transmit=False`, and sets the stop-loss `transmit=True`.

Submit with:

```python
bracket = ib.bracketOrder("BUY", 100, 100.00, 110.00, 95.00)
for order in bracket:
    ib.placeOrder(contract, order)
```

Bracket and transmit behavior is safety-sensitive; paper-test and verify root semantics before live use.

## Gotchas

- Order status callbacks are not enough for fill/fee reconciliation; inspect executions and commission reports.
- `ValidationError`/warning handling in the wrapper can still leave an order live. Do not assume every warning cancels the order.
- `cancelOrder` is a request, not a guarantee; fills can race with cancellation.
- `clientId=0` can bind manual TWS orders; this changes visibility and management behavior.
- Short-lived connections that place orders should allow time for socket flush before disconnecting.
- Preserve `orderId`, `permId`, raw error codes, and `advancedError` in logs.

## Root Skill Links

Use root `orders.md` for canonical `placeOrder`, modification, cancellation, parent/child, transmit, and bracket semantics. Use root `executions-commissions.md` for reconciliation.
