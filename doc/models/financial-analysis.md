
# Financial Analysis

## Structure

`FinancialAnalysis`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `monthly_bill` | [`MonthlyBill`](../../doc/models/monthly-bill.md) | Required | - |
| `panel_config_index` | `int` | Required | - |
| `financial_details` | [`FinancialDetails`](../../doc/models/financial-details.md) | Optional | - |
| `leasing_savings` | [`LeasingSavings`](../../doc/models/leasing-savings.md) | Optional | - |
| `cash_purchase_savings` | [`CashPurchaseSavings`](../../doc/models/cash-purchase-savings.md) | Optional | - |
| `financed_purchase_savings` | [`FinancedPurchaseSavings`](../../doc/models/financed-purchase-savings.md) | Optional | - |
| `default_bill` | `bool` | Optional | - |

## Example (as JSON)

```json
{
  "monthlyBill": {
    "currencyCode": "USD",
    "units": "20"
  },
  "panelConfigIndex": -1,
  "financialDetails": {
    "initialAcKwhPerYear": 245.5,
    "remainingLifetimeUtilityBill": {
      "currencyCode": "currencyCode6",
      "units": "units8"
    },
    "federalIncentive": {
      "currencyCode": "currencyCode6",
      "units": "units8"
    },
    "stateIncentive": {
      "currencyCode": "currencyCode2",
      "units": "units2"
    },
    "utilityIncentive": {
      "currencyCode": "currencyCode8",
      "units": "units6"
    },
    "lifetimeSrecTotal": {
      "currencyCode": "currencyCode0"
    },
    "costOfElectricityWithoutSolar": {
      "currencyCode": "currencyCode6",
      "units": "units8"
    },
    "netMeteringAllowed": false,
    "solarPercentage": 199.4,
    "percentageExportedToGrid": 118
  },
  "leasingSavings": {
    "leasesAllowed": false,
    "leasesSupported": false,
    "annualLeasingCost": {
      "currencyCode": "currencyCode6",
      "units": "units2",
      "nanos": 194
    },
    "savings": {
      "savingsYear1": {
        "currencyCode": "currencyCode8",
        "units": "units6"
      },
      "savingsYear20": {
        "currencyCode": "currencyCode6",
        "units": "units8"
      },
      "presentValueOfSavingsYear20": {
        "currencyCode": "currencyCode0",
        "units": "units4",
        "nanos": 244
      },
      "financiallyViable": false,
      "savingsLifetime": {
        "currencyCode": "currencyCode6",
        "units": "units8"
      },
      "presentValueOfSavingsLifetime": {
        "currencyCode": "currencyCode2",
        "units": "units2",
        "nanos": 134
      }
    }
  },
  "cashPurchaseSavings": {
    "outOfPocketCost": {
      "currencyCode": "currencyCode4",
      "units": "units0",
      "nanos": 138
    },
    "upfrontCost": {
      "currencyCode": "currencyCode6",
      "units": "units8"
    },
    "rebateValue": {
      "currencyCode": "currencyCode0",
      "units": "units4",
      "nanos": 68
    },
    "paybackYears": 79.16,
    "savings": {
      "savingsYear1": {
        "currencyCode": "currencyCode8",
        "units": "units6"
      },
      "savingsYear20": {
        "currencyCode": "currencyCode6",
        "units": "units8"
      },
      "presentValueOfSavingsYear20": {
        "currencyCode": "currencyCode0",
        "units": "units4",
        "nanos": 244
      },
      "financiallyViable": false,
      "savingsLifetime": {
        "currencyCode": "currencyCode6",
        "units": "units8"
      },
      "presentValueOfSavingsLifetime": {
        "currencyCode": "currencyCode2",
        "units": "units2",
        "nanos": 134
      }
    }
  },
  "financedPurchaseSavings": {
    "annualLoanPayment": {
      "currencyCode": "currencyCode4",
      "units": "units0",
      "nanos": 70
    },
    "rebateValue": {
      "currencyCode": "currencyCode0"
    },
    "loanInterestRate": 114.9,
    "savings": {
      "savingsYear1": {
        "currencyCode": "currencyCode8",
        "units": "units6"
      },
      "savingsYear20": {
        "currencyCode": "currencyCode6",
        "units": "units8"
      },
      "presentValueOfSavingsYear20": {
        "currencyCode": "currencyCode0",
        "units": "units4",
        "nanos": 244
      },
      "financiallyViable": false,
      "savingsLifetime": {
        "currencyCode": "currencyCode6",
        "units": "units8"
      },
      "presentValueOfSavingsLifetime": {
        "currencyCode": "currencyCode2",
        "units": "units2",
        "nanos": 134
      }
    }
  },
  "defaultBill": false
}
```

