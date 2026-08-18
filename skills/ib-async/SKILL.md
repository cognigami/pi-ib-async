---
name: ib-async
description: Wrapper-specific guidance for Python ib_async projects using Interactive Brokers TWS or IB Gateway. Use with ibkr-tws-api when working with IB, Contract, Ticker, Trade, orders, market data, historical data, account state, executions, errors, pacing, asyncio, or ib_async wrapper idioms.
---

# ib-async

Use this skill for codebases that use Python `ib_async`.

## First Load the Root Skill

Always load `ibkr-tws-api` for canonical Interactive Brokers TWS API semantics. This wrapper skill explains `ib_async` syntax, object names, async/event patterns, and common gotchas; it does not replace the root skill's official API taxonomy or safety guidance.

For live order placement, modification, cancellation, bracket orders, transmit flags, or account-impacting code, read the root skill's `references/safety.md` and `references/orders.md` before editing.

## How to Use This Skill

Start with `references/map.md` when unsure. Then load only the relevant topic card:

- Setup, connection, sync/async model: `references/setup-and-client.md`
- Contracts and qualification: `references/contracts.md`
- Streaming/snapshot market data: `references/market-data.md`
- Historical bars and schedules: `references/historical-data.md`
- Orders, trades, bracket helpers: `references/orders.md`
- Account, portfolio, positions, PnL: `references/account-portfolio.md`
- Executions, fills, commissions: `references/executions-commissions.md`
- Errors, warnings, pacing, throttling: `references/errors-and-pacing.md`

Examples:

- `examples/basic-connection.md`
- `examples/market-data.md`
- `examples/historical-data.md`
- `examples/order-lifecycle.md`

## Wrapper Principles

- `IB` is the main high-level interface; it wraps request methods, synchronized state, and events.
- Blocking methods keep the framework spinning, but user code must not block the event loop for long. Use `ib.sleep()` instead of `time.sleep()` while connected.
- Most result-returning requests have blocking and `*Async` forms.
- Request IDs are usually hidden; use `ib.client.getReqId()` only when the wrapper requires an explicit ID, such as manual bracket order construction.
- `Contract`, `Ticker`, `Trade`, `Fill`, and account dataclasses are wrapper views of canonical TWS API concepts.
- Preserve raw IBKR IDs, error codes, messages, order IDs, `permId`, and execution IDs in diagnostics.

## Source Search Hints

In an `ib_async` checkout, inspect:

- `ib_async/ib.py` for `IB` methods, events, sync/async behavior, and order helpers.
- `ib_async/client.py` for connection readiness, request IDs, and throttling.
- `ib_async/contract.py` for contract dataclasses and convenience constructors.
- `ib_async/order.py` for `Order`, helper order classes, `OrderStatus`, and `Trade`.
- `ib_async/ticker.py` for `Ticker` fields and update events.
- `ib_async/wrapper.py` for callback translation, cached state, errors, and request futures.
