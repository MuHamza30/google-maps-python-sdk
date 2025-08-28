# Roads API

```python
roads_api_controller = client.roads_api
```

## Class Name

`RoadsAPIController`

## Methods

* [Snap to Roads](../../doc/controllers/roads-api.md#snap-to-roads)
* [Nearest Roads](../../doc/controllers/roads-api.md#nearest-roads)


# Snap to Roads

This service returns the best-fit road geometry for a given set of GPS coordinates. This service takes up to 100 GPS points collected along a route, and returns a similar set of data with the points snapped to the most likely roads the vehicle was traveling along. Optionally, you can request that the points be interpolated, resulting in a path that smoothly follows the geometry of the road.

```python
def snap_to_roads(self,
                 path,
                 accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `path` | `str` | Query, Required | (Required) The path to be snapped. The path parameter accepts a list of latitude/longitude pairs. Latitude and longitude values should be separated by commas. Coordinates should be separated by the pipe character: "\|". For example: `path=60.170880,24.942795\|60.170879,24.942796\|60.170877,24.942796`.<br><br><div class="note">Note: The snapping algorithm works best for points that are not too far apart. If you observe odd snapping behavior, try creating paths that have points closer together. To ensure the best snap-to-road quality, you should aim to provide paths on which consecutive pairs of points are within 300m of each other. This will also help in handling any isolated, long jumps between consecutive points caused by GPS signal loss, or noise.</div><br> |
| `accept` | `str` | Header, Required | - |

## Response Type

[`M200OK36`](../../doc/models/m200-ok36.md)

## Example Usage

```python
path = '<string>|<string>'

accept = 'application/json'

result = roads_api_controller.snap_to_roads(
    path,
    accept
)
print(result)
```

## Example Response *(as JSON)*

```json
{
  "snappedPoints": [
    {
      "location": {
        "latitude": -35.27800489993019,
        "longitude": 149.129531998742
      },
      "originalIndex": 0,
      "placeId": "ChIJr_xl0GdNFmsRsUtUbW7qABM"
    },
    {
      "location": {
        "latitude": -35.280323564795005,
        "longitude": 149.1290903128365
      },
      "originalIndex": 1,
      "placeId": "ChIJOyypT2hNFmsRZBtscGL0htw"
    },
    {
      "location": {
        "latitude": -35.28101395754623,
        "longitude": 149.1292430025548
      },
      "originalIndex": 2,
      "placeId": "ChIJv5r0smlNFmsR5nunau79Fv4"
    },
    {
      "location": {
        "latitude": -35.28146506991143,
        "longitude": 149.12978858234607
      },
      "originalIndex": 3,
      "placeId": "ChIJ601MoWlNFmsR5mvkfPp2ovA"
    },
    {
      "location": {
        "latitude": -35.28194399606459,
        "longitude": 149.1299842294294
      },
      "originalIndex": 4,
      "placeId": "ChIJ601MoWlNFmsR5mvkfPp2ovA"
    },
    {
      "location": {
        "latitude": -35.28282136229385,
        "longitude": 149.12956142620385
      },
      "originalIndex": 5,
      "placeId": "ChIJaUpThGlNFmsRMHWxoH7EOsc"
    },
    {
      "location": {
        "latitude": -35.28313383700836,
        "longitude": 149.12893500604946
      },
      "originalIndex": 6,
      "placeId": "ChIJWSb8ImpNFmsRp_4JAxJFE1A"
    },
    {
      "location": {
        "latitude": -35.284728747199374,
        "longitude": 149.12834860726772
      },
      "originalIndex": 7,
      "placeId": "ChIJtWxAZmpNFmsRlbUCkc6VtnA"
    }
  ]
}
```


# Nearest Roads

This service returns individual road segments for a given set of GPS coordinates. This services takes up to 100 GPS points and returns the closest road segment for each point. The points passed do not need to be part of a continuous path.

```python
def nearest_roads(self,
                 points,
                 accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `points` | `str` | Query, Required | (Required) The path to be snapped. The path parameter accepts a list of latitude/longitude pairs. Latitude and longitude values should be separated by commas. Coordinates should be separated by the pipe character: "\|". For example: `path=60.170880,24.942795\|60.170879,24.942796\|60.170877,24.942796`.<br><br><div class="note">Note: The snapping algorithm works best for points that are not too far apart. If you observe odd snapping behavior, try creating paths that have points closer together. To ensure the best snap-to-road quality, you should aim to provide paths on which consecutive pairs of points are within 300m of each other. This will also help in handling any isolated, long jumps between consecutive points caused by GPS signal loss, or noise.</div><br> |
| `accept` | `str` | Header, Required | - |

## Response Type

[`M200OK38`](../../doc/models/m200-ok38.md)

## Example Usage

```python
points = '<string>|<string>'

accept = 'application/json'

result = roads_api_controller.nearest_roads(
    points,
    accept
)
print(result)
```

## Example Response *(as JSON)*

```json
{
  "snappedPoints": [
    {
      "location": {
        "latitude": 88441122.26690334,
        "longitude": 12352141.930863738
      },
      "placeId": "do consequat id",
      "originalIndex": -12608215.018332243
    },
    {
      "location": {
        "latitude": -94456748.83172014,
        "longitude": 42911047.81595835
      },
      "placeId": "laborum u",
      "originalIndex": -23092839.797481135
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`M400BADREQUEST4Exception`](../../doc/models/m400-badrequest4-exception.md) |

