### 14.3 Parallelism Architecture

Celery workers handle document-level parallelism. Each stage fans out across all documents in parallel, with stage completion gates before the next stage begins. Within relationship resolution, each CIN-level group resolves independently and in parallel.

The batch metadata Redis index is built atomically before any relationship resolution begins. Pass 1 resolution reads from this shared index — no inter-worker communication required during resolution.
