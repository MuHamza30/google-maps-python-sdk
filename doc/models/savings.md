
# Savings

## Structure

`Savings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `savings_year_1` | [`SavingsYear1`](../../doc/models/savings-year-1.md) | Required | - |
| `savings_year_20` | [`SavingsYear1`](../../doc/models/savings-year-1.md) | Required | - |
| `present_value_of_savings_year_20` | [`PresentValueOfSavingsYear20`](../../doc/models/present-value-of-savings-year-20.md) | Required | - |
| `financially_viable` | `bool` | Required | - |
| `savings_lifetime` | [`SavingsLifetime`](../../doc/models/savings-lifetime.md) | Required | - |
| `present_value_of_savings_lifetime` | [`PresentValueOfSavingsLifetime`](../../doc/models/present-value-of-savings-lifetime.md) | Required | - |

## Example (as JSON)

```json
{
  "savingsYear1": {
    "currencyCode": "USD",
    "units": "310"
  },
  "savingsYear20": {
    "currencyCode": "USD",
    "units": "8394"
  },
  "presentValueOfSavingsYear20": {
    "currencyCode": "USD",
    "units": "5569",
    "nanos": 946289063
  },
  "financiallyViable": true,
  "savingsLifetime": {
    "currencyCode": "USD",
    "units": "8394"
  },
  "presentValueOfSavingsLifetime": {
    "currencyCode": "USD",
    "units": "5569",
    "nanos": 946289063
  }
}
```

