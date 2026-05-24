### 7.3 Veto Rules — Post-Classification Hard Constraints

Rules run after LLM classification. They do not reclassify. They veto structurally impossible classifications or lower confidence on structurally inconsistent ones.

```python
VETO_RULES = [
    Rule(
        name="PAS3_minimum_page_count",
        condition=lambda d: d.type == "PAS-3" and d.page_count < 3,
        action="ROUTE_TO_REVIEW",
        message="PAS-3 classified but page count {page_count} below minimum of 3"
    ),
    Rule(
        name="MCA_filing_requires_CIN",
        condition=lambda d: d.type in MCA_FILING_TYPES and not d.fingerprint.all_cin_found,
        action="REDUCE_CONFIDENCE_BY_0.25",
        message="MCA filing type classified but no CIN detected in document"
    ),
    Rule(
        name="List_of_allottees_requires_table",
        condition=lambda d: d.type == "List-of-Allottees" and not d.fingerprint.has_tables,
        action="ROUTE_TO_REVIEW",
        message="List of Allottees classified but no tabular structure detected"
    ),
    Rule(
        name="Attachment_without_probable_parent",
        condition=lambda d: d.is_attachment and not d.probable_parent_type,
        action="ADD_FLAG",
        flag="ATTACHMENT_WITHOUT_PROBABLE_PARENT_TYPE"
    ),
]
```

Each veto rule that fires produces a structured flag in the document record. Nothing is silently corrected or silently reclassified. Every veto action is logged in the audit trail.
