# 📄 SecurityDefinitionRequest Api Notes (CME)

This page explains how to create and send a `SecurityDefinitionRequestApi` message to CME using the EZX Python API.

## ✅ Overview

The `SecurityDefinitionRequestApi` is used to request information about strategy instruments (e.g., options spreads or combos). These requests are commonly sent to CME using the iLink3 protocol.

## 🛠️ Required Fields

To build a valid request:

- **account**: Your trading account ID. Must match the active PartyRequest on the CME session.
- **securitySubType**: Must be set to `"COMBO"` (as required by CME).
- **destination**: The routing destination, e.g., `"CME_OPT"` — this depends on your server configuration.
- **legList**: A list of two or more `SecurityLegInfo` objects. Each represents a leg of the strategy.

### Required Fields for Each Leg

Each leg must be an instance of `SecurityLegInfo`, and must include:

| Field        | Description                              |
|--------------|------------------------------------------|
| `securityID` | iLink3 Security ID of the instrument     |
| `side`       | `1` = Buy, `2` = Sell                    |
| `ratioQty`   | Quantity multiplier for the leg          |

## 🚀 Using the Convenience Class

The `ComboSecurityDefinitionRequest` class (available in `convenience_msgs`) simplifies creating valid requests:

```python
from iserver.msgs.SecurityLegInfo import SecurityLegInfo
from iserver.msgs.convenience_msgs import ComboSecurityDefinitionRequest

req = ComboSecurityDefinitionRequest(
    account="SIMU",
    destination="CME_OPT",  # Replace with your actual configured destination
    legs=[
        SecurityLegInfo(securityID="123456", side=1, ratioQty=1),
        SecurityLegInfo(securityID="654321", side=2, ratioQty=1),
    ]
)

client.send_message(req)
```

If you need to send more of the optional fields in your SecurityDefinitionRequest, see the section below.

## 📬 Server Response

The server will return a [`SecurityDefinitionResponseApi`](./SecurityDefinitionResponseApi) message with the exchange’s response.

- Check the `state` field to determine whether the request was accepted:
  - `"ACKED"` → Strategy was accepted by the exchange.
  - `"REJT"` → The request was rejected.

- If accepted, the response will include a `securityID`.  
  Use this `securityID` to submit tradable orders for the defined strategy.

## 🧾 Full Field Reference

For a full breakdown of the `SecurityDefinitionRequestApi` class — including optional fields and leg structure — see the  
📄 [Full SecurityDefinitionRequestApi Message Structure](./SecurityDefinitionRequest-Full-Fields) page.
