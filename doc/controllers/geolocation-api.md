# Geolocation API

```python
geolocation_api_controller = client.geolocation_api
```

## Class Name

`GeolocationAPIController`


# Geolocate

Geolocation API returns a location and accuracy radius based on information about cell towers and WiFi nodes that the mobile client can detect. This document describes the protocol used to send this data to the server and to return a response to the client.

Communication is done over HTTPS using POST. Both request and response are formatted as JSON, and the content type of both is `application/json`.

You must specify a key in your request, included as the value of a`key` parameter. A `key` is your application's  API key. This key identifies your application for purposes of quota management. Learn how to [get a key](https://developers.google.com/maps/documentation/geolocation/get-api-key).

```python
def geolocate(self,
             accept,
             body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `str` | Header, Required | - |
| `body` | [`Geolocaterequest`](../../doc/models/geolocaterequest.md) | Body, Required | - |

## Response Type

[`M200OK14`](../../doc/models/m200-ok14.md)

## Example Usage

```python
accept = 'application/json'

body = Geolocaterequest(
    home_mobile_country_code='<integer>',
    home_mobile_network_code='<integer>',
    radio_type='<string>',
    carrier='<string>',
    consider_ip='<string>',
    cell_towers=[
        CellTower(
            cell_id='<integer>',
            location_area_code='<integer>',
            mobile_country_code='<integer>',
            mobile_network_code='<integer>',
            age='<integer>',
            signal_strength='<number>',
            timing_advance='<number>'
        ),
        CellTower(
            cell_id='<integer>',
            location_area_code='<integer>',
            mobile_country_code='<integer>',
            mobile_network_code='<integer>',
            age='<integer>',
            signal_strength='<number>',
            timing_advance='<number>'
        )
    ],
    wifi_access_points=[
        WifiAccessPoint(
            mac_address='<string>',
            signal_strength='<integer>',
            signal_to_noise_ratio='<integer>',
            age='<integer>',
            channel='<integer>'
        ),
        WifiAccessPoint(
            mac_address='<string>',
            signal_strength='<integer>',
            signal_to_noise_ratio='<integer>',
            age='<integer>',
            channel='<integer>'
        )
    ]
)

result = geolocation_api_controller.geolocate(
    accept,
    body
)
print(result)
```

## Example Response *(as JSON)*

```json
{
  "location": {
    "lat": 37.421925,
    "lng": -122.0841293
  },
  "accuracy": 30
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`M400BADREQUESTException`](../../doc/models/m400-badrequest-exception.md) |
| 404 | Not Found | [`M404NOTFOUNDException`](../../doc/models/m404-notfound-exception.md) |

