### 3.3 Downstream Consumption Policy

Every data point served to a downstream system carries a status field with one of three values:

`system-verified` — classified, extracted, linked, and validated by the system with confidence above threshold. No human has reviewed it. Downstream systems may consume this data but do so accepting the system-verified status explicitly in their integration contract.

`human-confirmed` — a qualified reviewer has confirmed the classification, extraction, and linkage. This is the highest confidence status.

`pending-review` — below confidence threshold or carrying unresolved validation flags. This status is a hard block. No downstream system receives pending-review data. Attempts to retrieve it via API return HTTP 409 with the reason.
