
# Usps Data

## Structure

`UspsData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `standardized_address` | [`StandardizedAddress`](../../doc/models/standardized-address.md) | Required | - |
| `delivery_point_code` | `str` | Required | - |
| `delivery_point_check_digit` | `str` | Required | - |
| `dpv_confirmation` | `str` | Required | - |
| `dpv_footnote` | `str` | Required | - |
| `dpv_cmra` | `str` | Required | - |
| `dpv_vacant` | `str` | Required | - |
| `dpv_no_stat` | `str` | Required | - |
| `carrier_route_indicator` | `str` | Required | - |
| `post_office_city` | `str` | Required | - |
| `post_office_state` | `str` | Required | - |
| `fips_county_code` | `str` | Required | - |
| `county` | `str` | Required | - |
| `elot_number` | `str` | Required | - |
| `elot_flag` | `str` | Required | - |
| `address_record_type` | `str` | Required | - |
| `dpv_no_stat_reason_code` | `int` | Required | - |
| `dpv_drop` | `str` | Required | - |
| `dpv_throwback` | `str` | Required | - |
| `dpv_non_delivery_days` | `str` | Required | - |
| `dpv_no_secure_location` | `str` | Required | - |
| `dpv_pbsa` | `str` | Required | - |
| `dpv_door_not_accessible` | `str` | Required | - |
| `dpv_enhanced_delivery_code` | `str` | Required | - |

## Example (as JSON)

```json
{
  "standardizedAddress": {
    "firstAddressLine": "1600 AMPHITHEATRE PKWY",
    "cityStateZipAddressLine": "MOUNTAIN VIEW CA 94043-1351",
    "city": "MOUNTAIN VIEW",
    "state": "CA",
    "zipCode": "94043",
    "zipCodeExtension": "1351"
  },
  "deliveryPointCode": "00",
  "deliveryPointCheckDigit": "0",
  "dpvConfirmation": "Y",
  "dpvFootnote": "AABB",
  "dpvCmra": "N",
  "dpvVacant": "N",
  "dpvNoStat": "Y",
  "carrierRouteIndicator": "D",
  "postOfficeCity": "MOUNTAIN VIEW",
  "postOfficeState": "CA",
  "fipsCountyCode": "085",
  "county": "SANTA CLARA",
  "elotNumber": "0103",
  "elotFlag": "A",
  "addressRecordType": "S",
  "dpvNoStatReasonCode": 5,
  "dpvDrop": "N",
  "dpvThrowback": "N",
  "dpvNonDeliveryDays": "N",
  "dpvNoSecureLocation": "N",
  "dpvPbsa": "N",
  "dpvDoorNotAccessible": "N",
  "dpvEnhancedDeliveryCode": "Y"
}
```

