# 📄 RequestForQuoteApi & RequestForQuoteResponseApi

This page documents the fields and behavior of the `RequestForQuoteApi` and `RequestForQuoteResponseApi` messages used to request and receive quotes from the exchange.

---

## 📨 RequestForQuoteApi

Used to request a quote from the exchange. The message includes quantity, side, and identifying information.

### Full Fields

| Field | Type | Description |
|-------|------|-------------|
| `requestID` | `int` | Unique ID of the RFQ request |
| `securityID` | `str` | Security identifier for the RFQ |
| `manualOrderIndicator` | `int` | Indicates if the RFQ was manually entered |
| `account` | `str` | Account ID to associate with the RFQ |
| `destination` | `str` | Destination broker or venue |
| `text` | `str` | Optional text for tagging or simulation |
| `orderQty` | `float` | Requested quantity for quote |
| `side` | `int` | Buy/Sell indicator (1=Buy, 2=Sell) |

---

## 📬 RequestForQuoteResponseApi

Sent by the exchange or simulator in response to an RFQ. The message flow is typically:

```
NEW → ACKED or REJT
```

If the RFQ is rejected, the `rejectReason` field will be populated.

### Full Fields

| Field | Type | Description |
|-------|------|-------------|
| `requestID` | `int` | Unique ID of the RFQ request |
| `securityID` | `str` | Security identifier for the RFQ |
| `manualOrderIndicator` | `int` | Indicates if the RFQ was manually entered |
| `account` | `str` | Account ID to associate with the RFQ |
| `destination` | `str` | Destination broker or venue |
| `text` | `str` | Optional text for tagging or simulation |
| `rejectReason` | `str` | Reason for rejecting the RFQ (if any) |
| `state` | `str` | Current RFQ state: NEW → ACKED or REJT |
| `exchangeQuoteReqID` | `str` | Exchange-side identifier for the RFQ |