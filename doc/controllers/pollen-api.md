# Pollen API

```python
pollen_api_controller = client.pollen_api
```

## Class Name

`PollenAPIController`

## Methods

* [Get Forecast](../../doc/controllers/pollen-api.md#get-forecast)
* [Get Heatmap Tiles](../../doc/controllers/pollen-api.md#get-heatmap-tiles)


# Get Forecast

The [forecast](https://developers.google.com/maps/documentation/pollen/reference/rest/v1/forecast) endpoint provides up to 5 days of daily pollen information. You can control the following information that is shown to users:

- Number of forecast days

- Language code for translated fields

- Response page size

- Detailed information about a given area's plants and their allergenic potential

```python
def get_forecast(self,
                location_longitude,
                location_latitude,
                days)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location_longitude` | `str` | Query, Required | Required. The longitude from which the API searches for pollen forecast data. |
| `location_latitude` | `str` | Query, Required | Required. The latitude from which the API searches for pollen forecast data. |
| `days` | `str` | Query, Required | Required. A number that indicates how many forecast days to request (minimum value 1, maximum value is 5). |

## Response Type

`Any`

## Example Usage

```python
location_longitude = '<number>'

location_latitude = '<number>'

days = '<integer>'

result = pollen_api_controller.get_forecast(
    location_longitude,
    location_latitude,
    days
)
print(result)
```


# Get Heatmap Tiles

The [heatmapTiles](https://developers.google.com/maps/documentation/pollen/reference/rest/v1/mapTypes.heatmapTiles/lookupHeatmapTile) endpoint provides pollen-related heatmaps through tile overlay. A tile overlay is a collection of image tiles that can be displayed on top of Google Maps. Each image tile is 256 x 256 pixels.

The tile overlay is a grid assembled from a collection of tiles, each assigned (`X`,`Y`) coordinates. The tile with coordinates (0,0) is always at the northwest corner of the map. The `X` values increase from west to east, while the `Y` values increase from north to south.

The `zoom level` determines how large or small the contents of a map appear in a map view. The tile grid size is determined by scaling the `X` and `Y` coordinates exponentially by the zoom level.

```python
def get_heatmap_tiles(self)
```

## Response Type

`Any`

## Example Usage

```python
result = pollen_api_controller.get_heatmap_tiles()
print(result)
```

