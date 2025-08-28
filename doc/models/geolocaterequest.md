
# Geolocaterequest

## Structure

`Geolocaterequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `home_mobile_country_code` | `str` | Required | - |
| `home_mobile_network_code` | `str` | Required | - |
| `radio_type` | `str` | Required | - |
| `carrier` | `str` | Required | - |
| `consider_ip` | `str` | Required | - |
| `cell_towers` | [`List[CellTower]`](../../doc/models/cell-tower.md) | Required | - |
| `wifi_access_points` | [`List[WifiAccessPoint]`](../../doc/models/wifi-access-point.md) | Required | - |

## Example (as JSON)

```json
{
  "homeMobileCountryCode": "<integer>",
  "homeMobileNetworkCode": "<integer>",
  "radioType": "<string>",
  "carrier": "<string>",
  "considerIp": "<string>",
  "cellTowers": [
    {
      "cellId": "<integer>",
      "locationAreaCode": "<integer>",
      "mobileCountryCode": "<integer>",
      "mobileNetworkCode": "<integer>",
      "age": "<integer>",
      "signalStrength": "<number>",
      "timingAdvance": "<number>"
    },
    {
      "cellId": "<integer>",
      "locationAreaCode": "<integer>",
      "mobileCountryCode": "<integer>",
      "mobileNetworkCode": "<integer>",
      "age": "<integer>",
      "signalStrength": "<number>",
      "timingAdvance": "<number>"
    }
  ],
  "wifiAccessPoints": [
    {
      "macAddress": "<string>",
      "signalStrength": "<integer>",
      "signalToNoiseRatio": "<integer>",
      "age": "<integer>",
      "channel": "<integer>"
    },
    {
      "macAddress": "<string>",
      "signalStrength": "<integer>",
      "signalToNoiseRatio": "<integer>",
      "age": "<integer>",
      "channel": "<integer>"
    }
  ]
}
```

