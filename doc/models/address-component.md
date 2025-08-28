
# Address Component

## Structure

`AddressComponent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `component_name` | [`ComponentName`](../../doc/models/component-name.md) | Required | - |
| `component_type` | `str` | Required | - |
| `confirmation_level` | `str` | Required | - |
| `inferred` | `bool` | Optional | - |

## Example (as JSON)

```json
{
  "componentName": {
    "text": "1600",
    "languageCode": "languageCode8"
  },
  "componentType": "street_number",
  "confirmationLevel": "CONFIRMED",
  "inferred": false
}
```

