# 📄 SecurityDefinitionResponseApi

This message is sent by the server in response to a `SecurityDefinitionRequestApi`. It either contains the details of a strategy instrument (e.g., a combo or spread), or an indication that the request was rejected.

## 📥 When Is This Used?

- After a client sends a `SecurityDefinitionRequestApi` message (typically with subtype `"COMBO"` to CME), the server returns a `SecurityDefinitionResponseApi` if the request is accepted.
- The `securityID` returned here is used for submitting tradeable orders for SecurityDefinition.  (This is set on the `OrderRequest.securityID` field.)

## 🔧 Class Structure

The `SecurityDefinitionResponseApi` class extends `SecurityRequestInfo`, and includes a list of `SecurityLegInfo` objects describing the legs of the instrument.

### Top-Level Fields

| Field                | Description |
|---------------------|-------------|
| `seqNo`             | Sequence number of this response message |
| `securityResponseID`| Optional ID from exchange or system correlating with the request |
| `state`             | Optional status info (e.g., “APPROVED”, “REJECTED”) |
| `currency`          | Currency code for the instrument (e.g., `USD`) |
| `securityID`        | The assigned Security ID for the strategy instrument |
| `account`           | Copied from the original request |
| `securitySubType`   | Usually `"COMBO"` |
| `destination`       | Destination to which the request was routed |
| `legList`           | List of legs (`
