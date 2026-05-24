## 1. Executive Summary

This document describes the design of a production-grade system for classifying, extracting, and linking Indian corporate filing documents at scale — specifically the document types generated during startup funding rounds and IPO preparation processes regulated under the Companies Act 2013.

The system handles batches of 500-1000 uploaded documents, classifying each by type — SH-7, PAS-3, PAS-5, CCP Conversions, Board Resolutions, MGT-14, EGM/AGM Minutes, and their associated attachments — and constructing verified parent-child clusters that link each filing to its mandatory and conditional attachments.

**Three guarantees this system makes to every consumer of its output:**

Every extracted fact traces to a specific page, paragraph, and raw text snippet in a source document. If the source cannot be identified, the field is not surfaced.

When the system is uncertain — about a classification, a field value, or a document link — it says so explicitly, routes the document to human review, and withholds the uncertain output from downstream consumers until a human confirms it.

Every decision the system makes is logged immutably with the system version, confidence score, and full input context, creating an auditable chain of custody that survives regulatory inspection.

**What this system is not:** It is not the source of truth. The source of truth is always the original document. The system is a high-accuracy classification and linking assistant that makes compliance teams dramatically faster while keeping them in control of every consequential decision.

**Target throughput:** 1000 documents processed and ready for human review in under 15 minutes, P95. Typical delivery under 8 minutes.

**Target straight-through processing rate:** 88-92% of documents classified, linked, and validated without human intervention, rising to 95%+ within months of production operation as prompt calibration matures.

---
