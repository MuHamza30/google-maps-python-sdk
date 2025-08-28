
# Detail

## Structure

`Detail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Required | - |
| `field_violations` | [`List[FieldViolation]`](../../doc/models/field-violation.md) | Required | - |

## Example (as JSON)

```json
{
  "@type": "type.googleapis.com/google.rpc.BadRequest",
  "fieldViolations": [
    {
      "field": "cell_tower",
      "description": "Invalid value at 'cell_tower' (type.googleapis.com/maps_api.CellTower), \"foo\""
    }
  ]
}
```

