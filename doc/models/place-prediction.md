
# Place Prediction

## Structure

`PlacePrediction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `place` | `str` | Required | - |
| `place_id` | `str` | Required | - |
| `text` | [`Text`](../../doc/models/text.md) | Required | - |
| `structured_format` | [`StructuredFormat1`](../../doc/models/structured-format-1.md) | Required | - |
| `types` | `List[str]` | Required | - |

## Example (as JSON)

```json
{
  "place": "places/ChIJDXnVx4NZwokRv595PRboTQk",
  "placeId": "ChIJDXnVx4NZwokRv595PRboTQk",
  "text": {
    "text": "PizzArte, West 55th Street, New York, NY, USA",
    "matches": [
      {
        "endOffset": 5
      }
    ]
  },
  "structuredFormat": {
    "mainText": {
      "text": "PizzArte",
      "matches": [
        {
          "endOffset": 5
        }
      ]
    },
    "secondaryText": {
      "text": "West 55th Street, New York, NY, USA"
    }
  },
  "types": [
    "point_of_interest",
    "italian_restaurant",
    "food",
    "establishment",
    "restaurant",
    "pizza_restaurant"
  ]
}
```

