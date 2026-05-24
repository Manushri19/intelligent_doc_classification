### 16.2 Reprocessing Policy

New documents use the current prompt version immediately. Historical documents retain their original processing version unless explicitly reprocessed.

Reprocessing is non-destructive. A reprocessing run creates new version records for all affected fields. It does not overwrite the original processing output. Both versions are retained and the audit trail records which version is active.

**When to reprocess:** Targeted backfill jobs are run when a breaking prompt change affects a specific document type. The backfill runs in staging first, against a representative sample of historical documents of the affected type. A diff report is generated showing what changed between the old and new classification outputs. Only after engineering and compliance review of the diff report does the backfill run in production.
