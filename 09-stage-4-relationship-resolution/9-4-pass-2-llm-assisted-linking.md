### 9.4 Pass 2 — LLM-Assisted Linking

Documents that exit Pass 1 without a confirmed parent proceed to Pass 2. This represents approximately 25-30% (estimated) of documents in a typical batch — higher in the first months of operation, declining as Pass 1 signal patterns are calibrated.

Pass 2 constructs a cross-document context prompt combining the DNA summaries of the unlinked document and its top three candidate parents ranked by DNA similarity score:

```
[SYSTEM]
You are determining parent-child relationships between Indian corporate filing documents.

[USER]
Unlinked document:
  Type: {classified_type}
  Extracted fields: {extracted_fields_summary}
  Signals found: {key_signals}

Candidate parent 1 (DNA similarity: {score}):
  Type: {parent_type}
  Extracted fields: {parent_fields_summary}
  Signals that overlap: {overlapping_signals}
  Signals that conflict: {conflicting_signals}

[Candidate parent 2, 3 if applicable]

Return:
{
  "linked_to": "<parent_doc_id or null>",
  "confidence": <0.0-1.0>,
  "linking_signals_used": ["<signal>"],
  "conflict_explanation": "<if any signals conflict>",
  "what_would_confirm": "<the specific field, text, or document that would make this certain>"
}
```

The `what_would_confirm` field is operationally critical. When a document goes to human review after Pass 2, the reviewer sees this field prominently. Instead of reading two full documents to determine linkage, they check the one specific thing the system identified as the deciding signal. A 10-minute manual review becomes a 30-second targeted verification.
