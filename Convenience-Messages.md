# 📦 Convenience Message Wrappers

The `ezx-pyapi` includes convenience subclasses for commonly used message types to simplify order creation and management. These wrappers handle message type initialization and common default logic, reducing boilerplate when interacting with the iServer.

---

## 🆕 `NewOrder`

Simplified wrapper for creating a new order.

```python
from iserver.msgs.convenience_msgs import NewOrder

order = NewOrder(
    symbol='ZVZZT',
    side=1,               # 1 = Buy, 2 = Sell
    orderQty=100,
    price=125.50,
    destination='SIMU'
)
```

- Automatically sets `msgType = NEW`
- If `orderType` is omitted:
  - Defaults to `LIMIT` if price is positive
  - Otherwise uses `MARKET` and clears price

---

## 🔁 `ReplaceOrder`

Used to modify the price or quantity of an existing order.

```python
from iserver.msgs.convenience_msgs import ReplaceOrder

replace = ReplaceOrder(
    routerOrderID=551,
    newPrice=124.75,
    newQty=60
)
```

- Only the fields being changed need to be supplied
- Sets `msgType = REPL`

---

## ❌ `CancelOrder`

Used to cancel an existing order.

```python
from iserver.msgs.convenience_msgs import CancelOrder

cancel = CancelOrder(routerOrderID=551)
```

- Sets `msgType = CANC`
- Requires only the `routerOrderID`

---

## 🧩 `ComboSecurityDefinitionRequest`

Wraps a SecurityDefinitionRequest for CME-certified Combo instruments.

```python
from iserver.msgs.convenience_msgs import ComboSecurityDefinitionRequest
from iserver.msgs.SecurityLegInfo import SecurityLegInfo

leg1 = SecurityLegInfo(symbol='AAPL', side=1, price=0.0)
leg2 = SecurityLegInfo(symbol='AAPL', side=2, price=0.0)

combo_req = ComboSecurityDefinitionRequest(
    account='DEMO123',
    destination='CME_OPT',
    legs=[leg1, leg2]
)
```

- Sets `securitySubType = "COMBO"`
- Requires at least two legs (`SecurityLegInfo`)
