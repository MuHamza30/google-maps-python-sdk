
# Error

## Structure

`Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `int` | Required | - |
| `message` | `str` | Required | - |
| `errors` | [`List[Error1]`](../../doc/models/error-1.md) | Required | - |
| `status` | `str` | Required | - |
| `details` | [`List[Detail]`](../../doc/models/detail.md) | Required | - |

## Example (as JSON)

```json
{
  "code": 400,
  "message": "Invalid value at 'cell_tower' (type.googleapis.com/maps_api.CellTower), \"foo\"",
  "errors": [
    {
      "message": "Invalid value at 'cell_tower' (type.googleapis.com/maps_api.CellTower), \"foo\"",
      "reason": "invalid"
    }
  ],
  "status": "INVALID_ARGUMENT",
  "details": [
    {
      "@type": "type.googleapis.com/google.rpc.BadRequest",
      "fieldViolations": [
        {
          "field": "cell_tower",
          "description": "Invalid value at 'cell_tower' (type.googleapis.com/maps_api.CellTower), \"foo\""
        }
      ]
    }
  ]
}
```

