### 6.4 Structural Fingerprint Generation

Every document receives a structural fingerprint immediately after text extraction. This fingerprint is computed using only regex and heuristics — no LLM calls. It runs in under few milliseconds per document (estimate) and is the primary input to classification and relationship resolution.

```python
StructuralFingerprint = {
    # Structural signals
    "page_count": int,
    "has_tables": bool,
    "table_count": int,
    "has_signature_block": bool,
    "text_density_chars_per_page": float,
    "is_primarily_tabular": bool,      # > 60% of content in tables

    # Identity signals
    "first_page_text": str,            # first 800 characters verbatim
    "last_page_text": str,             # last 400 characters
    "bold_text_first_page": [str],     # typically form name, company name
    "all_dates_found": [str],          # every date-like string, ISO-normalized
    "all_cin_found": [str],            # CIN pattern matches
    "all_amounts_found": [str],        # monetary amounts
    "all_din_pan_found": [str],        # DIN and PAN patterns
    "form_number_patterns": [str],     # PAS-3, SH-7, MGT-14 etc if found

    # Template signals
    "ca_firm_template_hash": str,      # hash of structural template minus content
    "document_author_metadata": str,   # PDF metadata author field

    # Processing metadata
    "content_hash": str,               # SHA-256 for deduplication
    "extraction_method": str,          # "pymupdf" | "textract"
    "extraction_confidence": float,    # text layer quality score
    "page_bounding_boxes": [...]       # coordinate data for source attribution
}
```

The `ca_firm_template_hash` deserves explicit note. Most CA firms use the same document templates for years. The structural layout, footer format, and boilerplate text of a Khaitan & Co Board Resolution is consistently different from an AZB & Partners one. Hashing the structural template — not the content — provides a weak but real discriminative signal that two documents came from the same legal advisor, and are therefore likely part of the same filing event. This signal contributes to relationship resolution, not classification.
