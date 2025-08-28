
# Aggregate Preview Request

## Structure

`AggregatePreviewRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `insights` | `List[str]` | Required | - |
| `filter` | [`Filter`](../../doc/models/filter.md) | Required | - |

## Example (as JSON)

```json
{
  "insights": [
    "INSIGHT_COUNT",
    "INSIGHT_PLACES"
  ],
  "filter": {
    "locationFilter": {},
    "typeFilter": {},
    "operatingStatus": [],
    "priceLevels": [],
    "ratingFilter": {}
  }
}
```

