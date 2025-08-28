
# Solar Potential

## Structure

`SolarPotential`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `max_array_panels_count` | `int` | Required | - |
| `max_array_area_meters_2` | `float` | Required | - |
| `max_sunshine_hours_per_year` | `float` | Required | - |
| `carbon_offset_factor_kg_per_mwh` | `float` | Required | - |
| `whole_roof_stats` | [`WholeRoofStats`](../../doc/models/whole-roof-stats.md) | Required | - |
| `roof_segment_stats` | [`List[RoofSegmentStat]`](../../doc/models/roof-segment-stat.md) | Required | - |
| `solar_panel_configs` | [`List[SolarPanelConfig]`](../../doc/models/solar-panel-config.md) | Required | - |
| `financial_analyses` | [`List[FinancialAnalysis]`](../../doc/models/financial-analysis.md) | Required | - |
| `panel_capacity_watts` | `int` | Required | - |
| `panel_height_meters` | `float` | Required | - |
| `panel_width_meters` | `float` | Required | - |
| `panel_lifetime_years` | `int` | Required | - |
| `building_stats` | [`BuildingStats`](../../doc/models/building-stats.md) | Required | - |
| `solar_panels` | [`List[SolarPanel]`](../../doc/models/solar-panel.md) | Required | - |

## Example (as JSON)

```json
{
  "maxArrayPanelsCount": 70,
  "maxArrayAreaMeters2": 86.54,
  "maxSunshineHoursPerYear": 92.54,
  "carbonOffsetFactorKgPerMwh": 73.3,
  "wholeRoofStats": {
    "areaMeters2": 5409.6367,
    "sunshineQuantiles": [
      319.89764,
      638.455,
      746.8264,
      812.5826,
      864.35657,
      921.9141,
      977.22064,
      1031.4049,
      1069.7876,
      1166.144,
      1546.4452
    ],
    "groundAreaMeters2": 5277.29
  },
  "roofSegmentStats": [
    {
      "pitchDegrees": 100.96,
      "azimuthDegrees": 178,
      "stats": {
        "areaMeters2": 406.101,
        "sunshineQuantiles": [
          331.0002,
          922.07104,
          1125.0071,
          1144.3197,
          1156.3679,
          1170.8007,
          1186.2493,
          1197.3727,
          1209.4093,
          1228.6555,
          1311.0188
        ],
        "groundAreaMeters2": 406.1
      },
      "center": {
        "latitude": 40.748442,
        "longitude": -73.985661
      },
      "boundingBox": {
        "sw": {
          "latitude": 40.7480842,
          "longitude": -73.9854016
        },
        "ne": {
          "latitude": 40.7484383,
          "longitude": -73.985073
        }
      },
      "planeHeightAtCenterMeters": 2.92
    }
  ],
  "solarPanelConfigs": [
    {
      "panelsCount": 186,
      "yearlyEnergyDcKwh": 58.0,
      "roofSegmentSummaries": [
        {
          "pitchDegrees": 89.76,
          "azimuthDegrees": 50,
          "panelsCount": 242,
          "yearlyEnergyDcKwh": 97.62,
          "segmentIndex": 180
        }
      ]
    }
  ],
  "financialAnalyses": [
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
  ],
  "panelCapacityWatts": 4,
  "panelHeightMeters": 2.38,
  "panelWidthMeters": 217.42,
  "panelLifetimeYears": 250,
  "buildingStats": {
    "areaMeters2": 9572.702,
    "sunshineQuantiles": [
      319.86185,
      494.22192,
      655.2574,
      746.3806,
      814.26886,
      870.823,
      933.4919,
      1003.16547,
      1056.7181,
      1156.305,
      1546.4452
    ],
    "groundAreaMeters2": 7729.45
  },
  "solarPanels": [
    {
      "center": {
        "latitude": 40.7484044,
        "longitude": -73.9856702
      },
      "orientation": "LANDSCAPE",
      "yearlyEnergyDcKwh": 590.1452,
      "segmentIndex": 23
    }
  ]
}
```

