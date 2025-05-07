# 📄 SecurityDefinitionResponseApi

This message is sent by the server in response to a `SecurityDefinitionRequestApi`. It either contains the details of a strategy instrument (e.g., a combo or spread), or an indication that the request was rejected.

## 📥 When Is This Used?

- After a client sends a `SecurityDefinitionRequestApi` message (typically with subtype `"COMBO"` to CME), the server returns a `SecurityDefinitionResponseApi` if the request is accepted.
- The `securityID` returned here is used for submitting tradeable orders for SecurityDefinition.  (This is set on the `OrderRequest.securityID` field.)

## 🔧 Class Structure

The `SecurityDefinitionResponseApi` class extends `SecurityRequestInfo`, and includes a list of `SecurityLegInfo` objects describing the legs of the instrument.

### 🧾 Full Fields

| Field | Type | Description |
|-------|------|-------------|
| `myID` | `str` | Unique ID assigned to the request |
| `account` | `str` |  Account identifier |
| `securityReqID` | `int` | Request ID for security definition |
| `manualOrderIndicator` | `int` | Indicates if order was manually entered |
| `securityReqType` | `int` | Type of security request |
| `securitySubType` | `str` | Subtype for the security |
| `startDate` | `str` | Optional start date for request range |
| `endDate` | `str` | Optional end date for request range |
| `text` | `str` | Free-form text for simulation or tagging |
| `destination` | `str` | Target destination or broker |
| `seqNo` | `int` | Sequence number assigned to this message |
| `securityResponseID` | `int` | Unique ID for this security response |
| `state` | `str` | Current state of the security definition process |
| `currency` | `str` | Currency of the security |
| `securityID` | `str` | Security identifier returned by the broker |
| `legList` | `list[SecurityLegInfo]` | List of security legs returned |