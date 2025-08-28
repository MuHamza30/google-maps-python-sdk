
# Roof Segment Stat

## Structure

`RoofSegmentStat`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pitch_degrees` | `float` | Required | - |
| `azimuth_degrees` | int \| float | Required | This is a container for one-of cases. |
| `stats` | [`Stats`](../../doc/models/stats.md) | Required | - |
| `center` | [`Center`](../../doc/models/center.md) | Required | - |
| `bounding_box` | [`BoundingBox`](../../doc/models/bounding-box.md) | Required | - |
| `plane_height_at_center_meters` | `float` | Required | - |

## Example (as JSON)

```json
{
  "pitchDegrees": 113.04,
  "azimuthDegrees": 26,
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
  "planeHeightAtCenterMeters": 211.08
}
```

