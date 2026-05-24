### 6.3 PDF Processing

**Native PDFs:** PyMuPDF extracts text with bounding box coordinates preserved at the character level. This coordinate preservation is non-negotiable — source attribution requires the ability to say "this value appears at page 4, coordinates (x1, y1, x2, y2)" so the review UI can highlight the exact location in the original PDF. 

**Scanned PDFs:** Routed to AWS Textract. Textract provides character-level bounding boxes in its response, maintaining source attribution capability. Textract is used only when PyMuPDF text extraction yields a character density below a minimum threshold (empirically calibrated, starting at 50 characters per page average).

**Textract failure handling — three-tier fallback:**

Tier 1: Retry Textract once with a 30-second delay. Transient API failures account for approximately 60% of Textract errors.

Tier 2: Attempt PyMuPDF extraction regardless of apparent scan status. Some PDFs that appear scanned have an embedded text layer that Textract failed to use. If character density after PyMuPDF extraction exceeds the minimum threshold, proceed.

Tier 3: Route to manual extraction queue with flag `OCR_FAILURE`. Do not attempt classification on a document with failed OCR. Surface the failure explicitly. A plausible-looking wrong classification from garbage input is worse than a clear failure signal.

Alert engineering if more than 5% of documents in a single batch hit Tier 3. This indicates a batch-level issue — unusually degraded scans or a systematic OCR problem — not just individual failures.
