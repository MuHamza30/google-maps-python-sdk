
# Prediction 2

## Structure

`Prediction2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `str` | Required | - |
| `matched_substrings` | [`List[MatchedSubstring]`](../../doc/models/matched-substring.md) | Required | - |
| `place_id` | `str` | Required | - |
| `reference` | `str` | Required | - |
| `structured_formatting` | [`StructuredFormatting2`](../../doc/models/structured-formatting-2.md) | Required | - |
| `terms` | [`List[Term]`](../../doc/models/term.md) | Required | - |
| `types` | `List[str]` | Required | - |

## Example (as JSON)

```json
{
  "description": "Paris, France",
  "matched_substrings": [
    {
      "length": 5,
      "offset": 0
    }
  ],
  "place_id": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
  "reference": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
  "structured_formatting": {
    "main_text": "Paris",
    "main_text_matched_substrings": [
      {
        "length": 5,
        "offset": 0
      }
    ],
    "secondary_text": "France"
  },
  "terms": [
    {
      "offset": 0,
      "value": "Paris"
    },
    {
      "offset": 7,
      "value": "France"
    }
  ],
  "types": [
    "locality",
    "political",
    "geocode"
  ]
}
```

