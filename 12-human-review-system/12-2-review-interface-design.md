### 12.2 Review Interface Design

**Batch-level entry view:** Before any individual document review, show the reviewer a batch summary grouped by company. For each company: document count, cluster count, flags by severity, capital table reconciliation status. If there are batch-level inconsistencies, they appear here. Individual document review is unavailable until the reviewer acknowledges the batch summary.

**Individual document review — classification tasks:** Side-by-side view of the original PDF (with the first-page text highlighted) and the system's classification decision with its reasoning and confidence. Three actions: Confirm, Correct to [type selector], or Escalate. Correction requires selecting the correct type and optionally adding a note. All three actions are logged with identity and timestamp.

**Individual document review — linking tasks:** Side-by-side view of the candidate parent and the unlinked document. Overlapping signals highlighted in green. Conflicting signals highlighted in amber. The `what_would_confirm` field from Pass 2 shown prominently at the top. Three actions: Confirm Link, Reject Link, or Link to Different Parent (with search). All actions logged.

**Individual document review — validation flag tasks:** For HIGH severity flags, show both source documents side by side with the specific conflicting fields highlighted. The reviewer confirms the discrepancy, marks it as resolved, or escalates. For MEDIUM flags, a single acknowledgment action is sufficient.
