### 9.6 Cross-Batch Orphan Resolution

Orphans persist in the orphan resolution store for 90 days. After 90 days, an unresolved orphan is marked `PERMANENTLY_UNRESOLVED` and archived.

Every new batch, before its own relationship resolution begins, checks every document in the new batch against the `cross_batch_search_key` index of all open orphans. If a new document satisfies an orphan's search key, the orphan is tentatively resolved and routed to human review for confirmation. When confirmed, the cluster is updated, the orphan is closed, and the user who submitted the original orphaned batch receives a notification.

When an orphan is resolved by a late-arriving parent, the completed cluster is reprocessed through the validation layer — not the full pipeline — to run arithmetic reconciliation against the now-complete cluster. If the completed cluster fails validation, a new HIGH severity flag is generated and the relevant reviewer is notified immediately.

---
