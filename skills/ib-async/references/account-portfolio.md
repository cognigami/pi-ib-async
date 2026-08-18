# Account and Portfolio

## Use When

Working with managed accounts, account values, account summary, portfolio items, positions, PnL subscriptions, startup sync, or multi-account behavior.

## Wrapper Concepts

`IB` maintains cached account state after connection and updates it from wrapper callbacks.

Common read methods:

- `ib.managedAccounts()`
- `ib.accountValues(account="")`
- `ib.accountSummary(account="")`
- `ib.portfolio(account="")`
- `ib.positions(account="")`
- `ib.pnl(account="", modelCode="")`
- `ib.pnlSingle(account, modelCode, conId)`

Common subscription/request methods:

- `ib.reqAccountUpdates(account="")`
- `ib.reqAccountUpdatesMulti(account="", modelCode="")`
- `ib.reqAccountSummary()`
- `ib.reqPositions()`
- `ib.reqPnL(account, modelCode="")` / `ib.cancelPnL(...)`
- `ib.reqPnLSingle(account, modelCode, conId)` / `ib.cancelPnLSingle(...)`

## Events

- `accountValueEvent(value)`
- `accountSummaryEvent(value)`
- `updatePortfolioEvent(item)`
- `positionEvent(position)`
- `pnlEvent(entry)`
- `pnlSingleEvent(entry)`

## Startup Sync Notes

- `IB.connect()` can fetch and cache positions, open orders, completed orders, account updates, sub-account updates, and executions.
- Use `readonly=True` for read-only sessions that should not fetch/manage open orders.
- Use `fetchFields` (`StartupFetch`, `StartupFetchNONE`, `StartupFetchALL`) to limit startup data when needed.
- `MaxSyncedSubAccounts` limits automatic sub-account updates for many-account setups.

## Gotchas

- Multi-account setups may require explicit account selection.
- Account and portfolio values are live snapshots; they can update during `ib.sleep()` or any request.
- PnL subscriptions should be cancelled when no longer needed.
- Margin/account fields are broker-calculated and may depend on account configuration and timing.
- Preserve account identifiers when logging, but avoid exposing secrets unnecessarily.

## Root Skill Links

Load root `account-portfolio.md` for canonical account, portfolio, positions, PnL, margin, and subscription semantics.
