# Basic Connection Example

Use for simple read-only connection checks. Load root `ibkr-tws-api/references/connection-lifecycle.md` when debugging TWS/Gateway readiness.

```python
from ib_async import IB

ib = IB()
ib.connect(
    host="127.0.0.1",
    port=7497,      # common TWS paper port; confirm your environment
    clientId=1,
    readonly=True,
)
try:
    print("connected", ib.isConnected())
    print("accounts", ib.managedAccounts())
finally:
    ib.disconnect()
```

Notes:

- Use a unique `clientId` for each API client.
- Use `readonly=True` when the workflow should not manage orders.
- In notebooks, call `util.startLoop()` before using blocking `IB` methods.
- While connected, use `ib.sleep()` instead of `time.sleep()`.
