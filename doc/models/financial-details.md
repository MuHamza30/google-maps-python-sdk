
# Financial Details

## Structure

`FinancialDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `initial_ac_kwh_per_year` | `float` | Required | - |
| `remaining_lifetime_utility_bill` | [`RemainingLifetimeUtilityBill`](../../doc/models/remaining-lifetime-utility-bill.md) | Required | - |
| `federal_incentive` | [`FederalIncentive`](../../doc/models/federal-incentive.md) | Required | - |
| `state_incentive` | [`StateIncentive`](../../doc/models/state-incentive.md) | Required | - |
| `utility_incentive` | [`UtilityIncentive`](../../doc/models/utility-incentive.md) | Required | - |
| `lifetime_srec_total` | [`LifetimeSrecTotal`](../../doc/models/lifetime-srec-total.md) | Required | - |
| `cost_of_electricity_without_solar` | [`CostOfElectricityWithoutSolar`](../../doc/models/cost-of-electricity-without-solar.md) | Required | - |
| `net_metering_allowed` | `bool` | Required | - |
| `solar_percentage` | `float` | Required | - |
| `percentage_exported_to_grid` | `int` | Required | - |

## Example (as JSON)

```json
{
  "initialAcKwhPerYear": 1959.802,
  "remainingLifetimeUtilityBill": {
    "currencyCode": "USD",
    "units": "5578"
  },
  "federalIncentive": {
    "currencyCode": "USD",
    "units": "2114"
  },
  "stateIncentive": {
    "currencyCode": "USD",
    "units": "1233"
  },
  "utilityIncentive": {
    "currencyCode": "USD",
    "units": "320"
  },
  "lifetimeSrecTotal": {
    "currencyCode": "USD"
  },
  "costOfElectricityWithoutSolar": {
    "currencyCode": "USD",
    "units": "19826"
  },
  "netMeteringAllowed": true,
  "solarPercentage": 99.8461,
  "percentageExportedToGrid": 0
}
```

