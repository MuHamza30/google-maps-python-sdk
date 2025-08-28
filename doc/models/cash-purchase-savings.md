
# Cash Purchase Savings

## Structure

`CashPurchaseSavings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `out_of_pocket_cost` | [`OutOfPocketCost`](../../doc/models/out-of-pocket-cost.md) | Required | - |
| `upfront_cost` | [`UpfrontCost`](../../doc/models/upfront-cost.md) | Required | - |
| `rebate_value` | [`RebateValue`](../../doc/models/rebate-value.md) | Required | - |
| `payback_years` | float \| int | Required | This is a container for one-of cases. |
| `savings` | [`Savings`](../../doc/models/savings.md) | Required | - |

## Example (as JSON)

```json
{
  "outOfPocketCost": {
    "currencyCode": "USD",
    "units": "7369",
    "nanos": 200195313
  },
  "upfrontCost": {
    "currencyCode": "USD",
    "units": "3701"
  },
  "rebateValue": {
    "currencyCode": "USD",
    "units": "3668",
    "nanos": 370117188
  },
  "paybackYears": 5.75,
  "savings": {
    "savingsYear1": {
      "currencyCode": "USD",
      "units": "603"
    },
    "savingsYear20": {
      "currencyCode": "USD",
      "units": "14249"
    },
    "presentValueOfSavingsYear20": {
      "currencyCode": "USD",
      "units": "6006",
      "nanos": 564453125
    },
    "financiallyViable": true,
    "savingsLifetime": {
      "currencyCode": "USD",
      "units": "14249"
    },
    "presentValueOfSavingsLifetime": {
      "currencyCode": "USD",
      "units": "6006",
      "nanos": 564453125
    }
  }
}
```

