
# Error 4

## Structure

`Error4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `int` | Required | - |
| `message` | `str` | Required | - |
| `errors` | [`List[Error5]`](../../doc/models/error-5.md) | Required | - |

## Example (as JSON)

```json
{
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
```

