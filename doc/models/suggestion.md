
# Suggestion

## Structure

`Suggestion`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query_prediction` | [`QueryPrediction`](../../doc/models/query-prediction.md) | Optional | - |
| `place_prediction` | [`PlacePrediction`](../../doc/models/place-prediction.md) | Optional | - |

## Example (as JSON)

```json
{
  "queryPrediction": {
    "text": {
      "text": "pizza",
      "matches": [
        {
          "endOffset": 5
        }
      ]
    },
    "structuredFormat": {
      "mainText": {
        "text": "pizza",
        "matches": [
          {
            "endOffset": 5
          }
        ]
      }
    }
  },
  "placePrediction": {
    "place": "place2",
    "placeId": "placeId8",
    "text": {
      "text": "text0",
      "matches": [
        {
          "endOffset": 84
        }
      ]
    },
    "structuredFormat": {
      "mainText": {
        "text": "text8",
        "matches": [
          {
            "endOffset": 84
          }
        ]
      },
      "secondaryText": {
        "text": "text4"
      }
    },
    "types": [
      "types9"
    ]
  }
}
```

