# ib-async Reference Map

Use this map to choose the smallest wrapper-specific card needed for a task. Also load `ibkr-tws-api` for canonical TWS API semantics.

## By User Intent

| User task | Read first | Also read |
| --- | --- | --- |
| Connect to TWS/Gateway, choose sync vs async, notebook/event loop issues | `setup-and-client.md` | root `connection-lifecycle.md`, `errors.md` |
| Contract helpers, `conId`, ambiguous contract qualification | `contracts.md` | root `contracts.md`, `errors.md` |
| Streaming quotes, `Ticker` fields/events, snapshots, delayed data | `market-data.md` | root `market-data.md`, `pacing-limits.md` |
| Historical bars, chunking, `keepUpToDate`, date/time parameters | `historical-data.md` | root `historical-data.md`, `pacing-limits.md` |
| Place/modify/cancel orders, inspect `Trade`, use bracket helper | `orders.md` | root `safety.md`, `orders.md`, `executions-commissions.md` |
| Account values, positions, portfolio, PnL subscriptions | `account-portfolio.md` | root `account-portfolio.md` |
| Fills, executions, commissions, reconciliation | `executions-commissions.md` | root `executions-commissions.md`, `orders.md` |
| Request failures, warning codes, throttling, reconnect symptoms | `errors-and-pacing.md` | root `errors.md`, `pacing-limits.md` |

## Core Wrapper Map

- Main facade: `IB()` from `ib_async`.
- Client/request layer: `ib.client`, especially `getReqId()`, readiness, and throttling.
- Callback translation/cache layer: `ib.wrapper`.
- Events: `Event` objects on `IB`, `Ticker`, `Trade`, `BarDataList`, PnL/subscription containers.
- Contracts: `Contract`, `Stock`, `Option`, `Future`, `Forex`, `Index`, `Crypto`, etc.
- Orders: `Order`, `MarketOrder`, `LimitOrder`, `StopOrder`, `StopLimitOrder`, `Trade`.
- Market data: `Ticker` returned by `reqMktData()`/`reqTickers()`.
- Historical data: `BarDataList` returned by `reqHistoricalData()`.
- Account state: cached dataclasses returned by `accountValues()`, `accountSummary()`, `portfolio()`, `positions()`, `pnl()`.

## Research Policy

Prefer local wrapper source and docs for `ib_async` syntax. Do not copy large excerpts. Fetch official IBKR docs only for exact TWS semantics not already covered by the root skill.
