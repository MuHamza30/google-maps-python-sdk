# Street View API

```python
street_view_api_controller = client.street_view_api
```

## Class Name

`StreetViewAPIController`

## Methods

* [Street View](../../doc/controllers/street-view-api.md#street-view)
* [Street View Metadata](../../doc/controllers/street-view-api.md#street-view-metadata)


# Street View

The Street View Static API lets you embed a static (non-interactive) Street View panorama or thumbnail into your web page, without the use of JavaScript. The viewport is defined with URL parameters sent through a standard HTTP request, and is returned as a static image.

```python
def street_view(self,
               size,
               accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `size` | `str` | Query, Required | (Required) Specifies the output size of the image in pixels. Size is specified as `{width}x{height}` - for example, `size=600x400` returns an image 600 pixels wide, and 400 high. |
| `accept` | `str` | Header, Required | - |

## Response Type

`str`

## Example Usage

```python
size = '<string>'

accept = 'image/*'

result = street_view_api_controller.street_view(
    size,
    accept
)
print(result)
```

## Example Response

```
"sint cillum"
```


# Street View Metadata

The Street View Static API metadata requests provide data about Street View panoramas. Using the metadata, you can find out if a Street View image is available at a given location, as well as getting programmatic access to the latitude and longitude, the panorama ID, the date the photo was taken, and the copyright information for the image. Accessing this metadata allows you to customize error behavior in your application.

```python
def street_view_metadata(self,
                        accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `str` | Header, Required | - |

## Response Type

[`M200OK44`](../../doc/models/m200-ok44.md)

## Example Usage

```python
accept = 'application/json'

result = street_view_api_controller.street_view_metadata(accept)
print(result)
```

## Example Response *(as JSON)*

```json
{
  "copyright": "© Google",
  "date": "2014-04",
  "location": {
    "lat": 46.41434210086409,
    "lng": 10.01400595356193
  },
  "pano_id": "vPnURflnc8AZu5NMLYRddw",
  "status": "OK"
}
```

