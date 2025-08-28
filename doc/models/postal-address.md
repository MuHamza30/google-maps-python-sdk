
# Postal Address

## Structure

`PostalAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `region_code` | `str` | Required | - |
| `language_code` | `str` | Required | - |
| `postal_code` | `str` | Required | - |
| `administrative_area` | `str` | Required | - |
| `locality` | `str` | Required | - |
| `address_lines` | `List[str]` | Required | - |

## Example (as JSON)

```json
{
  "regionCode": "US",
  "languageCode": "en",
  "postalCode": "94043-1351",
  "administrativeArea": "CA",
  "locality": "Mountain View",
  "addressLines": [
    "1600 Amphitheatre Pkwy"
  ]
}
```

