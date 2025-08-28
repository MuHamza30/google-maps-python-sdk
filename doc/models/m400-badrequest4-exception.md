
# M400 BADREQUEST4 Exception

## Structure

`M400BADREQUEST4Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | [`Error16`](../../doc/models/error-16.md) | Required | - |

## Example (as JSON)

```json
{
  "error": {
    "code": 400,
    "message": "\"points\" is a required parameter.",
    "status": "INVALID_ARGUMENT"
  }
}
```

