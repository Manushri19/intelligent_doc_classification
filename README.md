## 5. System Overview

The system consists of two distinct sub-systems that operate in sequence.

**System A: Document Intelligence Pipeline**

An asynchronous, five-stage processing pipeline that takes raw PDFs and produces structured, source-traced, confidence-scored document clusters. Accuracy is paramount. Latency is secondary. This pipeline runs entirely in the background after user-triggered batch submission.

```
Stage 1: Ingestion & Pre-Processing
         ↓
Stage 2: Classification Engine
         ↓
Stage 3: Field Extraction
         ↓
Stage 4: Relationship Resolution
         ↓
Stage 5: Validation Layer
```

**System B: Confidence-Gated Output Layer**

The interface between System A's output and all downstream consumers — human reviewers, integrated tools, API clients. This layer enforces the three-tier status model (system-verified / human-confirmed / pending-review) and ensures that no uncertain output reaches a downstream consumer without human confirmation. This is where the accuracy guarantee lives — not in the pipeline, but in the gate.

**Infrastructure Stack:**

PDF Processing: PyMuPDF for native PDFs, AWS Textract for scanned documents.
Orchestration: FastAPI for API layer, Celery for async task execution, Redis for task queue and batch metadata index.
Storage: PostgreSQL for all document metadata, cluster records, validation flags, and audit events. S3 for raw PDF storage.
Classification and Extraction: Claude Sonnet API, async, batched, with structured JSON output enforcement.
Search: PostgreSQL full-text search for Version 1. Elasticsearch evaluated if query performance degrades at scale.
Frontend: Next.js for human review interface.
Monitoring: Datadog for infrastructure metrics, custom accuracy dashboard updated daily.

No vector store in Version 1. No custom ML models. No LangGraph. No Kafka. These are evaluated for Version 2 if production evidence demonstrates their necessity.

---
