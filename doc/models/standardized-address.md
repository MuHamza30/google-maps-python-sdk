
# Standardized Address

## Structure

`StandardizedAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first_address_line` | `str` | Required | - |
| `city_state_zip_address_line` | `str` | Required | - |
| `city` | `str` | Required | - |
| `state` | `str` | Required | - |
| `zip_code` | `str` | Required | - |
| `zip_code_extension` | `str` | Required | - |

## Example (as JSON)

```json
{
  "firstAddressLine": "1600 AMPHITHEATRE PKWY",
  "cityStateZipAddressLine": "MOUNTAIN VIEW CA 94043-1351",
  "city": "MOUNTAIN VIEW",
  "state": "CA",
  "zipCode": "94043",
  "zipCodeExtension": "1351"
}
```

