
# M400 BADREQUEST Exception

## Structure

`M400BADREQUESTException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | [`Error`](../../doc/models/error.md) | Required | - |

## Example (as JSON)

```json
{
  "error": {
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
}
```

