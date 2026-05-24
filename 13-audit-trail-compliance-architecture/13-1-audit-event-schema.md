### 13.1 Audit Event Schema

Every action in the system — by the pipeline, by an API consumer, by a human reviewer — generates an immutable audit event:

```python
AuditEvent = {
    "event_id": uuid,
    "timestamp": ISO8601,
    "batch_id": str,
    "doc_id": str,
    "actor": {
        "type": "system | human | api_consumer",
        "id": str,                    # system version or user ID or API key
        "prompt_version": str         # for system actors
    },
    "action": str,                    # from controlled vocabulary below
    "stage": str,                     # ingestion | classification | extraction | linking | validation | review
    "before_state": dict,             # full state snapshot before action
    "after_state": dict,              # full state snapshot after action
    "confidence": dict,               # confidence scores at time of action
    "source_attribution": dict,       # source references for the action
    "flags_generated": [dict],        # any flags produced by this action
    "session_id": str                 # groups related events in a processing run
}
```

Action vocabulary (controlled, extensible): `uploaded`, `deduplicated`, `ocr_processed`, `fingerprinted`, `classified`, `veto_applied`, `extracted`, `linked_pass1`, `linked_pass2`, `orphaned`, `orphan_resolved`, `validation_flag_generated`, `human_reviewed`, `human_corrected`, `human_escalated`, `reprocessed`, `downstream_consumed`, `exported`.
