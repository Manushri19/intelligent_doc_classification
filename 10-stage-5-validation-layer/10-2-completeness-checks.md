### 10.2 Completeness Checks

For every classified parent, check for mandatory and conditional attachments:

```python
ATTACHMENT_REQUIREMENTS = {
    "PAS-3": {
        "mandatory": ["List-of-Allottees"],
        "conditional": {
            "Valuation-Report": lambda p: (
                p.fields.get("is_fdi_allotment", {}).get("value") == True
                or p.fields.get("class_of_shares", {}).get("value") in ["CCPS", "CCD", "preference"]
            ),
            "Consent-Letters": lambda p: (
                p.fields.get("section_reference", {}).get("value") == "Section 42"
            )
        }
    },
    "SH-7": {
        "mandatory": ["Board-Resolution or Shareholder-Resolution"],
        "conditional": {
            "Auditor-Certificate": lambda p: True  # always expected but not always filed
        }
    }
}
```

Missing mandatory attachments generate `MISSING_MANDATORY_ATTACHMENT` flags at HIGH severity. Missing conditional attachments — where the condition evaluates to True based on the parent's extracted fields — generate `MISSING_CONDITIONAL_ATTACHMENT` flags at MEDIUM severity with the specific condition that triggered the requirement explained in plain language.
