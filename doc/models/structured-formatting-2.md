
# Structured Formatting 2

## Structure

`StructuredFormatting2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `main_text` | `str` | Required | - |
| `main_text_matched_substrings` | [`List[MainTextMatchedSubstring]`](../../doc/models/main-text-matched-substring.md) | Required | - |
| `secondary_text` | `str` | Required | - |

## Example (as JSON)

```json
{
  "main_text": "Paris",
  "main_text_matched_substrings": [
    {
      "length": 5,
      "offset": 0
    }
  ],
  "secondary_text": "France"
}
```

