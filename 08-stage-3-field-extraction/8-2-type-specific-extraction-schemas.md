### 8.2 Type-Specific Extraction Schemas

Every document type has its own extraction schema. There is no generic extractor. Using a generic extractor reduces accuracy on domain-specific fields and makes the output schema unpredictable.

Example schema for PAS-3:

```python
PAS3_SCHEMA = {
    "cin": {
        "required": True,
        "pattern": CIN_REGEX,
        "validation": "must match CIN in parent batch index"
    },
    "company_name": {"required": True},
    "date_of_allotment": {
        "required": True,
        "type": "date",
        "validation": "must be within last 15 days per Section 42"
    },
    "class_of_shares": {
        "required": True,
        "enum": ["equity", "preference", "CCPS", "CCD", "NCD"]
    },
    "number_of_shares_allotted": {"required": True, "type": "integer"},
    "face_value_per_share": {"required": True, "type": "currency_inr"},
    "premium_per_share": {"required": False, "type": "currency_inr"},
    "total_consideration": {"required": True, "type": "currency_inr"},
    "number_of_allottees": {"required": True, "type": "integer"},
    "section_reference": {
        "required": False,
        "note": "Section 42 for private placement, Section 62 for rights"
    },
    "board_resolution_date": {"required": False, "type": "date"},
    "pas5_reference_number": {"required": False},
    "is_fdi_allotment": {
        "required": False,
        "type": "boolean",
        "note": "if True, Valuation Report becomes mandatory attachment"
    },
    "round_series_identifier": {
        "required": False,
        "note": "Series A, Series B, Tranche 2 etc — used for relationship resolution"
    }
}
```

Extraction prompts for each type ask explicitly for source location on every field and include the hard instruction: "Never synthesize or infer a value you cannot point to verbatim in the provided text."
