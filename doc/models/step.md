
# Step

## Structure

`Step`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `distance` | [`Distance`](../../doc/models/distance.md) | Required | - |
| `duration` | [`Duration`](../../doc/models/duration.md) | Required | - |
| `end_location` | [`EndLocation`](../../doc/models/end-location.md) | Required | - |
| `html_instructions` | `str` | Required | - |
| `polyline` | [`Polyline`](../../doc/models/polyline.md) | Required | - |
| `start_location` | [`StartLocation`](../../doc/models/start-location.md) | Required | - |
| `travel_mode` | `str` | Required | - |
| `maneuver` | `str` | Optional | - |

## Example (as JSON)

```json
{
  "distance": {
    "text": "64 m",
    "value": 64
  },
  "duration": {
    "text": "1 min",
    "value": 9
  },
  "end_location": {
    "lat": 27.7550564,
    "lng": -18.0089896
  },
  "html_instructions": "Head <b>northeast</b> on <b>C. el Rumbaso</b> toward <b>C. Cruz Alta</b>/<wbr/><b>C. Frontera Dos</b>",
  "polyline": {
    "points": "ozkhDxn|lBIWi@{A"
  },
  "start_location": {
    "lat": 27.7548015,
    "lng": -18.0095701
  },
  "travel_mode": "DRIVING",
  "maneuver": "maneuver8"
}
```

