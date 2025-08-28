
# Structured Format 1

## Structure

`StructuredFormat1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `main_text` | [`MainText`](../../doc/models/main-text.md) | Required | - |
| `secondary_text` | [`SecondaryText`](../../doc/models/secondary-text.md) | Required | - |

## Example (as JSON)

```json
{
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
}
```

