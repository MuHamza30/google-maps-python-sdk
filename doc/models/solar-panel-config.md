
# Solar Panel Config

## Structure

`SolarPanelConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `panels_count` | `int` | Required | - |
| `yearly_energy_dc_kwh` | float \| int | Required | This is a container for one-of cases. |
| `roof_segment_summaries` | [`List[RoofSegmentSummary]`](../../doc/models/roof-segment-summary.md) | Required | - |

## Example (as JSON)

```json
{
  "panelsCount": 78,
  "yearlyEnergyDcKwh": 85.08,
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
```

