# 📄 Full Field Reference: SecurityDefinitionRequestApi

This page describes the full set of fields available in the `SecurityDefinitionRequestApi` class, including both required and optional fields.

Use this reference if you need more control over the request beyond the common parameters covered in the main [SecurityDefinitionRequest](./SecurityDefinitionRequest) page.

---

## 🔧 Top-Level Fields (`SecurityDefinitionRequestApi`)

| Field                | Description |
|---------------------|-------------|
| `myID`              | Optional client-defined ID for the request |
| `account`           | **Required** — Must match the active PartyRequest |
| `securityReqID`     | Optional request ID to correlate with the response |
| `manualOrderIndicator` | Optional indicator (0 or 1) |
| `securityReqType`   | Optional integer indicating the request type (e.g., 3 = Request for Security definition) |
| `securitySubType`   | **Required** — `"COMBO"` is the certified value for CME strategy definitions |
| `startDate`         | Optional start date for filtering results (format: `YYYYMMDD`) |
| `endDate`           | Optional end date (format: `YYYYMMDD`) |
| `text`              | Optional free-text field |
| `destination`       | **Required** — Exchange routing destination (e.g., `"CME_OPT"`) |
| `legList`           | **Required** — A list of two or more `SecurityLegInfo` objects |

---

## 🧱 Leg Fields (`SecurityLegInfo`)

Each entry in the `legList` describes a leg of the strategy. These are instances of `SecurityLegInfo`.

| Field                | Description |
|---------------------|-------------|
| `securityID`        | **Required** — CME's iLink3 identifier for the option leg |
| `side`              | **Required** — `1` for Buy, `2` for Sell |
| `ratioQty`          | **Required** — Quantity multiplier relative to parent |
| `symbol`            | Optional — Root symbol for clarity |
| `price`             | Optional — Not typically required in definition requests |
| `securityIDSource`  | Optional — Source of the `securityID`, if not default |
| `optionDelta`       | Optional — Estimated delta value of the option leg |

---

> ℹ️ You don’t need to populate optional fields unless specifically required by your workflow or exchange configuration.
