
# Field Violation

## Structure

`FieldViolation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | - |
| `description` | `str` | Required | - |

## Example (as JSON)

```json
{
  "field": "cell_tower",
  "description": "Invalid value at 'cell_tower' (type.googleapis.com/maps_api.CellTower), \"foo\""
}
```

