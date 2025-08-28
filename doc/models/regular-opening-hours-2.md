
# Regular Opening Hours 2

## Structure

`RegularOpeningHours2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `open_now` | `bool` | Required | - |
| `periods` | [`List[Period6]`](../../doc/models/period-6.md) | Required | - |
| `weekday_descriptions` | `List[str]` | Required | - |

## Example (as JSON)

```json
{
  "openNow": true,
  "periods": [
    {
      "open": {
        "day": 0,
        "hour": 7,
        "minute": 0
      },
      "close": {
        "day": 0,
        "hour": 23,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 1,
        "hour": 7,
        "minute": 0
      },
      "close": {
        "day": 1,
        "hour": 23,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 2,
        "hour": 7,
        "minute": 0
      },
      "close": {
        "day": 2,
        "hour": 23,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 3,
        "hour": 7,
        "minute": 0
      },
      "close": {
        "day": 3,
        "hour": 23,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 4,
        "hour": 7,
        "minute": 0
      },
      "close": {
        "day": 4,
        "hour": 23,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 5,
        "hour": 7,
        "minute": 0
      },
      "close": {
        "day": 5,
        "hour": 23,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 6,
        "hour": 7,
        "minute": 0
      },
      "close": {
        "day": 6,
        "hour": 23,
        "minute": 0
      }
    }
  ],
  "weekdayDescriptions": [
    "Monday: 7:00 AM – 11:00 PM",
    "Tuesday: 7:00 AM – 11:00 PM",
    "Wednesday: 7:00 AM – 11:00 PM",
    "Thursday: 7:00 AM – 11:00 PM",
    "Friday: 7:00 AM – 11:00 PM",
    "Saturday: 7:00 AM – 11:00 PM",
    "Sunday: 7:00 AM – 11:00 PM"
  ]
}
```

