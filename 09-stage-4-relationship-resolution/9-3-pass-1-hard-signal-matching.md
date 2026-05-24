### 9.3 Pass 1 — Hard Signal Matching

Groups all documents in the batch using deterministic signals. No LLM calls. No probabilistic matching.

```python
GroupKey_L1 = (CIN, event_date)
# Handles the majority of clean, well-formatted document sets

GroupKey_L2 = (CIN, event_date, share_class, total_consideration)
# Resolves same-company, same-date ambiguity between two allotment events

GroupKey_L3 = (CIN, round_series_identifier)
# For attachments with no date but explicit round reference
```

Within each candidate cluster formed by group key matching, document type cardinality rules from Section 2.2 determine parent-child assignments. If a cluster has exactly one valid parent type and all children have valid parent type mappings — auto-link at high confidence, log the specific signals that drove the match.

**Conflict detection:** If a cluster has two potential parents of the same type — two PAS-3 filings with the same CIN and same allotment date — this is a `DUPLICATE_PARENT_CONFLICT` flag. Do not auto-link. Route both parents and all candidate children to human review with full DNA comparison shown side by side.
