
# Address

## Structure

`Address`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `region_code` | `str` | Required | - |
| `locality` | `str` | Required | - |
| `address_lines` | `List[str]` | Required | - |

## Example (as JSON)

```json
{
  "regionCode": "US",
  "locality": "Mountain View",
  "addressLines": [
    "1600 Amphitheatre Pkwy"
  ]
}
```

