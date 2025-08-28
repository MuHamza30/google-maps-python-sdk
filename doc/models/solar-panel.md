
# Solar Panel

## Structure

`SolarPanel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `center` | [`Center`](../../doc/models/center.md) | Required | - |
| `orientation` | `str` | Required | - |
| `yearly_energy_dc_kwh` | `float` | Required | - |
| `segment_index` | `int` | Required | - |

## Example (as JSON)

```json
{
  "center": {
    "latitude": 40.7484044,
    "longitude": -73.9856702
  },
  "orientation": "LANDSCAPE",
  "yearlyEnergyDcKwh": 590.1452,
  "segmentIndex": 23
}
```

