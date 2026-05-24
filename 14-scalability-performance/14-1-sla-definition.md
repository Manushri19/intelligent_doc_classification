### 14.1 SLA Definition

**Target: 1000-document batch processed and ready for human review in under 15 minutes (estimated), P95.**

Typical delivery: under 8 minutes (estimated) for a batch with standard PDF quality mix. The gap between target and typical is the operational buffer for OCR degradation, LLM API latency spikes, and retries.

Users are notified by webhook when batch processing completes. Users do not poll. They upload and continue working. When the batch is ready, they receive a notification.
