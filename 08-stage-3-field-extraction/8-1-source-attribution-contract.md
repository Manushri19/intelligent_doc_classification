### 8.1 Source Attribution Contract

Every extracted field, regardless of its value, carries four properties:

```json
{
  "value": "<extracted value>",
  "page": <page number>,
  "raw_text": "<verbatim text snippet of 20-50 chars containing the value>",
  "bounding_box": {"x1": 0, "y1": 0, "x2": 0, "y2": 0},
  "confidence": <0.0-1.0>,
  "extraction_method": "pattern_match | llm | table_parse"
}
```

If `raw_text` is null, the field value is null. The system does not serve a value without its source. This is enforced at the data model level, not by convention.

The `raw_text` field enables the review UI to highlight the exact text in the original PDF when a reviewer examines an extracted field. It also enables a post-extraction consistency check: if the value doesn't appear verbatim or near-verbatim in the `raw_text`, flag it as a potential extraction error.

Required fields that are not found are returned as:

```json
{
  "value": null,
  "page": null,
  "raw_text": null,
  "bounding_box": null,
  "confidence": 0.0,
  "extraction_status": "MISSING_REQUIRED",
  "not_found_reason": "<brief explanation of where it was expected and not found>"
}
```

The system does not retry or attempt harder to find a missing required field. It records the failure explicitly and surfaces it. A PAS-3 with a missing `total_consideration` is a PAS-3 that goes to human review with a specific flag: `MISSING_REQUIRED_FIELD: total_consideration`.
