### 10.4 Capital Table Consistency

For batches containing both PAS-3 filings and SH-7 filings for the same CIN, run a batch-level capital reconciliation: the sum of shares allotted across all linked PAS-3 filings should be consistent with the delta in paid-up capital shown in the SH-7. Discrepancies generate a `CAPITAL_TABLE_INCONSISTENCY` flag at the batch level, not the document level.

This batch-level check is shown to the human reviewer as the first view when they open the review interface for a batch — before individual document review begins. If something is wrong at the batch level, individual document review is premature.

---
