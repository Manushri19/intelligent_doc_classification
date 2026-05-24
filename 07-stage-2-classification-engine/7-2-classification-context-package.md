### 7.2 Classification Context Package

The LLM does not receive the full document. It receives a Classification Context Package — a carefully constructed 1200-1500 token input containing everything needed for classification and nothing extraneous. The package is built from the structural fingerprint, not from raw PDF text.

```
[SYSTEM]
You are classifying Indian corporate filing documents for a regulated investment banking platform. Documents are filings under the Companies Act 2013 and related regulations.

Classify the document into EXACTLY ONE type from this taxonomy:
[Full taxonomy — 12 types with precise definitions, discriminating signals for each,
 and explicit guidance on the two most commonly confused pairs:
 Board-Resolution vs MGT-14, and PAS-3 vs PAS-5]

Return ONLY valid JSON matching this schema exactly:
{
  "document_type": "<type from taxonomy>",
  "confidence": <0.0-1.0 float>,
  "classification_reasoning": "<one sentence citing specific signals that drove this>",
  "key_signals_found": ["<signal1>", "<signal2>"],
  "is_attachment": <true|false>,
  "attachment_type_if_true": "<attachment type or null>",
  "probable_parent_type": "<parent type this likely belongs to, or null>",
  "ambiguity_flags": ["<flag if ambiguous>"],
  "missing_for_certainty": ["<what specific text would have made this certain>"]
}

Hard rules:
- confidence < 0.80 requires non-empty missing_for_certainty
- Never infer document type from filename alone — filename is provided for context only
- If the document could plausibly be two types, set confidence < 0.70 and explain
- A document containing both a parent filing and an attachment as sequential pages
  should be classified as the parent type with ambiguity_flag "COMPOUND_DOCUMENT"

[USER]
Filename: {filename}
Page count: {page_count}
Has tables: {has_tables}, Table count: {table_count}
Is primarily tabular: {is_primarily_tabular}
Has signature block: {has_signature_block}
Form number patterns found: {form_number_patterns}
CIN found: {all_cin_found}
Dates found: {all_dates_found}
Amounts found: {all_amounts_found}
Bold text on first page: {bold_text_first_page}

First page:
---
{first_page_text}
---
Last page:
---
{last_page_text}
---
```

All 1000 classification calls run async with 50 concurrent requests. Target wall clock time for classification across a full batch: 40-60 seconds.
