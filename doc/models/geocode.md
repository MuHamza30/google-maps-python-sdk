
# Geocode

## Structure

`Geocode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | [`Location`](../../doc/models/location.md) | Required | - |
| `plus_code` | [`PlusCode`](../../doc/models/plus-code.md) | Required | - |
| `bounds` | [`Bounds`](../../doc/models/bounds.md) | Required | - |
| `place_id` | `str` | Required | - |
| `place_types` | `List[str]` | Required | - |

## Example (as JSON)

```json
{
  "location": {
    "latitude": 37.422535,
    "longitude": -122.0847281
  },
  "plusCode": {
    "globalCode": "849VCWF8+24"
  },
  "bounds": {
    "low": {
      "latitude": 37.422535,
      "longitude": -122.0847281
    },
    "high": {
      "latitude": 37.422535,
      "longitude": -122.0847281
    }
  },
  "placeId": "ChIJF4Yf2Ry7j4AR__1AkytDyAE",
  "placeTypes": [
    "street_address"
  ]
}
```

