
# Roof Segment Summary

## Structure

`RoofSegmentSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pitch_degrees` | `float` | Required | - |
| `azimuth_degrees` | int \| float | Required | This is a container for one-of cases. |
| `panels_count` | `int` | Required | - |
| `yearly_energy_dc_kwh` | `float` | Required | - |
| `segment_index` | `int` | Required | - |

## Example (as JSON)

```json
{
  "pitchDegrees": 109.5,
  "azimuthDegrees": 124,
  "panelsCount": 60,
  "yearlyEnergyDcKwh": 178.12,
  "segmentIndex": 254
}
```

