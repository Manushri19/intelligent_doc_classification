### 6.5 Batch Metadata Index

After all fingerprints are generated — before any LLM calls begin — a batch-level metadata index is built in Redis. This is a lookup structure keyed by every discriminative signal found across all documents:

```
cin_index:     {CIN_value → [doc_ids]}
date_index:    {ISO_date → [doc_ids]}
amount_index:  {amount_string → [doc_ids]}
template_index: {template_hash → [doc_ids]}
```

This index is the backbone of Pass 1 relationship resolution. Building it across 1000 documents takes under few seconds. It costs nothing in API calls and dramatically reduces the search space in Stage 4.

---
