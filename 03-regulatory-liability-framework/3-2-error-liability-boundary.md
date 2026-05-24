### 3.2 Error Liability Boundary

**System classification error:** If the system misclassifies a document and the error is not caught during human review, the liability rests on the human reviewer who confirmed or failed to review the output — not on the system, which will have surfaced its confidence score and flagged uncertain classifications. The audit trail records who reviewed what and when.

**Source document error:** If the PAS-3 itself contains an incorrect allottee count and the system faithfully extracts and reports that incorrect count, the error is in the filing — not in the system. The system's source attribution capability makes this distinction traceable and defensible.

**System error in high-confidence output:** If the system produces a high-confidence extraction that is factually wrong despite appearing certain — a number misread from a poorly formatted table, for example — this is a system failure. It is mitigated by the validation layer's arithmetic reconciliation and by mandatory human review of HIGH severity validation flags. It is not fully preventable, which is why the system's output is positioned as input to human judgment, not as ground truth.
