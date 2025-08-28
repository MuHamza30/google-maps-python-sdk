
# Step 2

## Structure

`Step2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `distance_meters` | `int` | Required | - |
| `static_duration` | `str` | Required | - |
| `polyline` | [`Polyline2`](../../doc/models/polyline-2.md) | Required | - |
| `start_location` | [`StartLocation4`](../../doc/models/start-location-4.md) | Required | - |
| `end_location` | [`EndLocation4`](../../doc/models/end-location-4.md) | Required | - |
| `navigation_instruction` | [`NavigationInstruction`](../../doc/models/navigation-instruction.md) | Required | - |
| `localized_values` | [`LocalizedValues`](../../doc/models/localized-values.md) | Required | - |
| `travel_mode` | `str` | Required | - |

## Example (as JSON)

```json
{
  "distanceMeters": 61,
  "staticDuration": "13s",
  "polyline": {
    "encodedPolyline": "y`nlFtgeuMTW@EBI?s@AYAG"
  },
  "startLocation": {
    "latLng": {
      "latitude": 38.9071651,
      "longitude": -77.036915
    }
  },
  "endLocation": {
    "latLng": {
      "latitude": 38.9070545,
      "longitude": -77.0362754
    }
  },
  "navigationInstruction": {
    "maneuver": "DEPART",
    "instructions": "Head southeast on Scott Cir NW toward Rhode Island Ave NW"
  },
  "localizedValues": {
    "distance": {
      "text": "200 ft"
    },
    "staticDuration": {
      "text": "1 min"
    }
  },
  "travelMode": "DRIVE"
}
```

