
# Candidate

## Structure

`Candidate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `formatted_address` | `str` | Required | - |
| `geometry` | [`Geometry2`](../../doc/models/geometry-2.md) | Required | - |
| `name` | `str` | Required | - |
| `opening_hours` | [`OpeningHours2`](../../doc/models/opening-hours-2.md) | Required | - |
| `rating` | `float` | Required | - |

## Example (as JSON)

```json
{
  "formatted_address": "140 George St, The Rocks NSW 2000, Australia",
  "geometry": {
    "location": {
      "lat": -33.8599358,
      "lng": 151.2090295
    },
    "viewport": {
      "northeast": {
        "lat": -33.85824377010728,
        "lng": 151.2104386798927
      },
      "southwest": {
        "lat": -33.86094342989272,
        "lng": 151.2077390201073
      }
    }
  },
  "name": "Museum of Contemporary Art Australia",
  "opening_hours": {
    "open_now": false
  },
  "rating": 4.4
}
```

