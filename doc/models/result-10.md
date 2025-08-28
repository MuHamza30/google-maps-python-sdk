
# Result 10

## Structure

`Result10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `business_status` | `str` | Required | - |
| `formatted_address` | `str` | Required | - |
| `geometry` | [`Geometry2`](../../doc/models/geometry-2.md) | Required | - |
| `icon` | `str` | Required | - |
| `icon_background_color` | `str` | Required | - |
| `icon_mask_base_uri` | `str` | Required | - |
| `name` | `str` | Required | - |
| `opening_hours` | [`OpeningHours2`](../../doc/models/opening-hours-2.md) | Required | - |
| `photos` | [`List[Photo]`](../../doc/models/photo.md) | Required | - |
| `place_id` | `str` | Required | - |
| `plus_code` | [`PlusCode2`](../../doc/models/plus-code-2.md) | Required | - |
| `price_level` | `int` | Optional | - |
| `rating` | `float` | Required | - |
| `reference` | `str` | Required | - |
| `types` | `List[str]` | Required | - |
| `user_ratings_total` | `int` | Required | - |

## Example (as JSON)

```json
{
  "business_status": "OPERATIONAL",
  "formatted_address": "1 Macquarie St, Sydney NSW 2000, Australia",
  "geometry": {
    "location": {
      "lat": -33.8592041,
      "lng": 151.2132635
    },
    "viewport": {
      "northeast": {
        "lat": -33.85786707010728,
        "lng": 151.2147093298927
      },
      "southwest": {
        "lat": -33.86056672989272,
        "lng": 151.2120096701072
      }
    }
  },
  "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
  "icon_background_color": "#FF9E67",
  "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
  "name": "Aria Restaurant Sydney",
  "opening_hours": {
    "open_now": false
  },
  "photos": [
    {
      "height": 4032,
      "html_attributions": [
        "<a href=\"https://maps.google.com/maps/contrib/112033760018394328606\">Dohyun Kim</a>"
      ],
      "photo_reference": "Aap_uED7B83PoQ1wNgzYcFZEOw1P2DqNjlaqiXxo-r4F_NaR27uV2OiIvijkI6RYyfiiHYo9UqjnZkRtZaNTk4C6Ickh3k3stsSvBU0KfLtFow-oRujSYYChYwiYhVyP27omLzQQjafhJ2N3LJbjcMxSePKXsQzYCqmOLWg0E9mSExMJ4aM",
      "width": 3024
    }
  ],
  "place_id": "ChIJdxxU1WeuEmsR11c4fswX-Io",
  "plus_code": {
    "compound_code": "46R7+88 Sydney, New South Wales, Australia",
    "global_code": "4RRH46R7+88"
  },
  "price_level": 4,
  "rating": 4.5,
  "reference": "ChIJdxxU1WeuEmsR11c4fswX-Io",
  "types": [
    "restaurant",
    "point_of_interest",
    "food",
    "establishment"
  ],
  "user_ratings_total": 1681
}
```

