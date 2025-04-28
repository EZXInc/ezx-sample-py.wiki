# 📄 MultiLeg Orders

This page describes how to create and send MultiLeg (strategy) orders using the EZX Python API.

MultiLeg orders allow you to submit complex option or equity strategies as a **single order** consisting of multiple linked legs.

---

## 🧠 Overview

A MultiLeg order consists of:

- A **parent** order (of type `MultiLegOrder`)
- One or more **legs** (each created using `EquityLegOrder` or `OptionLegOrder`)
- The iServer will automatically calculate quantities for the legs based on the parent order's quantity and the `ratioQty` specified for each leg.

Each leg describes the side (buy or sell), the instrument, and its ratio relative to the overall strategy.

---

## 🛠️ Classes Used

| Class               | Purpose |
|---------------------|---------|
| `MultiLegOrder`      | Creates the parent strategy order |
| `EquityLegOrder`     | Defines an equity leg |
| `OptionLegOrder`     | Defines an option leg |

These classes are found in the `orders` module.

---

## 📦 Creating a MultiLeg Order

Example:

```python
from orders import *
from iserver.enums.msgenums import Side, CFICode

# Create parent MultiLeg order
mleg = MultiLegOrder(price=1.50, quantity=10, destination="CME_OPT", account="SIMU")

# Add equity leg
mleg.add_leg(EquityLegOrder(symbol="AAPL", side=Side.BUY, ratioQty=1))

# Add option leg
mleg.add_leg(OptionLegOrder(
    symbol="AAPL",
    side=Side.SELL,
    ratioQty=1,
    cfiCode=CFICode.OPTION_CALL,
    strikePrice=150.00,
    maturityDate="20240920"  # Format: YYYYMMDD
))

# Send the order
client.send_message(mleg)
```
> ℹ️ **Note:**  
> The `MultiLegOrder`, `EquityLegOrder`, and `OptionLegOrder` classes are convenience wrappers provided in the **sample app**.  
> They are **not** part of the `ezx-pyapi` library package.  
>  
> A MultiLeg strategy is fundamentally an `OrderRequest` object that contains other `OrderRequest` objects in its `legList`.  
>  
> If preferred, you can construct MultiLeg orders using only the `OrderRequest` class.



---

## 📬 Responses

After submitting a MultiLeg order:

- The server returns **multiple `OrderResponse` messages**:
  - One for the **parent** order.
  - One for **each leg**.
- The following fields help correlate the responses:
  - `basketID`: Shared across parent and all leg responses.
  - `refID`: Unique for each leg order.

---

## 🔄 Replacing a MultiLeg Order

To replace a MultiLeg order (e.g., change price or quantity):

```python
from iserver.msgs.convenience_msgs import ReplaceOrder

client.send_message(ReplaceOrder(orderID=parent_order_id, newPrice=1.60, newQty=12))
```

- Only the **parent** order can be replaced.
- Legs automatically adjust based on their `ratioQty`.

---

## ❌ Canceling a MultiLeg Order

To cancel a MultiLeg order:

```python
from iserver.msgs.convenience_msgs import CancelOrder

client.send_message(CancelOrder(routerOrderID=parent_order_id))
```

- Canceling the parent order cancels all associated legs automatically.

---

## 📎 Notes

- **Quantities** for legs are computed as: `parent.orderQty * leg.ratioQty`.
- **Prices** are only set on the parent; legs inherit pricing relationships based on strategy type.
- Always verify your `destination` matches your exchange's supported configuration (e.g., `CME_OPT`).

---