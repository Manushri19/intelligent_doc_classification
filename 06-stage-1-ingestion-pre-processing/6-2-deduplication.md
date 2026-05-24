### 6.2 Deduplication

Before any processing, every document is checked against the deduplication index at three levels:

**Level 1 — Exact duplicate:** SHA-256 hash of raw PDF bytes. Exact match means the second document is deduplicated — logged with `EXACT_DUPLICATE` flag and not processed. The user sees a deduplication notice in the batch summary.

**Level 2 — Content duplicate, different export:** SHA-256 hash of normalized extracted text, stripped of whitespace variation, page numbers, and common watermark strings. Match here means probable re-export of the same document. Process only the higher-quality version measured by text extraction confidence. Route to review with both documents shown side by side, flagged as `PROBABLE_DUPLICATE`.

**Level 3 — Near-duplicate with material differences:** Documents with 85%+ text similarity but differing key fields. Do not suppress either. Flag both with `NEAR_DUPLICATE_CONFLICT`, surface the specific differing fields, and require explicit human confirmation of which version is authoritative. This pattern typically represents an amendment filing. Never assume automatically.
