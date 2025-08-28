
# M404 NOTFOUND Exception

## Structure

`M404NOTFOUNDException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | [`Error4`](../../doc/models/error-4.md) | Required | - |

## Example (as JSON)

```json
{
  "error": {
    "code": 404,
    "message": "Not Found",
    "errors": [
      {
        "message": "Not Found",
        "domain": "geolocation",
        "reason": "notFound"
      }
    ]
  }
}
```

