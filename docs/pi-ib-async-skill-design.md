# `ib-async` Skill Design

## Goal

Provide a wrapper-specific Pi skill for projects that use Python `ib_async` to talk to Interactive Brokers TWS or IB Gateway.

The skill should help agents translate `ib_async` idioms into canonical TWS API concepts while relying on the root `ibkr-tws-api` skill for official API semantics, safety boundaries, pacing, and order lifecycle guarantees.

## Sources Inspected

- Root collection and canonical skill docs in `../pi-ibkr-tws-api/docs/`.
- Root skill scaffold in `../pi-ibkr-tws-api/skills/ibkr-tws-api/`.
- Wrapper checkout at `~/Documents/ib_async/`:
  - `README.md`
  - `docs/api.rst`
  - `docs/recipes.rst`
  - `ib_async/__init__.py`
  - `ib_async/ib.py`
  - `ib_async/client.py`
  - `ib_async/contract.py`
  - `ib_async/order.py`
  - `ib_async/ticker.py`
  - `ib_async/wrapper.py`

## Loading Model

Agents should load skills in this order:

1. Load `ibkr-tws-api` for canonical IBKR/TWS semantics.
2. Load `ib-async` when the codebase imports or depends on `ib_async`.
3. Load only the topic cards needed for the current task.

If wrapper behavior appears to conflict with official TWS semantics, inspect `ib_async` source for translation behavior and defer to `ibkr-tws-api` for API meaning.

## Wrapper Scope

This skill includes:

- `IB` lifecycle, sync/async request styles, and event model.
- `ib_async` type mappings for contracts, tickers, trades, fills, account state, errors, and request IDs.
- Wrapper-specific safety notes for order placement, modification, cancellation, and bracket orders.
- Concise examples suitable for agents to adapt after considering account/live-trading risk.

This skill excludes:

- Full official IBKR documentation summaries.
- Exhaustive lists of order fields, tick types, or error codes.
- Trading strategy or broker/account policy advice.

## Core Mapping

| TWS API concept | `ib_async` idiom |
| --- | --- |
| `EClient` request methods | `IB` methods such as `reqMktData`, `reqHistoricalData`, `placeOrder`; most result requests also have `*Async` forms. |
| `EWrapper` callbacks | `IB` and object events such as `pendingTickersEvent`, `orderStatusEvent`, `execDetailsEvent`, `errorEvent`, `Ticker.updateEvent`, `Trade.fillEvent`. |
| Request IDs | Usually hidden; generated with `ib.client.getReqId()` when needed for manual order IDs or low-level diagnostics. |
| Connection readiness / `nextValidId` | `IB.connect()` and `connectAsync()` return after synchronization; `client.getReqId()` is ready afterward. |
| Contract identity | `Contract` dataclasses and helpers (`Stock`, `Forex`, `Option`, etc.); use `qualifyContracts()` to populate `conId` and resolve ambiguity. |
| Market data ticks | `Ticker` objects updated over time; subscriptions are cancelled by contract. |
| Historical bars | `BarDataList` from `reqHistoricalData`; optional live updates with `keepUpToDate=True`. |
| Order lifecycle | `Trade` combines `Contract`, `Order`, `OrderStatus`, fills, log, and events. |
| Executions/commissions | `Fill`, `Execution`, `CommissionReport`; delivered through `Trade.fills`, `IB.fills()`, and execution/commission events. |
| Account/portfolio state | Cached state and events: `accountValues`, `accountSummary`, `portfolio`, `positions`, PnL objects. |
| API errors | `IB.errorEvent`, `RequestError` for request-scoped failures when `RaiseRequestErrors=True`, wrapper warning/error classification. |
| Pacing | `Client` has automatic request throttling, but official IBKR pacing constraints still apply. |

## File Layout

```text
skills/ib-async/
├── SKILL.md
├── references/
│   ├── map.md
│   ├── setup-and-client.md
│   ├── contracts.md
│   ├── market-data.md
│   ├── historical-data.md
│   ├── orders.md
│   ├── account-portfolio.md
│   ├── executions-commissions.md
│   └── errors-and-pacing.md
└── examples/
    ├── basic-connection.md
    ├── market-data.md
    ├── historical-data.md
    └── order-lifecycle.md
```

## Quality Bar

The initial skill is sufficient when an agent can:

- Know to load `ibkr-tws-api` before relying on wrapper details.
- Identify the right `ib_async` object or method for common tasks.
- Preserve live-trading safety boundaries around order-affecting code.
- Avoid blocking the `IB` event loop with `time.sleep()` or long CPU work.
- Keep wrapper reference cards concise and navigation-oriented.
