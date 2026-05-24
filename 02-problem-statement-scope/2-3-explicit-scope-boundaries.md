### 2.3 Explicit Scope Boundaries

**In scope for Version 1:**

All document types listed in Section 2.2. Single and multi-company batches. Native PDF and scanned PDF input. Documents in English. MCA21 portal format documents. Data room exports from standard platforms.

**Explicitly out of scope for Version 1:**

FEMA compliance documents and RBI reporting forms.

ESOP grant letters, vesting schedules, and employee equity documents — outside the MCA corporate event taxonomy.

Documents in languages other than English — Hindi-language board resolutions and regional language consent letters are a real edge case in Indian filings but require dedicated OCR treatment and extraction models.

NCLT filings, NCLAT orders, and litigation-related documents.

Foreign subsidiary documents eg. Cayman Islands shareholder registers and Delaware incorporation documents.

MCA V3 portal fillable PDF forms with dynamic form fields — behavioral differences from exported PDFs require separate handling. Scoped for Version 2.

Password-protected PDFs which aare routed to a manual extraction queue with a specific flag. Not processed automatically.

**The out-of-scope list is contractually significant.** Any integration partner or internal consumer relying on this system must be explicitly informed of these boundaries. Scope additions require a design document update and re-review.

---
