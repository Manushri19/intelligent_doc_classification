### 6.1 Batch Initiation

Batches are user-triggered. When a user uploads documents — via the UI or API — documents are queued in S3 and a batch record is created with status `UPLOADING`. The user sees upload progress. When the user explicitly clicks "Process Batch," the batch status moves to `QUEUED` and the pipeline begins.

Automatic processing is available as an opt-in setting — "auto-process after 30 minutes of inactivity in this upload session." This is off by default. When enabled, the system is explicit in the UI that the batch will be processed with whatever documents are present at the trigger time.

The batch ID is generated at process initiation, stamped on every document in the batch, and immutable. All downstream references use the batch ID.
