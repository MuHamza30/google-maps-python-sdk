
# Verdict

## Structure

`Verdict`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `input_granularity` | `str` | Required | - |
| `validation_granularity` | `str` | Required | - |
| `geocode_granularity` | `str` | Required | - |
| `address_complete` | `bool` | Required | - |
| `has_inferred_components` | `bool` | Required | - |

## Example (as JSON)

```json
{
  "inputGranularity": "PREMISE",
  "validationGranularity": "PREMISE",
  "geocodeGranularity": "PREMISE",
  "addressComplete": true,
  "hasInferredComponents": true
}
```

