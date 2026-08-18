# Executions and Commissions

## Use When

Working with fills, execution details, commission reports, trade reconciliation, partial fills, `permId`, `execId`, or post-trade state.

## Wrapper Concepts

- `Trade.fills` accumulates fills associated with that trade.
- `ib.fills()` returns known `Fill` objects from wrapper state.
- `ib.executions()` returns known `Execution` objects.
- `ib.reqExecutions(execFilter=None)` requests execution details and returns fills.
- `ib.execDetailsEvent(trade, fill)` emits fills as they arrive.
- `ib.commissionReportEvent(trade, fill, report)` emits commission reports after their fills.
- `Trade.fillEvent`, `Trade.commissionReportEvent`, and `Trade.filledEvent` provide per-trade hooks.

## Mapping to Root Concepts

| TWS callback concept | `ib_async` view |
| --- | --- |
| `execDetails` | `Fill` plus `Execution`, emitted through `execDetailsEvent` and stored in `Trade.fills`/`ib.fills()` |
| `commissionReport` | `CommissionReport` attached to the matching fill and emitted by commission events |
| Order status filled quantity | `trade.orderStatus.filled`/`remaining`; useful but not complete reconciliation by itself |
| Permanent order identity | `trade.order.permId` and `trade.orderStatus.permId` when available |
| Execution identity | `fill.execution.execId` |

## Gotchas

- Commission reports can arrive after execution details.
- Partial fills require aggregating fills; do not treat a single fill as final unless state confirms it.
- Order status messages can be duplicated or insufficient for accounting.
- Reconnect/startup sync may populate historical executions separately from live events.
- Preserve `execId`, `permId`, `orderId`, account, exchange, price, quantity, and commission fields for reconciliation.

## Root Skill Links

Load root `executions-commissions.md` for canonical execution, fill, commission report, partial-fill, and reconciliation semantics. For order lifecycle changes, also load root `orders.md` and `safety.md`.
