### 14.2 Stage-by-Stage Latency Budget

Ingestion and fingerprinting — 8 parallel workers, CPU-bound, asyncio for I/O. 1000 documents processed in approximately 90 seconds. Higher for batches with more than 20% scanned documents due to Textract latency.

Classification — 50 concurrent async LLM calls. 1000 documents in approximately 40-60 seconds wall clock. The batch is processed in rounds of 50 concurrent requests. Retry with exponential backoff on rate limit errors.

Field extraction — type-specific extraction, parallel per document type group. Approximately 2-3 minutes for 1000 documents.

Relationship resolution Pass 1 — pure in-memory computation against the Redis batch index. Under 15 seconds for 1000 documents.

Relationship resolution Pass 2 — approximately 250-300 LLM calls (25-30% of documents). Approximately 60-90 seconds.

Validation layer — pure computation. Under 30 seconds.

Total: 5-8 minutes under normal conditions. 12-15 minutes for a worst-case batch of predominantly scanned, complex documents.

Note: All times are approximated (they could be less or moee depending upon multiple factors like the size of the document, internet speed, model of llm etc.)