
# Geocoded Waypoint

## Structure

`GeocodedWaypoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `geocoder_status` | `str` | Required | - |
| `place_id` | `str` | Required | - |
| `types` | `List[str]` | Required | - |

## Example (as JSON)

```json
{
  "geocoder_status": "OK",
  "place_id": "ChIJwZNMti1fawwRO2aVVVX2yKg",
  "types": [
    "locality",
    "political"
  ]
}
```

