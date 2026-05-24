## 4. Core Architectural Principles

These five principles are non-negotiable constraints. Every implementation decision must be evaluated against them. If a proposed implementation violates one of these principles, it is rejected regardless of the performance or cost benefit.

**Principle 1: Source Attribution or Silence**
Every extracted field has a `source` property containing the document ID, page number, character offset, and raw text snippet. If the source cannot be identified, the field value is null and the field is marked `EXTRACTION_FAILED`. The system never synthesizes, infers, or estimates a value it cannot point to in the original document.

**Principle 2: Explicit Uncertainty**
The system never hides its uncertainty. Low-confidence outputs are marked, routed to human review, and withheld from downstream consumers. The system's job is to be accurately uncertain, not to appear more confident than it is.

**Principle 3: Immutable Audit Trail**
Every system action generates an immutable audit event. No application-level update or delete operations on the audit log. Ever. The audit log is the legal record of the system's operation.

**Principle 4: Human Review is a First-Class Feature**
The human review interface is not a fallback for system failures. It is a designed, optimized workflow that handles the documents the system correctly identifies as requiring human judgment. The quality of this interface directly determines the quality of the system's output.

**Principle 5: Boring Infrastructure, Novel Domain Logic**
The hard problems in this system are in the domain logic — the MCA filing taxonomy, the parent-child cardinality rules, the validation logic, the confidence calibration. The infrastructure is deliberately conventional: FastAPI, Celery, PostgreSQL, Redis, S3. No infrastructure novelty that the team doesn't already know how to operate under pressure.

---
