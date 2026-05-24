### 11.1 Output Structure

The pipeline output for a batch is a structured JSON payload with four sections:

**Section 1: Verified Clusters**
Fully classified, fully linked, all validation checks passed, all required fields extracted with source attribution, confidence above threshold, no unresolved flags. Ready for downstream consumption with status `system-verified`.

**Section 2: Flagged Clusters**
Classified and linked with confidence above threshold, but carrying validation flags — arithmetic discrepancies, missing conditional attachments, regulatory period concerns. Downstream consumption permitted with `system-verified` status but flags are surfaced to every consumer. Flags are named, sourced, and actionable — not generic warnings.

**Section 3: Pending Review**
Documents with classification confidence below threshold, orphaned documents, documents with HIGH severity validation flags, and documents where Pass 2 LLM linking returned `uncertain`. Status `pending-review`. Downstream consumption blocked at the API level until human reviewer confirms.

**Section 4: Processing Failures**
Documents that failed OCR, exact duplicates that were deduplicated, and documents that triggered unhandled exceptions during processing. Each failure has a specific reason code, the last successful processing stage, and the recommended action.
