# Contracts

## Use When

Working with `Contract`, instrument helper classes, contract qualification, ambiguous contract errors, or `conId`-based identity.

## Wrapper Concepts

- `Contract` is a dataclass that can represent any IBKR contract using keyword fields.
- Convenience constructors include `Stock`, `Option`, `Future`, `FuturesOption`, `Forex`, `Index`, `CFD`, `Bond`, `Crypto`, `Bag`, and related leg types.
- `qualifyContracts(*contracts)` mutates contracts in place and fills details such as `conId`, `localSymbol`, and `tradingClass` when qualification succeeds.
- `qualifyContractsAsync(..., returnAll=True)` can expose ambiguous matches for diagnostics.

## Common Patterns

```python
from ib_async import IB, Stock, Forex

ib = IB()
ib.connect("127.0.0.1", 7497, clientId=1)

aapl = Stock("AAPL", "SMART", "USD", primaryExchange="NASDAQ")
eurusd = Forex("EURUSD")
qualified = ib.qualifyContracts(aapl, eurusd)
```

## Mapping to Root Concepts

| TWS concept | `ib_async` idiom |
| --- | --- |
| Security type | Constructor class or `Contract(secType="...")` |
| Contract details request | `ib.reqContractDetails(contract)` |
| Contract qualification | `ib.qualifyContracts(contract)` |
| Unique contract ID | `contract.conId` after qualification |
| Ambiguous contract | Empty/`None` result or warning from qualification; use more fields or inspect all candidates |

## Gotchas

- Ambiguous stocks often need `primaryExchange` in addition to `SMART` routing.
- A `Contract` without `conId` cannot always be hashed; qualify it before using it as a stable key.
- `qualifyContracts()` returns only successfully qualified contracts; check the result length and the mutated input objects.
- `includeExpired=True` is mainly relevant for historical expired futures; do not assume it works for every instrument type.
- For smart-routed contracts, `ib_async` preserves `exchange="SMART"` after qualification in some flows.

## Root Skill Links

Load root `contracts.md` for canonical IBKR fields, ambiguity semantics, and when to use `conId`, exchange, currency, `localSymbol`, or `primaryExchange`.
