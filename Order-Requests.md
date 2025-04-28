# 📄 Order Requests

This page describes how to send, replace, and cancel orders using the EZX Python API.

Order management is built around simple message types, with convenience classes provided to simplify common workflows.

---

## 🧠 Overview

The key message types for order management are:

| Class                | Purpose |
|----------------------|---------|
| `NewOrder`            | Submit a new order |
| `ReplaceOrder`        | Modify an existing order (e.g., price or quantity) |
| `CancelOrder`         | Cancel an existing order |

All classes are available in the `iserver.msgs.convenience_msgs` module.

These convenience classes are lightweight subclasses of the core `OrderRequest` message.  
They are designed to simplify message creation by focusing on the most important fields, which are exposed directly as constructor arguments.


---

## 🛒 Submitting a New Order

You can submit a new order by creating a `NewOrder` object and sending it through the `client`.

### Example

```python
from iserver.msgs.convenience_msgs import NewOrder

# Create a new order
order = NewOrder(
    symbol="AAPL",
    side=1,              # 1 = Buy, 2 = Sell
    orderQty=100,
    price=150.25,
    destination="CME_OPT",
)

# Send the order
client.send_message(order)
```

---

## 🔄 Replacing an Order

Use a `ReplaceOrder` message to change the price or quantity of an existing order.

### Example

```python
from iserver.msgs.convenience_msgs import ReplaceOrder

# Replace an existing order
replace = ReplaceOrder(
    routerOrderID=12345,    # Original order ID
    newPrice=151.00,
    newQty=120
)

# Send the replace
client.send_message(replace)
```

- Only fields provided in the `ReplaceOrder` will be changed.
- Typically, you can only modify **price** and/or **quantity**.

---

## ❌ Canceling an Order

Use a `CancelOrder` message to cancel an existing order.

### Example

```python
from iserver.msgs.convenience_msgs import CancelOrder

# Cancel an existing order
cancel = CancelOrder(
    routerOrderID=12345   # Original order ID
)

# Send the cancel
client.send_message(cancel)
```

---

## 📎 Notes

- The `routerOrderID` is returned by the server when the original `NewOrder` is accepted.
- Replaces and cancels must reference the correct `routerOrderID` or they will be rejected.
- Some exchanges impose restrictions on what fields can be modified in a Replace.

---