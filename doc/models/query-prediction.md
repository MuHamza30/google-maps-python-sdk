
# Query Prediction

## Structure

`QueryPrediction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `text` | [`Text`](../../doc/models/text.md) | Required | - |
| `structured_format` | [`StructuredFormat`](../../doc/models/structured-format.md) | Required | - |

## Example (as JSON)

```json
{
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
}
```

